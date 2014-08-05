```c++
template <typename T> boxed_versioned_value {
public:
    typedef T value_type;
    typedef uint64_t /*???*/ version_type;
    static boxed_versioned_value<T>* make(version_type version, value_type&& value);
    boxed_versioned_value<T>* change(const value_type& value_to_be_applied);
    void apply_update(value_type&& value);
    version_type version() const;
    const T& value() const;
    void lock();
    void unlock();
}
```

How to use to update:

```c++
boxed_versioned_value<T>* old_vers_value = ...;
boxed_versioned_value<T>* new_vers_value = old_vers_value->change(new_value);
if (new_vers_value != old_vers_value) {
    old_vers_value->rcu_free();
    install new_vers_value in data structure;
}
```
