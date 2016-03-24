## Micro-benchmarks

### Scalability
STO version: [221040e](https://github.com/nathanielherman/sto/commit/221040e328b3fde8b96c5790aa69d07c13e44fb0)

Parameters:

`./concurrent 3 --ntrans=8000000`, use `array` or `array_nonopaque`

### Transaction sizes
STO verison: [221040e](https://github.com/nathanielherman/sto/commit/221040e328b3fde8b96c5790aa69d07c13e44fb0)

Parameters:

`./concurrent 3 array-nonopaque`, total number of items 7096320, median run time in seconds

Results:

```
txn size, time-1th, time-16th, speedup@16
       1,   1.4444,    0.1168,    12.3679
       4,   0.9890,    0.0798,    12.3904
       8,   0.9681,    0.0761,    12.7184
     128,   0.9315,    0.0728,    12.7887
     512,   1.1465,    0.0947,    12.1036
```

##STAMP

### intruder

STO version: [3a04370](https://github.com/nathanielherman/sto/commit/3a043705937d0dba3ed5b32cdc6a86a0e97ffb73)

Parameters:

`./intruder -t1 -a10 -l2048 -n10000 -s1`

Result summary:

```
n              4      16
seq        79.48
stm        173.4   153.9
sto        29.08   11.81
genSTM     159.3   147.6

swisstm     30.3   12.22

{'seq' :    79.48, 'sto' :    29.08, 'stm' :    173.4, 'gen' :    159.3, 'swisstm' :   30.3}
{'seq' :    79.48, 'sto' :    29.04, 'stm' :    162.6, 'gen' :    133.7, 'swisstm' :   30.11}
{'seq' :    79.48, 'sto' :    29.19, 'stm' :    182.2, 'gen' :    164.0, 'swisstm' :   31.5}

{'seq' :    79.48, 'sto' :    11.81, 'stm' :    153.9, 'gen' :    147.6, 'swisstm' :   12.22}
{'seq' :    79.48, 'sto' :    11.71, 'stm' :    143.4, 'gen' :    140.7, 'swisstm' :   11.91}
{'seq' :    79.48, 'sto' :    11.87, 'stm' :    165.1, 'gen' :    157.6, 'swisstm' :   12.39}
```

### genome

STO version: [3a04370(+)](https://github.com/nathanielherman/sto/commit/3a043705937d0dba3ed5b32cdc6a86a0e97ffb73) (trylock spins for 1<<14 times)

Parameters:

`./genome -t1 -g16384 -s64 -n16777216`

Result summary:

```
n              4      16
seq        6.637
stm        2.281   1.206
sto        1.608  0.8354
genSTM     47.25   39.67

swisstm    1.855  0.8736

{'seq' :    6.637, 'sto' :    1.608, 'stm' :    2.281, 'gen' :    47.25, 'swisstm' :    1.855}
{'seq' :    6.637, 'sto' :    1.575, 'stm' :    2.252, 'gen' :     46.7, 'swisstm' :    1.827}
{'seq' :    6.637, 'sto' :    1.686, 'stm' :    2.367, 'gen' :    48.34, 'swisstm' :    2.01}

{'seq' :    6.637, 'sto' :   0.8354, 'stm' :    1.206, 'gen' :    39.67, 'swisstm' :   0.8736}
{'seq' :    6.637, 'sto' :   0.7943, 'stm' :    1.146, 'gen' :    39.02, 'swisstm' :   0.8619}
{'seq' :    6.637, 'sto' :   0.8768, 'stm' :    1.299, 'gen' :    42.09, 'swisstm' :   0.8926}
```

### kmeans

STO version: [2cfe959](https://github.com/nathanielherman/sto/commit/2cfe9596664019f7c993b63cda83cfac8747fb7e)

Parameters:

`./kmeans -p1 -m160 -n160 -t0.001 -i inputs/random-n65536-d32-c16.txt`

Result summary:

```
n              4      16
seq        21.22
stm        13.37   6.915
sto        5.679   2.316
genSTM     6.898   3.286

swisstm    5.653   2.119

{'seq' :    21.22, 'sto' :    5.679, 'stm' :    13.37, 'gen' :    6.898, 'swisstm' :    5.653}
{'seq' :    21.22, 'sto' :    5.665, 'stm' :    11.66, 'gen' :    6.619, 'swisstm' :    5.335}
{'seq' :    21.22, 'sto' :    6.433, 'stm' :     18.0, 'gen' :    7.786, 'swisstm' :     6.51}

{'seq' :    21.22, 'sto' :    2.316, 'stm' :    6.915, 'gen' :    3.286, 'swisstm' :    2.119}
{'seq' :    21.22, 'sto' :    2.132, 'stm' :    4.497, 'gen' :    2.336, 'swisstm' :    1.939}
{'seq' :    21.22, 'sto' :    2.747, 'stm' :    7.847, 'gen' :    3.458, 'swisstm' :    2.611}

```

### labyrinth

STO version: [3a04370](https://github.com/nathanielherman/sto/commit/3a043705937d0dba3ed5b32cdc6a86a0e97ffb73)

Parameters:

`./labyrinth -t1 -i inputs/random-x512-y512-z7-n512.txt`

Result summary:

```
n              4      16
seq        62.43
stm        20.09   10.45
sto        13.89   5.997
genSTM     17.75   7.515

swisstm    15.31   7.959

{'seq' :    62.43, 'sto' :    13.89, 'stm' :    20.09, 'gen' :    17.75, 'swisstm' :    15.31}
{'seq' :    62.43, 'sto' :    13.79, 'stm' :    19.88, 'gen' :    17.33, 'swisstm' :    15.16}
{'seq' :    62.43, 'sto' :    14.09, 'stm' :    20.66, 'gen' :    17.86, 'swisstm' :    15.97}

{'seq' :    62.43, 'sto' :    5.997, 'stm' :    10.45, 'gen' :    7.515, 'swisstm' :    7.959}
{'seq' :    62.43, 'sto' :    5.916, 'stm' :    10.28, 'gen' :    7.323, 'swisstm' :    7.777}
{'seq' :    62.43, 'sto' :    6.071, 'stm' :    10.65, 'gen' :    7.754, 'swisstm' :     8.08}
```

### vacation

STO version: [3a04370](https://github.com/nathanielherman/sto/commit/3a043705937d0dba3ed5b32cdc6a86a0e97ffb73)

Parameters:

* Low contention: `./vacation -c1 -n2 -q90 -u98 -r1048576 -t4194304`
* High contention: `./vacation -c1 -n4 -q1 -u90 -r184857 -t12194304`

Result summary:

```
LOW CONTENTION
n                  4        16
seq            12.72
stm            10.35     3.628
STO            5.466     1.779
STOplus        5.612     1.839
gen            11.11     6.297
boosting       5.856     2.519

swisstm        7.605     2.568

{'seq' :    12.72, 'stm' :    10.35, 'STO' :    5.466, 'STOplus' :    5.612, 'gen' :    11.11, 'boosting' :    5.856, 'swisstm' :    7.605}
{'seq' :    12.72, 'stm' :     10.3, 'STO' :    5.409, 'STOplus' :    5.534, 'gen' :     11.0, 'boosting' :    5.853, 'swisstm' :    7.549}
{'seq' :    12.72, 'stm' :    10.38, 'STO' :    5.485, 'STOplus' :    5.651, 'gen' :    11.24, 'boosting' :    5.877, 'swisstm' :    7.693}

{'seq' :    12.72, 'stm' :    3.628, 'STO' :    1.779, 'STOplus' :    1.839, 'gen' :    6.297, 'boosting' :    2.519, 'swisstm' :    2.568}
{'seq' :    12.72, 'stm' :    3.608, 'STO' :    1.763, 'STOplus' :    1.828, 'gen' :    6.042, 'boosting' :    2.106, 'swisstm' :    2.546}
{'seq' :    12.72, 'stm' :    3.724, 'STO' :    1.783, 'STOplus' :    2.000, 'gen' :    6.483, 'boosting' :    3.295, 'swisstm' :    2.597}

HIGH CONTENTION
n                  4        16
seq            25.99
stm            835.4      1013
STO            28.92     32.37
STOplus         17.8     6.923
gen            533.1     651.4
boosting       20.96     15.15

swisstm         24.2     23.04
{'swisstm' :     24.2}
{'swisstm' :    23.87}
{'swisstm' :    24.59}

{'swisstm' :    23.04}
{'swisstm' :    21.43}
{'swisstm' :     23.5}


{'seq' :    25.99, 'stm' :    835.4, 'STO' :    28.92, 'STOPlus' :     17.8, 'gen' :    533.1, 'boosting' :    20.96, 'swisstm' :     24.2}
{'seq' :    25.99, 'stm' :    826.7, 'STO' :    28.68, 'STOPlus' :    17.77, 'gen' :    527.9, 'boosting' :    19.74, 'swisstm' :    23.87}
{'seq' :    25.99, 'stm' :    841.6, 'STO' :    29.16, 'STOPlus' :    17.82, 'gen' :    547.0, 'boosting' :    21.65, 'swisstm' :    24.59}

{'seq' :    25.99, 'stm' :     1013, 'STO' :    32.37, 'STOPlus' :    6.923, 'gen' :    651.4, 'boosting' :    15.15, 'swisstm' :    23.04}
{'seq' :    25.99, 'stm' :    983.4, 'STO' :    31.52, 'STOPlus' :    6.804, 'gen' :    631.1, 'boosting' :    15.07, 'swisstm' :    21.43}
{'seq' :    25.99, 'stm' :     1043, 'STO' :    33.53, 'STOPlus' :    7.161, 'gen' :    672.6, 'boosting' :    15.19, 'swisstm' :     23.5}
```
### bayes

STO version: [3a04370](https://github.com/nathanielherman/sto/commit/3a043705937d0dba3ed5b32cdc6a86a0e97ffb73)

Parameters:

`./bayes -t1 -v32 -r4096 -n10 -p40 -i2 -e9 -s1`

Result summary:

```
n              4      16
seq        22.73
stm        4.725   13.25
sto        4.382   7.991
genSTM     6.226   8.028



{'seq' :    22.73, 'sto' :    4.382, 'stm' :    4.725, 'gen' :    6.226}
{'seq' :    22.73, 'sto' :    3.698, 'stm' :    3.295, 'gen' :    4.343}
{'seq' :    22.73, 'sto' :    11.47, 'stm' :    8.029, 'gen' :    6.903}

{'seq' :    22.73, 'sto' :    7.991, 'stm' :    13.25, 'gen' :    8.028}
{'seq' :    22.73, 'sto' :    3.618, 'stm' :    8.944, 'gen' :    5.982}
{'seq' :    22.73, 'sto' :    14.08, 'stm' :    23.82, 'gen' :    10.91}
```

## Silo

STO version: [7cc05ce](https://github.com/nathanielherman/sto/commit/7cc05ce86f399f1bdf0dcd3eec33dc0321149ff9)

Parameters (e.g. for STO- aka "us"):
`out-perf.masstree/benchmarks/dbtest --runtime 30  --num-threads 24 --scale-factor 24 -dmbta --bench tpcc --verbose`

Results:
```
1 thread
us
([78018.4, 77626.0, 78097.1, 77326.8, 76716.9], [1054268.0, 1048956.0, 1055351.0, 1044894.0, 1036748.0])
ht
([80517.8, 80852.2, 80827.1, 80849.0, 80957.6], [1088040.0, 1092589.0, 1092236.0, 1092542.0, 1093983.0])
silo
([63382.0, 63597.5, 63377.5, 63335.5, 63232.2], [856754.0, 859673.0, 856692.0, 856112.0, 854733.0])
readmywrites
([75524.9, 75092.9, 75494.3, 76318.7, 75268.6], [1020784.0, 1014952.0, 1020374.0, 1031389.0, 1017345.0])
readmywrites_ht
([78122.9, 79216.8, 78021.1, 77976.7, 78032.1], [1055717.0, 1070496.0, 1054297.0, 1053702.0, 1054447.0])

4 threads
us
([287945.0, 286227.0, 284401.0, 287219.0, 288801.0], [3888763.0, 3865625.0, 3840908.0, 3878973.0, 3900402.0])
ht
([307537.0, 305594.0, 304646.0, 304768.0, 307285.0], [4153801.0, 4127483.0, 4114737.0, 4116420.0, 4150411.0])
silo
([238388.0, 240832.0, 239504.0, 239958.0, 239489.0], [3218638.0, 3251532.0, 3233586.0, 3239850.0, 3233381.0])
readmywrites
([281408.0, 284938.0, 279666.0, 284774.0, 281446.0], [3800541.0, 3848150.0, 3776774.0, 3845771.0, 3801031.0])
readmywrites_ht
([294378.0, 296236.0, 297148.0, 291227.0, 297252.0], [3975403.0, 4000712.0, 4013191.0, 3932856.0, 4014602.0])

24 threads
us
([979767.0, 979534.0, 981540.0, 987124.0, 974855.0], [13229536.0, 13225849.0, 13252767.0, 13328637.0, 13163147.0])
ht
([1030670.0, 1025810.0, 1033330.0, 1033500.0, 1032990.0], [13915123.0, 13849528.0, 13951456.0, 13953199.0, 13946570.0])
silo
([823498.0, 830154.0, 822019.0, 824217.0, 823206.0], [11119376.0, 11208904.0, 11099399.0, 11129390.0, 11115261.0])
readmywrites
([961088.0, 963569.0, 955909.0, 952364.0, 971062.0], [12977374.0, 13010281.0, 12907420.0, 12859186.0, 13111382.0])
readmywrites_ht
([989488.0, 1007320.0, 1006490.0, 992477.0, 986015.0], [13360152.0, 13600154.0, 13589361.0, 13399892.0, 13313155.0])
```

## Boosting microbenchmark
Run the `exp_boosting_micro` function in `microbenchmarks/run_benchmarks.py` (output is experiment_data.json).
To run manually is `./concurrent-executable 3 hash --nthreads=16 --ntrans=10000000 --opspertrans=50 --writepercent=0.1`.
First you need the executables. `run_benchmarks.py` describes the commit used to generate them (022d56df086cbddc618a2feadc9ddbb9c3efc889). In particular you need concurrent.cc to have ARRAY_SZ `10000000`, and HASHTABLE_LOAD_FACTOR `1.1` (I think this is still the case in master as of 3/24/16). Then `concurrent-sto` is made with just `make concurrent`, `concurrent-boostingsto` is made with `make concurrent BOOSTING_STO=1`, and `concurrent-boostingstandalone` is made with `make concurrent BOOSTING_STANDALONE=1`.

If you want to run STO-pessimistic, checkout `origin/pessimism` and `make concurrent BOOSTING_STO=1`. It's not supported in `run_benchmarks.py` yet but could be easily enough (I'll move it into master eventually but it's kinda gross right now.)