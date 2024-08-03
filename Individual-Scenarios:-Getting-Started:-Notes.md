**[Please keep asides, critiques, proposals, etc. to the** [discussion](https://github.com/edurange/edurange3/wiki/Individual-Scenarios:-Getting-Started:-Discussion) **page, Discord server or other channels suited for interactive communication wherever possible. Consider appending to notes pages rather than overwriting the work of others. Include your GitHub name and a timestamp. Use a horizontal bar ("---" only surrounded by blank lines above and below) to delimit your additions.]**

**[Back to** [Getting Started](https://github.com/edurange/edurange3/wiki/Individual-Scenarios:-Getting-Started)**]**

---

The below is from @cookjackc's original Getting Started: Notes page.

- @jwgranville 20240803 194400GMT

---

# Getting Started: Learning Objectives

Note: this exercise is meant for Linux bash shell.
Sections: shell, file system overview (rather than focusing on root)


 
## Commands/shell
What is a shell? What is a command? A command is a program that can be run in a shell. 
There are different shells. On Linux and Mac: bash, Bourne, csh, zsh, 
on Windows: power shell, cmd shell.

A shell is a program that takes text input from the user and calls the operating system. 

### cd
 The first command to learn is cd. This is how you navigate the file system. Note that cd with no arguments will take you to your home directory.

### ls
  second command is ls. List short. Lists the files in directories (folders). Files and directories that begin with ‘.’ are hidden when you use the default options for ls.
Relative vs absolute addresses

### man
The `man` command is important because it allows you to learn about other commands.

### pwd
Again relative and absolute paths

### sudo

## File System

The linux files system is a tree, where the root is /. Nodes in the tree can be files or directories. We use the term directory which is synonymous with folder.

Every user should have a home directory which is the root of a subtree. The user home directories are usually found in /home

The administrator user is also called root; however the home directory for root is /root 

Note that the root user has special privileges and an ordinary user cannot read files in /root more about the root user later.

 file types (node types). The file command. Question 3, What is the purpose of the file command as described at the top of the man page?

### cat, less, more

### touch
### I/O streams and > and >> (angle brackets) redirection
### echo

## editors
### nano
### vim

## searching: find, grep and regular expressions
### regex
### grep
### find

NOTES on user interface/interactivity

Responses to questions, are they marked correctly?

How to handle multiple answers, comma separated? What if some are correct

---

Below are the edit notes excerpted from my edit in [Summer 2023](https://github.com/edurange/edurange3/wiki/Individual-Scenarios:-Getting-Started:-Legacy-edit-Summer-2023).

- @jwgranville 20240803 200500 GMT

---

# Review Notes

Undefined/under-defined vocabulary:

- shell
- terminal
- binary
- sudo
- path
- string/text vocabulary like truncate, catenate, append, etc.
- cat


Application not demonstrated:

- echo


Missing concepts:

- shell
- everything is a file
- permissions
- sudoers
- paths
- tab completion
- escaping whitespace and other special characters
- relative vs absolute paths
- superuser


Inconsistent styling:

- use of quotes/code quotes in section titles
- filenames/paths
- keystroke modifiers
- parameters/optional input for commands (square/angle brackets, etc.)


Nonsequitur:

- sudo
- echo


Outside of the copy:

- External links load in the current context; should pop new window/tab
- cowsay and fortune are not included in the current scenario package
- I recall being able to complete the final task, but Damiana reports being unable to find the final file - verify existence?

Removed for rework/reordering:

When a user logs in, their directory is set to their home directory. For other users, their home directories are found in `/home/` e.g. if you were logged in as the user `student` your home directory would typically be `/home/student`.

The `chmod` command can be used to change the permissions.

Original:

### Tip: command and file name completion

Autocompletion can be very annoying, but filename completion can be very useful and save time. If you are typing a long filename or path, you can hit tab, and the shell will try to complete it. The nice thing is that if the completion is not unique, the shell will only complete to the point of ambiguity.

A note on filenames: Using spaces in a filename does not play well with the shell because the shell will try to interpret it as separate names. There are various solutions to handle this, including tab completion, but it is better not to create the problem in the first place.

For example, a superuser could do
```sh
sudo ls /root
```



## `vim`, Regular Expressions, and `find`

### `vim`

`vim` is a program that is used to edit files, and hopefully it will be your new best friend! To create a file with `vim` just type:

```sh
vim mynewfile.txt
```

To edit a file that is already created it's the same procedure - just make sure not to misspell the file's name in the command or you'll create a new file with that spelling.

`vim` works a little different than editors or word processors you may have encountered before. `vim` has two "modes"; one for reading and scrolling through a file called "command mode", and another for making changes to the file called "insert mode". Some keystrokes are only available in a certain mode, or do different things according to which mode you're in. By default `vim` starts in command mode. Once you are in `vim` the main keystrokes to editing a file are:

- `i` - This puts you in insert mode to enter and edit text like you normally would in any other text editor or word processor.

- `esc` - Hitting the escape key will take you out of insert mode and into command mode. 

- `:w` - This keystroke will save the file. `w` stands for "write".

- `:q!` - To quit without saving. Did you edit a file and don't want to commit that change? This keystroke will exit 'vim' and _not_ save your file.

- `:q` - This keystroke will quit `vim`. `:q` will not work unless you have saved your file or you have made no changes whatsoever. You can also do `:wq` as a shortcut to save the file and quit right away.

- `dd` - When you are in command mode (_not_ in insert mode) this will delete an entire line. (Make sure your cursor is on the line you want to delete.)

- `u` - If you make changes that you didn't mean to, you can press `u` for "undo". And if you undo too many things you can press `ctrl+r` to "redo".

- `0` - A zero will take you to the beginning of a line.

- `$` - The dollar sign will take you to the end of a line.

There is a _lot_ that `vim` can do, too much to list it all here. By the end of this lesson we will will introduce a few more commands that you will find to be helpful. Do a search on the internet to learn more! `vim` is a popular and widely used tool, and there are many resources on it, even whole books. You can also check out `vimtutor`, a command line tutorial that comes with most `vim` installs:

```sh
vimtutor
```

TASK: In your home directory there is a folder called `editme`, and inside there is a file called `editme.txt`. Open that up in `vim`. Delete lines 4 and 5 and add two more lines of anything you would like at the end of the file. Don't forget to save.

### More `vim`

There are a few more useful commands in `vim` that might help you up ahead.

If you want to open up multiple files at the same time you can do:

```sh
vim fileone filetwo.c filethree.h filefour.cc
```

You can also open up another file or create a new file while you are still in `vim` with:

```sh
:e anotherfile.js
```

With multiple files open, you can jump from file to file with the `:n` and `:prev` keystrokes.



Information on regular expressions
[regexone.com](https://regexone.com)

[regexr.com](https://regexr.com)

---


