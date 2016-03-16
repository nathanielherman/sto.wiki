## Micro-benchmarks


## Iterators
cmd: python runIterators.py outputfile
<br>
graph: python plotIterators.py datafile outputfile

## Predicates
./predicates 
<br>         --nthreads=NTHREADS
<br>         --ntrans=NTRANS, how many total transactions to run (they'll be split between threads)
<br>         --opspertrans=OPSPERTRANS, how many operations to run per transaction
<br>         --searchpercent=SEARCHPERCENT, probability with which to do searches 
<br>         --pushbackpercent=PUSHBACKPERCENT, probability with which to do push backs 
<br>         --prepopulate=PREPOPULATE, prepopulate table with given number of items 
<br>         --seed=SEED, global seed to run the experiment
## STAMP

## Silo
repository: https://github.com/jinala/silo
<br>
MODE=perf make -j dbtest
<br>
cmd: python data_collect.py outputfile [runtime=30] [rounds=5] [optional test arguments]
<br>
graph: python plot.py datafile outputfile