This page explains how to install AutoDock-GPU in order to run it on hen with the regular sbatch command from SLURM. The setup contains 4 small steps.
- Download
- setting necessary variables/environment
- manual adjustments
- making the executable

The procedure is tested for AutoDock-GPU v1.5.3-73 (via executing `./autodock_gpu_64wi -v`). It is recommended to change into your home directory before starting the installation via `cd`.

1. Download the git repository and change into the directory   
`git clone https://github.com/ccsb-scripps/AutoDock-GPU`   
`cd AutoDock-GPU`

2. Set the GPU-variables accordingly and load the SLURM environment   
`module load gcc/8.2.0`   
`module load cuda/11.8.0`   
`export GPU_INCLUDE_PATH=$CUDA_PATH/include`   
`export GPU_LIBRARY_PATH=$CUDA_PATH/lib64`   

3. Manually adjust `Makefile.Cuda`.   
`printf "CFLAGS+=-DVERSION=\"$(GIT_VERSION)\" -lstdc++fs\nTOOL_CFLAGS+=-DVERSION=\"$(GIT_VERSION)\" -lstdc++fs" >> Makefile.Cuda`   
   
4. Make the executable   
`make DEVICE=GPU NUMWI=64`   
   
If this command is successful there should be an executable called `autodock_gpu_64wi` located in the `path/to/AutoDock-GPU/bin` directory. Should you encounter any errors, make sure to fully delete the repo and retry the installation from a clean slate, since step 3 cannot be executed multiple times without risking unexpected behavior. 

Attached you can find a zip directory with a worked minimal example that you can try when you succesfully installed AutoDock-GPU. There are some output files in there, so you can see what is the expected output:
- ZINC001547201223.xml - Ligand Docking output in XML format.
- ZINC001547201223.dlg - Ligand Docking output in DLG format (can be opened with PyMOL).
- slurm_dockingtest-335059.out - SLURM output of unsuccessful run. Fixed by repeating `make DEVICE=GPU NUMWI=64` in the correct directory.
- slurm_dockingtest-335084.out - SLURM output of successful run. Shows the expected Standard Output of AutoDock-GPU.   
   
To run the minimal example simply type `./sbatch_virtual_screening.sh` after completing step 1-4.

[sbatch_AutoDock-GPU_minimal.zip](https://github.com/tum-t38/firefly/files/14853151/sbatch_AutoDock-GPU_minimal.zip)
