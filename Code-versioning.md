## What is Code Versioning?

**Code versioning** is a way to store code in a secure and organized way. It **allows having multiple versions of code** available to us at any time and to **come back to any version** or **add a new version** at ease.

Have you ever lost the code on which you have been working a long time ago? Had you made good progress, but then a mistake and wanted to go back, but couldn't because the changes were made across multiple places after closing the application. Are you in a team and looking for and struggle to work together? If done right- code version solves such problems.

## What is Git?

**Git is a code versioning system.**

**Git has its own language**- a command line integration which we use to version code. You don't have to learn the commands right away because there are visual tooling alternatives. However, being savvy with git commands will come in handy when encountering difficult situations. As a beginner, it's okay if you just use visual tooling.

### What is GitHub?

**GitHub is a Git host**. It offers a remote code storage location. 

### Git Bash

**Git Bash** is a command-line tool for Git. Here is [a beginner's guide to Git with command examples](https://rogerdudler.github.io/git-guide/).

### Visual studio

Visual Studio integrates with many code versioning systems, including git. In fact, it has extra support even for GitHub.

[Team Menu in Visual Studio]
Code versioning in VS can be found in Team menu.

Here is a [a guide to work with Git in Visual Studio](Github-In-Vs)

### Tortoise Git

Tortoise Git is a tool to integrate with Git natively, through windows explorer extensions. If you right-click on an empty space while inside a directory, you will get a 

## Git is just 3 areas

Understanding git comes down to understanding how do files move from one place to another. And it's quite simple, because there are 3 places in total!

### Working directory

Working directory is your normal directory where all the work happens. It's any folder really and has little to do with git. 
Git is related to working directory only because there is an **index** file which stores all status updates.

### Staging area

This is the most simple of all the areas. It serves as an intermediate area between git and working directory.
Files in staging area are the files that will be commited with the statuses they were added there.
You can add all files to staging area using this git command:

```
git add .
```

Add moves files from working area to staging area.
However, if you changed any of the added files, they are already staged and for their status to be updated again, you need to do the same command again.

### Repository

Repository is the last place where files in git end up. It's divided in two areas called local and remote repository.

#### Local

As mentioned before, files in staging area are ready to be commited. But what is a commit? A commit is a changelist with a message summarising what was changed.
Changes that are commited end up in local repository. You can commit the changes with this command:

```
git commit -m "Meaningful message"
```

Commit moves files from staging area to local repository

#### Remote

Remote is just like your local repository, but except it being native to your local machine, it's native to whatever git hosting service you are using.
In other words, remote repository has is like local repository of some commit. Like local repository, it holds all the changes in history.

## File statuses

- **Untracked**- does not exist outside your local environment.  
- **Unmodified**- being tracked by git, but has no local changes and so can be ignored for now.  
- **Modified**- has been modified locally. You need to stage files for them to be moved further down the git pipeline.  
- **Staged**- ready to be committed
