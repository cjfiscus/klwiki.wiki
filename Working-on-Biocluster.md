# Working on Biocluster
The biocluster is a computing cluster hosted by the [UCR High-Performance Computing Center](http://hpcc.ucr.edu/) that we use for all of our high performance computing. The biocluster is running CentOS and uses a slurm queuing system. All interactions with the cluster are done through a command line interface.  

This page is intended as a quick reference to help you get up and running ASAP on the cluster. More extensive documentation is found [here](http://hpcc.ucr.edu/manuals_linux-cluster_intro.html).  

[Logging in](Biocluster-Login)  

[Running Java programs](Java-on-biocluster)

## Data Storage
There are two primary places where data is stored on the cluster: 1) your home folder 2) bigdata. Everyone's home folder is limited to 20GB and is a good place to store small files such as custom software installs. Your bigdata folder is limited to the amount of space that the lab has reserved on the filesystem and is where you should store the majority of your data. There is also the shared folder where data is shared between users of the lab. 

The location of these places is as follows:
```
# home folder
/rhome/<netid>

# bigdata (also aliased by default in home folder)
/rhome/<netid>/bigdata

# shared folder (also aliased by default in home folder)
/rhome/<netid>/shared
```

### Temp folders
In addition to storing temp files in running directories on bigdata, there are three paths where temp files can be stored for running jobs:
1. /tmp
This is the default temp file location for Linux systems, but is not recommended for use on the cluster system. 
2. /scratch
This is SSD storage and is quite fast. 
3. /dev/shm
This is RAM storage and is the fastest, but must be considered when determining how much memory to use for a job. 

To be considerate to others on the system, it is important that you delete your temp files after running each job. To circumvent this issue, it is recommended to use the following directory for storage of temporary files: 
```bash
/scratch/$USER/$SLURM_JOB_ID
```
This folder is automatically created when each job starts and automatically deleted when each job completes. 

## Working with Modules
For convenience, software is installed on the cluster as modules. To see a list of **all** the software currently installed on the cluster: 
```bash
module avail 
```
To find something specific:
```bash
module avail samtools
```

If the software you would like to run is not installed on the cluster, you can request that it be installed by emailing [the amazing biocluster admins](mailto:support@hpcc.ucr.edu). Usually the requested software is installed within 72 hours.  

To use installed software, you must first load the proper module:
```bash
module load samtools # loads the default version OR
module load samtools/1.3 # loads a specific version 
```
Software can also be unloaded (to prevent conflicts from changing versions, etc.)
```bash
module unload samtools
```
To see what modules are currently loaded (and available for use)
```bash
module list
```

