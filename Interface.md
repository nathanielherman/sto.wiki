*Designers* are programmers responsible for writing transaction-aware objects; *users* are more naive programmers who use those objects in their programs.

Transactional programs work as follows:

1. The user initiates a transaction by declaring a `Transaction` object.
2. The user calls transaction-aware methods on transaction-aware objects. Example methods are “transactional read,” “transactional write,” “transactional look up item,” “transactional remove key.” In this description, those methods are assumed to take the relevant `Transaction` object as an argument; we hope in the long run to develop syntactic sugar that supplies that object automatically. We’ll call those transaction-aware methods *txn-methods*.
3. The implementation of each txn-method interacts with the `Transaction` object, for instance to record the version number read or the value written. The `Transaction` object exports an interface for this purpose; call it the *txn-store* interface. The txn-store interface basically comprises a read-set and a write-set. Users never call the txn-store interface directly, but designers must interact with it.
4. The user commits or aborts the transaction by calling a method on the `Transaction`. This passes control to the `Transaction` object.
5. The `Transaction` object verifies the transaction and either commits or aborts it. During the commit protocol, it iterates through the txn-store and interacts with the relevant transaction-aware objects. The transaction-aware objects export an interface for this purpose called the *txn-commit* interface. Users never call the txn-commit interface directly, but designers must implement it.

## Txn-method

Txn-methods are data-type-specific, so there’s no single definition of the interface. Here, though, is an example set of txn-methods, from our `Array`.

```c++
class Array1<T> : public Shared { ...
    T transRead(Transaction& t, const Key& k);
    void transWrite(Transaction& t, const Key& k, const T& v);
};
```

Users call txn-methods.

## Txn-store

The txn-store interface is intended for txn-methods to use. A txn-method calls `Transaction::item` to fetch a “transaction item,” which represents the state for a given transaction, shared object, and key. A TransItem is essentially an abstract-datatype version of a transactional memory word. The txn-method then calls methods on the `TransItem` to store relevant information about the transaction, such as the read version and the written value.

```c++
class Transaction { ...
    TransItem item<K>(Shared* shared, K key);
};

class TransItem {
    K key<K>() const;

    bool has_read() const;
    bool has_write() const;

    void add_read<T>(T version);
    void add_write<T>(T value);

    T read_value<T>();
    T write_value<T>();

    void remove_key<K>(); // free storage for key if necessary
    void remove_read<T>(); // also frees read_value<T> if any
    void remove_write<T>(); // also frees write_value<T> if any

    // TransItem also exports other methods for convenience,
    // especially a set of boolean flags. These methods and
    // state are uninterpreted by Transaction.
    bool has_undo();
    bool has_after_commit();
    void add_undo();
    void add_after_commit();
    void remove_undo();
    void remove_after_commit();
};
```

The `Transaction::item()` method looks up an existing item with the same shared object and key and returns it if it exists. If not found, the method creates a new item, adds it to the item list, and returns it. This new item is empty except for the key (`has_read()` and `has_write()` are false).

`Transaction::item()` can be expensive, since it must search the read and write sets for an existing occurrence of the item. This is often not required. For performance reasons, we also provide other special-purpose methods for adding items. These multiple methods are an alternative to the `combine` interface from the proposal. It is not clear to us how many of them are important for performance.

```c++
class Transaction { ...
    TransItem insert_item<K>(Shared* shared, K key);
    TransItem read_item<K>(Shared* shared, K key);
    TransItem fresh_item<K>(Shared* shared, K key);
};
```

* `insert_item`: Add an item for a key that *must not* be in the read or write set yet. Used when inserting new items into containers.
* `read_item`: Add an item for a key that will be read (not written). The designer must not call `add_write()` on the resulting item. In some cases this can be faster.
* `fresh_item`: Create a new item for a given key. The returned item will always have `!has_read() && !has_write()`. Used when read-my-writes is not required.

Not described here is the method we use to compare keys. This is actually unresolved in our current code. Something like `compare()` will be required, but for efficiency with the common case of pointer/integer keys, we will need to do it differently.

## Txn-commit

The txn-commit interface comprises methods called by `Transaction` during commit or abort time. Users never call txn-commit methods directly. Instead, they call txn-methods appropriate for the shared objects’ types (e.g., “add item,” “remove item”). The txn-commit interface is implemented by every shared object, and is defined on the `Shared` class.

Each `Shared` method takes a `TransItem`, described above, which holds an item’s transactional state: the version number read, if any; the value written, if any; and the relevant key, if the `Shared` is a container.

```c++
class Shared {
public:
    abstract virtual void lock(TransItem& item);
    abstract virtual bool check(TransItem& item, Transaction& t);
    abstract virtual void install(TransItem& item);
    abstract virtual void unlock(TransItem& item);

    // optional; default implementation does nothing
    virtual void cleanup(TransItem& item, bool committed);
};
```

The implementations of these methods should act as follows.

* `lock`: Lock the state corresponding to the item. Called only on items with `has_write()`.
* `check`: Verify that the item may commit. Called only on items with `has_read()`. Returns true if the item may commit (e.g., the read version has not changed), false otherwise.
* `install`: Perform the write. Called on items with `has_write()` at the commit point, assuming all `check` methods returned true. The items are locked by `lock()`.
* `unlock`: Unlock the state corresponding to the item. Called only on items with `has_write()`.
* `cleanup`: Clean up the state corresponding to the item. This should free any storage allocated by the shared object for the item, such as strings allocated for values. Combines the functionality of `undo()` and `after_commit()`. Is *not* called with the item locked.
