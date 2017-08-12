## How to login to biocluster 

Open a terminal application. 

Enter the following command, replacing your UCR NetID for NETID 
```bash
ssh -XY NETID@biocluster.ucr.edu  
```
Note: the -XY flag is not required to login. It enables X11 forwarding (required for generating X11 windows in your session, useful for R graphics visualization).

You will be prompted for your password. The password will not be displayed as you type it. Press enter when done.   

For more information, see the HPCC manual [here.](http://hpcc.ucr.edu/manuals_linux-cluster_intro.html)

### Making biocluster login easier next time
To save keystrokes, we can create an alias to make login to biocluster easier next time. Note, this can also be accomplished by editing ssh config (not covered here).   

cd to your home directory
 
```bash
cd 
```
and edit your `.bash_profile` (if on MacOS) or `.bashrc` or `.profile` on Linux.  
 
```bash
nano .bash_profile  
```

Add the following to this file and save (Ctrl-O, ENTER, Ctrl-X):  

```bash
## biocluster login  
alias biocluster='ssh -XY -o ServerAliveInterval=30 NETID@biocluster.ucr.edu'
```

The `-o ServerAliveInterval=30` sends a signal to biocluster to keep your session alive for at least 30 minutes. This reduces the tendency of the server to kick you off when you're idle. 
