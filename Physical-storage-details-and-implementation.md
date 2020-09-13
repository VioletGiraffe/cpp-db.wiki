* Tombstone values for marking deleted records can only be used in a stream of equally sized (and fixed-sized) records. Otherwise a live record that only partially occupies a former larger gap may obscure the tombstone.
* Tombstone values are not required for normal operation, only for recovery from abnormal termination when free space map (FSM) goes out of sync with the data storage itself.
* Column-oriented storage? 
* Each column in its own file? Then at least statically-sized columns can be re-scanned for dead records.

Are there any other benefits to column-wise storage?
How to ensure transactional safety?