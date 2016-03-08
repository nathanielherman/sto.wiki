In some cases it might be nice to not lock in the lock phase, if e.g. two concurrent writes to something don't conflict. But, we still need to lock in the lock phase in order to invalidate reads.

An example of this is with `List.size()` (which two separate inserts could update without conflict):

```
List<int> l1 = [];
List<int> l2 = [];
t1 {
  int size = l1.size();
  l2.insert(size);
}

t2 {
  int size = l2.size();
  l1.insert(size);
}
```

If we don't lock in the lock phase, these can both commit at the same time. The check() phases of both transactions will both succeed if they run at the same time, and then we end with a final state of `l1 == [0]`, `l2 == [0]`.

But that is not a serial order.  
If t1 ran first and then t2, the final result would be `l1 == [1]`, `l2 == [0]`.  
If t2 ran first and then t1, the final result would be `l1 == [0]`, `l2 == [1]`.

Thus, `l1 == [0]`, `l2 == [0]` isn't a valid result from these two transactions running.