# Variant Annotation with SnpEff

SnpEff is software that allows you to annotate variant calls (.vcf) with their predicted effect based on a genome annotation.  

These steps correspond to annotating calls for an unpublished genome.  

SnpEff is already installed on biocluster, but it's difficult to find the jar file so it's probably easier to just install it on your own. 

## download SnpEff
Download SnpEff from [here](https://pcingola.github.io/SnpEff/download/) to your folder of choice. Unzip the folder and add /snpEff/exec to your PATH.

## Add genome to config file
First you need to add information about your genome to config file so SnpEff will recognize it. Example given below for *Capsella bursa-pastoris*. 

Add the following line to file called snpEff.config in the folder containing SnpEff.
```bash
# add the following at the end of the snpEff.config file
Cbp2-2.genome : Capsella bursa-pastoris, genome assembly
```

## copy genome to SnpEff path/genomes
Make directory in snpEff data directory for your genome. Copy the genome to snpEff/data/name/sequences.fa where name is the prefix to .genome. Copy the gff annotation to snpEff/data/name/genes.gff.  

```bash
# cd into snpEff dir
cd /rhome/cfisc004/software/snpEff

# make directory for new genome
mkdir data/Cbp2-2

# copy genome 
GENOME=/rhome/cfisc004/shared/CAPSELLA_GENOMES/genomes/Cbp2-2_plus_manual_correction.fasta
cp $GENOME data/Cbp2-2/sequences.fa

# copy annotation
GFF=/rhome/cfisc004/shared/CAPSELLA_GENOMES/annotation/Cbp2-2.v1.gff
cp $GFF data/Cbp2-2/genes.gff
```

## Build database
```bash
# cd into snpEff folder
cd /rhome/cfisc004/software/snpEff

# build database
snpeff build -gff3 -v Cbp2-2
``` 

## annotate variants
Using the database you just built, you can now annotate variants in vcfs.

```bash
# set variables
VCF_IN=/rhome/cfisc004/shared/CAPSELLA_GENOMES/vcf/Cbp_filtered.vcf.gz
VCF_OUT=/rhome/cfisc004/bigdata/vcf_test.vcf

# run snpeff in verbose mode (-v)
snpeff -v Cbp2-2 $VCF_IN > $VCF_OUT
```
