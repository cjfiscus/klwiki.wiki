## What is cactus/progressiveCactus?  

[cactus](https://github.com/ComparativeGenomicsToolkit/cactus) is a reference-free whole genome aligner. 

## Setting up cactus on biocluster
To install cactus, you must download the latest precompile binary, create a conda environment with the proper python version, activate the environment, 
then install the software from within the environment.  

Download the latest precompiled binary (cactus-bin-v.X.X.X.tar.gz) from [here](https://github.com/ComparativeGenomicsToolkit/cactus/releases).  

Extract the tar.gz archive  
```bash
tar -zxvf cactus-bin-v.X.X.X.tar.gz
``` 

Unload troublesome modules and make new conda environment  
```bash
module unload python perl
module unload miniconda2
module load miniconda3

conda create -n cactus python=3.6.4
```

Activate the environment and install dependencies with pip
```bash
conda activate cactus

conda install pip
pip install -U setuptools pip
```
Go to the directory where you downloaded and extracted cactus precompiled binary and configure with pip  
```bash
cd cactus-bin-v.X.X.X

pip install -U -r ./toil-requirement.txt
pip install -U .
```

Congrats! if you've made it this far you've got cactus installed. Don't forget to activate the cactus conda environment before attempting to use the program. 

## test software with example (straight from manual)
```bash
#!/bin/bash -l

#SBATCH --nodes=1
#SBATCH --ntasks=4
#SBATCH --mem=64G
#SBATCH --output=%j.stdout
#SBATCH --error=%j.stderr
#SBATCH --mail-type=ALL
#SBATCH --job-name="test_c"
#SBATCH -p koeniglab

# setup environment
module unload python perl
module unload miniconda2
module load miniconda3
conda activate cactus

# change to your own paths
cactus ./cactus /rhome/cfisc004/software/cactus-bin-v1.2.3/examples/evolverMammals.txt /rhome/cfisc004/software/cactus-bin-v1.2.3/examples/evolverMammals.hal --root mr
```

An advantage of toil-based system is that you can have slurm run the subjobs for you as separate jobs. You need to provide the ```bash --batchSystem Slurm``` flag
as well as setting additional slurm arguments using the TOIL_SLURM_ARGS variable. Example below:   

```bash
#!/bin/bash -l

#SBATCH --nodes=1
#SBATCH --ntasks=4
#SBATCH --mem=64G
#SBATCH --output=%j.stdout
#SBATCH --error=%j.stderr
#SBATCH --mail-type=ALL
#SBATCH --job-name="test_c"
#SBATCH -p koeniglab

module unload python perl
module unload miniconda2
module load miniconda3
conda activate cactus

export TOIL_SLURM_ARGS="-p koeniglab"

cactus --batchSystem Slurm ./cactus /rhome/cfisc004/software/cactus-bin-v1.2.3/examples/evolverMammals.txt /rhome/cfisc004/software/cactus-bin-v1.2.3/examples/evolverMammals.hal --root mr
```

Note: running cactus as described above could overwhelm the cluster. As an alternate, use the following code. You will need to add the environment setup commands to your .profile to load the conda environment by default otherwise you will get ```_toil_worker:command not found``` error. 
```bash
#!/bin/bash -l

#SBATCH --nodes=1
#SBATCH --ntasks=4
#SBATCH --mem=64G
#SBATCH --output=%j.stdout
#SBATCH --error=%j.stderr
#SBATCH --mail-type=ALL
#SBATCH --job-name="test_c"
#SBATCH -p koeniglab

module unload python perl
module unload miniconda2
module load miniconda3
conda activate cactus

export TOIL_SLURM_ARGS="-p koeniglab"
cactus-prepare-toil ./cactus \
        /rhome/cfisc004/software/cactus-bin-v1.2.3/examples/evolverMammals.txt \
        --binariesMode local
        --batchSystem Slurm --realTimeLogging --outHal /rhome/cfisc004/software/cactus-bin-v1.2.3/examples/evolverMammals.hal \
        --defaultDisk 20G --defaultMemory 12G --defaultCores 4
```
