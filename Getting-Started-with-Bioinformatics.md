## Foraying into Bioinformatics 

### You'll need a terminal 
To do any bioinformatics work, you must have access to a unix terminal running the [bash shell](https://en.wikipedia.org/wiki/Bash_(Unix_shell)).      

#### Mac and Linux:  

Linux and MacOS both have built in unix terminals that are sufficient for bioinformatics.   

Some folks prefer to use [iTerm](https://www.iterm2.com) on MacOS for its expanded features compared to the default Terminal. 

#### Windows:  
[Cygwin](https://www.cygwin.com) or [cmder](http://cmder.net) are probably the best terminal emulators for Windows. Windows 10 also has a bash shell installed that can be [enabled](https://www.laptopmag.com/articles/use-bash-shell-windows-10). 

If you only need access to biocluster and have **NO** plans to run scripts locally, check out [mobaxterm](https://mobaxterm.mobatek.net) or [PuTTY](http://www.putty.org). 


#### ChromeOS
We recommend that you install a Linux distribution to run alongside ChromeOS. See instructions [here](https://www.howtogeek.com/162120/how-to-install-ubuntu-linux-on-your-chromebook-with-crouton/).  
Alternatively we recommend the Secure Shell app/extension.  

### FTP clients make life easier
FTP (file transfer protocol) clients are GUI applications that make it easy to transfer files between two remote computers (e.g. from your system to the biocluster and vice versa)

[Cyberduck](https://cyberduck.io/?l=en) and [FileZilla](https://filezilla-project.org) are good options for MacOS and Windows.  

**Connecting Cyberduck to HPCC in MacOS**
1. Open Cyberduck. For each of the settings... (see picture below)
    - change dropdown to "SFTP SSH File Transfer Protocol"
    - Server: "biocluster.ucr.edu"
    - Username: biocluster username
    - Password: biocluster password
    -SSH Private Key: "none"

<img src ="https://github.com/cjfiscus/klwiki/blob/master/cyberducksetup.png" height="346" width="399">

2. Click "Connect" and "Allow" on warning about unknown fingerprint. 
3. To avoid setting up again, click the clock icon <img src ="https://github.com/cjfiscus/klwiki/blob/master/cyberduckclock.png" height="18" width="24"> at the top left corner to login into cluster using previous history. 

### You'll need a biocluster account 
Ask Dan to create an account for you. 

### Okay how do I use all this stuff? 

If you need to get up and running on the command line (terminal) quickly, check out the Korf lab's [Command Line Bootcamp](http://korflab.ucdavis.edu/bootcamp.html). An interactive version is [here](http://rik.smith-unna.com/command_line_bootcamp/?id=y3shhd1a5n).    
[Command Line interactive tutorial from Codecademy](https://www.codecademy.com/learn/learn-the-command-line)  
[Another reference guide to bash](http://cs.lmu.edu/~ray/notes/bash/)  
[And here's a more detailed bash guide ](https://guide.bash.academy/inception/)  

The [High-Performance Computing Center](http://hpcc.ucr.edu/index.html) @ UCR has [manuals](http://hpcc.ucr.edu/manuals_linux-basics_intro.html) that explain how to use unix and how to log into biocluster.  
They also hold classes each quarter about how to use the cluster system, bash, python, etc.  

Folks in the lab have also had success using [Practical Computing for Biologists](http://practicalcomputing.org) to learn the command line, regular expressions, and programming in Python 2. However, Python 2 is [on its way out](https://pythonclock.org/).  
#### Recommended Reading Order   
Chapter 4 Command Line operations: the shell  
chapter 5 handling text in the shell  
Chapter 2: regular expressions  
Chapter 3: exploring the flexibility of regular expressions  
Chapter 6: scripting with the shell  
    
Vince Buffalo's [Bioinformatics Data Skills](http://vincebuffalo.org/book/) is probably the best book for learning how to do bioinformatics, but assumes that you're already comfortable using the command line.  

Shawn O'Neil's [A Primer for Computational Biology](http://library.open.oregonstate.edu/computationalbiology/) is free and teaches the Unix command line, Python, and R. 