## Working with Python  
Biocluster is now using conda to manage python versions/ packages. Information for how to setup a python environment are listed [here](http://hpcc.ucr.edu/manuals_linux-cluster_package-manage.html). The instructions are correct but folks in the lab have had more success using the anaconda2/anaconda3 modules over the miniconda2/miniconda3 modules. Be sure to unload miniconda2 when you login to biocluster.  

## Working interactively 
The primary way that folks work on biocluster is to submit jobs (scripts) to the queueing system and have the work delegated to the compute nodes. However, sometimes it's convenient to work in an interactive fashion. Working interactively on the headnodes (where you are when you login) is frowned upon and will result in recurring nightmares featuring scary clowns.  

To work interactively, one should allocate appropriate resources and work on a compute node:
```bash
## Give me an hour on the short partition with 10 cpus and 8GB of RAM
srun --x11 --partition=short --mem=8gb --cpus-per-task 10 --ntasks 1 --time 1:00:00 --pty bash -l 
```

Alternatively, one can move into the testing node, owl, which is allocated for testing jobs interactively:
```bash
ssh owl
```
While working in a testing node it is often useful to ensure you aren't logged out at any time. [Tmux](https://github.com/tmux/tmux/wiki) is a terminal multiplexer that allows you continuous access to the node essentially sending an "I'm still here" signal. It also has alot of other cool features like splitting your terminal window into multiple "sessions". See above link for details.  

To use tmux:
```bash
ssh owl
tmux
## now I can use my awesome commands without worrying about hogging memory and being logged out!
```
Then continue using the cluster as normal without giving anyone else headaches by working on the headnode.
Keep in mind that logging in to owl and tmux will cause you to have to log out of each as well when ending your session.


## Submitting jobs to compute nodes
To submit jobs to the compute nodes your script must be a bash script with a special header:
```bash
#!/bin/bash -l # shebang line that says run this in bash

#SBATCH --nodes=1				# 99.999999999999% of the time this stays 1
#SBATCH --ntasks=10				# number of CPU (threads) to use
#SBATCH --cpus-per-task=1			# how many CPUs to assign to each task (almost always 1) 
#SBATCH --mem-per-cpu=1G			# how much memory to use per CPU. Total memory is mem-per-cpu * #CPUs
#SBATCH --time=1-00:15:00			# time, 1 day and 15 minutes
#SBATCH --output=my.stdout 			# where to write the standard out file 
#SBATCH --mail-user=useremail@address.com	# get emails for when your job starts and fails
#SBATCH --mail-type=ALL 			# send all the possible emails
#SBATCH --job-name="just_a_test"		# name that you'll see when checking on your running job 
#SBATCH -p intel 				# which partition to run on. Intel is default. Options:  intel, batch, highmem, gpu

# amazing commands to do extraordinary things
```

## Getting information on running jobs
```bash
scontrol show jobid <jobid>
```

## Updating a currently running job
```bash
## Example: Let's send a job running on intel to the batch partition
scontrol update jobid=<jobid> partition=batch
```

## Getting information on completed jobs
```bash
sacct -j <jobid> --format=JobID,JobName,MaxRSS,Elapsed
```

## Seeing what jobs you have running
```bash
squeue -u <netid> 
``` 

## Cancelling jobs
```bash
scancel -j <jobid>
```

## Copying files to/ from biocluster
This can be done from the command line-  
Copy to the cluster
```bash
rsync -av --progress LOCAL_FOLDER/ NETID@cluster.hpcc.ucr.edu:BIOCLUSTER_FOLDER/
```
Copy from the cluster
```
rsync -av --progress NETID@cluster.hpcc.ucr.edu:BIOCLUSTER_FOLDER/ LOCAL_FOLDER/
```
Most folks prefer to use a FTP client such as [Cyberduck](https://cyberduck.io/?l=en) or [FileZilla](https://filezilla-project.org) to transfer files to and from the cluster. 

## Checking your account usage
[Login to Biocluster dashboard](dashboard.hpcc.ucr.edu)

## Working in RStudio
[Follow this link & login](https://rstudio.hpcc.ucr.edu/)


## Array Jobs
Slurm jobs can be split into arrays, which is convenient for reusing code or computing using parallelization. When a slurm script with an array is specified, the scheduled will launch a separate instance of the script for each array. Each array runs with the same amount of resources designated in the header (i.e. not all arrays collectively must complete in the allotted time, the time is for *each* task). The array value is assigned to the variable $SLURM_ARRAY_TASK_ID which can then be used in your script. 

### Submitting an array job
To submit an array job, you need to add the following to your slurm header (see example above):
```bash
# e.g. array from 1-10
--array=1-10
```

Array ids do not need to be consecutive. 
```bash
--array=1,3,5,6-10
```


### Using array variables in Rscripts
Add this line to your R script so you can use the array ID as a variable.
```bash
`task_id <- as.numeric(Sys.getenv("SLURM_ARRAY_TASK_ID"))`
```

### Cancelling array jobs
An entire array job can be cancelled like any other slurm job (see above).  

Additionally specific arrays can be cancelled:
```bash
scancel <jobid>_<taskid>
```

Or you can cancel all arrays that are not currently running but leave the jobs that have been allocated resources running.  
``` bash
scancel --state=PENDING <jobid>
```

## Temp files

