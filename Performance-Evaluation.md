# Comparison with Boosting

## Red-black tree as map

* `vacation` low contention (`vacation -n2 -q90 -u98 -r1048576 -t4194304`), run time in seconds, the lower the better:
  + at 4 threads
    - tl2: 10.14
    - boosting: 6.40
    - sto: 6.76
  + at 16 threads
    - tl2: 3.51
    - boosting: 3.48
    - sto: 3.47