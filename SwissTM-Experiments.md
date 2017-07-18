## STO
Commit version: [758b314](https://github.com/nathanielherman/sto/tree/758b3140a48640883a240fea05056c655483266d)

Prerequisites: build the `concurrent` executable. In `concurrent.cc`, make sure `ARRAY_SZ` is *10 million*.
```text
$ make concurrent
```

Run the Random Reads & Writes microbenchmark:
* Without pinning
```text
$ ./concurrent 3 array-nonopaque --ntrans=10000000 --opspertrans=100
```
* With pinning
```text
$ taskset -c 1,3,5,7,9 ./concurrent 3 array-nonopaque --ntrans=10000000 --opspertrans=100
```
Note: Make sure the processors selected are idle and on the same socket.

To run the microbenchmark without conflicts, set the `NON_CONFLICTING` macro in `concurrent.cc` to 1, and rebuild and run the `concurrent` executable.

Results on STOO:

| | Conflicting | Non-Conflicting  |
| ------------- |:-------------:| :-----:|
| Pinning | 25.33 | 24.71 |
| No Pinning | 31.83 | 23.51 |

## STO Swiss Generic
Commit version: [47a45b7](https://github.com/nathanielherman/sto/tree/47a45b73e829765c4fef0bf7c610bd290548d53b)

Prerequisites: build the `concurrent` executable. In `concurrent.cc`, make sure `ARRAY_SZ` is *10 million*.
```text
$ make concurrent
```

Run the Random Reads & Writes microbenchmark:
* Without pinning
```text
$ ./concurrent 3 swissgeneric --ntrans=10000000 --opspertrans=100
```
* With pinning
```text
$ taskset -c 1,3,5,7,9 ./concurrent 3 swissgeneric --ntrans=10000000 --opspertrans=100
```
Note: Make sure the processors selected are idle and on the same socket.

To run the microbenchmark without conflicts, set the `NON_CONFLICTING` macro in `concurrent.cc` to 1, and rebuild and run the `concurrent` executable.

Results on STOO:

| | Conflicting | Non-Conflicting  |
| ------------- |:-------------:| :-----:|
| Pinning | 21.58 | 21.04 |
| No Pinning | 26.17 | 17.72 |

## SwissTM
Commit version: [ef5e19b](https://github.com/WeirdSeven/SwissTM/tree/ef5e19bf3610c9d664fa7e203a842a856fdbd7b7)

1. Download and install the  [`libatomic_ops`](https://github.com/ivmai/libatomic_ops/wiki/Download) library (version 7.4.4).
2. Build the `libwlpdstm.a` binary (the result appears in `SwissTM/lib`).
```text
$ cd SwissTM
$ make clean
$ make
```
3. Compile the Random Reads & Writes microbenchmark. In `test_randomrws.cc`, make sure `ARRAY_SZ` is *10 million*, `ntrans` is *10 million*, and `opspertrans` is 100.
```text
$ cd SwissTM/test
$ make random
```
4. Run the microbenchmark
* Without pinning
```text
$ ./test_randomrws
```
* With pinning
```text
$ taskset -c 1,3,5,7,9 ./test_randomrws
```
Note: Make sure the processors selected are idle and on the same socket.

To run the microbenchmark without conflicts, set the `NON_CONFLICTING` macro in `test_randomrws.cc` to 1, and rebuild and run the `test_randomrws` executable.

Results on STOO:

| | Conflicting | Non-Conflicting  |
| ------------- |:-------------:| :-----:|
| Pinning | 17.79 | 17.10 |
| No Pinning | 25.16 | 17.18 |

