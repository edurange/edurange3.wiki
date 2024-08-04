**[Learning objectives are canonical and not to be edited without approval.]**

---

## Goals
- learn how to learn using man pages
- Understand the structure of the Linux file system: ls, cd, pwd, relative and absolute paths, find
- Interact with files and permissions: touch, mkdir, cat, chmod, cp, mv, bash, grep, sort, uniq, md5sum
- write a bash script

## Learning Objectives ('N' means new)

### Section 0
- use man pages to find the options for a command
- use apropos or Google to find the right command

### Section 1 (file system)
- describe a typical Linux file system as a tree (N)
- use `ls` with `-a` and `-l`
- read man pages and describe what a command does (N)
- search man pages to find an option
- use `cd` with . and ..
- create a new file with `touch`
- create a new directory with `mkdir` (N)
- use `which` to see where command files are located (N)
- modify permissions of a file using chmod (N)
- use `find` to locate files in branches of the file system, not connected to your home dir
- find a file in a branch of the file tree using the name option for `find`
- read the descriptions of `cowsay` and `fortune` in the man pages

### Section 2 (scripts, pipe, redirect)
- execute a bash script in the current directory (N)
- redirect stdout to a file (with and without overwriting)
- pipe 2 commands together
- write a bash script to pipe 2 commands together, use the #! directive (N)


### Section 3 (sort, uniq, grep)
- use `sort` to sort a text file or with pipe `|`(N), e.g. sort a log file of from_IP and to_IP addresses with times
- sort a file and count or remove duplicates (N), e.g. use the log file
- use `grep` to find a string in a file (N), e.g. password example in FW
- compute the `md5sum` and compare with a known value (N)