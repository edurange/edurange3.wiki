**[Back to** [Getting Started](https://github.com/edurange/edurange3/wiki/Individual-Scenarios:-Getting-Started)**]**

**[Learning objectives are canonical and not to be edited without approval.]**

---

## Goals
- Learn how to use the command line
- learn how to learn about commands using man pages
- Understand the structure of the Linux file system: ls, cd, pwd, relative and absolute paths, find
- Interact with files and permissions: touch, mkdir, cat, chmod, cp, mv, bash, grep, sort, uniq, md5sum
- use scripts, pipes, and redirection
- write a bash script

## Learning Objectives ('N' means new)

### Section 0 (command line interface)
<ol>
  <li> use man pages to find the options for a command, e.g. find the option for `ls` to include hidden files, search man pages of `ls` for a sorting option.
</li>
  <li> use apropos or Google to find the right command, e.g. find a command to print a file</li>
  <li> read the descriptions of `cowsay` and `fortune` in the man pages, e.g. run `cowsay` to say 'meow' [is this important?]</li>
</ol>

### Section 1 (file system)
<ol>
 <li> describe a typical Linux file system as a tree (N), e.g. find a file that is a descendant of x </li>
 <li> relative and absolute paths</li>
 <li> use <code>ls</code> with `-a` and `-l`, e.g. find a hidden file that is larger than 1KB </li>
 <li> use <code>cd</code> to navigate to a relative path.</li>
 <li> use `cd` with ..</li>
 <li> use . to specify the current directory</li>
 <li> create a new file with `touch`
 <li> create a new directory with `mkdir` (N)
 <li> use `which` to see where command files are located. This could also be in Section 0 (N)
 <li> modify permissions of a file using chmod (N), e.g. add execute permission, subtract write permission
 <li> use `find` to locate files in branches of the file system, not descendants to your current directory</li>
 <li> find a file in a branch of the file tree using wildcards and the iname option/flag for `find`, e.g. File Wrangler</li>
</ol>

### Section 2 (scripts, pipe, redirect)
- execute a bash script in the current directory (N)
- redirect output from a command to a file (with and without overwriting)-
- pipe 2 commands together


### Section 3 (sort, uniq, grep, md5sum)
- use `sort` to sort a text file or with pipe `|`(N), e.g. sort a log file of from_IP and to_IP addresses with times
- sort a file and count or remove duplicates (N), e.g. use the log file
- use `grep` to find a string in a file (N), e.g. password example in ssh inception
- compute the `md5sum` and compare with a known value (N)
- pipe the output of `md5sum` into grep, e.g. there could be multiple files with different names and you need to select the one which is the 
same as a known file 

### section 4 (writing scripts)
- write a bash script to pipe 2 commands together, use the #! directive (N)
