[Back to [Getting Started](https://github.com/edurange/edurange3/wiki/Individual-Scenarios:-Getting-Started)]

---

Still working on cuts in sections four and five. This version cuts about 20% of the sentences and 25% words/estimated reading time, though the reading time estimate is dubious due to the presence of code quotes and other diagrammatic information.

- @jwgranville 20240820 200200 GMT

---

**This version is for editorial review only and not to be used directly in the scenario file. Please ask Jack or Joe for details.**

---

<short>

# 0 Preamble

## Welcome to eduRange

### Your Briefing

Welcome to eduRange. Malicious influences are a reality in this world. In computing, we must learn to protect ourselves from the possibility of invasive and covert attacks. We must protect our data. We must understand the fundamentals of our systems in order to steward them into the future.

Before you can complete the other parts of your training you may need to strengthen your command line skills. That’s what we’ll work on here.

((Security is a narrow framing. Could be improved by speaking to the role of security in the context of workplaces/applications - why is it important to the rest of a company/organization? What exists outside the world of security nodes attacking one another?))

### How to Connect

Use the credentials and IP address provided on the scenario page to SSH into the exercise. SSH, short for “**S**ecure **Sh**ell Protocol”, is an important communication standard that is used in most of our scenarios, so you need some minimal knowledge on how to use it on your OS. Please be sure that you have a working SSH terminal client and are able to connect to the eduRange SSH address before proceeding.

## Using the Terminal Commands in the Unix shell

When using your computer (Mac, Linux, Windows), you often need to interact with the operating system to access shared resources like disk storage or external hardware. A “*shell*” is a program that allows you to interact with the OS in text mode, also called a “***c**ommand **l**ine **i**nterface*” or CLI.

“***G**raphical **u**ser **i**nterfaces*” (GUI) are generally designed to simplify and expedite user interactions. However, they can sometimes restrict the user beyond that requirement. Text-based interfaces are more complex by comparison, but they allow more freedom.

To get into the guts of your computer and really to control it we will learn how to use the command line. The device and/or software that connects you to the command line can sometimes be called a “*terminal*”. The software that provides the command line interface itself on the host computer is called the “*shell*” because it wraps around the operating system.

### How to Read and Write Commands

When reading examples and help documents about the command line, some conventions will be used.

A command - as it should be typed on the command line - always begins with its name. A command “`example`” would be written:

```sh
example
```

If that command takes “*arguments*” after it, those arguments are separated by spaces.

```sh
example argument
```

Means the literal text “`example`”, followed by a space, followed by an argument. Here I’ve called that argument “*argument*” just to introduce the idea, but in practice people will try to use descriptive names to indicate the use or meaning of the argument.

You would not write “`example argument`” based on this description. Instead, “`argument`” is a name for text you should replace. Why? Because generally commands follow this pattern:

```sh
<command name> <argument 1> <argument 2> ... <argument N>
```

The command receives the arguments as a list according to the order you specified them. So when you’re talking about the command line input “`example argument`” you know “`argument`” is shorthand for whatever came after the command name.

“`ls`” is a command that’s used for viewing files in a directory. By itself, it looks at the directory you are currently working in. But it can be given *arguments* to change where it looks and how it displays what it finds.

You might see the use of `ls` described like this:

```sh
ls [argument ...]
```

In the above statement, “`ls`” is the literal text you’d enter, followed by a space.

What about the square brackets “`[]`”, then? Square brackets indicate an argument that is not required but can be provided for alternative or extra behavior.

The “`...`” indicates that you can give as many arguments as you like. Inside the square brackets “`[]`” their meanings combine: “`[argument ...]`” means “*zero or more arguments*”.

In this case, you can give `ls` *paths* - the locations of directories or files. If the path is a directory, `ls` will list the files inside it. If you provide more than one path, `ls` will list each in turn. Some paths you might try are “`.`”, “`/`”, “`~`”, “`/bin`” and “`/home`”

<task>

((Question interpreting a command synopsis))

### How to Read This Guide

*Italics* indicate key terms and are used for emphasis.

**Bold** is used to identify acronyms, initialisms, etc.

`Code quotes` represent a command, literal characters or text strings, or other things as they appear or are used on the computer.

```sh
Code quote blocks like this indicate a prompt you should type in, or something you should expect to see on the command line.
```

When new definitions are introduced, “quotes *with italics*” will be used.

Usually we’ll be discussing text as it appears on the command line. As such, the above conventions describing commands and their arguments will generally be observed.

Angle brackets might be used where whitespace is not available: “`/home/<username>`” means the string “`/home/`” followed immediately by a user name, with no space in between.

In some places where there might be ambiguities or command line syntax otherwise doesn’t apply, angle brackets “`<>`” may also be used to indicate metatextual substitution. An example of such as used previously:

```sh
<command name> <argument 1> <argument 2> ... <argument N>
```

- “`<command name>`” indicates a location where the text of a command would be
- “`<argument 1`”, “`<argument 2>`” indicate the position of arguments
- “`...`” indicates logical/mathematical repetition

# 1 `man` and System Documentation

## `man` Pages

“*`man` pages*" is short for “**man**ual” pages. These are text documents with lots of information on things installed on your system. “`man`” is a command for reading the `man` pages. Remember the command we did for listing our files, `ls`? Let's find that `man` page.

<task>

Type:

```sh
man ls
```

To exit `man`, just type `q`.

<question>

Open the `man` page for `cp`. What option would provide verbose output? It’s worth noting that many commands provide this option, not just `cp`.

</question>

`man` pages are an important resource because they are specific to the software actually installed on the system you’re currently using. Some commands have different behavior depending on their version.

### `man` Page Key Points: SYNOPSIS and EXAMPLES

For many commands, there’s an overwhelming amount of information  in the `man` pages.

The pages are divided up into sections. Most every `man` page includes two particularly useful sections: a synopsis showing how the command is written in the format discussed earlier, and a series of examples showing exact instances of the command in particular uses.

When in a `man` page, you can type a slash “`/`” to search for text. The headers are in all capitals, so after opening up a particular page, to search for the synopsis you’d type:

```sh
/SYNOPSIS
```

and then hit enter. `man` will highlight all instances of the text “`SYNOPSIS`”. Typing “`n`” will bring you to the “**n**ext” search result, and “`b`” will take you “**b**ack”. Remember, “`q`” to “**q**uit”.

<task>

Try searching for the “`EXAMPLES`” section in `man ls`.

```sh
man ls
/EXAMPLES
```

## `apropos`

“`apropos`” searches all `man` pages for some given text (meaning “*to the purpose; fitly, opportunely*”, from “***aprop**riate*”).

It’s useful when you aren’t sure what commands are relevant to the term you’re looking for, or can’t remember the proper spelling.

`apropos` is often a wrapper for `man -k`. If a system lacks `apropos`, it may still have `man -k`.

<task>

Use:

```sh
apropos rename
```

Check the `man` pages to figure out which command is used to “rename” a file. You may need to search for examples (“`/EXAMPLES`” within `man`).

# 2 The Filesystem and Navigation

## Unix Filesystems

### Hierarchy

Unix folders and files are arranged in a tree structure, where the root node is the beginning of a path to any file in the entire file system. The “*root node*” (or “*root directory*”) of the filesystem is written with the slash character “`/`”. The leaves of the tree are the individual files. This means that if you want to search the entire file system, you need to start at `/`.

```mermaid
flowchart TD
    A["/"] --> B(/bin)
    A --> C(/home)
    C --> C1(/home/user1)
    C --> C2(/home/user2)
    C --> CElipsis(...)
    C --> CHomeDir("~ [aka you!]")
    A --> D(/usr)
    D --> D1(/usr/bin)
    D --> DElipsis(...)
    A --> E(...)
```

### Exploring the Filesystem With `ls`

Due to its tree structure, the locations of files stored in a filesystem are called paths. A “*path*” can refer to both a file or a directory.

When logging in, your shell session starts in a directory designated specifically to your account on that system. This directory that belongs just to you is called your “*home directory*”.

<task>

As before, you can look around the filesystem by typing:

```sh
ls
```

and hitting enter. You should see something like this:

```sh
[username]@[hostname]$ ls
[example output]
```

These are the contents of your home directory. `ls` shows where the shell session is currently located within the filesystem, also called the “*current working directory*”.

`ls` is short for “***l**i**s**t*” (files) and can display other parts of the filesystem as well.

<task>

Try:

```sh
ls /
```

In this case, “`ls`” is the command you’re invoking, and “`/`” is a path. The path is an argument that’s provided to the command when the shell invokes it. “`ls /`” shows the contents of the root directory “`/`”.

`ls` doesn’t change anything, so you are free to look around the filesystem without worry. There will be some paths to which you don’t have permission to see, but `ls` can’t cause anything bad to happen.

### Naming Conventions

- `/`, as mentioned earlier, might be called just “root” or more specifically the “*root node*” or “*root directory*”.
- `/home` contains the “***home***” directories for all users, other than root. (On Mac OS, desktop users’ homes are in `/Users` instead.)
- `/usr` contains common data for resources provided to all (particularly unprivileged) “***user**s*”, such as libraries and the files that `man` use to deliver documentation. Many commands are stored here as well.
- `/usr/bin` is where the “***bin**ary*” executables in `/usr` are stored specifically.
- `/bin` also contains binary executables, but if you `ls /bin`, you’ll see there are many more in `/usr/bin` than `/bin`. Why? In different Unix distributions, user-land binaries may be stored in various places. But by convention, `/bin` contains commands that are always loaded, even in low-resource environments such as single-user (“safe”) mode.

There are a number of other top-level directories related to system operation that are outside the scope of this first lesson. `/etc` stores shared data like configuration files; `/dev` and `/mnt` are related to how the operating system manages hardware. You won’t need to interact with such areas today. For now remember that they’re system critical and not to be changed casually.

### Navigation: Long and Complicated Paths

Typing paths can be cumbersome. Most shells provide shortcuts to help.

A “`.`” (“*dot*”) is short for your “*current working directory*”. We’ll introduce how to move around the filesystem shortly. For now your current working directory will be the same as your home directory like we talked about earlier; that’s where you start when logging in. If the current working directory is “`/foo/bar`” then “`./baz`” will become “`/foo/bar/baz`” when the shell interprets it.

“`..`” (“*dot-dot*”) then is the parent directory of the current working directory. If the current working directory is “`/foo/bar`” then “`./baz`” will become “`/foo/baz`” when the shell interprets it. “`/..`” is one exception - `/` is the root of all nodes, including itself, so “`/..`” is interpreted as just “`/`”.

`.` and `..` only have these meanings when they are used as directory names by themselves:

- “`/..foo`” means *“the file or directory called* ‘`..foo`’ *in our current location”*.
- “`../foo`” means *“the file or directory called* ‘`foo`’ *in the parent directory of our current location.*”

Another shortcut is “`~`” (“tilde”). Used by itself, `~` is interpreted as the path to your home directory (admittedly not that useful until you move out of that home directory).

### Tab Completion

The shell also has an auto-completion feature. Modern auto-correct algorithms share common ancestors with shell “*tab completion*”.

((Discuss typo correction functions of bash?))

You can hit tab to complete a path on the command line. If the path you’ve typed is ambiguous and there’s more than one possible completion, the shell will prompt you with a list of possibilities. If there are a lot of possibilities the shell may warn you that it’s about to print a big list. You can add to your command input to narrow the available choices.

<task>

((Need a file structure that’s obnoxious to type to demonstrate tab completion))

## Technical Points

Unix is a powerful tool and as a result it has some technical details that may be unexpected or counterintuitive. The following points are dense but we hope they help you understand some subsequent exercises.

### Absolute vs. Relative Paths

If you looked at `ls /`, `ls /bin`, etc. earlier, these paths specified the root directory “`/`” or paths starting at `/`.

When you write `ls foo`, however, “`foo`” specifies a directory (or file) in your current working directory.

We call paths that start at the root directory `/` “*absolute*” paths. Paths that do not begin with the root directory are called “*relative*” paths. They’re mutually exclusive.

The shell and OS interpret absolute paths differently than relative paths, so it’s important to be able to distinguish them.

### Expansions

You can use “`~`” at the beginning of a path to name a location relative to your home directory. Is such a path relative or absolute?

In practice, it’s an absolute path, even though it doesn’t *literally* begin with “`/`”.

Technically a string beginning with “`~`” isn’t a path at all. Before being interpreted as a path, the shell replaces the “`~`” with the absolute path to the relevant home directory, at which point the whole string becomes an absolute path.

As an aside, this process is called “*tilde expansion*” and it’s one of many input processing steps that the shell performs behind the scenes. `.` and `..` are interpreted as a part of “*filename expansion*”. We’ll introduce a few other expansions later on.

<question>

Consider the path “`../foo`”. Is this path relative or absolute?

What about “`foo/..`”? Is this path relative or absolute?

Explain your answers.

</question>

### Case Sensitivity

“*Case sensitivity*” means that lower case characters are considered different than their upper case equivalents. If you name a file “`foo.txt`” it would not be the same as ones named “`Foo.txt`” or “`foo.TXT`”. If a path is capitalized incorrectly, it will not work even if what you’re looking for is there with different capitalization.

### Whitespace

Whitespace characters like spaces are allowed in filenames. They have double meaning in shell commands though, because they are used to separate the command and its arguments.

When a filename or other parts of a path have literal spaces in them, you will need to precede each space character with a backslash “`\`”, also known as the “*escape character*”. `\` tells the shell to interpret the following character as a literal that’s part of the current input parameter rather than reading it as a delimiter between parameters. The alternative is to put the entire parameter in quotes, which also has the effect of telling the shell to read it all as a single parameter.

If you have a file with spaces in its name, then use tab completion to refer to it, you’ll see that the shell inserts escapes before the spaces automatically.

((Can/should this be demonstrated? Should we have them touch “name with spaces” or make a preexisting file?))

## Commands

What is a shell command? Commands are executable programs that you can call from your command line terminal. A common place to find shell commands is the `/usr/bin` folder, but remember that some critical ones will be in `/bin` instead.

There are quite a lot of commands, even on simple systems. The list would be impractically long but if you wanted to you could get a sense of all the commands available on your system with `apropos -s1 .` (or `man -k -s1 .`).

Let's narrow it down to a few that you really need to get around the filesystem.

### `pwd`

`pwd` stands for "***p**rint **w**orking **d**irectory*" - it will tell you where you are within the filesystem, your current working directory.

<task>

Now type:

```sh
pwd
```

You should see something similar to `/home/<foo>` where “`foo`” is your username. To learn more type `man pwd`. (Remember, type `q` to exit when you're done with `man`.)

((Substitute actual username))

### `cd`

“`cd`” stands for “***c**hange **d**irectory*”, meaning to navigate to a different folder. If you ever are lost in the filesystem, `cd` by itself will take you back to your home directory.

<task>

Type each of the following, one at a time, hitting enter after each. If you use `ls` after each, you’ll see that your working directory is changing from your home directory:

```sh
cd /
cd /root
cd
cd ../
```

- The first command sends you to the root of your entire file system.
- The second command sends you to the root user's home directory, but notice that you don't have permissions to `cd` to that directory.
- The third command sends you back to your home directory because no path was specified with the command.
- The fourth command sends you backwards (up) a level (remember the `..` above).

((To add: validate understanding of ., .. and /; verify that students can differentiate))

### `ls` and File Access Control

As mentioned before, “`ls`” “***l**i**s**ts*” files and directories.

We’ve already seen a little of what `ls` can do. But as we mentioned earlier, there are arguments and options you can give a command to change how it behaves.

<task>

First make sure you’ve returned to your home directory:

```sh
cd
```

Try:

```sh
ls -la
```

That's a lot of info! What you see are all the files and directories in the directory (folder) where you are currently working, including files that were hidden before! There’s also a lot more information, so rather than a list of filenames, we get a whole table with one file per row and columns with additional information about each.

<task>

Type:

```sh
man ls
```

and hit enter.

When we wrote `ls -la`, “`-la`” was a collection of *options*, sometimes also called “flags”

Recall: options are prefixed by a hyphen “`-`” and are used to instruct a command to provide extra or alternative behavior. Options are specified by a single letter and are usually case sensitive. Options like this can be combined without spaces, as with the “`-la`” we used.

#### Globbing With `ls`

If there are a lot of files in a directory, it can be useful to restrict what `ls` looks at to a subset of those files. The shell allows you to do that with paths that describe a pattern. This is called “*globbing*”. For example, if you are only interested in files with the extension `.jpg`, you can use:

```sh
ls *.jpg
```

The “`*`” “star” is a special character called a “*wildcard*”. Wildcards represent a part of the pattern that could vary. `*` specifically means that any substring could occur in that position of the *glob pattern*.

<question>

Use `ls -la` on ((choose a path)) and look at the files inside. Which file is both hidden and larger than 1KB in size?

((Need files to choose among))

((To add: use ls to find a file meeting several qualities, eg find a hidden file larger than 1KB))

</question>

### `mv`

`mv` is used to “**m**o**v**e” a file from one location to another, or to rename a file. Type `man mv` to learn more. Maybe it’s familiar?

You can use `mv` to move the filename and not just the directory it’s in, so there is no separate command to “rename” a file - renaming is the same as `mv`ing it from one name to another in the same directory.

### `cp`

`cp` is used to “***c**o**p**y*” a file to a new location.

### `mkdir`

`mkdir` is short for “***m**a**k**e **dir**ectory*” and does just what you’d think.

### `chmod`

`chmod` comes from “***ch**ange **mod**e*” and alters the *permissions* of files and directories. “*Permissions*”, mentioned earlier with regard to `ls -l`, are the settings on each file which determine who can use that file and how.

If you look at `man chmod` you’ll see that `chmod` accepts several different types of input, and has a lot more features than just the basic nine permissions. The essential points are:

- `chmod` takes a mode and a file: `chmod mode file`
- “`file`” is a path to the file you’d like to change (directories are files too)
- “`mode`” can be written a number of ways; we’ll use “*symbolic mode*” here but you’ll likely see “*absolute mode*” (a numeric representation) in older examples

*Symbolic* permission modes have a lot of shortcuts associated with them but we’ll focus on the basics here.

- The mode should begin with any combination of “`u`” for user, “`g`” for group and “`o`” for other.
- Then follows an operator (just one): equals “`=`” assigns precisely the following permissions to the user/group/other category, plus “`+`” adds permissions, and minus “`-`” takes them away.
- Finally, specify a combination of “`r`” for read, “`w`” for write, and “`x`” for execute.

((Still need chmod exercise - read and/or write, not execute))

### Background: File Types

Not all files appear as they really are. Just because you see a file named “`foo.png`” does not mean that there is PNG image data inside. It could be a text file hiding a secret message, or contain harmful executable code, or have been named by mistake.

File extensions are a convention for keeping things organized - not an enforced rule or a promise about what the file actually is. Whoever creates the file chooses its name and extension, however they like. So, how can you get more information on what a file actually contains? One way is with the `file` command!

### `file`

<short>

To find out what a file really is regardless of its extension, you could examine the byte data inside, but `file` can often do this for us automatically.

((Recreate this file structure possibly with different names))

<task>

Type:

```sh
file dog.jpg
```

You'll see something like:

```sh
[username]@[hostname]$ file dog.jpg
dog.jpg: ASCII text
```

((Substitute username/host))

Now type:

```sh
file cat.jpg
```

You'll see something like:

```sh
[username]@[hostname]$ file cat.jpg
cat.jpg: JPEG image data, Exif standard: TIFF image data, ... etc.
```

`file` tells you about the format of a file, and can sometimes even identify the data encodings used within that format.

### `find`

“`find`” does just what it sounds like - helps you “***find***” files on the filesystem. `find` takes different qualities that define what you’re looking for, and does the repetitive work of searching each directory in the tree work for you.

An example as discussed earlier:

```sh
find . *foo*
```

- First the “`.`” parameter is a path that tells `find` where to start the search; in this case it's the current working directory. (Remember the dot is shorthand for the directory where you are. We could also give a relative path like “`bar`” or an absolute path from the root “`/`”. Wherever you’d like to search from.)
- Second, we provide an expression for a filename. Here we’ve provided a glob pattern, “`*foo*`”. The `*`s on either side mean that we want everything with `foo` in the name, regardless of what is around it. The `*` can be any string, including an empty string, so “`foo`”, “`myfoo`”, “`foobar`” and “`event food vendors.txt`” would all be valid matches.

Maybe you noticed on the `man` page - `find` has lots of options. Many of them are related to how the search is performed and reported.

`find` additionally takes special kinds of arguments that it calls “*expressions*”. These expressions are specific to `find`, but they might look like command options at first glance.

We’ll demonstrate the expressions you’ll need for these exercises. But if you’d like more information on everything possible, it might be helpful to look at `man find` and begin by searching for the “`EXAMPLES`” section near the bottom of the page, or checking the definition of *expressions* (which are collections of “*primaries*” and “*operands*”).

((Add examples of expression primaries like size and iname))

TASK: Hidden throughout your home directory are six image files with the text “`eduRange`” in their names. Use your skills to find all six. Create a new file in your home directory and put the location and type of each image in that file. Remember there are many types of image file formats: PNG, JPEG, and GIF to name some common ones.

((Replace find exercise items))

Incidentally, some file extensions can refer to the same file type. For instance, JPEG files may appear with a `.jpg` suffix as well as `.jpeg`. At one time, some operating systems had limits on the length of file extensions, but today most systems recognize both long and short file extensions.

((Original question 6: What are the filenames (with extensions) of the six image files hidden in your home directory that contain edurange in the name? Please enter the filesnames as a comma separated list, e.g. ("file1.jpg, file2.png, file3.gif").))

((To add: use find to locate a file concealed somewhere outside the user’s home directory))

((To add: use find to find a file using the iname option))

- ((How to obscure the file so that searching by iname is non-trivial?))

# 3 File manipulation

So far we’ve looked at commands that browse and alter the filesystem, where data is saved. Next we’ll introduce some command line programs for reading and writing the data inside files, as well as some shell features that give us greater power over storing and manipulating that data.

## Commands

First we’ll take a look at some of the essential commands. Another term for CLI commands is “*utilities*” - you may have seen it used already in the `man` pages.

### `cat`

Let's learn a new command, `cat`. `cat` prints out the text from a file.

((Should we introduce ^C here or earlier in case students get caught in an interactive invocation of cat?))

<task>

Type:

```sh
cat dog.jpg
```

You should see something like:

```sh
meow I am a doggo
```

`cat` is short for “con**cat**enate”, which means “to connect, join or arrange”. If given more than one file argument, `cat` will print out each one in the order they’re specified, joining them (on the printed output, at least).

<question>

TASK: In your home directory there is a folder called `stuff`. Open that up and find out what file types are in there. One is a text file (ASCII). `cat` that to print and read it; find the secret code inside.

((Original question 4: What is the secret code in the text file in the stuff directory? (If you try and read a non-ASCII text file, something WILL break!!)))

### `touch`

“`touch`” is a command that "*touches*" a file. If the file exists `touch` updates its modified date. If the file does not exist, then an empty file will be created at that location.

Why is this useful? There are many other ways to create new files, particularly when saving new data from other programs. But `touch` may be convenient when you only need an empty file.

Then, why does it change the modification date? This is because `touch` is actually more often used as a scripting tool, when processing and organizing files for larger tasks. You may not need to `touch` files manually very often, but chances are you’ll come across its use in a script.

### `echo`

`echo` is a simple and versatile command. It can evaluate an expression and write it to the terminal standard output (STDOUT, which we'll explain further below). You can use this in many different ways. A simple example is where the expression is a string literal.

If you type:

```sh
[username]@[host]$ echo "This is echoed"
This is echoed
```

You will see that it was repeated back to you.

<task>

Now type:

```sh
echo ~
```

The shell performs substitutions and expansions for you, so what you get back is your home path, thanks to *tilde expansion*. `echo` is convenient for printing the results of stuff you can do with shell language substitutions.

### `md5sum`

“`md5sum`” is way to determine whether a file has been modified. 

This is the “*integrity*” property.

((What is the integrity property? Determining if a file has been modified? Modified how? Reference intelligence/security triangle))

Since it is only a function of the file contents, it can also be used to check whether two files have the same contents. 

`md5sum` is called a “*cryptographic hash function*”. A “*hash function*” maps a large, possibly infinite set of values (in this case, all possible file contents) to a smaller set of values of a fixed size (here, 128 bits). A *cryptographic* hash function does so in such a way that it is hard to construct an input that maps to a given output - thus it is not easy to infer the content of the file just by its MD5 hash.

((To add: manually compare a file’s hash against a known hash))

((To add: make a file, check its hash, copy the file, make a specific edit, and check the resulting hash - or multiple choice? Which of several files matches the given hash?))

## Pager Utilities

“*Pagers*” are a group of command line utilities that allows users to view text one page at a time. This is particularly useful when dealing with output that is too large to fit on a single screen, as it prevents the information from scrolling past too quickly to read.

### `less`

The command “`less`” is used to open larger files, page by page. It allows you more tools to read a file in an organized fashion than you might have just by scrolling through your terminal output.

### `more`

Counterintuitively, `more` actually has fewer features than `less`. `less` is a newer and more flexible pager. `more` doesn’t have search features, and can’t read a file that’s being written to at the same time. But you may see `more` because it’s included in a many system installations for compatibility.

### `tail`

The “`tail`” command is used to display the last part of a file. By default, it shows the last ten lines, but you can customize its behavior using various options.

## Text Editors

There are many ways to create and modify text files on the command line. When you need all the features of an interactive text editor, there are a number of choices.

We use the minimal editor “`nano`” for most examples in eduRange unless otherwise stated. In these exercises, `nano` is all you’ll need, but we’ll mention a few common alternatives by name so you know them when you see them.

### `nano`

Like the name implies, “`nano`” is a small text editor. Called with no arguments, it opens an editor session for an unnamed file; when you go to save, it will allow you to specify a path to write out to. Called with an argument, `nano` attempts to open and read the file at the path provided. If no file exists, a new one will be created when saving.

As with `man` or `less`, once `nano` starts, it is controlled differently than the shell. If you type, your text will be entered into the file to be written. Text is inserted at the blinking cursor, which can be moved around with arrow keys. At the bottom of the screen is a summary of command keystrokes. (Remember, “`^`” is shorthand for the Control key modifier.)

The most important are:

- `^O` to “*write **o**ut*” (when you type you’re writing to a temporary buffer; it doesn’t save to the actual file until you write out)
- `^X` to “*e**x**it*”
- `^G` to “***g**et help*” if you’re curious about the others

The keystrokes are case-insensitive.

### `pico`

Kind of like `less` is to `more`, `nano` is to `pico`. `pico` was developed at the University of Washington and `nano` is a clone by the GNU Project that was produced to succeed it.

Unlike `less` and `more`, the controls and capabilities of `pico` are near identical to `nano` above.

### `vim` and `vi`

You’ll probably come across references to `vim` or its predecessor `vi`. These have powerful tools related to searching and batch editing files, but we won’t have use for those features in this exercise.

### `emacs`

You might also hear mention of `emacs`, another editor associated with the GNU Project. `emacs` has many features and reaches clear outside the realm of a simple text editor. If you program in other languages on the command line, you may come back to `emacs` as part of your development environment.

# 4 Redirection, pipes, filters and composition 

## Input/Output Redirection

Redirection operators - written with angle brackets like “`>`” and “`<`” - are used to write the output of a command to a file or a file to the input of a command. They have many uses.

((Introduce STDIN/STDOUT))

### Output Redirection With `>` and `>>`

The “`>`” “*redirects output*” to a file. `<command> > <path>` will write a file to “`path`” with what is output by the “`command`” on the left hand side. If the file already exists, `>` will replace the file with what you sent it, in effect deleting the previous content. In contrast if you use `>>`, it will append what you sent to the end of the file, leaving the existing data intact.

<task>

Let's give it a try. Type:

```sh
echo "This is cool" > newfile
cat newfile
```

Now type:

```sh
echo "This is cool too" > newfile
cat newfile
```

You can see that `>` will replace any text with what you send it, while `>>` will append to a file.

Type:

```sh
echo "This is another thing" >> secondfile
echo "Hello World" >> secondfile
cat secondfile
```

Now let's combine the two files.

Type:

```sh
cat newfile >> secondfile
cat secondfile
```

You can see the contents of `newfile` appended to the end of `secondfile` whereas if you `cat newfile` it will still only have what we wrote to it earlier.

### Input Redirection With `<`

The “`<`” operator “*redirects input*” into a command from a file - the opposite of `>`. The command still comes first, followed by the operator and then the file (input) path. A command that reads keyboard input will then receive the contents of the input file rather than interacting with your terminal session.

Remember, `man bash` (or your particular shell) has the documentation on shell language features like redirection.

### Input and Output Redirection With Pipes `|`

`<` and `>` and their relatives help get data to and from the command line to the filesystem. The “*pipe*” operator, written as “`|`”, takes the output of one command and provides it as the input to another command. This allows you to combine the functionality of two commands in a single statement, without needing to save the intermediate data to file.

((Refer to relevant section of `man bash` because redirections are not a command nor sys call per se))

<task>

TASK: There is a directory in your home called `textfiles`. Inside are three files; append them all to a new file called `alltogether.txt` in your home directory.

## Filters

“*Filters*” are a category of commands that take input (generally text), apply some operation to the input and then print the result back out to standard output. Some examples of operations could be sorting, searching or counting.


### `sort`

The “`sort`” command is a tool that is used to **sort** lines of text. It’s handy for sorting lists that are out of order. It can sort specific columns or entire lines alphabetically, numerically, or even in reverse order.

`sort` by default will sort the list in alphabetical order according to the first letter of each line. Lowercase characters are listed before uppercase letters.

- The option `-r` sorts the list in reverse order.
- The option `-n` will sort the list numerically.
- You can sort a specific column using the option `-k` and a numeric parameter.

One use for the `sort` command is to the output of a shell command, such as `ls`, through the use of a pipe.

<task>

Task: Using `ls`, `sort`, and a pipe, organize the files in your home directory in reverse alphabetical order.

It should look like `<source> | <filter>` where:

- “`source`” is the `ls` output you want to `sort` and
- “`filter`” is the `sort` command and relevant options.

((To add: sort a text file or piped input eg sort a table of IP addresses by a time column))

- ((Make static file))

### `uniq`

The `uniq` command is used to reduce the number of repeated lines that are printed while viewing a file, and, as a result, it is very often used with `sort` (using a pipe). It only prints the first instance of a line, and does not print repetitions of that line that follow after that instance. Though it’s called “***uniq**ue*”, `uniq` doesn’t guarantee to remove all repetitions - just those that follow one another. 

Run on the input:

```sh
A
A
B
A
A
```

`uniq` alone would produce:

```sh
A
B
A
```

`uniq` only compares against the most recent line it has seen. For that reason, you’ll usually find it used in conjunction with `sort`. The syntax of the `uniq` command, used with `sort`, would look like this: `sort [file ...] | uniq`. This would give you actual *unique* lines.

<task>

((To add: use uniq to remove redundant entries from an especially verbose command, or a prepared data file)) - Winston

((To add: use the count option to create a histogram; use sort again to move most frequent lines to top? Combine files using sort or cat with multiple paths?))

((Tasks:))

How many unique combinations of source and destination IP addresses are there in the file ((make static file))?

### `grep`

The “`grep`” command is very similar to `find`, however, instead of searching for files, `grep` searches for lines within files that contain the string pattern you specify. `grep` stands for “**g**lobal / **r**egular **e**xpression search / and **p**rint” - originally it was a series of commands in an editor, but was so useful someone turned it into a utility of its own. The general syntax of the command is:

`grep [pattern] [file ...]`

Some options for `grep` include:

- Case insensitivity (“`-i`”)
- Only print the filename that contains the pattern (“`-l`”)
- Print out line numbers along with the matching criteria (“`-n`”)
- Print lines that do not match the criteria (“`-v`”).

((Explain regular expressions))

#### Regular Expressions

“*Regular expressions*” are another style of text patterns. They have similar uses to globs, but are much more complicated. We’ll only present a few of their uses here.

First, note that some symbols and ideas are shared between regular expressions (“*regexes*”) and glob-style patterns. The “`*`” is not a wildcard in a regex, but it does something similar; when “`*`” follows a sub-pattern in a regex, the resulting pattern matches zero or more occurrences of the sub-pattern.

Regexes allow you to specify the number of matches separately from the expression that is matched, whereas glob wildcards do both in a single symbol. Globs are shorter, but regexes are more flexible.

((That should be more than enough disambiguation - what regex syntax do students need at a minimum?))

((To add: use grep to find instances of a pattern in long output)) - Paul S

((To add: use grep to count the instances of redundant entries from the input used in the exercise for uniq)) - Paul S

((To add: use grep and redirection to compare md5sum hashes without hand-checking)) - Julia, Paul S? Richard?

((To add: use grep and md5sum to determine which among several files matches a given hash - is there a way to do this as a single pipeline, or are we looking for a solution that students iterate by hand?))

- How might we test these student solutions? Ask specifically for a command formulation, or distinctive grep output?

# 5 Scripts: How Commands Work

## More Commands

### `fortune`

`fortune` gives you, well, a **fortune**! Go ahead give it a whirl!

```sh
fortune
```

### `cowsay`

`cowsay` may not be the most useful command, but it is fun! See for yourself:

```sh
cowsay "this is fun”
```

`cowsay` is not just a (silly) command, but also an instance of a filter utility: it transforms input data and then prints it to the standard output.

### Piping

Can you see where we're going with this? 

When you give input to a command, that data passes through the standard input. In Unix everything is a file - so the command can read the input from STDIN just like it would read any other file. Similarly, when you see something printed out back to you, the command is communicating to your shell on the standard output.

</short>

A pipe, written `|`, takes the STDOUT from the command to its left, and sends that to the STDIN of the command to its right. This connects one command to another without redirecting to files.

Back to `fortune`. That quotation we get back is on `fortune`'s STDOUT. And `cowsay` needs us to type something for the `cowsay`er to say, which comes to it on its STDIN. We can put them together with:

```sh
fortune | cowsay
```

You might not use `fortune` or `cowsay` much in your security work, but pipes and filters will be unavoidable.

<short>

## Scripts

What if you wanted to use `fortune | cowsay` again? Imagine it’s not just something goofy, but a pretty specific sequence of commands you use for an important workflow. You might not want to type that all the time; it could take too much time, or the commands might be sensitive enough that you can’t afford to risk  a typo.

Perhaps you’ve already noticed - on most terminals a shell allows you to repeat commands you’ve typed before by pressing the up key. You can repeatedly press up to see even earlier commands, and press down to go back (until you run out of history.) This is your command history. In the context of the bash shell, it’s often called the “*bash history*”, because bash stores it in a hidden file called “`.bash_history`”. Other shells might call it something else and store it differently, but most have a similar feature.

Sometimes browsing back in your history just isn’t good enough. As it turns out, the shell is not just a way of manually interacting with the operating system. It’s designed to also be a programming environment - meaning you can build your own programs with the same utilities you use on the command line. Generally we call these programs “*shell scripts*”, and they are a convenient way to make custom commands without needing other tools like compilers or interpreters.

### Writing a Command

Let’s assume we want to always receive our `fortune`s from the `cowsay`er. `fortune`s are our data source, and `cowsay` is a filter process important to our oracular intelligence workflow. Our workers must never use a `fortune` without checking through `cowsay`, so why not replace your general version of `fortune` with one that always does `fortune | cowsay`?

First, put `fortune | cowsay` into a new file named “`fortune`”. This is just for your own use for now, so be sure to create this file in your home directory.

### It’s History

You have many tools capable of creating files now. One way to capture a command is to find it on your command line history, then `echo` the text to a file with redirection. Your input should look like: `echo “fortune | cowsay” > ~/fortune`

That’s not much more convenient though, is it? Navigating with your arrow keys is helpful when all you need is to find something in your history, but not much of a time-saver if you need to edit that command before you run it again.

Turns out, somebody already thought of that. You can type “`!!`” in the shell and it will be substituted with the last command in your history. Try:

```sh
fortune | cowsay
echo "!!"
```

Not only does `echo` see the text of your `fortune | cowsay` command - if you use up to check your history, you’ll see that your history now contains the `echo` command as it appeared after the line from your history was substituted.

The “`!!`” is called a “*history expansion*”, and they provide lots of ways to retrieve your history in shorthand. For starters: `!!-1` is equivalent to `!!`. `!!-2` then refers to the second-to-last line in your history, `!!-3` refers to the third and so on. “`!!`” might also be read “*bang-bang*”. Have fun with that. We try to find playfulness where we can.

Like other advanced shell features, some history expansion operators differ depending on which shell you use. Since we’re using `bash` here, you can search `man bash` for “`history expansion`” to get the details specific to this environment.

### Running Your Script

So you’ve got a file with a command you want to run. If you `bash fortune` then `bash` does read the file and run the commands within. You could also `bash < fortune`, which opens a shell and sends the commands on STDIN, but that’s not exactly what we’re looking for either.

If you just write `fortune`, you get the `fortune` installed on the main system. The shell doesn’t know that you’re talking about the “fortune” file you made. Is this because the `fortune` command is special? Change the name of your file to “foo” and then run `foo`. (Recall that in Unix, renaming a file is the same as `mv`ing it.)

Still no good. And even worse, there’s a new error now! Better change it back. What would the `cowsay`er think?

### How the Shell Finds Commands

Sorry for the artificial suspense, but the real issue is that your shell is looking in the wrong place to begin with. `fortune` isn’t special - it’s just first in line. The shell finds where the command “`fortune`” is first, so it doesn’t bother looking further for the script file named “`fortune`” in your working directory. There was no “`foo`” command, so when you changed the script to that name it did attempt to run but did not succeed.

When you write “`fortune`” on the command line - whether you mean the original command or your script you’re asking for - the shell is interpreting that as a path. Think back to the earlier definitions.

“`fortune`” is a relative path - it doesn’t specify where the root `/` is, so the shell looks relative to your working directory.

Because it is the same textually as a command the shell can already find, that command takes precedence, and the shell stops checking before it searches for paths relative to your working directory.

We can remove the ambiguity by providing an absolute path. There are a few ways you could write this. Any of these would work:

```sh
./fortune
~/fortune
/home/[username]/fortune
```

Do you agree or disagree that these are all absolute paths? Why or why not?

OK, so `./fortune` or something similar works. Except it doesn’t, does it? We still get an error.

You’re not getting the original `fortune` anymore, however. That’s an obstacle out of the way at least. Keen eyes will note that the command is now failing with the same error as when we tried to call it `foo`.

### `#!`, or, a Very Special Interlude

Perhaps you remember `chmod` - and maybe have even worked ahead - possibly by checking the `man` pages - to overcome this “permission denied” error. But wait! There’s a boring technical detail we can’t teach you with cute examples!

Remember earlier when we observed that files can look or be named in misleading ways? Sometimes scripts are hard to identify too. You might be using notation specific to `bash` and not another type of shell. On some systems, the shell may even be able to execute files written in languages other than shell script.

To tell your shell explicitly that you want this script to be interpreted as shell language, include `#!` as the first line of your “`fortune`” file. Use your preferred means to edit the file now. ((Ask the student to use cat or more to confirm?))

In hacker lingo, “`#`” is pronounced “hash” - or sometimes “sharp”, though that’s fallen out of favor - and “`!`” is “bang”. “`#!`” is informally read as “*shebang*” as a result. `#!` has some more details related to it - you can provide a path after it to your preferred shell or interpreter, if you know where it’s stored.

For now just remember that if you don’t include `!#`, your scripts may work properly on some systems, but could be mistaken for different languages on others. Like specifying an absolute path, the “#!” leaves things unambiguous.

### Give Yourself Permission

So if you haven’t already, get in there and make your script executable. Don’t know what that means? `man chmod` - we believe in you! We trust you to verify your understanding, but do note that you can `chmod u+x fortune` to make it quick.

((Discuss absolute/numeric vs symbolic input modes?)) - Taylor?

((To add: testing the script))

Maybe you’re in suspense, or maybe you worked ahead. In either case, do `./fortune`. If things went according to plan, you received a revelation from the `cowsay`er. Only one hurdle remains - why can’t we just write `fortune`?

### `which`

Again, there’s a command for that. `which` tells us where the shell is reading to dispatch a particular command. Try `which fortune`. What you’ll see is an absolute path (from the root directory) to the command you’ll get when you type `fortune`. That’s all that remains between you and unlimited `cowsay`.

((Could compare commands that are in /bin vs /usr/bin here but it seems like a digression))

Did you notice that `chmod u+x fortune` worked without needing an absolute path? The shell found the one in your working directory without help. The shell (and `which`) look for things differently when they’re a command as opposed to a regular file. When “`fortune`” is in the position of a command at the front of the input, the shell uses separate rules to interpret it than when it occurs as a parameter (after a command).

### The Shell Follows the `PATH`

Who decides where the shell looks for commands, or `which`? Unsurprisingly, it’s you.

A lot of the behavior of your shell environment can be customized. In our case, to determine where to dispatch a command, the shell looks at “`PATH`”. “`PATH`” is what’s known as an environment variable. An easy way to see what’s in it is `echo $PATH`.

Why “`$PATH`” and not just “`PATH`”? The “`$`” tells the shell that what follows is a “*parameter expansion*”, similar to the history expansion earlier. Also like history expansion, parameter expansions can be used many ways. In this case when “`$`” is followed by a string as we’ve shown above, the expansion is replaced with the value of the variable named by the string.

So what’s this in “`PATH`”? Perhaps you can identify the pattern.

“`PATH`” isn’t a single “**path**”. “`PATH`” is a list of paths - specifically to directories - delimited by colons.

When attempting to resolve a command that looks like a relative path, the shell looks at the directories in PATH in turn and searches for matching filenames relative to each location. Every directory in `PATH` is checked, in order, before the shell tries your working directory.

“`./fortune`” works where “`fortune`” did not because “`/home/[username]/fortune`” can’t match any other path found while looking through `PATH`.

### Shell Variables

You can change a shell variable with the equals sign “`=`”. Formally this is called “*assignment*”.

`PATH=~/:$PATH` does three things:

- Expansions transform “`~/`” into the path to your home directory and “`$PATH`” into your current `PATH` value
- The shell appends the expansion results together with the “`:`” in between
- The shell then assigns the new results of the above operations into `PATH`, overwriting the original value

Try `fortune` again. What did you get? The shell now looks in your home directory first!

### Shell Variables and `export`

Ordinarily, shell variables will go back to pre-specified values  when a new shell starts, such as if you start a new `bash` command within your current `bash` session. Some other shell features not discussed here also start new shell sessions as part of their operation.

The “`export`” command allows you to make value changes available to other shells that your session creates. `export PATH=~/:$PATH` will add your home directory to `PATH` not just for you, but also for scripts you invoke or other programs that try to resolve command names through the shell. ((There has to be a better way to word that last clause))

You’ll often see it related to the environment because of their useful functions, but `export` works with any shell variable, not just environment variables. It can be used to pass values between scripts in any number of ways.

### Persistent Configuration

Once your shell session ends - by logout or system shutdown - shell variables are forgotten just like variables in most other programming environments.

The “default” behavior of your environment variables are determined largely by the operating system, the server that hosts the terminal/SSH session, and your shell. Much of the values aren’t default as much as they are specified by other parts of the system configuration.

“*RC files*”, short for “**r**un **c**ommand” files, conventionally refer to configuration files that are run at the start of some process, often services like servers and shells. It’s sometimes written without capitalization as “rc files”, and also as “`.rc` files” because RC files are almost always hidden files.

In `bash`, “`.bashrc`” is the RC file run at the beginning of a `bash` shell session. If you wanted the modified `PATH` above to be available any time you start `bash`, you could `echo “export PATH=~/:$PATH” >> ~/.bashrc”` to add a line containing the `export` to your RC file.

RC files are just scripts, so the order of lines is only important insofar as the order of execution of the individual commands. Different situations might call for certain types of organization. Here we’re starting with a fresh file, so there’s only one place for `export` to go.

In practice, you probably wouldn’t put your whole home directory on your `PATH` - then all your files would risk shadowing command names. Realistically you’d create a subdirectory like “`~/bin`” and keep your callable scripts there.

# *Orphaned items:

## Shell Globbing vs Regular Expressions

We briefly mentioned globbing earlier as a way to search or filter certain filenames. This is also known more generally as pattern matching; glob patterns are one of several pattern matching tools you'll have available on the command line. They can be used with many shell commands, e.g. `ls`, `cat`.

The `*` wildcard in the pattern can match any string. For example, if I wanted to find a file with the substring `spekter` in it, then I could use `*spekter*`. This means, "Match zero or more characters before, then match the literal string 'spekter', then match zero or more characters after." Or more casually, "Search for 'spekter' and I don't care if there is anything else before or after." This would match any of the following:

```sh
spekter
spekters
allspekters
```


On the other hand, regular expressions are used to search text. They can help you find something on your computer in a file and can be used in your programs to make handling textual data easier. Regular expressions (or "regex") are a big topic alone, big enough that entire books are written about them.

Globbing and regex are both used for pattern matching, but they are not the same, so don't mix them up. In particular, '*' in a regex has a completely different meaning from that in globbing and is not a wildcard. It's not always clear just from looking at a command whether a pattern is a glob or a regex. When in doubt, check the command's man page to see what it expects.

There are other wildcards besides from the `*` that do different things, such as to match a single character, and you can go further to mix the way wildcards work by matching specific selections of characters or even substrings.

## Final Mission

Here at CyberSec you have been well trained, recruit. Now let's put your training to test! This is a mission of the utmost importance. Complete this and you are assured a spot on our team.

TASK: Our intelligence indicates that somewhere in your computer is an image file that is vital to our organization. This image has a weird name - we know for certain that it contains the word `cowFJS` in it. The file is somewhere on this system, but it is _not_ in your home directory. Through our sources we also know that there is another crucial file in that folder. Copy _both_ the image and second file to a new folder in your home directory, called `final-mission`. Finally, create a new file called `cowsay.file` in the folder, `final-mission`, with the contents of the `cowsay` man file in it.

((Original question 7: What is the absolute path of the directory containing the file that has 'cowFJS' in its name? (Just the path to the directory, no filename)))