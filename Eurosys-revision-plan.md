## Revision plan

Our main technical work is improving our evaluation section, including (1) clearer explanation of the consequences of our data structure choices (i.e., hash tables vs. red-black trees), with measurements (most likely including measurements of our own red-black tree implementation), and (2) a comparison with boosting, as well as more specific requests from the reviewers described below.

Other plans:

* Potential terminology improvements. Read/write => observe/update?
* Description of our support for “predicates,” which allows us to commit transactions conditional on *expressions* like “v.size() > 2”.

## Response to reviews

> ===========================================================================
>                          EuroSys 2016 Review #220A
> ---------------------------------------------------------------------------
>       Paper #220: Type-Aware Transactions for Faster Concurrent Code
> ---------------------------------------------------------------------------
> 
>                       Overall merit: 2. Weak reject [Top 75% but not top
>                                         50% of submitted papers]
>                  Reviewer expertise: 4. I know a lot about this area
> 
>                          ===== Paper summary =====
> 
> The paper describes a new software transactional memory called STO. STO
> utilizes semantic properties of shared data structures in order to improve
> parallelism and to reduce the bookkeeping overhead of the concurrency control.
> The shared data structures are designed and implemented specifically for STO –
> a data structure implementation translates its high level operations (like
> insert and delete on a linked list) into read/write operations on logical
> items. Each data structure exposes a set of logical items, the exact meaning
> of these items is defined by the data structure implementation; from STO's
> perspective a logical item can be seen as a standard memory location. The
> concurrency control of STO is similar to TL2 [10] where the shared memory is
> represented by the logical items.
> 
> The authors implemented various general-purpose data structures for STO, and
> used them in several benchmarks. The experimental evaluation shows that, in
> some cases, STO provides scalable and efficient transactions.
> 
>                         ===== Paper strengths =====
> 
> - The paper describes a generic way to reduce overhead of software
>   transactional memory systems.
> 
> - The paper presents a new practical approach to combine generic concurrency
>   control algorithm with hand-crafted implementations of concurrent data
>   structures.
> 
>                        ===== Paper weaknesses =====
> 
> - Part of the text is vague (especially sections 2 and 3.5). 

We intend to fix this.

> - I am not sure you can safely disable opacity in a C++ application. How do
>   you know that opacity is not required in a given C++ program (like the
>   benchmarks in section 5)? If opacity is violated, then a transaction may
>   have an irreversible effect (e.g., transaction may write to memory that is
>   not protected/managed by STO).

We clearly need to address this misunderstanding. We're not sure how best to do it though.

First off, the *application* disables opacity (via a compile time switch). We don't disable opacity independent of the application. So the application promises that it will behave safely, just as STO applications promise that transactions will not have irreversible effect (e.g. no system calls). This is not actually different from TL2/STAMP absent compiler support (a TL2/STAMP application can write to arbitrary memory inside a transaction, including memory not managed by the STM).

How do we know that disabling opacity is safe for a given application? Well, here is a toy application for which disabling opacity is safe:

```
Sto::Array<int, 300> a;
int thread_func(int n) {
    for (int i = 0; i + n <= 300; i += n) {
        TRANSACTION {
            int tmp = a[i];
            a[i] = a[i + n - 1];
            a[i + n - 1] = a[i];
        }
    }
}
... spawn a bunch of thread_funcs ...
```

Opacity aborts a transaction as soon as the transaction observes inconsistent state. Such a transaction can never commit, but it might otherwise behave badly—access invalid memory, go into an infinite loop, cause a runtime error such as divide-by-zero. But observe that the transaction above can *never* behave badly. The code inside the transaction cannot go into an infinite loop, it never accesses invalid memory, there is no potentially undefined behavior. All potentially-problematic memory accesses are to transactional objects (specifically `a`), and Sto data structures must ensure safety. So this particular application may safely disable opacity.

We are asserting that Silo running TPC-C is also safe without opacity. We assert this because we wrote Silo. But we worry that a simple assertion is not convincing for the reader.

Perhaps what's needed is a set of rules that describe when opacity can be safely left out. E.g.: If all potentially-problematic memory accesses are encapsulated within transactional objects, and no transaction can loop indefinitely or cause a runtime error, then an application may safely disable opacity.

