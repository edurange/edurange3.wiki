[Back to [Getting Started](https://github.com/edurange/edurange3/wiki/Individual-Scenarios:-Getting-Started)]

---

**New version to be forked into three shorter scenarios. Currently making some content edits based on reviews, and making continuity checks for references to materials that will be separate in the forked version.**

- @jwgranville 20240823 155700 GMT <br>
last edited 20240823 172200 GMT

---

Index:
- [Level 1: the new Getting Started](#level-1)
  - In the fashion of the original with minimal repetition of tasks
  - Intention is to present students with new information and verify acquisition
  - Introduces shell concepts, man and apropos, filesystem navigation, filename expansion, glob patterns, pwd, cd, ls, mv, cp, mkdir, chmod, sudo, file, find, cat, touch, echo, md5sum, less, more, tail, nano/pico, STDIO, redirection, sort, uniq, grep, regular expressions
- [Level 2: the new File Wrangler](#level-2)
  - Uses the same subject matter as Getting Started with questions/tasks at a higher level
  - Assumes students don't need definitions and background; guide content is limited to questions, tasks and necessary context
  - Intention is to have students apply and extend existing knowledge
  - Filesystem/environment should be similar/identical to level 1
- [Level 3: new scripting exercise](#level-3)
  - Integrates commands introduced above
  - Intention is to walk students through an integrative activity
  - Applies concepts: redirection, filter utilities, shell expansions
  - Teaches some new shell concepts: script execution, shell variables, environment manipulation, profile
  - Uses cat, echo, mv, chmod, mkdir, editors, redirection, expansions

---

# Level 1

<short>

# 1 Preface: eduRange and System Documentation

((Synopsis))

- Preface
	- Conventions used in this guide
	- Conventions used in Unix documentations
	- The man and apropos commands
- Navigating Unix Systems
	- Where things are stored
	- How to view the contents of directories
	- How to organize and rename files
- Manipulating Files on the Command Line
	- How to read and write files
	- How to identify different types of file data
- Redirection and Command Composition: the Shell as a Programming Environment

((Correct absolute/relative path discussion))

## Welcome to eduRange

### Your Briefing

Welcome to eduRange. Malicious influences are a reality in this world. In computing, we must learn to protect ourselves from the possibility of invasive and covert attacks. We must protect our data. We must understand the fundamentals of our systems in order to steward them into the future.

Before you can complete the other parts of your training you may need to strengthen your command line skills. That’s what we’ll work on here.

((Security is a narrow framing. Could be improved by speaking to the role of security in the context of workplaces/applications - why is it important to the rest of a company/organization? What exists outside the world of security nodes attacking one another?))

### How to Connect

Use the credentials and IP address provided on the scenario page to SSH into the exercise. SSH, short for “**S**ecure **Sh**ell Protocol”, is an important communication standard that is used in most of our scenarios, so you need some minimal knowledge on how to use it on your OS. Please be sure that you have a working SSH terminal client and are able to connect to the eduRange sessions SSH address before proceeding.

## Using the Terminal Commands in the Unix shell

When using your computer (Mac, Linux, Windows), you often need to interact with the operating system to access shared resources like disk storage or external hardware. A “*shell*” is a program that allows you to interact with the OS in text mode, also called a “***c**ommand **l**ine **i**nterface*” or CLI.

“***G**raphical **u**ser **i**nterfaces*” (GUI) are generally designed to simplify and expedite user interactions. However, they can sometimes restrict the user beyond that requirement. Text-based interfaces are more complex by comparison, but they allow more freedom.

To get into the guts of your computer and really to control it we will learn how to use the command line. The device and/or software that connects you to the command line can sometimes be called a “*terminal*”. The software that provides the command line interface itself on the host computer is called the “*shell*” because it wraps around the operating system.

</short>

### `bash` and Other Shells

In eduRange we use the “***B**ourne **A**gain **Sh**ell*”, “`bash`”. `bash` owes its name to one of the first shells, the “*Bourne **Sh**ell*” “`sh`”, originally by Bell Laboratories. `bash` was created by the GNU Project and Free Software Foundation as part of the open source movement.

There are other shells, though. Many common Unix-like operating systems come with more than one installed. When working outside of eduRange, remember that you may not always be presented with a `bash` shell by default.

Shells and many other programs on the command line have different and alternative versions. It helps to check documentation regularly, because there are too many details to remember practically.

((Should we direct them to echo $$ to check their shell? We don’t cover expansions like $$ at all, just variables))

<short>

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

```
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

```
<command name> <argument 1> <argument 2> ... <argument N>
```

- “`<command name>`” indicates a location where the text of a command would be
- “`<argument 1`”, “`<argument 2>`” indicate the position of arguments
- “`...`” indicates logical/mathematical repetition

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

</short>

There are even entirely different implementations of some programs - even shells, as mentioned earlier. When it comes to shell information remember to ask `man` about the right shell. In eduRange that will be `man bash`, but the default shell on your own systems might vary.

<short>

### `man` Page Key Points: SYNOPSIS and EXAMPLES

For many commands, there’s an overwhelming amount of information  in the `man` pages.

The pages are divided up into sections. Most every `man` page includes two particularly useful sections: a *synopsis* showing how the command is written in the format discussed earlier, and a series of *examples* showing exact instances of the command in particular uses.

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

</short>

### How to Read and Write Commands, Revisited

`man` pages describe some pretty complicated features, and the explanations of how they’re used are dense. There’s some shorthand you should know.

An argument prefixed with a hyphen “`-`” is called an “*option*”. Options are indicated by a single character, so they can be combined into one string after the “`-`”.

Options are used when commands have many alternate modes that can be combined. Imagine a `man` page with this command synopsis:

```sh
example [-abc]
```

The above text would suggest that the command “`example`” can receive any combination of the options “`-a`”, “`-b`” or “`-c`”.

Some commands may have extra rules about how options are specified or used - for now, just try to remember that options are a special type of argument. One key difference is that options can often come in any order, because they have specific names. Arguments without specified names can only be distinguished by their order.

A vertical bar “`|`” should be read like a logical “or” in a command synopsis. ((Simplest real example?))

```sh
example [-a | -b]
```

The above would indicate that `example` can take options “`-a`” or “`-b`” alone, but not both at the same time, in exception to the general convention that options can be combined arbitrarily.

Options can sometimes be followed by their own arguments.

```sh
example [-a] [-b optionarg] argument
```

The above means:

- `example` must be given an argument
- `example` can take an option “`-a`”
- `example` can also take an option “`-b`” but it must be followed by an argument (which would be referred to here as “`optionarg`” if this description had any more to tell about it)

<short>

## `apropos`

“`apropos`” searches all `man` pages for some given text (meaning “*to the purpose; fitly, opportunely*”, from “***aprop**riate*”).

It’s useful when you aren’t sure what commands are relevant to the term you’re looking for, or can’t remember the proper spelling.

`apropos` is often a wrapper for `man -k`. If a system lacks `apropos`, it may still have `man -k`.

</short>

`man` pages contain information about many topics, not just shell commands. `apropos` or `man -k` will return information on all `man` contents. To constrain `apropos` to just shell commands, use the option “`-s1`”. “`s`” is short for “**s**ection”. Pages on commands are contained in section one of `man`. You won’t need to refer to any other sections for this scenario.

<short>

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

</short>

Tab completion even works for other commands on many shells. Behavior varies according to the command and what arguments have been provided. If the shell doesn’t have a policy for a particular command it will fall back to trying to find paths for tab completion.

<short>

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

((Filename expansion correction))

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

</short>

Paths are case sensitive because it is actually the “*filesystem*” - the data format that defines how files are physically stored on disk - that specifies case sensitivity. Other parts of commands may or may not be case sensitive. Commands themselves are not. Command arguments that are not paths may or may not be. Flags or single-character options often are. Be mindful of capitalization when reading definitions and examples in `man` pages.

Most Unix systems have case sensitive filesystems, though they can be optionally configured to be case insensitive. Systems in eduRange exercises are case sensitive.

<short>

### Whitespace

Whitespace characters like spaces are allowed in filenames. They have double meaning in shell commands though, because they are used to separate the command and its arguments.

When a filename or other parts of a path have literal spaces in them, you will need to precede each space character with a backslash “`\`”, also known as the “*escape character*”. `\` tells the shell to interpret the following character as a literal that’s part of the current input argument rather than reading it as a delimiter between arguments. The alternative is to put the entire string in quotes, which also has the effect of telling the shell to read it all as a single argument.

If you have a file with spaces in its name, then use tab completion to refer to it, you’ll see that the shell inserts escapes before the spaces automatically.

((Can/should this be demonstrated? Should we have them touch “name with spaces” or make a preexisting file?))

</short>

### root Has More Than One Meaning

In a Unix system, control over the root directory (or root “node”) is protected by restricting it to a single user. Early systems engineers chose to call this user “`root`”, which became a convention. Because this user has control of the root node, and thus anything stored on the system at all, the root user became the de facto authority over most things security-related. (In Windows, this user is instead called “`administrator`” by default, but its role is similar.)

With both the root user and root node being important vocabulary for system administration, you'll come across ambiguities sometimes. The root (node), signified by just “`/`”, is the beginning of all the system's files. But if you were to log in as (the) root (user), your home directory - where you can save files - would be the *folder* “`/root`”, not the *root node*, “`/`”.

`root`’s home directory “`/root`” is not to be confused with the formal *root directory* “`/`”, the beginning of the path to all the files, even though they both might be casually read as “root directory” aloud.

It’s considerate to your coworkers to call “`/root`” “*slash-`root`*” or something like “*`root`’s home*”. Reserve “*`root`*” to refer to the path “`/`” or the user “`root`” exclusively, specifying whether you mean a path or user when it isn’t obvious. This is generally how you can expect the terms to be used.

### About root Privileges and Security

A root user is someone who has access to everything on the computer. They could even delete everything on the computer. When setting up your own systems, be aware of how the root user and privileges are configured and controlled. Some systems might not ask to set up credentials initially, leaving the password for root set to a default value after install. You won’t be using protected parts of the system in this exercise, but there are many security exploits related to them that you’ll likely encounter in the future.

<short>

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

</short>

- The first column is a string of characters indicating the type of file followed by its “*permissions*”, settings that determine who is allowed to use files and what operations can be done on them.
	- A `–` at the beginning means a regular file. `d` is a directory (folder). `l` is a link. The rest of the string is either `-` or `r`, `w`, and `x`.
	- `r` here stands for "read", `w` for "write" and `x` for "execute". `-` in the position of one of the letters means that type of permission is denied.
	- Permissions can be set based for the user owning the file, users in the group owning the file, or all other users, and so the permission string repeats each `rwx` position three times.
	- Even more can be done with permissions, but those details are not displayed by `ls`. We’ll discuss what permissions mean and how to control them below.
- The second column is the number of links or sub-directories in the directory, if this file is a directory. (In Unix, we tend to think of all things as files; even directories are just a special type of file.)
- The third column is the user that owns the file.
- The fourth is the group that owns the file.
- The fifth is the size of the file.
- The sixth is the date and time it was last edited.
- And finally, the file name in the seventh column, on the far right.

<short>

<task>

Type:

```sh
man ls
```

and hit enter.

When we wrote `ls -la`, “`-la`” was a collection of *options*, sometimes also called “flags”

Recall: options are prefixed by a hyphen “`-`” and are used to instruct a command to provide extra or alternative behavior. Options are specified by a single letter and are usually case sensitive. Options like this can be combined without spaces, as with the “`-la`” we used.

</short>

Let's learn what “`l`” and “`a`” mean.

#### Locate Option "-l"

<task>

Remember that to search inside a `man` page, you can use “`/`”; type `/-l` and hit enter. You should see the page move to the first occurrence of `-l` found and that `-l` is highlighted. You can jump to the next matching result by hitting “`n`” (for “**n**ext").

Press `n` until you see `-l` highlighted at the beginning of the line; this is where the option is defined and will be above the line for `-L`. The “**l**ong" listing option shows results with details in columns as seen in the earlier exercise.

#### Locate Option "-a"

<task>

Type `/-a` and hit enter. Hit `n` till you can't go any further. Now hit `b` (which stands for “**b**ack") until you find the entry for `-a` which is above `-A`. The explanation on the `man` page might be a little terse.

Remember when we mentioned that files can be hidden? By default, `ls` ignores file names that start with `.`. The “**a**ll" option specifies that hidden files, which start with `.` like `.profile`, ((insert a specific reference)) should be displayed.

Hidden files aren’t hidden in the “secret” sense as much as they are just “hidden from view” to reduce visual clutter. Hidden files are often used to store configuration and other information that might repeat in many places and would be distracting if it showed up all the time.

Use `q` to exit the `man` page when you’re finished looking.

((Create a hidden file to point to here))

<short>

#### Globbing With `ls`

If there are a lot of files in a directory, it can be useful to restrict what `ls` looks at to a subset of those files. The shell allows you to do that with paths that describe a pattern. This is called “*globbing*”. For example, if you are only interested in files with the extension `.jpg`, you can use:

```sh
ls *.jpg
```

The “`*`” “star” is a special character called a “*wildcard*”. Wildcards represent a part of the pattern that could vary. `*` specifically means that any substring could occur in that position of the *glob pattern*.

</short>

So the “`*.jpg`” means any string followed by “`.jpg`”, including just “`.jpg`” by itself - the empty string is still a string, so it satisfies the pattern.

We’ll discuss and use *globs* more later on.

<short>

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

</short>

Files all have sets of permissions for three categories: the owner of the file (a user), the group the file belongs to (a collection of users), and all users not included by the first two categories.

For each category, members of that category may or may not be allowed to read, write or execute the file. Thus, as we said before, there are three sets of three permission “bits” representing each combination of category and file operation.

<short>

If you look at `man chmod` you’ll see that `chmod` accepts several different types of input, and has a lot more features than just the basic nine permissions. The essential points are:

- `chmod` takes a mode and a file: `chmod mode file`
- “`file`” is a path to the file you’d like to change (directories are files too)
- “`mode`” can be written a number of ways; we’ll use “*symbolic mode*” here but you’ll likely see “*absolute mode*” (a numeric representation) in older examples

*Symbolic* permission modes have a lot of shortcuts associated with them but we’ll focus on the basics here.

- The mode should begin with any combination of “`u`” for user, “`g`” for group and “`o`” for other
- Then follows an operator (just one): equals “`=`” assigns precisely the following permissions to the user/group/other category, plus “`+`” adds permissions, and minus “`-`” takes them away
- Then follows a combination of “`r`” for read, “`w`” for write, and “`x`” for execute

</short>

So:

```sh
chmod g=r foo
```

sets the permissions “`foo`” to read-only for groups.

```sh
chmod u=rwx foo
```

sets the permissions “`foo`” to read, write and execute for the owner.

```sh
chmod o-wx foo
```

removes write and execute permissions for others on “`foo`”, if it had write or execute permissions before.

```sh
chmod ugo+r
```

adds read permissions to “`foo`” for all categories if they didn’t have them before.

<short>

((Still need chmod exercise - read and/or write, not execute))

</short>

You can further combine symbolic mode statements with commas, and there are more functions we won’t discuss here. They’re described under “`MODES`” in the `man` page.

In actuality, most modern Unixes support even more customizable permissions than the choices above, but we’ll focus on the main permission modes in our exercises.

### `sudo`

Access to some commands and files may need to be restricted, but as we said logging in as `root` gives the user permissions to do anything. The way to manage this safely is with “`sudo`” (which stands for “**s**ubstitute **u**ser **do**”.

`sudo` can be used to run commands as any other user, but in practice it’s mostly useful for accessing privileged commands. The use of `sudo` is usually restricted to a small number of users referred to as “*superusers*”.

You may also come across the related command “`su`”, which changes the user identity and privileges of the current shell, whereas `sudo` runs the commands given as input and then returns to the normal shell environment.

<short>

### Background: File Types

Not all files appear as they really are. Just because you see a file named “`foo.png`” does not mean that there is PNG image data inside. It could be a text file hiding a secret message, or contain harmful executable code, or have been named by mistake.

File extensions are a convention for keeping things organized - not an enforced rule or a promise about what the file actually is. Whoever creates the file chooses its name and extension, however they like. So, how can you get more information on what a file actually contains? One way is with the `file` command!

### `file`

To find out what a file really is regardless of its extension, you could examine the byte data inside, but `file` can often do this for us automatically.

((Recreate this file structure possibly with different names))

<short>

There are two files in a directory called “`toLearn`” within your home. One is called “`cat.jpg`” and the other is “`dog.jpg`”.

Both look like JPEG images, right? But using `ls -l` you can see that one is a lot larger in size than the other - over a thousand times larger! One is about 25,000 bytes whereas the other is only about 20. Let's see what’s really going on.

</short>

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

- First the “`.`” argument is a path that tells `find` where to start the search; in this case it's the current working directory. (Remember the dot is shorthand for the directory where you are. We could also give a relative path like “`bar`” or an absolute path from the root “`/`”. Wherever you’d like to search from.)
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

</short>

Make sure you’re in your home directory. Use `pwd` to check and `cd` if you need to change directories.

<task>

Now try:

```sh
touch foo
ls -l
```

You’ll see that there’s a new file named “`foo`”. You can see from `ls` the file is very small - is it really empty? `cat foo` to print its contents if you want to check. Even when a file is empty, it takes a little bit of data to note the existence of the file itself.

((To add: use touch on an existing file to update it))

Notice there’s another file already in your home directory, “`bar`”. Check its contents - it’s not empty. Then: 

```sh
touch bar
ls -l
```

The modification date of “`bar`” has now changed. But you can see that the contents have not changed - it’s not a new file.

<short>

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

</short>

This category of functions also includes SHA256 and others in the SHA family. Cryptographic hash functions and their hash values are also sometimes called “*checksums*”, but the two terms are not identical. Used in specific senses, checksums pertain to transmission errors, whereas cryptographic hashes are about security risks.

((Why should new students recognize these algorithms by name alone? Without context this reads like a technical detail to be remembered, not background information.))

You can pipe the result of `md5sum` into `grep` to make it easier to verify.

((Hand check first, return to grep as a convenience method - better emphasizes the different roles of the two commands))

Try that.

<short>

((To add: manually compare a file’s hash against a known hash))

((To add: make a file, check its hash, copy the file, make a specific edit, and check the resulting hash - or multiple choice? Which of several files matches the given hash?))

## Pager Utilities

“*Pagers*” are a group of command line utilities that allows users to view text one page at a time. This is particularly useful when dealing with output that is too large to fit on a single screen, as it prevents the information from scrolling past too quickly to read.

</short>

The most commonly used pagers in Unix-like systems are “`less`”, “`more`” and “`tail`”.

Pagers give you an adjustable view of a file like a text editor, but pagers are read-only - you cannot edit the file while viewing it.

<short>

### `less`

The command “`less`” is used to open larger files, page by page. It allows you more tools to read a file in an organized fashion than you might have just by scrolling through your terminal output.

</short>

`less` and other "pager" programs like it date back to time when memory for terminal scrollback was limited or not available at all. `less` remains a useful tool when working with files on the command line.

It happens that many of its advanced search features are similar to those found in common Unix text editors, which we’ll introduce shortly.

<short>

### `more`

</short>

The “`more`” command is used to view the contents of a file in a paginated manner. It allows users to scroll through the file one screen at a time, which is particularly useful for viewing large files.

<short>

Counterintuitively, `more` actually has fewer features than `less`. `less` is a newer and more flexible pager. `more` doesn’t have search features, and can’t read a file that’s being written to at the same time. But you may see `more` because it’s included in a many system installations for compatibility.

</short>

((We should probably select a limited number of tasks and share them among all filters introduced. The rest can be saving for question variations/difficulty levels or subsequent scenarios. Pipe is appropriate here but should be given a brief introduction before the full explanation of redirection in the next section.))

((Tasks:))

1. Use the more command to view a file, for example, `more /etc/passwd`.
	- Navigate through the file using the spacebar and enter key.
2. Open a terminal and use `more` to view a large file, such as a log file.
	- Use the spacebar to scroll through the content.
	- Press “`b`” to go back one screen.
	- Use “`/`” followed by a keyword to search for text within the file.
	- Try searching for a common word and observe how more highlights it.
3. Use different options with the more command.
	- Use `more -d /etc/passwd` to view the file and observe the navigation instructions at the bottom.
	- Use `more -c /etc/passwd and notice how the screen clears before displaying the next page.
	- Use `more -s /etc/passwd` to see how multiple blank lines are squeezed into one.
4. Combine `more` with other commands using pipes.
	- Use a command that generates a lot of output, such as `ls -lR /`, and pipe it to `more` like this: `ls -lR / | more`.
	- Navigate through the output using the navigation keys.

<short>

### `tail`

The “`tail`” command is used to display the last part of a file. By default, it shows the last ten lines, but you can customize its behavior using various options.

</short>

- Custom line count: Use the `-n` option to specify the number of lines to display.
- Real-time monitoring: With the `-f` option, `tail` can follow a file, displaying new lines as they are added. Run this way `tail` will continue even when it reaches the end of the file, waiting to print additional new lines. Press ^C to stop monitoring and return to the shell.

((Introduce modifier key conventions earlier; reinforce here))

`tail` is convenient when you don’t need or want to scroll manually. `less` can follow the tail of a file too, but it takes a few more keystrokes.

((These exercises seem to fall on either side of the challenge level we’re looking for. Default behavior is a little simple, whereas the more engaging tasks use some options, utilities and filesystem locations that are unexplained.))

((Tasks:))

1. Use the `tail` command to view a file, for example, `tail /var/log/syslog`.
	- Observe the last ten lines of the file.
2. Display a custom number of lines from the end of a file.
	- Use `tail -n 20 /var/log/syslog` to display the last 20 lines of the file.
	- Experiment with different numbers to see how the output changes.
3. Monitor a file in real-time as it updates.
	- Use `tail -f /var/log/syslog` to follow the log file in real-time.
	- In another terminal, generate some log activity (e.g., by restarting a service).
	- Observe how `tail` updates the output as new lines are added to the log file.
4. Display the last specified number of bytes from a file.
	- Use `tail -c 100 /var/log/syslog` to display the last 100 bytes of the file.
	- Experiment with different byte counts to see how the output changes.
5. Combine tail with other commands using pipes.
	- Use a command that generates output, such as `dmesg`, and pipe it to tail like this: `dmesg | tail -n 15`.
	- Observe the last 15 lines of the output.
	- Experiment with different commands and line counts.

<short>

## Text Editors

There are many ways to create and modify text files on the command line. When you need all the features of an interactive text editor, there are a number of choices.

We use the minimal editor “`nano`” for most examples in eduRange unless otherwise stated. In these exercises, `nano` is all you’ll need, but we’ll mention a few common alternatives by name so you know them when you see them.

</short>

Often the convention in Unix-like systems is for tools to change data without asking. `nano` and other command line editors don’t change files until you save, and many of them offer conveniences like undo histories. It may seem like a small thing coming from graphical desktop environments, but editors are somewhat special in that they allow you to check your changes before committing them to disk.

<short>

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

</short>

Originally the open source status of `pico` was unclear, and so GNU was motivated to produce `nano` as a free replacement. UW has since moved newer versions of `pico` to a different license and continued development (whereas `more` became a relic after `less` was created). Today, both `nano` and `pico` have open licenses and are commonly present together on many systems.

<short>

### `vim` and `vi`

You’ll probably come across references to `vim` or its predecessor `vi`. These have powerful tools related to searching and batch editing files, but we won’t have use for those features in this exercise.

</short>

Many power users prefer `vim` (which stands for “**`vi`** I**m**proved”) - however `vi` is more likely to be preinstalled on most Unix distributions.

`vi` has different control modes for navigating a file as opposed to editing it, so it can be confusing for beginners. For that reason we favor `nano` here. But it’s interesting to note that the keystroke conventions for browsing files with `less` are shared by `vi` and `vim`.

<short>

### `emacs`

You might also hear mention of `emacs`, another editor associated with the GNU Project. `emacs` has many features and reaches clear outside the realm of a simple text editor. If you program in other languages on the command line, you may come back to `emacs` as part of your development environment.

# 4 Redirection, Filters and Command Composition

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

</short>

“`<<`” and even “`<<<`” have related meanings, but we won’t use input redirection here. Briefly, `<<` and `<<<` allow you to provide strings instead of proper files as input. These particular expressions are also called “*here*” statements, so for more information on `<<` you can search for “*here documents*” and for `<<<` “*here strings*”.

<short>

Remember, `man bash` (or your particular shell) has the documentation on shell language features like redirection.

### Input and Output Redirection With Pipes `|`

`<` and `>` and their relatives help get data to and from the command line to the filesystem. The “*pipe*” operator, written as “`|`”, takes the output of one command and provides it as the input to another command. This allows you to combine the functionality of two commands in a single statement, without needing to save the intermediate data to file.

</short>

We’ll practice using pipes a lot, as they’re widely used. Before that, here’s a couple notes related to finding information on pipes.

First, when they appear as a redirect operator, the “`|`” is usually read as “pipe”, but be aware that you may see it used as punctuation or as an operator in other languages. It can also be read as “bar” and “vertical bar” and in other languages may represent logical “or”.

Second, there’s a related term called a “named pipe”. Named pipes are special types of files. They are also for moving data from place to place, so they’re conceptually similar to these pipes, but named pipes are not redirection operators. We won’t use them today - just don’t confuse them with redirections.

<short>

((Refer to relevant section of `man bash` because redirections are not a command nor sys call per se))

<task>

TASK: There is a directory in your home called `textfiles`. Inside are three files; append them all to a new file called `alltogether.txt` in your home directory.

</short>

The following tip is not required, but if you want an extra challenge, there are ways to accomplish this task in one line. Here is one way: `echo "one"; echo "two"; echo "three"`

((We never introduce ; so this is a poor example))

((Original question 5?: What command or list of commands did you use to create a file with the contents of the three files in the textfiles directory? (Endless approaches, this question will not be graded automatically)))

### Tip: Use Redirection to Filter Output Streams

One useful trick you can do with redirection operators is suppress error messages.

Say you have a command that produces lots of output (like searching through every sub-directory of a big directory with `find`) and sometimes that command produces errors (for instance when `find` tries to search a directory for which you don't have permissions).

If you want to just focus on the normal output and suppress the error messages that may result, you can add '2>/dev/null' to your command. For example:

```sh
find . filename 2>/dev/null
```

There’s a little magic going on here. The “`2`” is short for “`STDERR`”. Like `STDIN` and `STDOUT`, `STDERR` is a sort of file that the shell and shell commands use to communicate text. Normally `STDERR` prints to the same place as `STDOUT`, but we’re sending it some place else so we don’t see it on `STDOUT` here.

Why “`2`” instead of `STDERR`? You won’t need the details for this lesson, but the numeric representation is called a “file descriptor” and discussion can be found in `man bash` and related `man` pages.

Similarly you won’t need to know much about the contents of `/dev` here, but for the curious, `/dev/null` is a special file that is always empty. It never changes, never stores data written to it, and contains only the end-of-file character when read. Unlike an invalid path, reading and writing to `/dev/null` always succeeds, so it’s used as a shortcut when a path is a required argument for some operation but you don’t need the results and would discard them anyways. Because it can’t be changed, `/dev/null` is a rare exception to the rule of `/dev` being a sensitive area.

<short>

## Filters

“*Filters*” are a category of commands that take input (generally text), apply some operation to the input and then print the result back out to standard output. Some examples of operations could be sorting, searching or counting.


### `sort`

The “`sort`” command is a tool that is used to **sort** lines of text. It’s handy for sorting lists that are out of order. It can sort specific columns or entire lines alphabetically, numerically, or even in reverse order.

`sort` by default will sort the list in alphabetical order according to the first letter of each line. Lowercase characters are listed before uppercase letters.

- The option `-r` sorts the list in reverse order.
- The option `-n` will sort the list numerically.
- You can sort a specific column using the option `-k` and a numeric argument.

One use for the `sort` command is to reorder the output of a shell command, such as `ls`, through the use of a pipe.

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

---

# Level 2

**[TBD using questions from level 1]**

---

# Level 3

# 1 Review: How Commands Work

((Include how to read this guide content? Separate out into a preamble for all guides later?))

((Preface))

((Prerequisites - cat, echo, mv, chmod, mkdir, editors, redirection))

## Some New Commands

### `fortune`

`fortune` gives you, well, a **fortune**. Go ahead give it a whirl.

```sh
fortune
```

### `cowsay`

`cowsay` may not be the most useful command, but it is fun! See for yourself:

```sh
cowsay "this is fun”
```

`cowsay` is not just a (silly) command, but also an instance of a filter utility: it transforms input data and then prints it to the standard output.

## Piping

Can you see where we're going with this? 

When you give input to a command, that data passes through the “*standard input*”. In Unix everything is a file - so the command can read the input from “`STDIN`” just like it would read any other file. Similarly, when you see something printed out back to you, the command is communicating to your shell on the “*standard output*” (or “`STDOUT`”).

A pipe, written `|`, takes the STDOUT from the command to its left, and sends that to the STDIN of the command to its right. This connects one command to another without redirecting to files.

### Composing Commands

Back to `fortune`. That quotation we get back is on `fortune`'s STDOUT. And `cowsay` needs us to type something for the `cowsay`er to say, which comes to it on its STDIN. We can put them together with:

```sh
fortune | cowsay
```

You might not use `fortune` or `cowsay` much in your security work, but pipes and filters will be unavoidable.

## Custom Commands

What if you wanted to use `fortune | cowsay` again? Imagine it’s not just something goofy, but a pretty specific sequence of commands you use for an important workflow. You might not want to type that all the time; it could take too much time, or the commands might be sensitive enough that you can’t afford to risk a typo.

### Command History

Perhaps you’ve already noticed - on most terminals a shell allows you to repeat commands you’ve typed before by pressing the up key. You can repeatedly press up to see even earlier commands, and press down to go back (until you run out of history.)

This is your *command history*. In the context of the `bash` shell, it’s often called the “*bash history*”, because `bash` stores it in a hidden file called “`.bash_history`”. Other shells might call it something else and store it differently, but most have a similar feature.

# 2 Scripts: the Shell is a Programming Environment

Sometimes browsing back in your history just isn’t good enough. As it turns out, the shell is not just a way of manually interacting with the operating system. It’s designed to also be a programming environment - meaning you can build your own programs with the same utilities you use on the command line. Generally we call these programs “*shell scripts*”, and they are a convenient way to make custom commands without needing other tools like compilers or interpreters.

## When You Need Your Own Command

Let’s assume we want to always receive our `fortune`s from the `cowsay`er. `fortune`s are our data source, and `cowsay` is a filter process important to our oracular cyberintelligence workflow. Our technicians must never use a `fortune` without checking through `cowsay`, so why not replace the general version of `fortune` with one that always does `fortune | cowsay`?

### Create a Script File

First, put `fortune | cowsay` into a new file named “`fortune`”. This is just for your own use for now, so be sure to create this file in your home directory.

### A Helpful Feature: Command History

You should have several tools capable of creating files on the command line by now. One way to capture a command is to find it on your command line history, then `echo` the text to a file with redirection. Your input would look like: `echo “fortune | cowsay” > ~/fortune`

That’s not much more convenient though, is it? Navigating with your arrow keys is helpful when all you need is to find something in your history, but not much of a time-saver if you need to edit that command before you run it again.

Turns out, somebody already thought of that. You can type “`!!`” in the shell and it will be substituted with the last command in your history.

If you haven’t already made your own script file named “`fortune`”, you can try:

```sh
fortune | cowsay
echo "!!" > fortune
```

Not only does `echo` see the text of your `fortune | cowsay` command - if you use up to check your history, you’ll see that it now contains the `echo` command as it appeared after the line from your history was substituted.

### History Expansion

The “`!!`” is called a “*history expansion*”, and they provide lots of ways to retrieve your history in shorthand. For starters: `!!-1` is equivalent to `!!`. `!!-2` then refers to the second-to-last line in your history, `!!-3` refers to the third and so on.

“`!!`” might be read “*bang-bang*”. Have fun with that. We try to find playfulness where we can in this business.

Like other advanced shell features, some history expansion operators differ depending on which shell you use. Since we’re using `bash` here, you can search `man bash` for “`history expansion`” to get the details specific to this environment.

# Running A Script

So you’ve got a file with shell commands in it and you want it to run. If you `bash fortune` then `bash` does read the file and run the commands within. You could also `bash < fortune`, which opens a shell and sends the commands on STDIN, but that’s not exactly what we’re looking for either.

If you just write “`fortune`” on the command line, you get the `fortune` command installed on the main system. The shell doesn’t know that you’re talking about the “`fortune`” script file you made. Is the other `fortune` special because it is a command?

Change the name of your file to “`foo`” and then try to run it as `foo`. (Recall that in Unix, renaming a file is achieved by `mv`ing it.)

Still no good. Even worse, there’s a new error now! Better change it back. What would the `cowsay`er think?

### How the Shell Locates Commands

Sorry for the artificial suspense, but the real issue is that your shell is looking in the wrong place to begin with.

The `fortune` command isn’t special - it’s just first in line. The shell finds where the command “`fortune`” is first, so it doesn’t bother looking further for the script file named “`fortune`” in your working directory.

There was no “`foo`” command, So when you changed the script to that name and called it, the shell did actually attempt to run it. But the shell did not succeed in starting it because you weren’t allowed to run that file.

So there are actually two obstacles here: the shell is calling the original “`fortune`” command instead of our script, and also we don’t have the permissions (“*privileges*”) to execute our script file.

### Commands Are Found Using Paths

When you write “`fortune`” on the command line - whether you mean the original command or your script you’re asking for - the shell is interpreting that as a path.

“`fortune`” is a *relative path* - it doesn’t specify where the root `/` is, so the shell must look relative to your working directory to find it.

Because it is the same textually as a command the shell can already find, that command takes precedence, and the shell stops checking before it searches for paths relative to your working directory.

We can remove the ambiguity by providing a path that can’t be mistaken for the path to the original “`fortune`” command by the shell - a path that leads only to our script file.

There are a few ways you could write this.

- You can provide an absolute path all the way from `/`.
- You can provide a path that gets evaluated to an absolute path by filename or tilde expansion.
- You can also rename your script so that it doesn’t shadow the name of another command, but here our intention is to do exactly that.

Any of these would work:

```sh
/home/[username]/fortune
./fortune
~/fortune
```

In practice, you’ll see people using a dot prefix like “`./fortune`” a lot, because it essentially means “*the ‘`fortune`’ file in my current working directory*”.

OK, so “`./fortune`” or something similar gets the right file. Except it still doesn’t work, does it? We still get an error.

You’re not getting the original `fortune` anymore, however. That’s an obstacle out of the way. Keen eyes will note that the command is now failing with the same error as when we tried to call it `foo`.

### `#!`, or, a Very Special Interlude

Perhaps you remember `chmod` - and maybe have even worked ahead - possibly by checking the `man` pages - to overcome this “permission denied” error. But wait! There’s a boring technical detail we can’t teach you with cute examples!

Sometimes scripts are hard to identify. You might be using notation specific to `bash` and not another type of shell. On some systems, the shell may even be able to execute files written in languages other than shell script.

To tell your shell explicitly that you want a script to be interpreted as shell language, include “`#!`” as the first line. You need to specify the absolute path to the shell the script is intended for after the `#!`.

How do you find the absolute path of your shell? In eduRange we use `bash`, so an easy way is to use `which bash`. `which` tells us where the shell found the executable used when calling a particular command.

<task>

Try it. Now that you’ve confirmed precisely where `bash` is installed, add “`#!`” and the `bash` path to your “`fortune`” script. Whitespace is optional, so both “`#!<path>`” and “`#! <path>`” will work.

Use your preferred means to edit the script file now.

((Ask the student to use cat or more to confirm?))

In hacker lingo, “`#`” is pronounced “hash” - or sometimes “sharp”, though that’s fallen out of favor - and “`!`” is “bang”. “`#!`” is informally read as “*shebang*” as a result. `#!` has some more details related to it - you can provide a path after it to your preferred shell or interpreter, if you know where it’s stored.

For now just remember that if you don’t include `#!`, your scripts may work properly on some systems, but could be mistaken for different languages on others. Like specifying an absolute path, the “#!” leaves things unambiguous.

### Give Yourself Permission

So if you haven’t already, get in there and make your script executable. Don’t know what that means? `man chmod` - we believe in you! We trust you to verify your understanding, but do note that you can `chmod u+x fortune` to make it quick.

((To add: testing the script))

Maybe you’re in suspense, or maybe you worked ahead. In either case, do `./fortune`. If things went according to plan, you received a revelation from the `cowsay`er. Only one hurdle remains - why can’t we just write `fortune`?

### `which fortune` Is It?

Try `which fortune`. What you’ll see is an absolute path (from the root directory) to the command you’ll get when you type `fortune`. That’s all that remains between you and unlimited `cowsay`.

((Could compare commands that are in /bin vs /usr/bin here but it seems like a digression))

Did you notice that `chmod u+x fortune` worked without needing an absolute path? The shell found the one in your working directory without help. The shell (and `which`) look for things differently when they’re a command as opposed to a regular path argument.

When “`fortune`” is in the position of a command at the front of the input, the shell uses separate rules to interpret it than when it occurs as an argument (after a command).

### The Shell Follows `PATH`

Who decides where the shell looks for commands, or `which`? Unsurprisingly, it’s you.

A lot of the behavior of your shell environment can be customized. In our case, to determine where to dispatch a command, the shell looks at “`PATH`”. “`PATH`” is what’s known as an environment variable. An easy way to see what’s in it is to `echo $PATH`.

Why “`$PATH`” and not just “`PATH`”? The “`$`” tells the shell that what follows is a “*parameter expansion*”, similar to the history expansion earlier. Also like history expansion, parameter expansions can be used many ways. In this case when “`$`” is followed by a string as we’ve shown above, the expansion is replaced with the value of the variable named by the string.

So what’s this in “`PATH`”? Perhaps you can identify the pattern.

“`PATH`” isn’t a single “**path**”. “`PATH`” is a list of paths - specifically to directories - delimited by colons.

When attempting to resolve a command that looks like a relative path, the shell looks at the directories in `PATH` in turn and searches for matching filenames relative to each location. Every directory in `PATH` is checked, in order, before the shell tries your working directory.

“`./fortune`” works where “`fortune`” did not because “`/home/[username]/fortune`” can’t match any other path found while looking through `PATH`.

### Shell Variables

You can change a shell variable with the equals sign “`=`”. Formally this is called “*assignment*”.

`PATH=~/:$PATH` does three things:

- Expansions transform “`~/`” into the path to your home directory and “`$PATH`” into your current `PATH` value
- The shell appends the expansion results together with the “`:`” in between
- The shell then assigns the new results of the above operations into `PATH`, overwriting the original value

Assign the `PATH` variable and try `fortune` again.

```sh
PATH=~/:$PATH
fortune
```

What did you get? The shell should now look in your home directory first.

### Shell Variables and `export`

Ordinarily, shell variables will go back to pre-specified values when a new shell starts, such as if you started a new `bash` command within your current `bash` session. Some other shell features not discussed here also start new shell sessions as part of their operation.

The “`export`” command allows you to make value changes available to other shells that your session creates. `export PATH=~/:$PATH` will add your home directory to `PATH` not just for you, but also for scripts you invoke or other programs that check the `PATH` variable through the shell. ((There has to be a better way to word that last clause))

You’ll often see it related to the environment because of their useful functions, but `export` works with any shell variable, not just environment variables. It can be used to pass values between scripts in any number of ways.

## Persistent Configuration

Just like variables in most other programming environments, once your shell session ends - by logout or system shutdown - shell variables are forgotten.

The “default” behavior of your environment variables are determined largely by the operating system, the server that hosts the terminal/SSH session, and your shell. The values aren’t default as much as they are specified by other parts of the system configuration.

You can provide the shell with information on how you’d like your environment configured, and it will be layered on top of the defaults.

### `.profile` and Run Command Files

“*RC files*”, short for “**r**un **c**ommand” files, conventionally refer to configuration files that are run at the start of some process; for instance, services like servers and shells. They’re sometimes written without capitalization as “rc files”, and also as “`.rc` files” because RC files are almost always hidden files.

“`.profile`” is a standard RC file that shells run at the beginning of a shell session. If you wanted the modified `PATH` above to be available any time you start `bash`, you could `echo “export PATH=~/:$PATH” >> ~/.profile”` to add a line containing the `export` to your RC file.

You may see `PATH` manipulation like this in files with names like “`.bashrc`”, “`.bash_profile`”, “`.cshrc`”, “`.kshrc`”, “`.zshrc`”, “`.zprofile`”, etc. These names are specific to particular shells.

Most shells support `.profile` in addition to their own specific file, so we’ll use that here.

### Set Up the Shell Environment in `.profile`

RC files are just scripts, so the order of lines is only important insofar as the order of execution of the individual commands. Different situations might call for different organization strategies.

Here we’re starting with a fresh file, so there’s only one place for `export` to go. If we needed to use our custom `fortune` command within the `.profile` script itself, the `export` line would need to come before it.

((Restart shell/invoke subshell? How to test without disrupting the ttylog session?))

In practice, you probably wouldn’t put your whole home directory on your `PATH` - then all your files would risk shadowing command names. Realistically you’d create a subdirectory like “`~/bin`” and keep your callable scripts there.

A common convention (used by Ubuntu Linux and others) is to store user-specific files in “`~/.local`”. Scripts and other executables would then be stored in “`~/.local/bin`”.

Create a directory called “`.local/bin`” in your home directory. You can just write `mkdir .local/bin` and `mkdir` will make both directories at the same time.

Then, move your `fortune` script to `~/bin/fortune` and edit your `.profile` to assign “`~/bin:$PATH`” instead of “`~/:$PATH`”.

((Create new script with alternate filter process - sort words, reverse the fortune string, etc?))

((Revisit $ - check what shell you’re in, update #!, explain #n))

((Activity with parameters? Take a string argument, reverse and cowsay it?))

((Introduce logical constructs? Flow control constructs? Probably not short-circuiting logic flows though... right?))

((Interactive input? Read?))

((Capstone - demonstrate taking string and file parameters in a single script? Or handling arguments of unknown length with a loop?))