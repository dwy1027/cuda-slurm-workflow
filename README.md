# cuda-slurm-workflow

Slurm batch script that compiles a CUDA program with `nvcc` and profiles the GPU run on a cluster node.

This repository holds one historical cluster job script, `gpu.sub`. The script requests a GPU node through Slurm, loads CUDA 11.2 and NVIDIA HPC SDK 21.2, compiles `myCUDA.cu` with `nvcc`, and runs the resulting `myCUDA` binary under `nsys nvprof --print-gpu-trace`. The CUDA source file is missing from this repository, so the job cannot be built or executed from the current tree.

## What this repository contains

| File | Role |
| --- | --- |
| `gpu.sub` | Slurm submission script for compile-and-profile on a GPU partition |
| `.gitignore` | Ignores compiler output, profiler reports, and Slurm logs |

## Requirements

Running the job needs a Slurm cluster with:

- the Environment Modules commands used in the script (`module add cuda/11.2` and `module load nvhpc/21.2`)
- `nvcc` from CUDA 11.2
- NVIDIA Nsight Systems (`nsys`), including the `nsys nvprof` compatibility wrapper used by the script
- a node that can satisfy `#SBATCH --gres=gpu:GeForceRTX3080:1`
- a CUDA source file named `myCUDA.cu` in the job working directory

The partition names, node comments, and GPU request in `gpu.sub` match a specific cluster layout (`cuda-ext.q` / `cuda-int.q`). Other clusters need those `#SBATCH` lines adjusted.

## How to build and run

1. Place `myCUDA.cu` next to `gpu.sub`. That source file is currently missing, so this step cannot be completed from the files in this repository.
2. Submit the job from a login node:

```bash
sbatch gpu.sub
```

The script compiles with:

```bash
nvcc -o myCUDA myCUDA.cu
```

and then profiles with:

```bash
nsys nvprof --print-gpu-trace ./myCUDA
```

Slurm writes job output to the default `slurm-<jobid>.out` file unless the submission is given another output path.

## Status

This snapshot is **unfinished**:

- `myCUDA.cu` is not included, and no assignment specification or original kernel is available here, so the CUDA program is not reconstructed in this repository.
- The job script has not been re-run on the original cluster. There are no verified compile logs, profiler traces, or performance numbers in this repository.
- `gpu.sub` is kept as the original cluster-specific script.
