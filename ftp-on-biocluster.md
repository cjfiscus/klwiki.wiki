# ftp on biocluster
The ftp is used on biocluster in order to share files with outsiders or make them available for download.  

In order to share files they must be put into folders that reside in your ~/.html directory. 

## Sharing files
```bash
# If not created already you need to make an html directory
mkdir ~/.html

# set permissions for sharing
chmod a+x ~/
chmod a+rx ~/.html

# Set up a folder 
cd ~/.html 
mkdir project_name
chmod a+rx project_name
```
Now copy your files to the ~/.html/project_name folder.  

The files will then be available online at https://cluster.hpcc.ucr.edu/~username/project_name/ 
