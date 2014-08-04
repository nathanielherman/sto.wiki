    MassTrans<SharedString> tree;
    MassTrans<SharedArray<int>> tree2;

    atomic {
        // what to do in case of reallocs
        tree["foo"].append("bar");
        tree["a"] = "d";

        tree2["baz"][3] = 10;
 
        tree.query("a", "z", [] (Str key, SharedString* val) {
            if (hash(key)==0) {
                 printf("%s\n", val.read());
            }
        });
    }

possible solution to realloc problem:

    class SharedString {
        install(TransItem& item) {
            // returns NULL if append is performed in-place
            SharedString *s = this->do_append(item.write_value());
            if (s) {
                c->locked_update(s);
            }
        }

        // somehow has a reference to the thing that contains it.
        Container *c;
    }

probably better solution Eddie suggested:
* at call time, not commit time, object decides if it's going to need a realloc, and if so, does the locked lookup right there (keeping v# etc the same, until commit time). 
* how do we/how does silo handle this with other concurrent updates?? e.g. t1 stores e1 to update, t2 finds e1 needs to be resized to update so does a locked lookup to replace with e2.
 * solution: at locked lookup time: 1) lock e1, mark invalid. 2) copy e1 to e2. 3) put e2 into the table in place of e1 and rcu_free e1. Now t1 will be forced to abort (or, it will commit before step 1 and e2 will have the value t1 set).
   * one unfortunate, but hopefully not very likely side effect, is that we can potentially make reads abort twice from a single update. e.g., t1 does a read of e1, then t2 replaces e1 with e2 during execution time, so t1 aborts at commit time. then t1 tries again, reads e2, then t2 commits, then t1 aborts again because e2's v# changed.


* alternatives:
 * when e1 is replaced, it has a next pointer that is pointed at e2, so other transactions can find that.
 * if t2 replaces e1 with e2 before commit time, it still stores e1 and waits to invalidate e1 til commit time (seems dumb)


What we're trying to solve:
* solutions that make sense for trivial values (just a versioned value basically)
* solutions that work for nontrivial values
** Pointers on pointers may be the best solution (that may be what a std::string shared object would have to do anyway)
* solutions that can be Xtra smart like inlining version with the string data
* what to do with range queries