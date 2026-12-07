# Batch jobs

The usual way to use HPC is to submit a **job** (a bash script, that for example here runs a Python file) to the scheduler. 

It queues until a compute node is free, runs it there and then save whatever logs your script generates. In the meanwhile, you as a human are free to continue with your beautiful life, and even turn off the computer because when it's done you will just find the results in a file.

## 1. Write a job script

Make sure you've done the [first setup](README.md#the-dumb-safe-first-setup), then connect with `ssh dtu-hpc` (or a VS Code terminal).

Create a `<job_name_whatever>.sh` next to your Python file:

> This is an **example**, you **have to** change it!

```bash
#!/bin/bash
#BSUB -q hpc
#BSUB -J my_job
#BSUB -o my_job_%J.out
#BSUB -e my_job_%J.err
#BSUB -W 00:30
#BSUB -R "rusage[mem=2GB]"

source ~/miniforge3/bin/activate <env_name>
python train.py
```

We see **two parts**: 
* the `#BSUB ...` lines instruct the scheduler about what you need for the job (e.g., memory, where to save the results, ...)
    | Parameter | What it does                                          | Example value here                        |
    |-----------|-------------------------------------------------------|-------------------------------------|
    | `-q`      | picks the queue (we use the main one)                                       | `hpc`           |
    | `-J`      | names the job                                         | `my_job`                            |
    | `-o`      | sets the stdout file (`%J` is the job ID)        | `my_job_%J.out`                     |
    | `-e`      | sets the stderr file                                  | `my_job_%J.err`                     |
    | `-W`      | sets the max run time (hh:mm) before killing the job | `00:30`               |  
    | `-R`      | how much memory you need                                    | `"rusage[mem=2GB]"` |
    > Ask only for what you need: small and short jobs start much sooner.

* what comes after is what script you need it to run, here it activates a conda environment and runs a Python file.

## 2. Submit it

After the script file is ready, move to the folder where it is and run:

```bash
bsub < job.sh
```

## 3. (Optional) Check if it's cooked

```bash
bstat              # your jobs and their status
bkill <job_id>     # cancel a job
classstat          # how busy each queue is
```

## 4. Read the output

Once it finishes, the `.out` and `.err` files appear with your results in the folder you ran the step 2 from.