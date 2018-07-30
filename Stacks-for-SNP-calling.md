Stacks is a user friendly program for calling SNPs (http://catchenlab.life.illinois.edu/stacks/) using either a de novo approach when a high quality reference genome is missing, or a reference approach. Below are lines of code to utilize both approaches using Stacks version 2.0 on the UCR Biocluster.

###########################################################
## De Novo approach
###########################################################
module load stacks/2.0

#make need directories
mkdir demultiplex
mkdir de_novo_wrapper

#process radtags, new addition of removing low quality reads and truncating all reads to 125 bp to get around inital warnings that all sequences were not same length
process_radtags -f /rhome/user/shared/SEQ_RUNS/date/FASTQ/sample.fastq.gz -i gzfastq --inline_null -e 'kpnI' -b barcodeIDS.txt -o demultiplex -q -t 125 --adapter_1 TACACGACGCTCTTCCGATCT


#use the denovo_map.pl wrapper to run through pstacks, cstacks, and sstacks using default parameters to start
/opt/linux/centos/7.x/x86_64/pkgs/stacks/2.0/bin/denovo_map.pl --samples demultiplex --popmap population_map.txt -o de_novo_wrapper -T 16

#export data and stats
#populations -b 1 -P /rhome/jlandis/bigdata/RADSeq/Stacks/ref_wrapper -M /rhome/jlandis/bigdata/RADSeq/Stacks/population_map.txt -t 8 --write_single_snp --fstats --ordered_export --vcf --beagle --plink

#version 1.4 tried to load all data at once, version 2 goes by chromosome, which should work better for memory purposes
#-r option requires a percentage of individuals to have a particular SNP before being exported
populations --batch_size 1 -P de_novo_wrapper -M population_map.txt -t 8 --write_single_snp --fstats --ordered_export --vcf --plink --genepop --structure -r 60

#output format options
#plink format
#--plink
#beagle format
#--beagle
#structure format
#--structure
#phylip format
#--phylip
#GenePop
#--genepop

###########################################################
## Reference guided approach
###########################################################
module load stacks/2.0

#make need directories
mkdir demultiplex
mkdir ref_wrapper_2.0


#process radtags
process_radtags -f /rhome/user/shared/SEQ_RUNS/date/FASTQ/file.fastq.gz -i gzfastq --inline_null -e 'kpnI' -b Barcodes.txt -o demultiplex

#need to run demultiplexed samples through BWA to map to reference genome, convert SAM to BAM, then sort
#example lines of code for this
bwa mem -t 8 -R "@RG\tID:45_1_A01_GACCCC\tSM:45_1\tPL:Illumina\tPU:HVTWWBGXY.1.GACCCC\tLB:Library1" -M /rhome/user/shared/GENOMES/150831_barley_pseudomolecules.fasta Barcode_files/45_1.fq > 45_1_bwa_mem.sam
bwa mem -t 8 -R "@RG\tID:46_1_B01_ACTGTAA\tSM:46_1\tPL:Illumina\tPU:HVTWWBGXY.1.ACTGTAA\tLB:Library1" -M /rhome/jlandis/user/GENOMES/150831_barley_pseudomolecules.fasta Barcode_files/46_1.fq > 46_1_bwa_mem.sam

#convert SAM to BAM, then sort
#
if [[ $start_step -le 1 ]]
then
	for file in *.sam
	do
		echo "Convert $file to to BAM"
		name=`basename $file .sam`
		samtools view -S -b $file > bam_files/$name.bam
	done
fi

#Sort BAM for SNP calling
if [[ $start_step -le 2 ]]
then
	for file in bam_files/*_mem.bam
	do
		echo "Sort $file"
		name=`basename $file _mem.bam`
		readid=$name
		samtools sort -o sorted_bam_files/$readid.sorted.bam $file
	done
f

#use the ref.map wrapper to run through pstacks, cstacks, and sstacks
#use -S to skip the database option
/opt/linux/centos/7.x/x86_64/pkgs/stacks/2.0/bin/ref_map.pl --samples Sorted_bam_files --popmap population_map.txt -o ref_wrapper_2.0 -T 16

#version 1.4 tried to load all data at once, version 2 goes by chromosome, which should work better for memory purproses
populations --batch_size 1 -P ref_wrapper_2.0 -M population_map.txt -t 8 --write_single_snp --fstats --ordered_export --vcf --plink --genepop --structure -r 60
