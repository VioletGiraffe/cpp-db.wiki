**CREATE (aka INSERT)**:
1. Write the opcode, parameters and unique op. ID to log file.
2. Perform the op.
3. Write the same unique ID the second time to confirm.

Failure handling:
* No log entry or malformed log: no problem.
* Log entry but no confirmation or malformed confirmation: perform the operation again with rewrite.