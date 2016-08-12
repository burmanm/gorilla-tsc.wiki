## Sending inserts to different HWKMETRICS nodes..

* Distribute inserts to nodes with the same hashing using Infinispan
  * Each node prosesses the insert and inserts it to the memory mapped file of the compressed series
    * This is to reduce memory usage and try to maximize the amount of stuff kept in the memory for next compaction
    * But needs persistence if there's a lot of timestamps sent during that time or memory is tight
      * Investigate Netty or Chronicle's ByteBuffer enhancements and some sort of lookup table
  * JGroups is used by the EhCache replication (or was - Hazelcast is probably same company these days), this is one option also
* After time series is full (2 hours block time has passed), write the block to the Cassandra (or ditch Cassandra eventually..)
  * This is technically what Facebook's Gorilla uses also, although they use just different memory boundaries
* When compacting, look for out-of-order writes and combine them to the compressed series (this can be done later also)