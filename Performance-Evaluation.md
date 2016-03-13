# Comparison with Boosting

## Red-black tree as map

* `vacation` low contention (`vacation -n2 -q90 -u98 -r1048576 -t4194304`), run time in seconds, the lower the better (run on our mat machine):
  + 1 thread
    - tl2: 33.37
    - boosting: 15.54
    - sto: 16.69
  + at 4 threads
    - tl2: 9.95
    - boosting: 5.05
    - sto: 5.50
  + at 16 threads
    - tl2: 3.45
    - boosting: 1.57
    - sto: 1.84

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

# STAMP: `vacation`

```
high contention (./vacation -n8 -q1 -u60 -r104857 -t4194304):
      1       4      16
seq:  6.648
tl2:  -       86.98  102.5
sto:  -       5.733  2.642
sto+: -       6.432  2.669

low contention (./vacation -n2 -q90 -u98 -r1048576 -t4194304):
      1       4      16
seq:  12.1
tl2:  -       9.943  3.453
sto:  -       5.578  1.846
sto+: -       5.736  1.861
```