## General concepts
* The index is in RAM and only serialized/deserialized on startup and graceful exit. This is fine because index can always be reconstructed by scanning the main data storage file (until it gets too large - then an index storage mechanism can be devised, but the important thing is that the index is always recoverable as long as the data is consistent).
* **Every record must have a unique primary key field.**
* **Every record must have a tombstone field** (and it must not be the primary key which identifies the record).
* Data is never modified or removed in-place on the disk - all items are persistent. New data is always appended to the end of the storage file. Whether it is insertion of the new item or update of an existing one ultimately makes no difference.
* Deleted data is marked by writing an item with the tombstone field set to the tombstone value. This places restrictions on the tombstone field - it cannot be the primary key field. Otherwise it would be impossible to identify which actual record was modified (deleted or updated).
* The existence of an item can be tested by querying the index.
* The index is not persistent, it is updated on-the-fly to reflect the true current state of the storage. When an item is updated the index only points to the new (most recent) value, and when it is deleted from the database it is deleted from the index.

* **Any write to disk is flushed right away!**

## Create
Stages:
1. Write to WAL.
2. Write the new record to storage.
3. Update the index.
4. Mark the operation in WAL as successful.

2 and 3 are mutually independent; 4 depends on 2 and 3; 2 and 3 depend on 1.

## Read

No WAL entry necessary since it's a non-modifying operation. Multiple reads can execute in parallel! But have to wait for writes.

Stages:
1. Lookup the record's location in the index.
2. Lookup the value at this location in the storage.

## Delete
Stages:
1. Lookup the record's location in the index. If it doesn't exist, abort and report an error.
2. Write to WAL.
3. Locate the record in the storage and write tombstone value.
4. Remove the entry from index.
6. Mark the operation in WAL as successful.

3 and 4 can be done in parallel, all the other operations depend on the previous one.

## Update
Stages:
1. Lookup the record's location in the index. If it doesn't exist, and insert if not present == false, go to 6 and report an error.
2. Write to WAL.
3. Delete this record (see **Delete**).
4. Update the index with the actual location of the new data.
5. Write the new data to the storage.
6. Mark the operation in WAL as successful.

4 and 5 may be concurrent? All the other stages depend on the previous one linearly.

### Further development ideas

* Not writing tombstone values can achieve MVCC, then a separate structure has to track deleted values.
* Storage file can be split into blocks with metadata. Does that simplify anything?
  * Info about deleted and stale (updated records). Garbage collection could be multi-threaded.
  * Locking can be at the block level instead of the whole storage. But this doesn't necessarily require any metadata to be present in the storage itself.
