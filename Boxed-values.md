```c++
template <typename T> boxed_versioned_value {
public:
    typedef T value_type;
    typedef uint64_t /*???*/ version_type;
    static boxed_versioned_value<T>* make(version_type version, value_type&& value);
    boxed_versioned_value<T>* change(value_type&& value);
    version_type version() const;
    const T& value() const;
    void lock();
    void unlock();
}
```
