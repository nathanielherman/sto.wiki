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

--------

```c++
class inline_string_versioned_value {
public:
    typedef Str value_type;
    typedef uint64_t /*???*/ version_type;
    static inline_string_versioned_value* make(version_type version, value_type&& value) {
        return make(version, value, value.length());
    }
    static inline_string_versioned_value* make(version_type version, const value_type& value, int new_length) {
        size_t size = sizeof(*this) + std::max(value.length(), new_length);
        return new(new char[size]) inline_string_versioned_value(version, value, new_length);
    }
    inline_string_versioned_value* change(const value_type& value_to_be_applied) {
        if (value_to_be_applied.length() <= capacity_)
            return this;
        else
            return make(version(), value(), value_to_be_applied.length());
    }
    void apply_update(value_type&& value) {
        lock();
        MARK INVALID;
        assert(value.length() <= capacity_);
        memcpy(value_, value.data(), value.length());
        length_ = value.length();
        UPDATE VERSION;
        unlock();
    }
    version_type version() const {
        return version_;
    }
    Str value() const {
        return Str(value_, length_);
    }
    void lock();
    void unlock();
private:
    version_type version_;
    int capacity_, length_;
    char value_[0];
    inline_string_versioned_value(version_type version, Str value, int capacity)
        : version_(version), capacity_(std::max(value.length(), capacity)), length_(value.length()) {
        memcpy(value_, value.data(), value.length());
    }
}
```

ACTUAL INTERFACE NATE USED (this is a description of the interface someone would need to implement to make their own custom box):

```c++
Box {
  typedef value value_type;
  typedef version version_type;

  static Box* make(const value_type& val, version_type version);

  // we need this too because we have to: check if it needs a resize; lock/mark invalid the old value; THEN call resizeIfNeeded, do the locked update etc.
  bool needsResize(const value_type& potential_value);

  // returns "this" if no resize needed
  Box* resizeIfNeeded(const value_type& potential_value)

  void set_value(const value_type& v);
  // could just be value_type (not const&)
  const value_type& read_value();

  version_type& version();
};

```

And then you do <pre><code>MassTrans<V, Box> tree;</code></pre> (where Box defaults to the version, value box)