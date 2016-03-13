## Micro-benchmarks


## Iterators
cmd: python runIterators.py outputfile
<br>
graph: python plotIterators.py datafile outputfile

## STAMP

## Silo
repository: https://github.com/jinala/silo
<br>
MODE=perf make -j dbtest
<br>
cmd: python data_collect.py outputfile [runtime=30] [rounds=5] [optional test arguments]
<br>
graph: python plot.py datafile outputfile