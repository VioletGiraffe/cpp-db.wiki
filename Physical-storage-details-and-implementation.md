* Tombstone values for marking deleted records can only be used in a stream of equally sized (and fixed-sized) records. Otherwise a live record that only partially occupies a former larger gap may obscure the tombstone.
* Column-oriented storage? 
* Each column in its own file? Then at least statically-sized columns can be re-scanned for dead records.

Are there any other benefits to column-wise storage?
How to ensure transactional safety?