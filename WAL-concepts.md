### Main ideas
* Read operation does not require a log entry since it's non-modifying.
* Access to the WAL is single-threaded (enforced by a mutex, if needed).
* Operations are written to the end of the log (its "head") as they are created. Then they are updated as they are completed by the DBMS (either successfully or otherwise). A marker of operation being pending completion / successful / failed is required.    
**The log can be flushed asynchronously**. This creates possibility for double commit during post-crash REDO, but this possibility always exists with REDO and must be handled correctly.
**Note:** ABA problem during REDO when determining whether the operation against the storage has completed or not?
* Thus, at most one operation - the one at the head - can be written to the WAL in a corrupted state. But more than one can be pending completion if the storage supports async requests.
* The log grows from 0 size up. Its head - the most recent operation - is always the last one.
* Operations need an ID so that they can later be referenced and marked completed. But there is no use in having IDs in the log file, they are runtime implementation detail.
* Well-formed log items shouldn't require their size to be stored explicitly in order to read them. It's possible to read the entire log sequentially. But if the last operation at the end of the file - the head - is corrupted, there needs to be a way to detect that. Use a tombstone that will double as the pending completion / success / failure marker?
* There is no need to store the whole log, just the pending operations. But it can be useful for debugging.

(*) The lock may be virtual. It's a way of denying parallel access, in a single-threaded environment the lock is not needed.

### Normal operation
1. The log file is cleared upon successful verification on DBMS startup.
1. Any operation against the database is first logged in append mode.
1. Writing can only be done by a single thread. _What are the implications?_
The size of each entry is located before the actual serialized operation data (which has variable length) - this facilitates iterating the log file starting in the beginning.
Data for the new log entry is composed in memory and then written by a single command to the disk (and flushed). 
    1. Space for the size of the entry is reserved (4 bytes).
    1. Write the unique ID of this operation.
    1. Followed by the actual operation data (var. length).
    1. Now the data size is known and it's written over the placeholder in the buffer. This is the size of the whole entry (the operation itself + checksum + size + ID) - see _WAL storage format_ below.
    1. The checksum is written. It's calculated over the whole log entry - including the size of the entry and op ID. One bit in the checksum is reserved for marking successful operation completion.
    1. The file lock(*) is acquired. This ensures that no more than one operation may be in the process of being written at any time, which means that only the one last operation may be left garbled if there is a system failure.
    1. The buffer is written to WAL and flushed.
    1. The file lock is released.
1. Upon successful write to the log, the same operation is performed on the storage.
1. When DBMS completes the operation, the log entry is marked as successful using the low bit in the checksum value - the checksum is overwritten in-place. This operation acquires the file lock.
**Note:** The operation that just completed may not be the one that's currently the last (the "head" of the log). If the DBMS is asynchronous, the operations may be completed out of order.
This implies that the map of in-progress operation IDs and offsets to their hash value locations (along with the value itself) must be kept. Once the operation succeeds and marking it as such in the log file also succeeds, it may be removed from the pending ops cache.
1. Log file can be trimmed during periods of inactivity or cleared altogether when it contains no pending operations. **How many log entries there need be at the same time is determined by how many operations the storage can perform in parallel?**

### Startup recovery
0. Make sure no one else is using the log file?
1. Verify the checksum and the format of each entry.
If an entry is corrupted, can there be more than one? _Because of the lock - not sensibly. Only if the log storage has been corrupted by some other means than the normal operation of this software. In other words, a regular system crash could only leave one operation in a corrupted state._
Thus: 
    1. Read the size of the entry.
    1. If it's `0xDEADF00D` - abort, this entry was being written when the system crashed.
    1. Read the entry itself. _If the read doesn't succeed - abort? - **No, check for more entries using the size value for skipping invalid entry.**_
    1. Read the checksum. If the read fails or the checksum doesn't match - the corrupted entry can be discarded as the corresponding write to the live data file had not yet happened, and only the last written op ("head" of the log) can be corrupted in this way. Use the entry size to skip this item and check for more. _There should never be any more?_
    1. Check the operation success marker. If it's set - move on. If it's not set, repair the storage (e. g. by replaying the operation).


### WAL storage format

  |            Field                |           Size              |        Offset from start        |
  |---------------------------------|-----------------------------|---------------------------------|
  | Complete entry SIZE (inc. hash) | sizeof(EntrySizeType) bytes |                         0 bytes |
  | Operation STATUS                |                     1 byte  | sizeof(EntrySizeType)     bytes |
  | Serialized operation DATA       |         var. length         | sizeof(EntrySizeType) + 1 bytes |
  | HASH of the whole entry data    |      sizeof(HashType) bytes | [SIZE] - sizeof(HashType) bytes |


### Problems
1. What if an operation is being written to the log (i. e. the lock is held), and DBMS asynchronously completes a previously pending operation? If the system crashes at this moment, a completed operation (either successfully or unsuccessfully) will still be logged as pending.

