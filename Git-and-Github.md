## What is git and GitHub?  

Git is a version control system that was created by Linus Torvalds, the creator of Linux. Using this system, a user can track changes and create snapshots of a project. Changes can also be rolled back and a project can be returned to a past state captured by a snapshot.  

Github is a home for git on the internet.  Using GitHub, multiple users can collaborate on a single project (called a repository) using git.   

## Installing Git and Using Github
In order to use GitHub, git must first be installed on your computer. 

1. If you don't have one already, make an account on [GitHub](https://github.com).  
2. Download and install git for your operating system from [here](https://git-scm.com/downloads). 
If you are running MacOS and have [Homebrew](https://brew.sh/) installed, you can install git like this:  

```bash
brew update  
brew install git
```
3. Configure Git to use your GitHub username and email. 
```bash 
git config --global user.name "Batman" # substitute your GitHub username

git config --global user.email "bwayne@wayneent.com" # substitute the email you use with GitHub
```

Alternatively, installation instructions are provided by GitHub [here](https://help.github.com/articles/set-up-git/).

### Great, I have git installed and I've signed up for an account on GitHub... how do I use this thing? 
At first learning to use git might seem daunting, but don't fear, you'll be pushing and pulling in no time! Here's some resources to help:   

1. Code School has a nice interactive tutorial that teaches the basics of git in 15 minutes. Code School requires a subscription but the tutorial is hosted by GitHub for [free](https://try.github.io/levels/1/challenges/1). 

2. GitHub has numerous guides to teach users how to use their platform. The [Hello World guide](https://guides.github.com/activities/hello-world/) provides a nice intro to GitHub for the uninitiated.  

3. Codecadamy also has interactive [lessons](https://www.codecademy.com/learn/learn-git) on using git which helps you understand the role of different git commands. It helps, especially when you're starting out, to understand the staging, committing, pushing, and pulling system that will enable you to effectively use github. 


Long story short, once you have git and your cluster connected, to use git from the command line you're going to need these commands. 
```bash
git clone <repository link copied from github>

git pull

git status

git add <file>

git commit <file> -m "commit message"

git push
```


