## Create
Phases:
1. Write to WAL.
2. Write the new data to storage.
3. Update the index.
4. Mark the operation in WAL as successful.

1, 2 and 3 are independent; 4 depends on 1-3.

## Read

## Update

## Delete