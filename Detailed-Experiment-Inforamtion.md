## Micro-benchmarks

STO version: [3e374b9(!)](https://github.com/nathanielherman/sto/commit/3e374b99a747f3974a89cdd61f2d859b1d10d938)

Parameters:

`./concurrent 3 --ntrans=8000000`, use `array` or `array_nonopaque`

##STAMP

### intruder

STO version: [1807181](https://github.com/nathanielherman/sto/commit/18071813405b00f5588e320e642731123b17ee41)

Parameters:

`./intruder -t1 -a10 -l2048 -n10000 -s1`

Result summary:

```
n              4      16
seq        79.48
stm        173.4   153.9
sto        29.08   11.81
genSTM     159.3   147.6
{'seq' :    79.48, 'sto' :    29.08, 'stm' :    173.4, 'gen' :    159.3}
{'seq' :    79.48, 'sto' :    29.04, 'stm' :    162.6, 'gen' :    133.7}
{'seq' :    79.48, 'sto' :    29.19, 'stm' :    182.2, 'gen' :    164.0}
{'seq' :    79.48, 'sto' :    11.81, 'stm' :    153.9, 'gen' :    147.6}
{'seq' :    79.48, 'sto' :    11.71, 'stm' :    143.4, 'gen' :    140.7}
{'seq' :    79.48, 'sto' :    11.87, 'stm' :    165.1, 'gen' :    157.6}
```

### genome

STO version: [1807181(+)](https://github.com/nathanielherman/sto/commit/18071813405b00f5588e320e642731123b17ee41) (trylock spins for 1<<14 times)

Parameters:

`./genome -t1 -g16384 -s64 -n16777216`

Result summary:

```
n              4      16
seq        6.637
stm        2.281   1.206
sto        1.608  0.8354
genSTM     47.25   39.67
{'seq' :    6.637, 'sto' :    1.608, 'stm' :    2.281, 'gen' :    47.25}
{'seq' :    6.637, 'sto' :    1.575, 'stm' :    2.252, 'gen' :     46.7}
{'seq' :    6.637, 'sto' :    1.686, 'stm' :    2.367, 'gen' :    48.34}

{'seq' :    6.637, 'sto' :   0.8354, 'stm' :    1.206, 'gen' :    39.67}
{'seq' :    6.637, 'sto' :   0.7943, 'stm' :    1.146, 'gen' :    39.02}
{'seq' :    6.637, 'sto' :   0.8768, 'stm' :    1.299, 'gen' :    42.09}
```

### kmeans

STO version: [1807181](https://github.com/nathanielherman/sto/commit/18071813405b00f5588e320e642731123b17ee41)

Parameters:

`./kmeans -p1 -m160 -n160 -t0.001 -i inputs/random-n65536-d32-c16.txt`

Result summary:

```
n              4      16
seq        20.82
stm        7.346    2.25
sto        5.312   1.748
genSTM     6.838    2.32
{'seq' :    20.82, 'sto' :    5.312, 'stm' :    7.346, 'gen' :    6.838}
{'seq' :    20.82, 'sto' :    5.132, 'stm' :    6.618, 'gen' :    6.734}
{'seq' :    20.82, 'sto' :    6.034, 'stm' :    8.701, 'gen' :    7.324}

{'seq' :    20.82, 'sto' :    1.748, 'stm' :     2.25, 'gen' :     2.32}
{'seq' :    20.82, 'sto' :    1.662, 'stm' :    2.163, 'gen' :     2.15}
{'seq' :    20.82, 'sto' :    1.859, 'stm' :    2.753, 'gen' :    2.378}
```

### labyrinth

STO version: [1807181](https://github.com/nathanielherman/sto/commit/18071813405b00f5588e320e642731123b17ee41)

Parameters:

`./labyrinth -t1 -i inputs/random-x512-y512-z7-n512.txt`

Result summary:

```
n              4      16
seq        62.43
stm        20.09   10.45
sto        13.89   5.997
genSTM     17.75   7.515
{'seq' :    62.43, 'sto' :    13.89, 'stm' :    20.09, 'gen' :    17.75}
{'seq' :    62.43, 'sto' :    13.79, 'stm' :    19.88, 'gen' :    17.33}
{'seq' :    62.43, 'sto' :    14.09, 'stm' :    20.66, 'gen' :    17.86}
{'seq' :    62.43, 'sto' :    5.997, 'stm' :    10.45, 'gen' :    7.515}
{'seq' :    62.43, 'sto' :    5.916, 'stm' :    10.28, 'gen' :    7.323}
{'seq' :    62.43, 'sto' :    6.071, 'stm' :    10.65, 'gen' :    7.754}
```

### vacation

STO version:

Parameters:

* Low contention: `./vacation -c1 -n2 -q90 -u98 -r1048576 -t4194304`
* High contention:

Result summary:

```
LOW CONTENTION
n                  4        16
seq            12.72
stm            10.35     3.628
STO            5.466     1.779
gen            11.11     6.297
boosting       5.856     2.519
{'seq' :    12.72, 'stm' :    10.35, 'STO' :    5.466, 'gen' :    11.11, 'boosting' :    5.856}
{'seq' :    12.72, 'stm' :     10.3, 'STO' :    5.409, 'gen' :     11.0, 'boosting' :    5.853}
{'seq' :    12.72, 'stm' :    10.38, 'STO' :    5.485, 'gen' :    11.24, 'boosting' :    5.877}

{'seq' :    12.72, 'stm' :    3.628, 'STO' :    1.779, 'gen' :    6.297, 'boosting' :    2.519}
{'seq' :    12.72, 'stm' :    3.608, 'STO' :    1.763, 'gen' :    6.042, 'boosting' :    2.106}
{'seq' :    12.72, 'stm' :    3.724, 'STO' :    1.783, 'gen' :    6.483, 'boosting' :    3.295}

HIGH CONTENTION
```
### bayes

STO version: [1807181](https://github.com/nathanielherman/sto/commit/18071813405b00f5588e320e642731123b17ee41)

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