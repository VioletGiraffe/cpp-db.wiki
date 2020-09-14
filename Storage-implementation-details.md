## Create
Stages:
1. Write to WAL.
2. Write the new record to storage.
3. Update the index.
4. Mark the operation in WAL as successful.

2 and 3 are independent; 4 depends on 1-3. (2 + 3) depends on 1?

## Read
Stages:
1. Write to WAL.
2. Lookup the record's location in the index.
3. Lookup the value at this location in the storage.
4. Mark the operation in WAL as successful.

3 depends on 2, 4 depends on 3. 2 depends on 1?

## Update
### Without "Insert if not present"
Stages:
1. Write to WAL.
2. Lookup the record's location in the index. If it doesn't exist, go to 6. **Or raise an error**?
3. Delete this record (see **Delete**).
4. Update the index with the actual location of the new data.
5. Write the new data to the storage.
6. Mark the operation in WAL as successful.

4 and 5 may be concurrent? All the other stages depend on the previous one linearly.

### With "Insert if not present"
1. Write to WAL.
2. Lookup the record's location in the index. If it doesn't exist, go to 6. **Or raise an error**?
3. Delete this record (see **Delete**).
4. Update the index with the actual location of the new data.
5. Write the new data to the storage.
6. Mark the operation in WAL as successful.

## Delete