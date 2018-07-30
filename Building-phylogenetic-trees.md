Preferred methods are either maximum-likelihood with Garli (for small datasets, less than 10 genes and fewer than 500 accessions) or RAxML (large numbers of either genes or samples) or bayesian with MrBayes. Avoid using Neighbor-Joining unless you are just doing clustering of SNP data; even then interpretations are limited.

For more details and tutorials, e-mail Jacob (jlandis@ucr.edu)

################################################################
Garli
################################################################

First, perform multiple sequence alignment with MAFFT. Other programs work well too, but MAFFT will determine if all of your sequences are in the same direction, which is important if they have been downloaded from Genbank

```bash
mafft --maxiterate 1000 --genafpair --adjustdirection --leavegappyregion AT1G01090.FNA > Nuclear_AT1G01090_MAFFT.fasta
```

For each multiple sequence alignment, determine the appropriate model of molecular evolution using jModelTest.

Run ML search in Garli by creating the garli.conf file, with specification for the appropriate model of evolution. To run the analyses type:

```bash
Garli
```
Need to be in the same directory as the configuration file and alignment.


################################################################
RAxML
################################################################

Create multiple sequence alignment as described above. If concatenation approach is desired, concatenate all alignments to one alignment file using SequenceMatrix. Then determine models of evolution using PartitionFinder

```bash
python /opt/linux/centos/7.x/x86_64/pkgs/PartitionFinder/2.0.0-pre10/PartitionFinder.py PartitionFinder -v --raxml
```

Need to have the configuration file in the same directory
```bash
## ALIGNMENT FILE ##
alignment = 50_threshold.phy;

## BRANCHLENGTHS: linked | unlinked ##
branchlengths = linked;

## MODELS OF EVOLUTION for PartitionFinder: all | raxml | mrbayes | beast | <list> ##
##              for PartitionFinderProtein: all_protein | <list> ##
models = raxml;

# MODEL SELECCTION: AIC | AICc | BIC #
model_selection = AIC;

## DATA BLOCKS: see manual for how to define ##
[data_blocks]
	VV00G02700 = 1-3214;
	VV00G05890 = 3215-5823;
	VV00G05900 = 5824-9438;
	
## SCHEMES, search: all | greedy | rcluster | hcluster | user ##
[schemes]
search = hcluster;
```

Next, perform RAxML analyses with the following code

```bash
raxmlHPC-PTHREADS-SSE3 -f a -m GTRGAMMA -q partition_scheme.txt -s Targeted_75_threshold.phy -o Taxa_listes -p $RANDOM -x $RANDOM -N 1000 -n T75 -T 12
```

