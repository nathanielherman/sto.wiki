## Micro-benchmarks
Prerequisites: build `concurrent` executable, make sure `ARRAY_SZ` is 1 million
```text
$ make concurrent
```

Run benchmarks:

1. Run scripts:

 ```text
 $ cd microbenchmarks
 $ ./run_experiments.py 5           # "5" is number of trails, can be any (odd) number
 $ ./get_data.py 5                  # this number "5" should the same as the one passed above 
 ```

2. The last command (`get_data.py`) should print a rather crypt summary of the results... to
generate the graph, copy a newly generated file `processed_scalability_overhead.json` to the `microbenchmarks/`
directory in the **paper repository** and execute

 ```text
 $ ./genplots.py
 ```

 The generated graph is `ub_scale_overhead.pdf`.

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