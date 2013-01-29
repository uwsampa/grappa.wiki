With the new CMake build system, the goal is to make (nearly) everything that was possible under the old Makefiles work.

## Configuring and building
Run `configure.sh`, which will make a new directory `build`, with all the files for the target build system (defaults to GNU Make, but could also be Ninja or XCode or whatever else is desired).

To build, just "cd" into the new build directory and use commands for the target build system. All of the targets are flat, and should have correct dependencies, so to build an application executable, for example:
```bash
make uts_grappa.exe
```
or to build just the Grappa static library:
```bash
make Grappa
```

## Running Grappa programs
Instead of using the makefile directly to run Grappa programs, we now have a script in `bin` called `grappa_srun.sh` which sets up the necessary environment variables and passes all the usual flags to `srun`. Note: during configuration (when `cmake ..` is called), the scripts are copied from `bin` into `build/bin` for convenience, so you can call the following from the build directory:

The form of calls to this run script is:
```
grappa_srun.sh [grappa run options] -- <executable> [executable options]
```

Example use:
```bash
bin/grappa_srun.sh --nodes=4 --cores-per-node=2 -- applications/graph500/grappa/bfs_beamer.exe --v=1 -- --scale=14
```
Note how two instances of '--' are used: the first delineates options passed to `grappa_srun.sh` from the rest, and the second separates GFlags flags and BFS flags (as determined by the Grappa BFS's use of "gflags".
