### Normal operation
1. The log file is cleared upon successful verification on DBMS startup.
2. Writing can only be done by a single thread?
3. Any operation against the database is first logged in append mode, followed by the size of this entry (the operation itself + checksum + size) and the checksum. The checksum is over the whole log entry. See _WAL storage format_ below.
4. Upon successful write to the log, the same operation is performed on the storage.
5. When that completes, the log entry is marked as successful. **Reserve a single bit in the hash field?**
6. Log file can be trimmed during periods of inactivity or cleared altogether after each successful operation. **How many log entries there need be at the same time is determined by how many operations the storage can perform in parallel?**

### Startup recovery
1. Verify the checksum and the format of each entry. The entries should be iterated backwards (since the size is in the end).
If an entry is corrupted, can it be anything but the last one? _Yes, if the storage is multi-threaded?_
Can there be more than one? _Yes, if the storage is multi-threaded?_
2. The corrupted entries from the log can be discarded as the corresponding write to the live data file had not yet happened.
3. For each valid entry from the log that was not confirmed (committed), repair the storage (e. g. by replaying the operation).


### WAL storage format

|  Offset  | Data  |
|---|---|
| +0 | Unique Operation ID  |
| +4 | Operation (serialized)  |
| +Variable - sizeof(operation) | Size of the whole entry (operation + size + checksum = sizeof(op) + 4 + 4) |
| +4 | Checksum of the whole entry - high bit indicates whether or not the OP has been finished successfully |


