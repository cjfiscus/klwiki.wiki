VarDict is an ultra sensitive variant caller for both single and paired sample variant calling from BAM files. VarDict implements several novel features such as amplicon bias aware variant calling from targeted sequencing experiments, rescue of long indels by realigning bwa soft clipped reads and better scalability than many Java based variant callers.

# Make sure you are in your home directory
cd ~/

# Copy the code to your home direcotry
git clone https://github.com/AstraZeneca-NGS/VarDict.git

# Change your working directory to inside the code directory
cd VarDict


# Add the code path to your bashrc file

echo export PATH=`pwd`:\$PATH >>~/.bashrc


# Start using the changes immediately

source ~/.bashrc

# Looks like you may also need samtools

module load samtools

# Test it
AF_THR="0.01" # minimum allele frequency
vardict -G /path/to/hg19.fa -f $AF_THR -N sample_name -b /path/to/my.bam -c 1 -S 2 -E 3 -g 4 /path/to/my.bed | teststrandbias.R | var2vcf_valid.pl -N sample_name -E -f $AF_THR