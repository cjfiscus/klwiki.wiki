## Foraying into Bioinformatics 

### You'll need a terminal 
To do any bioinformatics work, you must have access to a Unix terminal. Most bioinformaticians use the [bash shell](https://en.wikipedia.org/wiki/Bash_(Unix_shell)) for all of their scripting but ~~nerds~~ some folks use zsh instead. zsh is (nearly) fully compatible with the bash shell and is the default shell on macOS Catalina (previous versions of macOS had bash shell as default). When just starting out, the choice of shell doesn't matter much.  

#### Mac and Linux:  

Linux and MacOS both have built-in Unix terminals that are sufficient for bioinformatics.   

Some folks prefer to use [iTerm](https://www.iterm2.com) on MacOS for its expanded features (e.g. imgcat) compared to the default Terminal. 

#### Windows:  
##### Git Bash  
Probably the easiest to install and run quickly, you can download [Git for Windows](https://gitforwindows.org/), [Git Desktop](https://desktop.github.com/), and the associated text editor [Atom](https://atom.io/), more details on Atom below.  
Git software is well documented, comes with an easy to use GUI, and is always being improved and built upon. Plus, many Windows users in the lab use this setup and will be able to help.  

##### Ubuntu  
One way to get a fully-fledged terminal on Windows is to install Ubuntu. However, this method involves installing a parallel operating system on your computer, so explore other options first. [Instructions here](https://tutorials.ubuntu.com/tutorial/tutorial-ubuntu-on-windows#0), more info on [Dave Tang's blog](https://davetang.org/muse/2019/04/09/setting-up-windows-for-bioinformatics-in-2019/). 

##### Cygwin and Cmder  
[Cygwin](https://www.cygwin.com) or [cmder](http://cmder.net) are probably the best terminal emulators for Windows. Windows 10 also has a bash shell installed that can be [enabled](https://www.laptopmag.com/articles/use-bash-shell-windows-10). 

##### Mobaxterm and PuTTY  
If you only need access to biocluster and have **no** plans to run scripts locally, check out [mobaxterm](https://mobaxterm.mobatek.net) or [PuTTY](http://www.putty.org). 


#### ChromeOS
We recommend that you install a Linux distribution to run alongside ChromeOS. See instructions [here](https://www.howtogeek.com/162120/how-to-install-ubuntu-linux-on-your-chromebook-with-crouton/).  
However, many Chromebooks cannot run a Linux distribution for a variety of reasons. If this is the case, use the Secure Shell browser extension presented below.  


Alternatively we recommend the Secure Shell app/extension.  
You can add the extension to your chrome browser [here](https://chrome.google.com/webstore/detail/secure-shell-extension/iodihamcpbpeioajjeobimgagajmlibd?hl=en).

#### iOS
The local shell is not available on iOS. However, one can connect to biocluster via SSH and work there. [termius](https://termius.com/) is a nice SSH client for iOS. It offers SFTP for Pro users, which integrates nicely with the Files app in iPadOS. Students get termius Pro free with the [GitHub Student Developer Pack](https://education.github.com/students).

### Text Editors are nice
[Vim is the king of all text editors and is vastly superior to emacs.](https://en.wikipedia.org/wiki/Editor_war) However, vim (the super cool kids these days are using Neovim which is like 21st century vim) has a notoriously steep learning curve. I mean, so steep that [trying to figure out how to exit vim has become a meme](https://stackoverflow.blog/2017/05/23/stack-overflow-helping-one-million-developers-exit-vim/). But, some would argue that the effort to learn the editor is worth it.   

[Atom](https://atom.io/) is a cool text editor developed by the team behind github, hence its easy GUI for tracking script changes to your github. It is cross platform, very customizable, and strongly recommended by folks in the lab.  

[BBEdit](https://www.barebones.com/products/bbedit/TimeToSwitch.html?gclid=EAIaIQobChMI8-3_r4CZ5wIVl6DsCh2ejwKnEAAYASAAEgKt1_D_BwE) is also used by folks in the lab and replaces TextWrangler (the text editor recommended in Practical Computing for Biologists). 

[Kodex](https://kodex.app/) is a very capable text editor for iOS. 


### FTP clients make life easier
FTP (file transfer protocol) clients are GUI applications that make it easy to transfer files between two remote computers (e.g. from your system to the biocluster and vice versa). They are incredibly helpful to move small files between your local machine and the server without having to use the terminal. However, when copying *many* files or *large* files, the terminal is supreme. 

[Cyberduck](https://cyberduck.io/?l=en) and [FileZilla](https://filezilla-project.org) are good options for MacOS and Windows.  

**Connecting Cyberduck to HPCC in MacOS**
1. Open Cyberduck. For each of the settings... (see picture below)
    - change dropdown to "SFTP SSH File Transfer Protocol"
    - Server: "cluster.hpcc.ucr.edu"
    - Username: hpcc username
    - Password: hpcc password
    -SSH Private Key: "none"

<img src ="https://github.com/cjfiscus/klwiki/blob/master/cyberducksetup.png" height="346" width="399">

2. Click "Connect" and "Allow" on warning about unknown fingerprint. 
3. To avoid setting up again, click the clock icon <img src ="https://github.com/cjfiscus/klwiki/blob/master/cyberduckclock.png" height="18" width="24"> at the top left corner to login into cluster using previous history.  

#### Mobile
termius has SFTP for pro users. [Readdle Documents](https://readdle.com/documents) has SFTP capability and is free.   

### You'll need a biocluster (hpcc) account 
Ask Dan over to create an account for you. 

### Okay how do I use all this stuff? 

If you need to get up and running on the command line (terminal) quickly, check out the Korf lab's [Command Line Bootcamp](http://korflab.ucdavis.edu/bootcamp.html). An interactive version is [here](http://rik.smith-unna.com/command_line_bootcamp/?id=y3shhd1a5n).    

#### Additional command line tutorials
[Command Line interactive tutorial from Codecademy](https://www.codecademy.com/learn/learn-the-command-line)  
[Another reference guide to bash](http://cs.lmu.edu/~ray/notes/bash/)  
[And here's a more detailed bash guide ](https://guide.bash.academy/inception/)  

#### Other resources
The [High-Performance Computing Center](http://hpcc.ucr.edu/index.html) @ UCR has [manuals](http://hpcc.ucr.edu/manuals_linux-basics_intro.html) that explain how to use unix and how to log into biocluster.  
They also hold workshops each quarter about how to use the cluster system, bash, python, etc.  

Folks in the lab have also had success using [Practical Computing for Biologists](http://practicalcomputing.org) to learn the command line, regular expressions, and programming in Python 2. However, Python 2 is [on its way out](https://pythonclock.org/). This book does teach program flow in a straightforward manner, however.   

Vince Buffalo's [Bioinformatics Data Skills](http://vincebuffalo.org/book/) is probably the best intermediate book for learning how to do bioinformatics, but assumes that you're already comfortable using the command line.  

Shawn O'Neil's [A Primer for Computational Biology](http://library.open.oregonstate.edu/computationalbiology/) is free and teaches the Unix command line, Python, and R. 

##### Recommended Reading Order for Practical Computing (per JM)   
Chapter 4 Command Line operations: the shell  
chapter 5 handling text in the shell  
Chapter 2: regular expressions  
Chapter 3: exploring the flexibility of regular expressions  
Chapter 6: scripting with the shell  
