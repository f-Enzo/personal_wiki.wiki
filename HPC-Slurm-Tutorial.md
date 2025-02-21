# HPC with Slurm Quick Tutorial

## 1. Requirements
Ensure you have access to an HPC cluster running Slurm. Required tools:
- SSH client (e.g., OpenSSH, PuTTY)
- Slurm workload manager
- Basic knowledge of Linux terminal

## 2. Getting Started
Connect to the HPC cluster:
```sh
ssh username@hpc-cluster-address
```
Check available resources:
```sh
sinfo
```
List your active jobs:
```sh
squeue -u $USER
```
Search for installed softwares: 
```sh
module search <software_name>
```

## 3. Run Jobs
### Submit a Batch Job
Create a job script (e.g., `job.sh`):
```sh
#!/bin/bash
#SBATCH --job-name=my_job
#SBATCH --output=output.txt
#SBATCH --time=01:00:00
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=4G

module load my_software
srun my_program
```
Submit the job:
```sh
sbatch job.sh
```
Check job status:
```sh
squeue -u $USER
```
Cancel a job:
```sh
scancel JOB_ID
```

### Run an Interactive Job
```sh
srun --pty bash
```

## 4. Advanced Usage
### Job Dependencies
Run a job after another finishes:
```sh
sbatch --dependency=afterok:JOB_ID job.sh
```

### Job Arrays
Submit multiple jobs at once:
```sh
#SBATCH --array=1-10
```
Access array task ID in script:
```sh
echo "Running task $SLURM_ARRAY_TASK_ID"
```
#### Example Job Array
Create a script (`array_job.sh`):
```sh
#!/bin/bash
#SBATCH --job-name=array_job
#SBATCH --output=output_%A_%a.txt
#SBATCH --array=1-5
#SBATCH --time=00:30:00
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=2
#SBATCH --mem=2G

echo "Processing task $SLURM_ARRAY_TASK_ID"
srun my_program --input data_$SLURM_ARRAY_TASK_ID.txt --output result_$SLURM_ARRAY_TASK_ID.txt
```
Submit the array job:
```sh
sbatch array_job.sh
```
Each task in the array will process a different input file (`data_1.txt`, `data_2.txt`, etc.), generating corresponding output files (`result_1.txt`, `result_2.txt`, etc.).

### Using Arguments in sbatch
Pass arguments when submitting a job:
```sh
sbatch --export=VAR1=value1,VAR2=value2 job.sh
```
Access these variables inside the script:
```sh
echo "VAR1 is $VAR1 and VAR2 is $VAR2"
```
Example job script (`job_with_args.sh`):
```sh
#!/bin/bash
#SBATCH --job-name=job_with_args
#SBATCH --output=output.txt
#SBATCH --time=00:30:00
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=2
#SBATCH --mem=2G

echo "Processing with VAR1=$VAR1 and VAR2=$VAR2"
srun my_program --param1 $VAR1 --param2 $VAR2
```
Submit the job with arguments:
```sh
sbatch --export=VAR1=10,VAR2=20 job_with_args.sh
```

### Monitor Resource Usage
Check job efficiency:
```sh
seff JOB_ID
```
View job logs:
```sh
sacct -j JOB_ID --format=JobID,JobName,Elapsed,MaxRSS
```

---
This tutorial provides the essential commands to efficiently use Slurm on an HPC cluster.
