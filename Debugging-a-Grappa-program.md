(This page is work in progress and not complete)

# Run valgrind

Make sure you have a [properly built version of valgrind](http://valgrind.org/docs/manual/mc-manual.html#mc-manual.mpiwrap).

With slurm

```bash
salloc --nodes=2 --ntasks-per-node=2 mpiexec ./grappa_tpc_q5.exe
```