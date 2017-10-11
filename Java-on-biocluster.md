## Using Java-based software on biocluster 
Many common bioinformatics tools (GATK, Picard) are written as java applications. In order to use these software on the cluster (without installing it in your own home directory), you must specify the absolute path to the .jar file. 

Example: Using Picard, must be logged into biocluster
1. Load the module  

```bash
# check to see if module exists
$ module avail picard 

--------------------- /opt/linux/centos/7.x/x86_64/modules ---------------------
picard/1.130           picard/2.10.0(default) picard/2.6.0

$ module load picard
```

2. Find path of .jar file  

```bash
$ env | grep -i picard  

PICARDDIR=/opt/linux/centos/7.x/x86_64/pkgs/picard/2.10.0/lib 
...(bunch of stuff)...  

PICARD=/opt/linux/centos/7.x/x86_64/pkgs/picard/2.10.0/lib/picard.jar
...(bunch of stuff)...
```

or alternatively 
```bash
echo $PICARD
```  

3. Specify path when running software  
 
```bash
java -jar /opt/linux/centos/7.x/x86_64/pkgs/picard/2.10.0/lib/picard.jar CreateSequenceDictionary \
REFERENCE=Arabidopsis_thaliana.TAIR10.Pt.fa \
OUTPUT=Arabidopsis_thaliana.TAIR10.Pt.fa.dict
```
or
```bash
java -jar $PICARD CreateSequenceDictionary \
REFERENCE=Arabidopsis_thaliana.TAIR10.Pt.fa \
OUTPUT=Arabidopsis_thaliana.TAIR10.Pt.fa.dict
```