> - STO will probably have limited performance for read-only transactions
>   (compared to existing approaches like TL2) because STO's commit protocol
>   always checks all read items (in TL2, for example, a read-only transaction
>   is not required to check all read items). See more details below.

FWIW, when opacity is enabled, we don't need to check all read items. Opacity is a global switch, so we will implement an optimized commit protocol for read-only transactions when it is on.

>                    ===== Comments for the authors =====
> 
> - Some commutativity properties cannot be utilized by STO. For example, the
>   first page describes an example for non-conflicting transactions: "if two
>   transactions both increment a shared counter without observing its value,
>   then those transactions don't actually conflict on that counter" ; in this
>   example, it is not clear how STO can use the fact that the transactions do
>   not conflict on the counter. Can you explain what kind of commutativity
>   properties can be utilized by STO?

* We *can* support the counter example. We'll talk about exactly how.
* We're not sure that we can precisely characterize exactly which commutativity properties can be utilized (though we've read much of the commutativity literature), but we will try.

This appears to be a misunderstanding based on our terms “read version” and “write value.” Although the STO code centers around things we call “reads” and “writes”, individual data structure operations can use these things as they wish. It might be better to call them “observations” and “mutations.” A counter increment operation, for example, might store an item with a “mutation” of “INCREMENT COUNTER BY ONE” and no “observation”. At that point STO will correctly detect that the operations do not conflict.

Here's a counter example (needs more checking):

```
class TCounter : public TObject {
    unsigned val_;
    version_type v_;
public:
    void increment() {
        auto it = Sto::item(this, 0);
        if (!it.has_write())
            it.add_write(0U);
        it.add_write(it.write_value<unsigned>() + 1);
    }
    unsigned value() const {
        auto it = Sto::item(this, 0).add_read(v_);
        return val_ + (it.has_write() ? it.write_value<unsigned>() : 0);
    }

    void lock(TItem&) {
        v_.lock();
    }
    void check(const TItem& it) const {
        return v_.same_version(it.read_version<version_type>()) && (!v_.locked() || it.has_write());
    }
    void install(TItem& it) {
        val_ += it.write_value<unsigned>();
    }
    void unlock(TItem& it) {
        v_.unlock();
    }
}
```

Note that increment *does not observe anything*, so a transaction that increments the counter will *never* conflict with any other transaction. (Two transactions that increment will serialize on the lock, but they won't conflict.)

> - Regarding "Unlike STO, however, these approaches integrate the data
>   structures into a concrete untyped memory-word-based STM " (section 2,
>   paragraph 3): I am not sure that in  [14,16,17] the data structures are
>   integrated into a concrete memory-word-based STM.
> 
> - sizeof(TItem) should be a function of sizeof(R) and sizeof(W). How do you
>   know the size of TItem if sizeof(R) and sizeof(W) depend of the data
>   structure implementations?

“Simple” `R` and `W` objects are stored in the `TItem` directly. (C++ terms: pointer-sized objects `sizeof(T) <= sizeof(void*)` that are trivially-copyable `std::is_trivially_copyable<T>::value == true`.) Other items are stored in separately-allocated buffers; the `TItem` holds a pointer into that buffer. This lets Sto support large objects, though not for free.

> - In TObject: why do you use a "lock" method rather than a "trylock" method?
>   If a logical item is already locked by another transaction, then the current
>   transaction will probably be aborted. Furthermore, if "trylock" is used,
>   then there is no need to sort the items (to prevent deadlocks).

We're going to experiment with trylock, thanks!

> - If the global version is stored in a single global variable, then why do you
>   need to call "increment_version" in figure 2?

This is a good catch. It should read `vs_[it.itemid<int>()] = Sto::commit_tid()`.

> - In figure 2, the version in each vs_[i] is managed independently. This is
>   different than TL2. Can you explain the differences?

In TL2 there's a single version number pool for all memory locations; in STO each data structure manages its own version numbers. This fits in with our overall design of leaving data layout decisions to the data structure designers. It has some cache layout benefits (putting version numbers next to data).

