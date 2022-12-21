* Disk-aware: acknowledges that while disks are byte-addressable, in reality there is a smallest unit of reading and writing, e. g. 4 KiB. A write across the block boundary may be torn.
* SSD-friendly: updating (writing out) less than the SSD block size creates write amplification.

In practice, the DB block size should be equal to the FS cluster size, which should be equal to the disk block size.

### Paged database storage
The DB block, from now on called **page** to distinguish from the physical storage block, is the smallest unit of disk IO, but at the same time it's the largest atomic unit. Using smaller IO requests is both inefficient and problematic for post-crash recovery (because attempting to write a single byte will physically touch more than that, resulting in unexpected corruption of the surrounding data in case of a malfunction). Using larger units is not atomic which creates additional challenges for crash recovery.

It is presumed that the hardware guarantees atomicity when writing exactly the block-sized amount of data.
* TODO: Assert that DB page size is equal to the FS cluster size. If possible, also check the hardware block size.

* The storage file consists of a whole number of pages. Each page can be populated with data records (tuples) completely or partially.    
Instead of referring to records by physical byte-level file offset, page number and offset within the page can be used.

###Page structure
At 4 byte alignment and 4K page, 10 bits is required to store PgO.
At 8 bits per entry, the alignment is 16 (records smaller than 16 bytes will waste some space).
* Compromise: 16 bits per slot for addressing down to single byte. Varlen records cannot have a very small size, so using 2 bytes per slot is acceptable.
* Slots start from the first byte of the page and grow up, records are being added at the end of the page and grow inwards.
* Slot has value 0 if it's empty. An empty slot is the last slot.
* Tables with fixed size records do not need slots. Records are added from the beginning of the page + 2 bytes. The first 2 bytes of the page indicate the number of records stored.

###Indexing records in the storage
File offset = Page number * Page size + Record offset.

* Example: 1 PiB storage, 4 KiB page. Number of bits to store PgN: 50 (petabyte) - 12 (4K) = 38. Number of bits to store PgO with byte-level addressing: 12 (50 bits total). With 4 byte alignment: 8 (1 byte), 46 bits total. Useful choice: 40 bits for PgN (up to 4 Petabytes) + 8 bits for PgO = 48 bits = 6 bytes total: 5 bytes for PgN, 1 byte for PgN.    
* Max number of records in a page: 4096 / 4 = 1024, minus whatever metadata the page will have to store.

Assuming 8 TiB worth of data = 2^31 pages, the required storage for indexing these pages with memory-efficient flat hash map roughly is 2^31 * (8 bytes per record ID + 6 bytes per record offset + 1 byte hash table overhead) = 30 GiB :'(    

 * Assuming 8 TiB worth of data = 2^31 pages as above, storing just the PgN in the index requires 28 GiB :/ Might as well index complete record locations.
 * But without any metdata inside the page it's impossible to tell where record boundaries are if their size is not fixed.
 Hence, table of contents is required if the schema has var length fields.

### Page cache
Pages are loaded into a RAM cache as they are referenced. Referencing a record loads the whole page that contains that record.    
It is possible to reduce the index to storing just the PgN, omitting the page offset. The required record can be found by linear scanning, but only if records are fixed size. If not, either a complete record address must be indexed (with PgO), or something like the slotted page has to be used, trading RAM space for disk space and facilitating linear search for variable length records.
