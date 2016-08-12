## Sending inserts to different HWKMETRICS nodes..

* Distribute inserts to nodes with the same hashing using Infinispan
  * Each node prosesses the insert and inserts it to the memory mapped file of the compressed series
    * This is to reduce memory usage and try to maximize the amount of stuff kept in the memory for next compaction
    * But needs persistence if there's a lot of timestamps sent during that time or memory is tight
      * Investigate Netty or Chronicle's ByteBuffer enhancements and some sort of lookup table
  * JGroups is used by the EhCache replication (or was - Hazelcast is probably same company these days), this is one option also
  * One more option could be to use AtomicMap, which allows safe reading (a snapshot)
    * We however accept rewriting the same timestamp again - replacing the old one, AtomicMap is based on unmutable objects..
    * Can we verify somehow that if the map changed during reading that we don't delete it?
    * Performance? Usually state machines are not enough performant
* After time series is full (2 hours block time has passed), write the block to the Cassandra (or ditch Cassandra eventually..)
  * This is technically what Facebook's Gorilla uses also, although they use just different memory boundaries
  * Can we force this in Infinispan to happen on the key owning node?
* When compacting, look for out-of-order writes and combine them to the compressed series (this can be done later also)
  * Also, we could write the series to a final place later if using a method where we don't compress right away
* One option is to write directly to Cassandra's data table (like these days) and read the rows afterwards.
  * Data locality must be paid a lot of attention  otherwise the performance will suffer and there's huge amount of data transfers
    * http://www.planetcassandra.org/blog/data-locality-w-cassandra-how-to-scan-the-local-token-range-of-a-table/