> - Can you describe a concrete scenario where the extended version check
>   (section 3.5) improves the quick check?

Yes, we'll do this.

> -  The authors should evaluate the performance of STO for read-only
>    transactions. This is expected to be high since STO checks all read items
>    in read-only transactions (in contrast to other STM approaches). If we
>    ignore for a moment the side-effects that disabling opacity may cause, and
>    assume that opacity may indeed be disabled as suggested in the paper, then
>    this additional overhead is inherently required.

The overhead is required, but only if opacity is disabled. When opacity is enabled, as it is in most of our benchmarks, we don't require the overhead. But we will evaluate this.

> The following example shows that if opacity is disabled and STO would not
> check all read items in read-only transactions, then the commit protocol would
> be incorrect. Consider the following execution where T1 and T2 are two
> transactions and A is an instance of TArray<int,int> (as described in figure
> 2):
> 1) initially A[1]=0 and A[2]=0
> 2) T2 calls to A.set(1,100) and A.set(2,100)
> 3) T1 reads 0 from A[1] (by calling A.get(1))
> 4) T2 commits 
> 4) T1 reads 100 from A[2] (by calling A.get(2))
> 5) T1 can commit even though it has observed an inconsistent state (assuming
>    that T1 does not check A[1] and A[2])

This commit protocol is incorrect, but as the reviewer notes, it's not our commit protocol.

> ===========================================================================
>                          EuroSys 2016 Review #220B
> ---------------------------------------------------------------------------
>       Paper #220: Type-Aware Transactions for Faster Concurrent Code
> ---------------------------------------------------------------------------
> 
>                       Overall merit: 2. Weak reject [Top 75% but not top
>                                         50% of submitted papers]
>                  Reviewer expertise: 4. I know a lot about this area
> 
>                          ===== Paper summary =====
> 
> This paper proposes a software transactional memory
> framework called STO for building transactional data 
> structures that eschew traditional TM conflict detection 
> (tracking read and write sets for individual objects or 
> memory grains) in favor of transactional objects that 
> detect conflicts with semantic knowledge of which operations 
> can and cannot proceed concurrently. This re-organization 
> of concerns enables a data structure implementer to
> tailor conflict detection to the semantics of the 
> data structure itself. The ostensible benefit is
> both a reduction in overhead (read-write set tracking 
> is obviated and replaced with much lower-overhead
> mechanisms in the common case) and reduction in 
> conflict rates (due to removing false conflicts induced 
> by RW sharing at fine granularity for abstract operations 
> that actually can commute). Data structures must implement
> a handful of canonical interfaces (e.g. lock, check,
> install, cleanup) and adhere to some conventions 
> thread-safety, enabling the system to apply generic 
> protocols such as validation and commit without understanding
> the semantics of the data structures or their implementations.
> The authors implement a a number of data structures within 
> this framework and evaluate it on STAMP, Silo, and httpd.
> 
>                         ===== Paper strengths =====
> 
> + An interesting point in the optimistic concurrency design space.
> + Clearly effective at improving performance relative to fully
>   general STM. 
> + Data structure library is a good contribution with interesting 
>   implementation and optimization details.
> 
>                        ===== Paper weaknesses =====
> 
> - Imperfect methodology: inappropriate baseline in part of evaluation.
> - Important missing related work.
> - Appears to give up composability of atomic sections.
> 
>                    ===== Comments for the authors =====
> 
> The framework Is a nice piece of
> software design, factoring all the right interfaces in a way that
> enables a generic engine to drive transactions over data structures
> with opaque implementations. However, the lasting impression is 
> of a solid engineering effort rather than a research contribution. 
> This impression is bolstered by subsequent sections detailing
> the implementation challenges of various data structures.
> The grand ongoing hope of TM is a profitable tradeoff between 
> programmability/generality and performance, enabled by optimism.
> While optimistic concurrency is certainly an important facet of this
> work, any purported goals of programmability are achieved at a higher
> layer in the stack (namely the data structures). 
> 
> Consequently, the real contributions of this paper 
> are the data structure implementations themselves, and exploration
> of an under-explored point in the trade-off space between performance
> and generality. The data structure implementations are much 
> more specialized than what a standard TM system would provide
> given an unsynchronized data structure with the same data structure 
> interface, and we shouldn't be surprised when it is possible for
> a benchmark like STAMP to be accelerated signficantly with such 
> specialization relative to a memory-word based STM like TL2. STAMP
> is an interesting baseline, but arguably the wrong baseline in this
> regard. However, the data structures are more general than a collection
> of concurrent data structures, in that they interoperate through 
> a single concurrency engine. 
> 
> The paper misses an important piece of work: Galois (cites below)
> which took a position very similar in spirit to the one taken here.
> Galois proposes a framework in which which individual data structures specify operations can
> and cannot commute. The resulting system looks winds up with a remarkably
> different-looking solution (hence the oversight is non-fatal)
> despite the strikingly similar motivation and fundamental insights. 

