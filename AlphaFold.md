## Loading AlphaFold

AlphaFold is available using the module system. This particular installation is based on a fork of the official alphafold repository. More information can be found here [1]. An example input file is here [2].

The current version is 2.2.0. To load alphafold run

    module load alphafold/2.2.0

This also loads a miniconda environment which automatically activates. 

 

## Environment Variables
`$ALPHAFOLD_DATA` points to the databases and `$OPENMM_CPU_THREADS` defaults to 1 or `$SLURM_CPUS_PER_TASK` if it's defined. This should control the number of cpus that alphafold uses, but there are some parts which have been hard-coded to use 8 cores.

 

## Running AlphaFold
It's best to request 8 cpus-per-task from slurm and 56GB of memory.

Alphafold is started using the run_alphafold.sh script. For instance, one can run

    run_alphafold.sh -d $ALPHAFOLD_DATA -o ./dummy_test/ -f query.fas -t 2020-05-14