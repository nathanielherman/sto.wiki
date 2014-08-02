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