We will have more on Galois.

> Returning to the question of proper baselines: as I mentioned 
> previously, the STAMP comparison TL2 is unfair, as TL2 is trying
> to achieve something much more general. This paper neither characterizes
> the loss of generality/programmability in STO, nor compares to a
> baseline that admits arbitrarily specialized concurrent data structures.

There's some room for discussion here. On the one hand, there isn't really a loss of generality in STO. Thanks to our `GenericSTM` data structure, STO can support transactions on arbitrary memory words, just as TL2 does; we use this facility to make STAMP work. Our experience with STAMP and TL2 also convinced us that absent compiler support, TL2/generic-STM is just not that programmable for users. But on the other hand, generic STM concurrency isn't the point of STO. We don't want to trick ourselves into making a semi-fake generality argument.

We're not sure what the “baseline that admits arbitrarily specialized concurrent data structures” should be. Probably the answer is boosting, about which more below.

> In sum: of course you can do better with specialization, and the 
> STAMP results are exactly what we should expect. I would have rated
> the paper much higher had it handled this issue better. 
> 
> Comments/Nits
> 
> * Regarding composability: it appears this technique gives up 
> on composability, an important TM goal. For example, consider 
> the array implementation in Figure 2. If type T is another
> transactional type it's not immediately obvious that everything
> will continue to "just work". For example, subsequent
> calls to get() will get different copies of the same transactional
> object: do those copies duplicate any meta-data that must be 
> subsequently merged? How do you ensure data structure implementers
> don't write copy constructors that break transactional meta-data?
> It seems entirely plausible to me that SLO has indeed solved these
> problems, but some explicit treatment in the text would eliminate
> a lot of guesswork for readers. 

A fair question. We do allow composition of transactional objects. Our final version will clarify these issues.

> * The paper (and potentially the code) could benefit from much
> clearer nomenclature. A particular sore spot is "TItem"--"item"
> is so watery that it betrays almost nothing about what TItem's
> role is in your system. Arriving at a workable understanding 
> of your system would be a lot easier with some less opaque terms,
> or at least more concrete definitions. The text elucidates TItem
> as "the logical item" class, which isn't much help. Subsequent text
> helps somewhat, but it could be better. 

Fair!

> * Very cool use of RCU (end of section 3). Nice! 
> 
> * The techniques described at the end of the "Read-my-writes"
> section seem dangerous. More generally, it seems there are a lot 
> of ways for a data structure developer to shoot herself in the foot
> with respect to both performance and correctness. 

This isn't wrong.

