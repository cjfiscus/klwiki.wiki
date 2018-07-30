In many cases newest releases of specific R packages will need to be installed on your user account, and in rare cases older versions of packages will need to be used. Here are directions to install packages in both cases.

Installing older versions of R packages using Rstudio

   1. Download tar.gz file for the package of interest (i.e. APE 3.5) HPCC cluster (biocluster):
```bash
https://cran.r-project.org/src/contrib/Archive
```
   2. Log into RStudio Server: https://rstudio.bioinfo.ucr.edu
      1. Except the browser security certificate
      2. Type in your HPCC (biocluster) user name and password
   3. Click "Tools" from the top menu
   4. Then click "Install Packages..."
   5. Then click "Install From"  and select "Package Archive"
   6. Then browse for the tar.gz ape file that you downloaded in step 1



To install a typical CRAN package in R:

   1. Log into biocluster
   2. Request a node
```bash  
 srun --pty bash -l
```
   3. Run R
```bash
   R
```
   4. Install package
```bash   
install.packages('diversitree')
```
   5. Choose mirror from list, I just type 44 and hit enter.
   6. Package is now installed under:
   /rhome/user/R/x86_64-pc-linux-gnu-library/3.4

