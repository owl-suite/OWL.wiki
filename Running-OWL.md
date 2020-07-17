1. You need an input file to run OWL. Please refer to the [examples](https://github.com/owl-suite/OWL/tree/master/examples) in the ```examples/``` directory to set one up.

2. To start a serial simulation, execute 
```
mpirun -np 1 ./owl owl.input
```
This launches one MPI rank to execute OWL.

To run a parallel simulation using 5 MPI ranks, for example, execute
```
mpirun -np 5 ./owl owl.input
```
The ```mpirun``` command might be different depending on the machine you are running on.  Equivalents could be, e.g., ```mpiexec```, ```srun``` for Slurm workload manager, or ```aprun``` on Cray machines.