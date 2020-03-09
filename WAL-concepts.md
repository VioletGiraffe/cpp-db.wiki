### Normal operation
1. Log file is cleared upon successful verification on DBMS startup.
2. Any write is performed into the log first in the append mode in the format: 
  [write address (offset) - 8 bytes] [data length - 8 bytes] [data] [crc of the whole log entry]
3. Upon success, the same write is performed into the live data file.
4. Log file can be trimmed during periods of inactivity?

### Startup recovery
1. Verify the checksum and the format of each entry.  
If an entry is corrupted, can it be anything but the last one?  
Can there be more than one?
2. The corrupted entries from the log can be discarded as the corresponding write to the live data file had not yet happened.
2. For each valid entry from the log, locate, verify and repair this piece of data in the DB file.


