# Variant Calling with GATK
*updated 2020-08-25*

The Genome Analysis Toolkit (GATK) is the industry standard (as of mid 2020) variant calling pipeline for sequencing data. GATK is developed and maintained by the Broad Institute.  

Note that GATK is under active development and options for any tool may change at any time for apparently no reason. The following workflow is dependent on GATK v. 4.1.8.1. When starting any new project that will use GATK, one should follow [GATK's best practices](https://gatk.broadinstitute.org/hc/en-us). 

## Mapping
Current GATK recommendation is to use bwa-mem to map sequencing reads to genome. Prior to mapping, the genome should be indexed with bwa index. Read groups must be included in the .sam file and are easier to add with bwa during the mapping step than post-hoc. bwa mem produces .sam output, which needs to be converted into a sorted .bam using samtools. Sample code:

```bash
# load modules
module load bwa-mem2
module load samtools

# set variables
REFERENCE=genome.fa
THREADS=4
ID=UNIQUE_IDENTIFIER
NAME=SAMPLE_NAME

# index genome with bwa and samtools
bwa-mem2 index "$REFERENCE"
samtools faidx "$REFERENCE"

# map reads, example given for paired-end
bwa-mem2 mem -t "$THREADS" -M "$REFERENCE" \
                -R "@RG\tID:""$ID""\tSM:""$NAME""\tPL:ILLUMINA\tLB:""$ID" \
                "$NAME"_1.fq.gz "$NAME"_2.fq.gz > "$NAME".sam

# sam to sorted bam with samtools
samtools view -b "$NAME".sam | samtools sort -T temp - -o "$NAME".bam
```

## Mark Duplicates
The next step is to mark sequencing duplicates with picard. Picard used to be a standalone tool but is now part of GATK. Prior to duplicate marking, the genome must also be indexed by picard. 

```bash
# load module
module load gatk

# define variables
REFERENCE=genome.fa
OUT=genome.dict
BAMIN="$NAME.bam"
NAME=SAMPLE_NAME

# index
gatk --java-options "-Xmx8G" CreateSequenceDictionary \
            -R "$REFERENCE" \
            -O "$OUT"

# mark duplicates
gatk --java-options "-Xmx32G" MarkDuplicatesSpark \
            -I "$BAMIN" \
            -O "$NAME"_mkdup.bam \
            --conf 'spark.local.dir=./'
```

## Produce GVCFS with HaplotypeCaller
Next, using the GATK HaplotypeCaller pipeline, we produce GVCFs for each sample. GVCFs are similar to VCFs but contain rough calls for each individual sample. The following steps can be parallelized by genome regions for speed. Note, if one has multiple sequencing runs for a single sample, these runs should be merged and sorted as BAMs before running through HaplotypeCaller. This saves a lot of trouble and repetition down the road. 

```bash
# load module
module load gatk

# define variables
REFERENCE=genome.fa
INPUT="$NAME"_mkdup.bam
OUTPUT="$NAME".g.vcf.gz

# run haplotypecaller in GVCF mode
gatk --java-options "-Xmx32g" HaplotypeCaller  \
   -R "$REFERENCE" \
   -I "$INPUT" \
   -O "$OUTPUT" \
   -ERC GVCF
```

## Joint Genotyping
Once you have GVCFs for each individual sample, the next step is to consolidate GVCFs and perform joint genotyping to produce VCF files. For this step in particular, it's essential to parallelize by chromosome/scaffold since you must define a target genome sequence with the -L argument.  

The easiest way to tell GenomicsDBImport which samples need to be merged is by using a sample map file. The format of the file is as follows:

```bash
sample1\tsample1.g.vcf.gz
sample2\tsample2.g.vcf.gz
```
Note: by using the sample map file, GATK ignores the sample names in the GVCF headers and instead using the sample names provided in the first column of the sample map file. This is useful for renaming samples but must be checked before proceeding since one could mix up sample names at this point!! 

```bash
# load module
module load gatk

# define variables
REFERENCE=genome.fa
TEMP_DIR=/scratch/NETID
THREADS=3
SCAFFOLD=SCAFFOLD_NAME
# SLURM_ARRAY_TASK_ID is special variable that refers to the array_id when using slurm arrays
# db_SLURM_ARRAY_TASK_ID is folder that will be used to build the database and can be deleted after successful run

# consolidate GVCFS
gatk --java-options "-Xmx16g -Xms4g" GenomicsDBImport \
        --sample-name-map sample_map \
        --genomicsdb-workspace-path db_"$SLURM_ARRAY_TASK_ID" \
        --tmp-dir "$TEMP_DIR" \
        --reader-threads "$THREADS" \
        -L "$SCAFFOLD"

# joint genotyping
gatk --java-options "-Xmx16g" GenotypeGVCFs \
   -R "$REFERENCE" \
   -V gendb://db_"$SLURM_ARRAY_TASK_ID" \
   -O "$SLURM_ARRAY_TASK_ID".vcf.gz \
   --tmp-dir "$TEMP_DIR"
```

## Concat VCFS
In the previous step we produced individual .vcf.gz files for each chromosome, with each file named numerically by chr[omosome] number. Now we need to merge these chromosome-vcf files into the final raw vcf. We can accomplish this with bcftools. You will need to produce a file containing the target vcfs to merge. Example file (file_lst.txt):

```bash
../../results/1.vcf.gz
../../results/2.vcf.gz
../../results/3.vcf.gz
../../results/4.vcf.gz
../../results/5.vcf.gz
```

Here's sample code for the merge:
```bash
module load bcftools

bcftools concat --threads 3 -f file_lst.txt -o raw.vcf
```

## Filtering
Once you have your raw vcf, you can proceed to filtering. Filtering is more of an art than a science and filtering parameters should be chosen specifically for the dataset you are working on. In general, it's good to filter out low quality genotypes, individuals with a large proportion of missing data, and genotypes with very little read support. 
