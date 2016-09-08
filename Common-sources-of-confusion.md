#What's this?

As different pieces of the project evolve at different paces, especially with the likely inclusion of TicToc transaction timestamps, terms/variable names within the project is becoming increasing confusing and inconsistent. In addition to a clean-up effort, this document highlights a few sources of confusion and tries clarify them. Hopefully this can serve as a guideline/memo for the code cleanup as well.

#What's the difference between...
##1. `node_version` and `TVersion`/`TicTocVersion`?

`node_version` is used in Masstree, and `TVersion` and `TicTocVersion` are used by STO. `TicTocVersion` is also called `timestamps` in various member methods of `TransItem` and `TransProxy`. A `TicTocVersion` contains 2 timestamps, hence the plural.

Older versions of STO assumes that Masstree and STO use similar representations for their respective version numbers. This will no longer be true when we incorporate TicToc concurrency control. Modifications to `TItem` objects are made to fix this problem and make the system more general.

##2. `TransProxy::add_read()` and `TransProxy::observe()`?

Both add "stuff" to the read set of a transaction, but different "stuff". `add_read()` can add arbitrarily-typed data to the read set, whereas `observe()` only adds STO version numbers (aka. `TVersion` and `TicTocVersion`). As mentioned earlier, older versions of STO assumes that Masstree and STO both use 64-bit version numbers for OCC. Based on this assumption, `add_read()` and `observe()` both store the corresponding "read value" to the `rdata_` field in a `TItem`. `rdata_` itself only provides 64 bits of storage space, and a template meta-program decides whether to store the value inline or with a pointer indirection.

This trick becomes problematic when TicToc timestamps require more space than a single 64-bit word. Our current solution is simple: have a dedicated field in every `TItem` to store the TicToc timestamps (called `otss_`, observed timestamps), and keep the old `rdata_` field for all other types of data. We also added a new `observe_bit` to the `TItem` flags, indicating the existence of valid TicToc timestamp values in the `otss_` field.

Note that Masstree's `node_version`-typed values are just generic values from STO's point of view, so they must be added to read sets using `add_read()` instead of `observe()`.

A misconception I had for a long time is that `observe()` checks for opacity and `add_read()` doesn't. This is **FALSE**. Both can provide opacity.

##3. `TransProxy::has_read()` and `TransProxy::has_observation()`?

The former checks for `read_bit` in `TransItem`'s flags, the latter checks for `observe_bit`. As mentioned above, `read_bit` indicates the validity of `rdata_`, and `observe_bit` indicates the validity of `otss_`.

##4. `TransProxy::observed_timestamps()` and `TransProxy::read_value()`?

Again, this is due to the changes made to `TItem` to better accommodate TicToc timestamps. `observed_timestamps()` returns the timestamps stored in `otss_`, and `read_value()` returns data stored via `rdata_`. In the case that a value is not stored in `rdata_` in-line, `read_value()` will handle the indirection for you and return a lvalue reference to the full value.