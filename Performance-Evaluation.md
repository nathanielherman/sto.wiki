# Comparison with Boosting

## Red-black tree as map

* `vacation` low contention (`vacation -n2 -q90 -u98 -r1048576 -t4194304`), run time in seconds, the lower the better (run on our mat machine):
  + 1 thread
    - tl2: 33.66
    - boosting: 17.97
    - sto: 16.61
  + at 4 threads
    - tl2: 10.14
    - boosting: 6.77
    - sto: 6.03
  + at 16 threads
    - tl2: 3.51
    - boosting: 3.09
    - sto: 2.52

## Nate's original results (hashtable)

```
low contention vacation (4 threads):
tl2: 3.332613
boosting (+ tl2): 3.065580
STO: 2.476305

high contention vacation (4 threads):
tl2: 5.026499
boosting (+ tl2): 4.282064
STO: 3.615399
```
