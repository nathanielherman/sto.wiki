## Shared interface

```c++
class Shared {
public:
    abstract virtual bool check(TransItem& item, Transaction& t);
    abstract virtual void lock(TransItem& item);
    abstract virtual void unlock(TransItem& item);
    abstract virtual void install(TransItem& item);

    // optional; default implementations do nothing
    virtual void undo(TransItem& item);
    virtual void after_commit(TransItem& item);
    virtual void cleanup(TransItem& item);
};
```
