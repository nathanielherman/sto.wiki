## Where we are now

* Our version of Silo is beating Silo on TPC-C.
    * We are using Silo's TPC-C code, have hooked it up to a transactional Masstree.
    * Important optimizations included:
     * Don't read our writes (or at least don't read our writes for read-only transactions!)
     * Do as little boxing as possible. In particular, store version number in same allocation as string data
     * Only sort the writes (not reads) in a transaction
     * Use jemalloc, string arenas, and overwriting of values in the tree to reduce malloc calls/slowness
    * Performance graphs:
      ![](./images/tpcc.png =200x200)
      ![](./images/ycsb.png =200x200)
    * Code interface looks like:
     * MassTrans class which supports transGet, transPut, transInsert, etc.
      * light wrapper on top of that for interfacing with TPC-C code

## Where we are going

* Better support for overwritable values
* STAMP
 * In particular, a few of the benchmarks (network intrusion detection and gene sequencing) look interesting to get an idea of what non-database-y uses STM/specifically our system has
  * These tests use data structures such as linked lists and queues, which can probably be better implemented at a higher level than just using traditional STM (i.e., our system should have some success here)
* PLDI paper plans... "what have we done?"
