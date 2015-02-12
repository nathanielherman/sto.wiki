*Designers* are programmers responsible for writing transaction-aware objects; *users* are more naive programmers who use those objects in their programs.

Transactional programs work as follows:

1. The user initiates a transaction by declaring a `Transaction` object.
2. The user calls transaction-aware methods on transaction-aware objects, such as “transactional read,” “transactional write,” “transactional look up item,” “transactional remove key.” In this description, those methods are assumed to take the relevant `Transaction` object as an argument; we hope in the long run to develop syntactic sugar that supplies that object automatically. We’ll call those transaction-aware methods *txn-methods*.
3. The implementation of each txn-method interacts with the `Transaction` object, for instance to record the version number read or the value written. The `Transaction` object exports an interface for this purpose; call it the *txn-store* interface. The txn-store interface basically comprises a read-set and a write-set. Users never call the txn-store interface directly.
4. The user commits or aborts the transaction by calling a method on the `Transaction`. This passes control to the `Transaction` object.
5. The `Transaction` object verifies the transaction and either commits or aborts it. During the commit protocol, it iterates through the txn-store and interacts with the relevant transaction-aware objects. The transaction-aware objects export an interface for this purpose called the *txn-commit* interface. Users never call the txn-commit interface directly.

## Txn-method

Txn-methods are data-type-specific, so there’s no single definition of the interface. Here, though, is an example set of txn-methods, from our `Array`.

```c++
class Array1<T> : public Shared { ...
    T transRead(Transaction& t, const Key& k);
    void transWrite(Transaction& t, const Key& k, const T& v);
};
```

## Txn-store

## Txn-commit

The txn-commit interface is  `Shared` interface comprises methods called by `Transaction` during commit or abort time. Users never call Shared methods directly. Instead, they call transaction-aware methods appropriate for the shared objects’ types (e.g., “add item,” “remove item”). We ca

Each `Shared` method takes a `TransItem`, described below, which holds an item’s transactional state: the version number read, if any; the value written, if any; and the relevant key, if the `Shared` is a container. The `TransItem` was created by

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