> * cites [5] and [6] appear to be duplicates.
> 
> Missing cites: 
> 
> @inproceedings{DBLP:conf/pldi/KulkarniPWRBC07,
>   author    = {Milind Kulkarni and
>                Keshav Pingali and
>                Bruce Walter and
>                Ganesh Ramanarayanan and
>                Kavita Bala and
>                L. Paul Chew},
>   title     = {Optimistic parallelism requires abstractions},
>   booktitle = {Proceedings of the {ACM} {SIGPLAN} 2007 Conference on Programming
>                Language Design and Implementation, San Diego, California, USA, June
>                10-13, 2007},
>   pages     = {211--222},
>   year      = {2007},
>   crossref  = {DBLP:conf/pldi/2007},
>   url       = {http://doi.acm.org/10.1145/1250734.1250759},
>   doi       = {10.1145/1250734.1250759},
>   timestamp = {Wed, 13 Jun 2007 10:00:03 +0200},
>   biburl    = {http://dblp.uni-trier.de/rec/bib/conf/pldi/KulkarniPWRBC07},
>   bibsource = {dblp computer science bibliography, http://dblp.org}
> }
> 
> @inproceedings{DBLP:conf/pldi/KulkarniNPSP11,
>   author    = {Milind Kulkarni and
>                Donald Nguyen and
>                Dimitrios Prountzos and
>                Xin Sui and
>                Keshav Pingali},
>   title     = {Exploiting the commutativity lattice},
>   booktitle = {Proceedings of the 32nd {ACM} {SIGPLAN} Conference on Programming
>                Language Design and Implementation, {PLDI} 2011, San Jose, CA, USA,
>                June 4-8, 2011},
>   pages     = {542--555},
>   year      = {2011},
>   crossref  = {DBLP:conf/pldi/2011},
>   url       = {http://doi.acm.org/10.1145/1993498.1993562},
>   doi       = {10.1145/1993498.1993562},
>   timestamp = {Tue, 07 Jun 2011 16:07:38 +0200},
>   biburl    = {http://dblp.uni-trier.de/rec/bib/conf/pldi/KulkarniNPSP11},
>   bibsource = {dblp computer science bibliography, http://dblp.org}
> }
> 
> @inproceedings{DBLP:conf/pldi/KulkarniNPSP11,
>   author    = {Milind Kulkarni and
>                Donald Nguyen and
>                Dimitrios Prountzos and
>                Xin Sui and
>                Keshav Pingali},
>   title     = {Exploiting the commutativity lattice},
>   booktitle = {Proceedings of the 32nd {ACM} {SIGPLAN} Conference on Programming
>                Language Design and Implementation, {PLDI} 2011, San Jose, CA, USA,
>                June 4-8, 2011},
>   pages     = {542--555},
>   year      = {2011},
>   crossref  = {DBLP:conf/pldi/2011},
>   url       = {http://doi.acm.org/10.1145/1993498.1993562},
>   doi       = {10.1145/1993498.1993562},
>   timestamp = {Tue, 07 Jun 2011 16:07:38 +0200},
>   biburl    = {http://dblp.uni-trier.de/rec/bib/conf/pldi/KulkarniNPSP11},
>   bibsource = {dblp computer science bibliography, http://dblp.org}
> }
> 
> ===========================================================================
>                          EuroSys 2016 Review #220C
> ---------------------------------------------------------------------------
>       Paper #220: Type-Aware Transactions for Faster Concurrent Code
> ---------------------------------------------------------------------------
> 
>                       Overall merit: 4. Accept [Top 25% but not top 10% of
>                                         submitted papers]
>                  Reviewer expertise: 3. I know the material, but am not an
>                                         expert
> 
>                          ===== Paper summary =====
> 
> This paper describes STO, an efficient implementation of transactional
> memory. Most of the transactional functionality is embedded in
> specialized objects that can implement their own concurrency
> control. In this sense, this builds on approaches such as
> transactional boosting, but provides a more efficient implementation
> by avoiding global data structures. Experiments show the value of
> their system - STO implementation of Silo, an in-memory database,
> outperforms its custom transactional implementation.
> 
>                         ===== Paper strengths =====
> 
> + clean design that separates the transactional mechanism between the
> global transaction system and the individual transactional objects. 
> + performance improvement over TL2 and Silo.
> 
>                        ===== Paper weaknesses =====
> 
> - Comparison with transactional boosting is missing
> 
>                    ===== Comments for the authors =====
> 
> I really like this paper. The authors can be more honest about the
> similarities between transactional boosting and STO --- the subtle
> difference, I believe, is in how the functionality is separated between the
> transactional system and the individual objects. While transactional
> boosting maintains global datastructures to maintain semantic locks,
> STO makes locking part of the transactional objects. Overall, I
> believe STO is a better realization of prior ideas. 
> 
> The paper should also compare transactional boosting in its
> evaluation. 

We've reached out to the transactional boosting authors. They are not going to be able to provide us with a boosting implementation. So we are working on our own implementation. This process is going well, and we expect to compare with our implementation of boosting in the final version. However, the results may not be as expected. In particular, on our benchmarks, we are finding boosting performs *very similarly* as plain old TL2 (like 5% faster). This is in great contrast with the original boosting paper. Some of this may be implementation bugs that we can iron out by the final copy deadline. But the effect seems real.

Obviously, this isn't how people think boosting performs. The reason appears to be STAMP's choice of data structures. The boosting paper evaluates a STAMP benchmark that heavily uses a red-black tree as an unordered key-value store. This seemed crazy to us. Red-black trees are bad data structures for concurrent access, and *absolutely horrible* for unordered STMs (because frequent rebalancing causes memory conflicts and needless aborts). In some cases they are nevertheless the best data structure to use—in particular, when key ordering is important. But most of the STAMP benchmarks *do not use key ordering*, and in fact the STAMP map interface provides no access to range-scan interfaces or other ways of ordering keys. So in our paper, we replaced the RB tree with a concurrent hashtable when possible. We thought this was fair: it makes STAMP perform much better under TL2, which makes STO's performance win that much sweeter. But the original boosting paper wins over TL2 *on red-black trees*. We think this is because the TL2 RBtree costs are enormous. But when applied to hash tables (our current boosting implementation), the TL2 overheads aren't that bad, so boosting has less room to help.

There are situations where boosting wins. As you might expect, when contention is very very high, a pessimistic locking implementation has advantages over optimistic concurrency control; and we do observe that when contention is very high and our number of threads pretty large, boosting outperforms STO.

Anyway we are still tracking this down and will have more to report soon. We plan to, at minimum, highlight this benchmark change more in the final version, so people are less confused. We may also evaluate the original STAMP implementation, with red-black trees, both against our modified STAMP-TL2 with hash tables, and against our STO red-black trees.

> While the paper as a whole is well written, I would like the authors
> to provide more details on the commit algorithm particularly with
> respect to commuting actions. What happens if commutative cannot be
> explicitly reduced to reads and writes?

See above. We think our names of “reads” and “writes” has misled the reviewer. Commuting actions are mapped onto observations and mutations, and their semantics implemented by data structures. So a commuting action is *not* required to map onto *literal* reads and writes.

> ===========================================================================
>                          EuroSys 2016 Review #220D
> ---------------------------------------------------------------------------
>       Paper #220: Type-Aware Transactions for Faster Concurrent Code
> ---------------------------------------------------------------------------
> 
>                       Overall merit: 3. Weak accept [Top 50% but not top
>                                         25% of submitted papers]
>                  Reviewer expertise: 3. I know the material, but am not an
>                                         expert
> 
>                          ===== Paper summary =====
> 
> This paper presents STO, a STM that explores the semantics of concurrent data structures for improving efficiency. The key idea is to rely on concurrent data structures that internally can use the best concurrency control approach possible and create a management layer that combine accesses to multiple of these data structures. 
> The evaluation performed using STAMP and TPC-s shows good scalability.
> 
>                         ===== Paper strengths =====
> 
> - Supports the use of different concurrency control techniques for different data types.
> 
> - Elegant design, combining data structure with a layer for managing transactions.
> 
>                        ===== Paper weaknesses =====
> 
> - More complex than traditional boosting techniques. No results supporting if it is worth the complexity.
> 
> - Creating new data types is complex.
> 
>                    ===== Comments for the authors =====
> 
> The idea of supporting different concurrency control techniques in different data types, when implementing transactional memory, is interesting and worth exploring. The paper presents an elegant design for achieving this goal.
> 
> Although the paper presents some design patterns for creating new data types, I could not get a feeling of how complex it is to do it. Maybe the authors could add some number of how many lines of code were the data structures in the library before and after transforming them to use in STO.
> Looking at the code in figure 2, I wonder if it was not possible to automatize the creation of some of the code or create a wrapper for existing data structures.
> 
> The evaluation is the weakest part of the paper.
> 
> The main problem is that it misses a comparison with traditional boosting techniques, which are simpler to implement. If we take the results reported in [17] for vacation STAMP benchmark, speedup is higher than the speedup reported in this paper for STO (although the results are not with the same number of threads, machine).
> Without this evaluation it is hard to assess the benefits of STO when compared with related work.

See above on boosting. We don't see as high a speedup as [17] reports, at least so far, but the reason appears to be data structure choice.

> The results of section 5.3 seem to show that creating new data types from others is far from trivial — looking at the results of fig. 4, it seems that having a single lock over the complete data structure would be better than using STO TVector. Is my conclusion correct?

We'll evaluate this, and we may replace this benchmark altogether—we have better examples of iterator use now.

> Section 5.7 adds little in its current form. I agree that discussing the programmer experience is interesting, but the section is too small for being helpful. Maybe you can add some code with before and after versions. Also, you say that the code shrank by 41 lines, but you leave to the author to guess where the size decrease came from.

We aren't sure this section will make it into the final version—we have more to talk about.

> You introduce the term “conflict prevention” for something that, for what I can tell, is commonly known as “concurrency control”.
> 
> ===========================================================================
>                          EuroSys 2016 Review #220E
> ---------------------------------------------------------------------------
>       Paper #220: Type-Aware Transactions for Faster Concurrent Code
> ---------------------------------------------------------------------------
> 
>                       Overall merit: 3. Weak accept [Top 50% but not top
>                                         25% of submitted papers]
>                  Reviewer expertise: 2. I have passing familiarity
> 
>                          ===== Paper summary =====
> 
> The paper presents STO, a software transactional system which can leverage the
> semantics of data structures primitives to boost performance by avoiding
> unnecessary conflicts. STO provides an interface which allows to describe, in a
> fine-grained fashion, the parts of the data structure which are transactional by
> simply wrapping them in a special data type (TItem). For instance, every element
> of a queue can be transactional. As a result, two or more push operations, which
> do not observe the state of the queue, will commute, i.e., they can be executed
> in any order, thus avoiding any unnecessary conflict. In its core interface, STO
> also provides opportunities to customize callbacks triggered when transactions
> are committed, abort, etc. Using these, authors build transactional arrays,
> vectors, lists, queues, and other popular data structures, and show how they
> avoid frequent conflicts which occur with similar structures modeled in another
> STM systems. Authors evaluate the performance of STO, and then conclude.
> 
>                         ===== Paper strengths =====
> 
> * Fine-grained data structure oriented approach to transactions.
> 
> * It provides the building blocks to describe how data structure primitives
>   could affect transactions; thus potentially avoiding unnecessary collisions.
> 
> * Faster transactional data structures
> 
>                        ===== Paper weaknesses =====
> 
> * Some related work on STM seems to be missing (see my note below)
> 
> * The use of types is quite straightforward

?

>                    ===== Comments for the authors =====
> 
> All in all, I like the idea of programmers having control on their transactional
> data structures. While reading the paper, your core idea of having basic units
> (TItem) and a type-driving interface reminds me of STMs in Haskell. There, every
> data structure "item" is a transactional variable (something of type TVar a, for
> some type a).
> 
> http://research.microsoft.com/pubs/67418/2005-ppopp-composable.pdf
> 
> I believe that Haskell STM system does not implement the same validation/commit
> techniques that you describe in your paper -- for instance, I am pretty sure STM
> in Haskell do not handle the idea of locking a TVar so that other transactions
> failed as soon as they observe that the lock is held. Nevertheless, the idea of
> providing fine-grained control over data structure to the programmer is
> there. Have you compared that work with yours?
> 
> Page 1: don't --> do not
> 
> Page 3: aren't --> are not
> 
> Please, do not use contractions in formal text (there are more in the paper).

Sorry, we won't follow this advice. :)

> ===========================================================================
>                                   Comment
> ---------------------------------------------------------------------------
> PC Meeting Summary
> 
> Congratulations. This paper was discussed at length at the PC meeting.
> Please use the reviews to improve the final version of the paper. In
> particular,
> a) experimentally compare your solution to transactional boosting. 
> b) clarify the correctness of opacity support in Sec 3.5 
> c) Discuss whether disabling opacity for Silo is indeed safe. If unsafe, do
>    your experimental results still hold? Please measure the overhead of
>    opacity on Silo.
