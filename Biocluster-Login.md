## How to login to biocluster 

Open a terminal application. 

Enter the following command, replacing your UCR NetID for NETID 
```bash
ssh -XY NETID@cluster.hpcc.ucr.edu  
```
Note: the -XY flag is not required to login. It enables X11 forwarding (required for generating X11 windows in your session, useful for R graphics visualization).

You will be prompted for your password. The password will not be displayed as you type it. Press enter when done.   

For more information, see the HPCC manual [here.](http://hpcc.ucr.edu/manuals_linux-cluster_intro.html)

### Making biocluster login easier next time with aliases 
To save keystrokes, we can create an alias to make login to biocluster easier next time.   

cd to your home directory
 
```bash
cd 
```
and edit your `.bash_profile` (if on MacOS) or `.bashrc` or `.profile` on Linux [or `.zshrc` if running zsh ;-)].  
 
```bash
nano .bash_profile  
```

Add the following to this file and save (Ctrl-O, ENTER, Ctrl-X):  

```bash
## biocluster login  
alias biocluster='ssh -XY -o ServerAliveInterval=30 NETID@cluster.hpcc.ucr.edu'
```

The `-o ServerAliveInterval=30` sends a signal to biocluster to keep your session alive for at least 30 minutes. This reduces the tendency of the server to kick you off when you're idle. 

Then restart your terminal for the changes to take effect.  

### Biocluster login with saved password (ssh keys)
Secure Shell or ssh provides a way to login to a remote server without typing your password every time. Essentially, the server recognizes your computer and username and does a handshake and lets you in. More info on this topic [here](https://en.wikipedia.org/wiki/Secure_Shell).

On your local machine, cd to your home directory and generate a ssh keypair (private + public key)
```bash
cd
ssh-keygen -t rsa -b 4096 -C "NETID@ucr.edu"
## hit enter to save to default filename  
## password prompt, this is a new password, not your email or biocluster password
```
Add the key to ssh-agent

```bash
eval "$(ssh-agent -s)"
## Agent pid 59566

ssh-add -K ~/.ssh/id_rsa 
```

Copy public key from your computer to biocluster
```bash
 scp ~/.ssh/id_rsa.pub NETID@cluster.hpcc.ucr.edu:.ssh/id_rsa.pub
```
Login to biocluster
```bash
ssh NETID@cluster.hpcc.ucr.edu
```
Add your public key to the list of authorized keys and give the proper permissions

```bash
cd .ssh
cat id_rsa.pub >> authorized_keys 
chmod 644 authorized_keys
logout
```
Note: on MacOS you need to set up a config file or the key won't be recognized when you restart your terminal. 
```bash
echo -e "Host *\n\tUseKeychain yes" >> ~/.ssh/config
```

