# installing BUSCO
[BUSCO user guide](https://busco.ezlab.org/busco_userguide.html)
As of 06/11/2020, current version of BUSCO is 4.0.6. Installing BUSCO via conda will install v.3.x. 

To install BUSCO v.4, need to have python3 environment configured. Assumed to be loaded into this environment before proceeding. 
```bash
# clone from github
git clone https://gitlab.com/ezlab/busco.git
cd busco
python3 setup.py install --user
```
Then need to add the 
```bash 
busco/bin 
``` 
directory to your PATH.   

Also, need to set up busco config file
```bash
# go back to the busco dir, load augustus and blast
module load augustus
module load ncbi-blast/2.2.31+
./scripts/busco_configurator.py config/config.ini config/myconfig.ini
```
Finally, set up augustus config file
```bash
mkdir ~/bigdata/augustus/
cp -r /opt/linux/centos/7.x/x86_64/pkgs/augustus/3.3/config ~/bigdata/augustus/
```

# running BUSCO
To run BUSCO must first install the lineage file needed for your organism.  

Lineage datasets are available [here](https://busco.ezlab.org/busco_v4_data.html)

Then to run BUSCO one must specify the augustus and busco config directories specificied previously. 

Example script:
```bash
#!/bin/bash -l

#SBATCH --nodes=1
#SBATCH --ntasks=4
#SBATCH --mem=64G
#SBATCH --output=%j.stdout
#SBATCH --error=%j.stderr
#SBATCH --mail-user=cfisc004@ucr.edu
#SBATCH --mail-type=ALL
#SBATCH --job-name="busco"
#SBATCH -p koeniglab

# software
module load ncbi-blast/2.2.31+
module unload miniconda2
module load anaconda3
source activate PyEnv3


# busco 4.0.6
module load augustus/3.3
export BUSCO_CONFIG_FILE="/rhome/cfisc004/software/busco/config/myconfig.ini"
export AUGUSTUS_CONFIG_PATH="/rhome/cfisc004/bigdata/augustus/config"

GENOME=/rhome/cfisc004/shared/GENOMES/BARLEY/2019_Release_Morex_vers2/Barley_Morex_V2_pseudomolecules.fasta
OUTPUT=H_vulgare
LINEAGE=../data/poales_odb10

busco --offline -c 3 -i "$GENOME" -o "$OUTPUT" -l "$LINEAGE" -m geno
```
