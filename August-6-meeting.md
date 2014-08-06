## Where we are now

* Our version of Silo is beating Silo on TPC-C.
    * We are using Silo's TPC-C code, have hooked it up to a transactional Masstree.
    * Important optimizations included:
     * Don't read our writes (or at least don't read our writes for read-only transactions!)
     * Do as little boxing as possible. In particular, store version number in same allocation as string data
     * Only sort the writes (not reads) in a transaction
     * Use jemalloc, string arenas, and overwriting of values in the tree to reduce malloc calls/slowness
    * Performance graphs:
      ![](images/tpcc.png)
      ![](images/ycsb.png)
    * Code interface looks like:
     * MassTrans class which supports transGet, transPut, transInsert, etc.
      * light wrapper on top of that for interfacing with TPC-C code

## Where we are going

* Better support for overwritable values
 * Mostly done now
 * Our interface for this is as follows:
  * For trivial types we store them in the tree as a boxed (version, value) pair
  * For nontrivial types, by default, we store them in the tree as a boxed (version, value*) pair (i.e. double boxed), so we can do atomic updates/rcu freeing
  * Can also template the tree with a custom box type, for instance our version of Silo uses a box of (version, size, capacity, data) (i.e., all needed data is stored in the same allocation). 
       * Because the string data is stored inlined with everything else, in some cases it needs to be resized if we overwrite with a larger string, and doing this requires a locked update on the tree.
       * To handle this we: at transaction execution time, detect if an update will require a realloc. If so, we mark invalid the current box (to prevent further changes), make a new, bigger box, but store the old data in it, then do a locked update to switch the tree to point to our new box (which is bigger but with the same data). This way our update will be guaranteed to succeed at commit time.
* STAMP
 * In particular, a few of the benchmarks (network intrusion detection and gene sequencing) look interesting to get an idea of what non-database-y uses STM/specifically our system has
  * These tests use data structures such as linked lists and queues, which can probably be better implemented at a higher level than just using traditional STM (i.e., our system should have some success here)
* PLDI paper plans... "what have we done?"