* Disk-aware: acknowledges that while disks are byte-addressable, in reality there is a smallest unit of reading and writing, e. g. 4 KiB. A write across the block boundary may be torn.
* SSD-friendly: updating (writing out) less than the SSD block size creates write amplification.

In practice, the DB block size should be equal to the FS cluster size, which should be equal to the disk block size.

### Paged database storage
The DB block, from now on called **page** to distinguish from the physical storage block, is the smallest unit of disk IO, but at the same time it's the largest atomic unit. Using smaller IO requests is both inefficient and problematic for post-crash recovery (because attempting to write a single byte will physically touch more than that, resulting in unexpected corruption of the surrounding data in case of a malfunction). Using larger units is not atomic which creates additional challenges for crash recovery.




