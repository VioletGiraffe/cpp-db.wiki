Disk-aware, SSD-friendly WAL operates in chunks equal in size to the underlying disk's block size. 

## Basic principles
* All modifying operations are first logged in consecutive order.
* Then the data is submitted to the storage, but not flushed immediately. When the storage is flushed, a "transaction complete" message is logged.
* A block-sized buffer is accumulated for the WAL data. Once a block is full, it is flushed and it is at this point that the transaction can be confirmed to the client.
* Records in the log need unique IDs / numbers to indicate that a previously pending operation has completed on the storage (or failed).
It would be possible to patch operation result back into its original log entry, but that's write amplification and poor I/O performance.

TODO: does the WAL need to know if the transaction succeeded or failed?

Problem: a single writer, or 2-3-4 writers, may never be able to fill up the block if they're waiting for one write to succeed before commencing the next.    
Possible solutions:
* Flush on timer even if the block is incomplete.
* Support for transactions: if the client can make several modifying requests in one batch (transaction) that will either all succeed or all fail atomically, a single client can fill up the buffer faster. But it does not guarantee that a stall can never happen, so timeout is still needed.

## WAL storage format

  |            Field                |           Size              |        Offset from start        |
  |---------------------------------|-----------------------------|---------------------------------|
  | Complete entry SIZE (inc. hash) | sizeof(EntrySizeType) bytes |                         0 bytes |
  | Operation STATUS                |                     1 byte  | sizeof(EntrySizeType)     bytes |
  | Serialized operation DATA       |         var. length         | sizeof(EntrySizeType) + 1 bytes |
  | HASH of the whole entry data    |      sizeof(HashType) bytes | [SIZE] - sizeof(HashType) bytes |



