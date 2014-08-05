```c++
template <typename T> boxed_versioned_value {
public:
    typedef T value_type;
    typedef uint64_t /*???*/ version_type;
    static boxed_versioned_value<T>* make(version_type version, value_type&& value) {
        return new boxed_versioned_value<T>(version, std::move(value));
    }
    boxed_versioned_value<T>* change(const value_type& value_to_be_applied) {
        return this;
    }
    void apply_update(value_type&& value) {
        lock();
        value_type* old_value = value_;
        value_ = new value_type(std::move(value));
        RCU FREE old_value;
        UPDATE VERSION;
        unlock();
    }
    version_type version() const {
        return version_;
    }
    const T& value() const {
        return *value_;
    }
    void lock();
    void unlock();
private:
    version_type version_;
    value_type* value_;
    boxed_versioned_value(version_type version, value_type&& value)
        : version_(version), value_(new value_type(std::move(value))) {
    }
}
```

How to use to update during execution:

```c++
boxed_versioned_value<T>* old_vers_value = ...;
boxed_versioned_value<T>* new_vers_value = old_vers_value->change(new_value);
if (new_vers_value != old_vers_value) {
    old_vers_value->rcu_free();
    install new_vers_value in data structure;
}
```

How to use to update during commit:

```c++
boxed_versioned_value<T>* vers_value = WRITE SET MEMBER;
vers_value->apply_update(std::move(new_value));
```
