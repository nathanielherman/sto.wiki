## Micro-benchmarks

STO version: [3e374b9(!)](https://github.com/nathanielherman/sto/commit/3e374b99a747f3974a89cdd61f2d859b1d10d938)

Parameters:

`./concurrent 3 --ntrans=8000000`, use `array` or `array_nonopaque`

##STAMP

### intruder

STO version: [de0c2a3](https://github.com/nathanielherman/sto/commit/de0c2a33f73bf7009f157439261d59d92f604d2f)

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

### kmeans

### labyrinth

STO version: [de0c2a3](https://github.com/nathanielherman/sto/commit/de0c2a33f73bf7009f157439261d59d92f604d2f)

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

### bayes