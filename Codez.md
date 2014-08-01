<code>
MassTrans<SharedString> tree;
MassTrans<SharedArray<int>> tree2;

atomic {
 // what to do in case of reallocs
 tree["foo"].append("bar");
 tree["a"] = "d";

 tree2["baz"][3] = 10;

 tree.query("a", "z", [] (Str key, SharedString val) {
   if (hash(key)==0) {
     printf("%s\n", val.read());
   }
 });
}

</code>