**[Back to** [Getting Started](https://github.com/edurange/edurange3/wiki/Individual-Scenarios:-Getting-Started)**]**

# This is a legacy document and not for general use

---

- [Full Text](#full-text) - The current copy in use.
- [Edit Version](#edit-version) - A raw edit including proofreading marks, commentary.
- [Draft Version](#draft-version) - The proposed draft with edits integrated. [latest version]
- [Review Notes](#review-notes) - Notes and discussion on proposed changes.



# Full Text

# Getting Started



## Welcome to Cybersec

### Your Briefing

Congratulations and welcome to CyberSec. As an intern you will need to complete this training on how to use the command line. You may need to strengthen your command line skills before you can complete the other parts of your training. Remember, this world is being controlled by the malicious corporations and individuals and we must learn to protect ourselves from their invasive attacks. We must protect our data. This is why you are here. To protect yourself, your company and your community. And it all starts here, at the beginning, with a terminal command prompt.

### How to Connect

Use the credentials and IP Address provided on the scenario page to SSH into the exercise






## Using the Terminal Commands

When using your computer (Mac, Linux, Windows) you typically are using a GUI (Graphical User Interface). It's a pretty representation of how your computer works. To really get into the ‘guts' of your computer and to really learn how to control it we will learn how to use the terminal. The terminal is a text based representation of your computer (rather than graphical). Learning to use the terminal will help you along your path to protecting your community and your self.

Why should you learn the command line?

- You gain greater control over the system (computer) because you have more options

- You can script repetitive tasks. A GUI interface just doesn't have the option to loop.

- Doing anything from a simple task of renaming a file, changing a user information and searching for files is faster and easier through command line once you are comfortable with it.

- Scalability

- Scriptability

- Simple design

- Simple interface

- Stable design: sometimes it is the only interface you have

In summation, it allows you to do stuff faster than GUI and provides built in automation support.





## Linux File System

### Hierarchy

Linux folders and files are arranged like an upside down tree, where the slash `/` is called the root node, or beginning, of all your files in the entire computer. The root is the base of the tree and as you go down it keeps splitting into branches and leaves. The leaves would be a file and the branches are folders. This means that if you want to search the entire file system, you need to start at `/`

### `/` vs. logging in as root

The root, signified by a `/` , is the beginning of your files. But you can also log in as the root user. When you do this, your home directory (where your files are typically saved) is in the folder `/root` not at, `/`. The `/root` folder is not to be confused with the slash (root) the beginning of all the files. Just like if you were logged in as student you would typically save your files in `/home/student`, whereas the root user saves their files in `/root`.

### Important

A root user is someone who has access to everything on the computer. They could even delete everything in a computer. It is best practices to disable login to root or use a VERY strong password. For example using numbers, letters, capitals, special symbols and a random sampling of each, and no dictionary words. There are safer solutions where you can run specific programs as root without needing to login as root.



## Commands 

What is a command? Commands are executable programs that you can call from your command-line terminal. The most common place to look for bash commands is in the `/bin` folder. Let's get started right away and use two different commands.

### cd

`cd` stands for "change directory", meaning to navigate to a new folder.
Type each of the following. One at a time. Hitting enter after each

```sh
cd /
cd /root
cd
cd ../
```

The first command sends you to the root of your entire file system.

The second command sends you to the user root folder, but notice that you don't have permissions to that directory.

The third command sends you to your home directory

The fourth sends you backwards (up) a level.

TASK: `cd` to `/bin` then `cd` back to your home directory.

### ls

`ls` "lists" the files and directories of where you are now.

Type

```sh
ls
```

<question 1>

<question 2>

There are parameters and options you can give a command. What if you wanted to list the permissions of a file and find hidden files? (Yes there are hidden files!)

Now type

```sh
ls -la
```

Then hit enter.

That's a lot of info! What you see is all the files and folders in the folder you are at currently.

- The first column is the type of file followed by permissions. `–` means a regular file. `d` is a directory (folder). `l` is a link. `rwx` are the permission for each file. `rwx` stands for `7` so `rwxrwxrwx` would be `777`. These correspond to binary. There are 3 bits. `000` would stand for `0`. `111` is `7`. `101` is `5`, etc. Each file has visible 3 permissions User, Group, Anyone.

- The next column is the number of links or directories in the folder

- The 3rd column is the user that owns the folder/file

- The 4th column is the group that owns the folder/file

- The 5th is the size of the file/folder

- The 6th is the month day and time it was last edited/touched

- And finally the file name




### Man Pages

Man Pages is short for manual pages. These are text documents with lots of information on commands. Remember the command we did for listing our files? `ls`! Let's find that man page.

Type

```sh
man ls
```

and hit enter.

Remember we typed `ls -la`? Let's learn what `-l` and `-a` is!



#### -l

To search inside a man page, you use a `/` . Now type `/-l` and hit enter. You will probably see the page move to the first occurrence found and on top of that you should see that `-l` was highlighted. To move around your search keep hitting `n` (stands for next) until you see `-l` highlighted to the left. This will be above `-L` Long listing stands for listing the items in a row as seen in figure 2

#### -a

Type `/-a` and hit enter. Hit `n` till you can't go any further. Now hit `b` (stands for back) until you find the entry for `-a` which is above `-A`. The man page is telling you that files that start with `.` like `.bashrc` (which are typically hidden) are now going to be displayed.

#### q

When in a man page and you need to get out, just type `q`

TASK: Open the man page for `mv`. Can you give a brief description of what the command `mv` does?

- If you don't see it highlighted, you may have typed something by mistake or your console colors may not be optimized. If you typed something by mistake, just retype `/-l` etc.

<question 3>



### pwd

`pwd` stands for "Print working directory" - it will tell you where you are within the filesystem.
Now type in

```sh
pwd
```
 You should see something similar to `/home/yourusername`. To learn more type `man pwd` , then to get out of that page type `q`


TASK: `cd` into your home directory and then type `ls` and you will see a directory called `follow_Me`. Travel as deep as that folder will go. When you get to the end there is a file whose name is a randomized number. Find that.

### sudo

Sometimes commands can only be run as a super user. This is when the command sudo comes to use (which stands for: superuser do). This gives unprivileged users access to privileged commands. The use of sudo in EDURange is restricted, however.





## File Types

Not all files appear as they really are. Just because you see a file that says, `imanimage.png` does not mean that it is an image. It could be a text file or a harmful file if executed! So... how do you protect yourself? One way is with the file command!

### file

To find out what a file really is regardless of its extension is file. Check out the man page. Give it a peruse by typing in man file. What type of options are there with file? Now let's test it. Type `q` to get out of the man page.

There are 2 files in your Linux box in a folder at your home directory called `/toLearn` . One is called `cat.jpg` and the other is `dog.jpg`

Both look like images to me! But if you type in `ls -l` you will notice that one is a lot larger in size than the other. One is about 25,000 bytes whereas the other is only about 20. Now let's see what is really going on.

Type

```sh
file dog.jpg
```

You'll see something like, dog.jpg: ASCII text

Now type

```sh
file cat.jpg
```

You'll see something like, cat.jpg: JPEG image data, Exif standard: TIFF image data, ... etc.

### cat

Now let's learn a new command, cat. cat prints out the text from a file.

Type

```sh
cat dog.jpg
```
Go through to the end
You should see something like:

`meow I am a doggo`

TASK: In your home directory there is a folder called `stuff`. Open that up and find out what file types are in there. One is a text file (ASCII). `cat` that and find the secret code inside.



<question 4>


## Case Sensitivity/touch/echo/Angle Brackets

### Case Sensitivity

Case sensitivity means that HoW yoU labEL yoUR files matters. If you search for a file called hiya.docx, it would not be the same as finding a file, hiyA.docX.

### touch

`touch` is a command that ‘touches' a file. If the file exists it updates its modified date. If the file does not exist, then the file will be created with nothing in it. `man touch` to learn more.

### echo

`echo` will copy what you write to stdout (standard out, explained more later). You can use this in many different ways.

Type

```sh
echo "This is echoed"
```

You will see that it was repeated back to you!

### Angle Brackets

Angle Brackets are `>` `>>` `<` `<<` . They have many uses. `>` Will replace a file with what you input. If the file already existed `>` will delete everything in that file and replace it with what you sent it. In contrast if you use `>>` , this will append what you sent to the bottom of the file, leaving the rest of the file intact. Let's give it a try.

Type

```sh
echo "This is cool" > newfile
cat newfile
```

Now type

```sh
echo "This is cool too" > newfile
cat newfile
```

You can see that `>` will replace any text with what you send it. While `>>` will append to a file

Type

```sh
echo "This is another thing" >> secondfile
echo "Hello World" >> secondfile
cat secondfile
```

Now let's combine the two files.

Type

```sh
cat newfile >> secondfile
cat secondfile
```

You can see the newfile appended to the end of secondfile whereas if you cat newfile it will still only have what we added to it earlier.

TASK: There is a folder in your home directory called `textfiles`. There are three files, append them all to a new file called, `alltogether.txt` in your personal directory. (Your home directory)

The tip below is NOT required but only if you want a harder task!

There are many ways to accomplish this in one line, here is a hint for one way, type

`echo "one"; echo "two"; echo "three";`

One of the most useful tricks you can use angle brackets for is suppressing error messages. If you want to suppress all errors that may result from a command, add '2>/dev/null' to the end of your command. Ex: "find . filename 2>/dev/null". To learn more about what the number 2 stands for there, and what /dev/null is, read this reference on tty streams: <link TODO>


<question 5>



## vim, Regular expresssions, and find

### vim

vim is a program that is used to edit files, and will hopefully be your new best friend! There are different editors out there for example, nano and emacs. To create a file just type

```sh
vim mynewfile.txt
```

Or

```sh
vim thisisfun
```

To edit a file that is already created it's the same procedure, just make sure not to misspell it or you'll create a new file with that spelling.

Once you are in vim the main key strokes to editing a file are:

- `i` - This puts you in edit mode to type and delete text like you normally would

- `esc` - Hitting the escape key will take you out of edit mode. `:w` - These keystrokes will save the file. `w` stands for write. `:q!` - To quit without saving. Did you edit a file and don't want to commit that change? These keystrokes will exit vim and NOT save your file.

- `:q` - These keystrokes will quit the vim program. You can also do `:wq` to save the file and quit right away. `:q` will not work unless you have saved your file or you have made no changes what-so-ever.

`dd` - When you are NOT in edit mode this will delete an entire line. (Make sure your cursor is on the line you want to delete).

`u` - If you make changes that you didn't mean to, you can press `u` for 'undo' - And if you undo too many things you can press Ctrl+R to 'redo'

`0` - zero will take you to the beginning of a line

`$` - will take you to the end of a line

There is a LOT that vim can do but we won't list it all here. Do a search on the internet to learn more! You can also check out a vim command cheat sheet, here and here. But at the end of this lesson will be a couple more commands that you will find to be amazingly helpful! You can also check out vimtutor:

```sh
vimtutor
```

TASK: In your home directory in a folder called `editme` there is a file called `editme.txt`, open that up in vim. Delete lines 4 and 5 and add 2 more lines of anything you would like at the end of the file. Don't forget to save.

### Regular Expressions

Regular expressions are used to help you find something on your computer and can be used in programming to enhance your programs. There are a LOT of websites out there that teach you all about it but the gist is that you can use symbols like a `*` to mean something when parsing through text. For example the `*` is a wild card. Let's say I wanted to find a file with the word spekter in it. But there could be other text before and after the word spekter. So I could say search for, spekter. This means, search for spekter and I don't care if there is anything else before or after.

To learn about how powerful regular expressions are check out these sites:

[regular expressions 1](https://regexone.com)

[regular expressions 2](https://regexr.com)

### find

This leads us to find. find is a very helpful tool that you can use to find things on your computer. Take a moment to peruse the man page for find. (man find) Get an idea of how it is used.

An example as given earlier:

```sh
find . -type f -iname *spekter*
```

- What you see is the command find. The next `.` is telling us where we want to find. It's the path. The dot means, search in this location where I am at. We could also type in `/Documents` or a full path from the root. Where ever you need to search.

- The parameter `-type` is telling find that you specifically want to find a type of object, in this case, `f` stands for a regular file.

- `-iname` is telling the name of the file we are looking for. You can also use `-name` but `-iname` is case insensitive. This means that my search will pull up, SpeKter as well.

- Lastly, the `*`'s on either side again tell find that I want everything with spekter in it, regardless of what is around it. If I did not add that, my find will pull up nothing.

TASK: Hidden throughout your home directory are image files with the name, `edurange`. Take your skills and find all 6. Create a new file in your home directory and put the location and type of each in that file. Remember there are many types of file images. Png, jpg, jpeg, and gif to name the widely used ones.


<question 6>



## More Commands

### mv

`mv` is used to move a file from one location to another, or to rename a file. type `man mv`
to learn more.

### cp

`cp` is used to copy a file to a new location. Type `man cp` to learn more.

### less

less is more. The command less is used to open larger files, page by page. It allows you more tools to read a file in an organized fashion.

### cowsay

cowsay is probably one of the best commands... ever. Well maybe not ever, but it is fun!

```sh
cowsay "this is fun"
```

### fortune

fortune gives you, well, a fortune! Go ahead give it a whirl!

### Piping

Piping is a new concept but stick with me on this one. When you give input to a command it is considered a standard in (STDIN). In other words it is data that is fed to a program/command. Whereas when you see something printed out back to you it is using standard out (STDOUT). A pipe, also recognized as `|` is used when you want something that is a STDOUT to then be used as the STDIN. To understand this we will use a fun example.

Remember fortune? If we just type fortune we get a fortune back. That fortune we get back is a STDOUT. But when we use cowsay we type something for the cow to say, which is STDIN. So we can use a pipe to take our fortune and have the cow say it!

```sh
fortune | cowsay
```

### More vim

There are a few more really useful commands I would like to teach you about vim.

If you want to open up multiple files at the same time you can do:

```sh
vim fileone filetwo.c filethree.h filefour.cc
```

Or you can open up another file or create a new file while you are still in vim with:

```sh
:e anotherfile.js
```

And you can jump from file to file with the `:b` keystrokes and using tab to go through which file you would like to edit next.



## Final Mission

Here at CyberSec you have been well trained recruit, now let's put your training to test! This is a real mission of the utmost importance. Complete this and you are assured a spot on our team.

TASK: Our intelligence has told us that somewhere in your computer is an image that is vital to our company. This image has a weird name but we know for certain that it contains the word `cowFJS` in it. This file is somewhere on the system, but it is NOT in your home directory. Through our sources we also know that there is ANOTHER file in that folder. COPY both the image and second file to your home directory in a new folder, called `final-mission`. Then create a new file in the folder, `final-mission`, called `cowsay.file` with the contents of the cowsay man file in it.



<question 7>



# Edit Notes

JWG: Preliminary thoughts - For this first edit pass I'm going to exclude a few things. For one, there's a lot of authorial intent in the "CyberSec" storytelling aspect of the scenarios and I don't have a good feel for what's desired there yet. Two, there's a number of places where I'd like to contest factual content, but so far the inconsistencies I've found don't seem severe enough to pose a problem to the educational value of the scenario. In both cases I felt it was safe to leave edits aside until I've had time to gather information from senior members of the group.




# Edit Version

> # Getting Started

JWG: The de facto introductory scenario. I felt this one was a bit on the easy side, and had some repetitions and digressions that could be trimmed, but overall it seems like a good example.

> ## Welcome to Cybersec

> ### Your Briefing

> Congratulations and welcome to CyberSec. As an intern you will need to complete this training on how to use the command line. You may need to strengthen your command line skills before you can complete the other parts of your training. Remember, this world is being controlled by the malicious corporations and individuals and we must learn to protect ourselves from their invasive attacks. We must protect our data. This is why you are here. To protect yourself, your company and your community. And it all starts here, at the beginning, with a terminal command prompt.

JWG: I'm tempted to rework this significantly but I'd like to have a larger discussion about what we're doing with this prose throughout the scenarios. Just a few basic corrections for now. I did feel like "corporations and individuals" was a weird mix of specific and vague (ie why not state actors, terrorists?) and so I substituted an umbrella term. Perhaps we could use something of a story bible to introduce some standards and guidance on how the fictional aspect of the scenarios are presented. Can we at least consider a title more exciting than intern?

> Congratulations and welcome to CyberSec. As an intern you will need to complete this training on how to use the command line. You may need to strengthen your command line skills before you can complete the other parts of your training. Remember, this world is being controlled by ~~the~~ malicious ~~corporations and individuals~~ ^influences^ and we must learn to protect ourselves from their invasive attacks. We must protect our data. This is why you are here~~.~~ ^; /to protect yourself, your company and your community. ^This is^ O the beginning - ~~And~~ it all starts here, ~~at ~~O~~the beginning,~~ with a terminal command prompt.

> ### How to Connect

> Use the credentials and IP Address provided on the scenario page to SSH into the exercise

JWG: May come back to this to elaborate instructions, add styling for emphasis. Should we consider a short definition of an IP address, or describing authorization conventions such as the `<user>@<domain>` idiom?

> Use the credentials and IP /address provided on the scenario page to SSH into the exercise^.^






> ## Using the Terminal Commands

> When using your computer (Mac, Linux, Windows) you typically are using a GUI (Graphical User Interface). It's a pretty representation of how your computer works. To really get into the ‘guts' of your computer and to really learn how to control it we will learn how to use the terminal. The terminal is a text based representation of your computer (rather than graphical). Learning to use the terminal will help you along your path to protecting your community and your self.

JWG: We go from using 'terminal' to 'command line' without explicitly defining them as synonymous for our purposes. Should we distinguish the two? Should the concept of other serial connections be defined in contrast, eg to TTY text mode delivering a command prompt?

> When using your computer (Mac, Linux, Windows) you typically are using a GUI (Graphical User Interface). It's a pretty representation of how your computer works. To ~~really~~ get into the ‘guts' of your computer and ~~to~~ really learn how to control it we will learn how to use the ^command line through a^ terminal. The ~~terminal~~^command line^ is a text based representation of your computer (rather than graphical). Learning to use the ~~terminal~~^command line^ will help you along your path to protecting your community and your self.

> Why should you learn the command line?

> - You gain greater control over the system (computer) because you have more options

JWG: Just punctuation consistency.

> - You gain greater control over the system (computer) because you have more options^.^

> - You can script repetitive tasks. A GUI interface just doesn't have the option to loop.

> - Doing anything from a simple task of renaming a file, changing a user information and searching for files is faster and easier through command line once you are comfortable with it.

JWG: Kind of a preferential change here; trying to appeal to students' prior experience.

> - ^Just like keyboard shortcuts in a GUI, the command line is quick to use.^ ~~Doing~~ /Anything from ~~a simple task of renaming a file, changing a user information and~~ ^starting a program to^ searching for files is faster and easier through ^the^ command line once you are comfortable with it.

> - Scalability

JWG: Added elaboration in place of bullet point.

> - ~~Scalability~~ ^Creating scripts and having logical control structures like loops provide all the tools you need to create new programs and commands. This isn't just a convenience feature - it allows you handle tasks simultaneously and automatically so that you can concentrate on the big picture.

> - Scriptability

JWG: This isn't saying anything we haven't both alluded to and stated explicitly.

> ~~- Scriptability~~

> - Simple design

> - Simple interface

JWG: These are vague and overlapping, both with each other and the other adjacent items on the list. I think they're better served by concrete arguments. Not satisfied with my addition. It's a little wordy and also manages to not explicitly explain that CLI commands can be composed together.

> ~~- Simple design~~

> ~~- Simple interface~~

> ^- In a GUI, the computer sorts information into windows, menus, buttons, etc. - to make it easier for a human operator to perform certain workflows. The command line takes a much simpler approach - to make it more flexible for a programmer to design new workflows. While there are many commands that do many things, on the command line, everything is controlled and reported by text.

> - Stable design: sometimes it is the only interface you have

JWG: Do we want topical titles on all of these? I can do that.

> - ^Stable design: sometimes it is the only interface you have^ The command line has been a part of computing for a long time. It is ubiquitous, even if it is often invisible to the end user. Because so many systems depend on it, it is stable, reliable, fast and lightweight. So lightweight, in fact, that you might be surprised at how many devices you can talk to through the command line. As cybersecurity specialist, it will be an important tool - sometimes the only tool you have.

> In summation, it allows you to do stuff faster than GUI and provides built in automation support.

JWG: 

> In summation, it allows you to ~~do stuff~~ ^work^ faster than ^a^ GUI^,^ ~~and~~ provides built^-^in automation^,^ ~~support~~ ^and you'll find it on almost any system^.





> ## Linux File System

> ### Hierarchy

> Linux folders and files are arranged like an upside down tree, where the slash `/` is called the root node, or beginning, of all your files in the entire computer. The root is the base of the tree and as you go down it keeps splitting into branches and leaves. The leaves would be a file and the branches are folders. This means that if you want to search the entire file system, you need to start at `/`

JWG: I think this could use a general rework and/or some illustrations to help. For now I'm just going to add a trailing period.

> Linux folders and files are arranged like an upside down tree, where the slash `/` is called the root node, or beginning, of all your files in the entire computer. The root is the base of the tree and as you go down it keeps splitting into branches and leaves. The leaves would be a file and the branches are folders. This means that if you want to search the entire file system, you need to start at `/`^.^

> ### `/` vs. logging in as root

> The root, signified by a `/` , is the beginning of your files. But you can also log in as the root user. When you do this, your home directory (where your files are typically saved) is in the folder `/root` not at, `/`. The `/root` folder is not to be confused with the slash (root) the beginning of all the files. ^OThe root user saves their files in `/root`, /just like if you were logged in as student you would typically save your files in `/home/student`.~~, whereas Othe root user saves their files in `/root`.~~

JWG: I think it's unnecessary to jump into this ambiguity in this manner. It's like we've sought out a confusing bit of UNIX trivia, not something that flows from educational content being presented in this scenario. Additionally, it seems incongruous to present this information as something students need to be warned of, but then assume that they are already familiar enough with the filesystem to know confidently where their own home directory is. I won't remove it, but I think it goes down easier with a little additional context provided before.

> ^In a Linux system, control over the root node is protected by restricting it to a single user. Naturally, early systems engineers chose to call this user `root`, which became a convention. Because they have control of the root node, and thus anything stored on the system at all, the root user became the de facto authority over most things security-related. With both the root user and root node being important parts of system operation, you'll come across ambiguities sometimes. For example:^

> The root, signified by ~~a~~ ^just^ `/`, is the beginning of ~~your~~ ^all the system's^ files. But ~~you can also~~ ^if you were to^ log in as the root user~~. When you do this~~, your home directory ~~(~~ ^-^where your files are typically saved ^-^ ~~)~~ ~~is in~~ ^would be^ the folder `/root`^,^ not ^the root node^~~at~~, `/`. The `/root` folder is not to be confused with the ~~slash (root)~~ ^`/`^ the beginning of all the files. Just like if you were logged in as ~~student~~ ^the user `student`^ you would typically save your files in `/home/student`, whereas the root user saves their files in `/root`.

> ### Important

> A root user is someone who has access to everything on the computer. They could even delete everything in a computer. It is best practices to disable root or use a VERY strong password. For example using numbers, letters, capitals, special symbols and a random sampling of each, and no dictionary words.

JWG: The first of several things presented as important or urgent that have no bearing on the task at hand. Does this serve the tone of the scenario? I tried to qualify it a little but I fear my addition was more of a tangent than anything else.

> A root user is someone who has access to everything on the computer. They could even delete everything ~~in a~~ ^on the^ computer. ~~It is~~ /Best practices ^are^ to disable root or use a VERY strong password~~.~~ ^(^for example using numbers, letters, capitals, special symbols and a random sampling of each, and no dictionary words^)^. ^When setting up your own systems, be aware of how the root user and privileges are configured and controlled. Some systems might not ask to set up credentials initially, leaving the root password set to a default value after install. That might be convenient for an attacker, but don't let it happen to a system of your own!^



> ## Commands 

> What is a command? Commands are executable programs that you can call from your command-line terminal. The most common place to look for ~~bash~~ ^shell^ commands is in the `/bin` folder. Let's get started right away and use two different commands.

> ### cd

> `cd` stands for "change directory", meaning to navigate to a new folder.
> Type each of the following. One at a time. Hitting enter after each

JWG: Punctuation.

> `cd` stands for "change directory", meaning to navigate to a new folder.
> Type each of the following~~.~~^,^ /one at a time~~.~~^,^ /hitting enter after each^:^

> ```sh
> cd /
> cd /root
> cd
> cd ../
> ```

> The first command sends you to the root of your entire file system.

> The second command sends you to the user root folder, but notice that you don't have permissions to that directory.

> The third command sends you to your home directory

JWG: While I'm trying not to make serious content edits right now I've seen enough logs where students spam cd or ls that the following seems like it might be a helpful point.

> The third command sends you to ^the default location,^ your home directory^, because no path was specified with the command.^

> The fourth sends you backwards (up) a level.

JWG: Aligning content to the list pattern. Tempted to expound further here but it would slow the pace of the exercise.

> The fourth ^command^ sends you backwards (up) a level. ^Why does it do that? `..`, pronounced "dot-dot", is a special shorthand meaning the parent of the directory at that point on the path. Similarly, `.` means the current directory. (Why would you need that? A full explanation would take too long at this point, but suffice to say that the `.` helps you specify a file that's in your current directory in cases where it would be ambiguous otherwise.)^

> TASK: `cd` to `/bin` then `cd` back to your home directory.

> ### ls

> `ls` "lists" the files and directories of where you are now.

JWG: I don't see anything to be gained by scoping the behavior of ls just to the current directory.

> `ls` "lists" ~~the~~ files and directories ~~of where you are now~~.

> Type

> ```sh
> ls
> ```

> <question 1>

> <question 2>

> There are parameters and options you can give a command. What if you wanted to list the permissions of a file and find hidden files? (Yes there are hidden files!)

> Now type

JWG: Grammar, punctuation.

> There are parameters and options you can give a command. What if you wanted to ^both^ list the permissions of a file and find hidden files? (Yes^,^ there are hidden files!)

> Now type^:^

> ```sh
> ls -la
> ```

> Then hit enter.

> That's a lot of info! What you see is all the files and folders in the folder you are at currently.

JWG: Maybe I'll have to roll this back but I'm going to make an executive decision here and say that if we're teaching serious Linux users, they can use proper vocabulary like "directory" without much handholding.

> That's a lot of info! What you see ~~is~~ ^are^ all the files and ~~folders~~ ^directories^ in the ^directory (folder) where^ you are ~~at~~ currently ^working^.

> - The first column is the type of file followed by permissions. `–` means a regular file. `d` is a directory (folder). `l` is a link. `rwx` are the permission for each file. `rwx` stands for `7` so `rwxrwxrwx` would be `777`. These correspond to binary. There are 3 bits. `000` would stand for `0`. `111` is `7`. `101` is `5`, etc. Each file has visible 3 permissions User, Group, Anyone.

JWG: Discussion of octal permissions representation is not relevant to this usage of ls, and of limited merit given most modern distributions of chmod support the symbolic permission notation. This might be a good place to refer to an external source since it isn't a necessary point to understand in order to complete the scenario.

> - The first column is ^a string of characters indicating^ the type of file followed by ^its^ permissions. ^A^ `–` ^at the beginning means a regular file. `d` is a directory (folder). `l` is a link. The rest of the string is either `-` or `r`, `w`, and `x`. `r` here stands for "read", `w` for "write" and `x` for "execute". `-` in the position of one of the letters means that type of permission is denied. Permissions can be set based on the user owning the file, users in the group owning the file, or all other users, and so the permission string repeats each `rwx` three times. (Finer control over permissions is possible, but those details are not displayed by `ls`.)^ ~~`rwx` are the permission for each file. `rwx` stands for `7` so `rwxrwxrwx` would be `777`. These correspond to binary. There are 3 bits. `000` would stand for `0`. `111` is `7`. `101` is `5`, etc. Each file has visible 3 permissions User, Group, Anyone.~~

> - The next column is the number of links or directories in the folder

> - The 3rd column is the user that owns the folder/file

> - The 4th column is the group that owns the folder/file

> - The 5th is the size of the file/folder

> - The 6th is the month day and time it was last edited/touched

> - And finally the file name

JWG: A little bit of cleanup. Also this is the first reference to touch. I'm tempted to remove it but for now I'll just format it so the it's obvious that the term corresponds to a command.

> - The ~~next~~ ^second^ column is the number of links or ^sub-^directories in the ~~folder~~ ^directory, if this file is a directory. (In Linux, we tend to think of all things as files; even directories are just a special type of file.)^

> - The ~~3rd~~ ^third^ column is the user that owns the folder/file^.^

> - The ~~4th~~ ^fourth^ ~~column~~ is the group that owns the folder/file^.^

> - The ~~5th~~ ^fifth^ is the size of the ~~file/~~folder^/folder.^

> - The ~~6th~~ ^sixth^ is the ~~month day~~ ^date^ and time it was last edited~~/~~^ (or `touch`ed).^

> - And finally^,^ the file name^ in the seventh column, on the far right.^




> ### Man Pages

> Man Pages is short for manual pages. These are text documents with lots of information on commands. Remember the command we did for listing our files? `ls`! Let's find that man page.

> Type

JWG: Just formatting.

> ^"^Man /pages^"^ is short for manual pages. These are text documents with lots of information on commands. Remember the command we did for listing our files~~?~~^,^ `ls`~~!~~^?^ Let's find that man page.

> Type^:^

> ```sh
> man ls
> ```

> and hit enter.

> Remember we typed `ls -la`? Let's learn what `-l` and `-a` is!

JWG: The informal grammar was bugging me and punctuation didn't fix the vibe.

> Remember ^how^ we typed `ls -la`? Let's learn what `-l` and `-a` ~~is~~ ^do^!



> #### -l

> To search inside a man page, you use a `/` . Now type `/-l` and hit enter. You will probably see the page move to the first occurrence found and on top of that you should see that `-l` was highlighted. To move around your search keep hitting `n` (stands for next) until you see `-l` highlighted to the left. This will be above `-L` Long listing stands for listing the items in a row as seen in figure 2

JWG: Trying to get the punctuation and voice more consistent. Also it seems like "figure 2" might have been an explicit thing at one time - do we need to add some sort of title to the ls -la example so that there's an anchor to refer back to?

> #### ^Find "^-l^"^

> To search inside a man page, you ^can^ use ~~a~~ `/`~~.~~^;^ ~~Now~~ type `/-l` and hit enter. You ~~will probably~~ ^should^ see the page move to the first occurrence ^of `-l`^ found and ~~on top of that you should see~~ that `-l` ~~was~~ ^is^ highlighted. ^You can jump to the next matching result by^ ~~To move around your search keep~~ hitting `n` (stands for ^"^next^"^)^.^ ^Press `n`^ until you see `-l` highlighted to the left~~.~~^;^ /this will be above ^the line for^ `-L`^.^ ^The^ /long listing ^option shows results with details in columns as seen in the earlier exercise.^ ~~stands for listing the items in a row as seen in figure 2~~

> #### -a

> Type `/-a` and hit enter. Hit `n` till you can't go any further. Now hit `b` (stands for back) until you find the entry for `-a` which is above `-A`. The man page is telling you that files that start with `.` like `.bashrc` (which are typically hidden) are now going to be displayed.

JWG: Trying to make this step more symmetric with the previous one.

> #### ^Find "^-a^"^

> Type `/-a` and hit enter. Hit `n` till you can't go any further. Now hit `b` (stands for back) until you find the entry for `-a` which is above `-A`. The ^explanation on the^ man page ^might be a little terse. Remember when we mentioned that files can be hidden? By default, `ls` ignores file names that start with `.`. The all option specifies^ ~~is telling you~~ that files that start with `.` like `.bashrc` (which are typically hidden) ~~are now going to~~ ^should^ be displayed.~~ 


> #### q

> When in a man page and you need to get out, just type `q`

JWG: Punctuation.

> When in a man page and you need to get out, just type `q`^.^

> TASK: Open the man page for `mv`. Can you give a brief description of what the command `mv` does?

> - If you don't see it highlighted, you may have typed something by mistake or your console colors may not be optimized. If you typed something by mistake, just retype `/-l` etc.

JWG: We have no other attempts at addressing console configuration, so there's effectively no way for a student to fix console colors if that is the problem here. Should it even be mentioned? Is this a problem that actually occurs in practice? Do students actually get hung up here with any consistency or do they manage to find the relevant text even without highlighting?

> - If you don't see it highlighted, you may have typed something by mistake^,^ or your console colors may not be ~~optimized~~^set up properly^. ~~If you typed something by mistake, just retype `/-l` etc.~~ ^Try retyping `/-l`.^

> <question 3>



> ### pwd

> `pwd` stands for "Print working directory" - it will tell you where you are within the filesystem.
> Now type in

> ```sh
> pwd
> ```
>  You should see something similar to `/home/yourusername`. To learn more type `man pwd` , then to get out of that page type `q`

JWG: Formatting, punctuation.

> `pwd` stands for "/print working directory" - it will tell you where you are within the filesystem.

> Now type ~~in~~^:^

> ```sh
> pwd
> ```

>  You should see something similar to `/home/yourusername`. To learn more type `man pwd` ~~,~~^.^ ^(Remember,^ ~~then to get out of that page~~ type `q` ^to exit when you're done with `man`.)^


> TASK: `cd` into your home directory and then type `ls` and you will see a directory called `follow_Me`. Travel as deep as that folder will go. When you get to the end there is a file whose name is a randomized number. Find that.

JWG: Not changing for now but I'd like to revisit the wording of "Travel as deep as that folder will go."

> TASK: `cd` into your home directory and then type `ls` and you will see a directory called `follow_Me`. Travel as deep as that folder will go. When you get to the end there is a file whose name is a randomized number. Find that.

> ### sudo

> Sometimes commands can only be run as a super user. This is when the command sudo comes to use (which stands for: superuser do). This gives unprivileged users access to privileged commands. The use of sudo in EDURange is restricted, however.

JWG: Minor touchup to spelling, punctuation. But why is it here? Wouldn't it be more meaningful/memorable if it were discussed relative to the other information about root? None of the points about privileged commands really get reinforced afterwards - are they making an effective impression on students? Also, this is the first use of the term superuser - should it be defined relative to root, since that already has been discussed? Further, isn't it a little too specific to say that use is just restricted in edurange? It's restricted in most systems. Should we mention the sudoers file, or that sudo attempts get logged for security?

> Sometimes commands can only be run as a ~~super user~~^superuser^. This is when the command ^`^sudo^`^ comes to use (which stands for: "superuser do"). This gives unprivileged users access to privileged commands. The use of ^`^sudo^`^ in EDURange is restricted, however.





> ## File Types

> Not all files appear as they really are. Just because you see a file that says, `imanimage.png` does not mean that it is an image. It could be a text file or a harmful file if executed! So... how do you protect yourself? One way is with the file command!

JWG: PNG is a less commonly seen file format for most users; adding some context to make it clear that the file extension is the clue suggesting it's an image.

> Not all files appear as they really are. Just because you see a file ~~that says~~^named^, `imanimage.png` does not mean that ~~it is an image~~^there is PNG image data inside^. It could be a text file^,^ or ~~a harmful file if executed~~ ^even contain harmful executable code^! ^File extensions are a convention for keeping things organized - not an enforced rule or a promise about what the file actually is. Whoever creates the file chooses its name and extension, however they like.^ So~~... how do you protect yourself~~^, how can you get more information on what a file actually contains^? One way is with the ~~file~~^`file`^ command!

> ### file

> To find out what a file really is regardless of its extension is file. Check out the man page. Give it a peruse by typing in man file. What type of options are there with file? Now let's test it. Type `q` to get out of the man page.

> There are 2 files in your Linux box in a folder at your home directory called `/toLearn` . One is called `cat.jpg` and the other is `dog.jpg`

> Both look like images to me! But if you type in `ls -l` you will notice that one is a lot larger in size than the other. One is about 25,000 bytes whereas the other is only about 20. Now let's see what is really going on.

JWG: Some weird grammar, missed quoting commands, etc.

> To find out what a file really is regardless of its extension^,^ ~~is file~~ ^try `file`^. Check out the man page~~. Give it a peruse by typing in man file~~ ^using `man file`^. What type of options are there with ~~file~~^`file`^? Now let's test it. Type `q` to get out of the man page.

> There are 2 files in ~~your Linux box in a folder at your home directory~~ ^a directory^ called `~~/~~toLearn`^, under your home directory^. One is called `cat.jpg` and the other is `dog.jpg`^.^

> Both look like ^JPEG^ images ~~to me!~~^, right?^ But if you type in `ls -l` you will notice that one is a lot larger in size than the other. One is about 25,000 bytes whereas the other is only about 20. ~~Now~~ /Let's see what is really going on.



> Type

> ```sh
> file dog.jpg
> ```

> You'll see something like, dog.jpg: ASCII text

> Now type

> ```sh
> file cat.jpg
> ```

> You'll see something like, cat.jpg: JPEG image data, Exif standard: TIFF image data, ... etc.

JWG: Formatting.

> Type^:^

> ```sh
> file dog.jpg
> ```

> You'll see something like^:

> ```sh
> user@GettingStarted$ file dog.jpg
> dog.jpg: ASCII text
> ```

> ^

> Now type^:^

> ```sh
> file cat.jpg
> ```

> You'll see something like^:

> ```sh
> user@GettingStarted$ file cat.jpg
> cat.jpg: JPEG image data, Exif standard: TIFF image data, ... etc.
> ```

> ... etc.^

> ### cat

> Now let's learn a new command, cat. cat prints out the text from a file.

> Type

JWG: Formatting. Won't for now, but I could add some info about the name and purpose of cat here to make this more in line with discussion of other commands.

> Now let's learn a new command, ~~cat~~^`cat`^. ~~cat~~^`cat`^ prints out the text from a file.

> Type^:^

> ```sh
> cat dog.jpg
> ```
> Go through to the end
> You should see something like:

> `meow I am a doggo`

JWG: Formatting.

> ```sh
> cat dog.jpg
> ```

> Go through to the end^.^ You should see something like:

> ```sh
> meow I am a doggo
> ```

> TASK: In your home directory there is a folder called `stuff`. Open that up and find out what file types are in there. One is a text file (ASCII). `cat` that and find the secret code inside.



> <question 4>


> ## Case Sensitivity/touch/echo/Angle Brackets

JWG: Just a little vocabulary change for now. But this is a real grab bag of a section - should this maybe be reorganized into other parts?

> ## Case Sensitivity~~/~~^,^ touch~~/~~^,^ echo~~/~~^, and^ ~~Angle Brackets~~^Input/Output Redirection^

> ### Case Sensitivity

> Case sensitivity means that HoW yoU labEL yoUR files matters. If you search for a file called hiya.docx, it would not be the same as finding a file, hiyA.docX.

JWG: Changing to a definition rather than an implied example. Is there room for discussion of other systems that are typically case sensitive/insensitive?

> Case sensitivity means that ~~HoW yoU labEL yoUR files matters~~^lower case characters are considered different than their upper case equivalents^. ^Most, but not all, Linux systems have case-sensitive file systems.^ If you search for a file called ^`^hiya.docx^`^, it would not be the same as finding a file, ^`^hiyA.docX^`^.

> ### touch

> `touch` is a command that ‘touches' a file. If the file exists it updates its modified date. If the file does not exist, then the file will be created with nothing in it. `man touch` to learn more.

JWG: Slight changes to wording.

> `touch` is a command that ‘touches' a file. If the file exists `touch` updates its modified date. If the file does not exist, then ~~the~~ ^an empty^ file will be created ~~with nothing in it~~ ^at that location^. `man touch` to learn more.

> ### echo

> `echo` will copy what you write to stdout (standard out, explained more later). You can use this in many different ways.

> Type

JWG: Relating this back to previously introduced concepts, name cleanup. I'd like to change "You can use this in many different ways." as well because the uses are not necessarily intuitive and I feel this kind of unquantified assertion can be discouraging to beginners.

> `echo` will copy what you write ^back^ to ^the terminal standard output^ ~~stdout~~ (~~standard out~~ ^stdout^, ~~explained more later~~ ^which we'll explain further below^). You can use this in many different ways.

> Type^:^

> ```sh
> echo "This is echoed"
> ```

> You will see that it was repeated back to you!

> ### Angle Brackets

> Angle Brackets are `>` `>>` `<` `<<` . They have many uses. `>` Will replace a file with what you input. If the file already existed `>` will delete everything in that file and replace it with what you sent it. In contrast if you use `>>` , this will append what you sent to the bottom of the file, leaving the rest of the file intact. Let's give it a try.

> Type

JWG: Vocabulary/formatting cleanup. Should we mention that < and << will be covered later?

> ### ~~Angle Brackets~~ Input/Output Redirection

> ^Redirection operators, written with /angle /brackets as^ `>` `>>` `<` ^and^ `<<`^are used to automatically copy the output of one file or command to the input of another^. They have many uses. `>` /will replace a file with what you input. If the file already ~~existed~~ ^exists,^ `>` will delete everything in that file and replace it with what you sent it. In contrast if you use `>>`, this will append what you sent to the bottom of the file, leaving the rest of the file intact. Let's give it a try.

> Type^:^

> ```sh
> echo "This is cool" > newfile
> cat newfile
> ```

> Now type

JWG: Formatting.

> Now type^:^

> ```sh
> echo "This is cool too" > newfile
> cat newfile
> ```

> You can see that `>` will replace any text with what you send it. While `>>` will append to a file

> Type

JWG: Formatting, punctuation.

> You can see that `>` will replace any text with what you send it~~.~~^,^ /while `>>` will append to a file^.^

> Type^:^

> ```sh
> echo "This is another thing" >> secondfile
> echo "Hello World" >> secondfile
> cat secondfile
> ```

> Now let's combine the two files.

> Type

JWG: Formatting.

> Type^:^

> ```sh
> cat newfile >> secondfile
> cat secondfile
> ```

> You can see the newfile appended to the end of secondfile whereas if you cat newfile it will still only have what we added to it earlier.

JWG: Punctuation, grammar. Some vocabulary changes might be good (appended is kind of uncommon).

> You can see the ^contents of^ newfile appended to the end of secondfile whereas if you ~~cat~~^`cat`^ newfile it will still only have what we ~~added~~^wrote^ to it earlier.

> TASK: There is a folder in your home directory called `textfiles`. There are three files, append them all to a new file called, `alltogether.txt` in your personal directory. (Your home directory)

JWG: Punctuation, grammar, vocabulary.

> TASK: There is a ~~folder~~^directory^ in your home ~~directory~~ called `textfiles`. ~~There~~^Inside^ are three files~~,~~^;^ append them all to a new file called~~,~~ `alltogether.txt` in your ~~personal directory. (Your~~ home directory~~)~~^.^

> The tip below is NOT required but only if you want a harder task!

> There are many ways to accomplish this in one line, here is a hint for one way, type

> `echo "one"; echo "two"; echo "three";`

JWG: Original had weird grammar, rewrite was easier than direct corrections.

> ~~The tip below is NOT required but only if you want a harder task!~~

> ~~There are many ways to~~ ^Optionally, for an extra challenge, there are ways to^ accomplish this in one line~~,~~. /Here is a hint for one way ^to do it.^~~,~~ /Type^:^

> `echo "one"; echo "two"; echo "three"~~;~~`

> One of the most useful tricks you can use angle brackets for is suppressing error messages. If you want to suppress all errors that may result from a command, add '2>/dev/null' to the end of your command. Ex: "find . filename 2>/dev/null". To learn more about what the number 2 stands for there, and what /dev/null is, read this reference on tty streams: <link TODO>

JWG: I would like to come back to this, both to pick an external resource and also to add some more info to distinguish this part from the preceding task. Got rid of the exemplary qualifier because this is actually a pretty boring trick, and most students won't have seen explosions of output where redirecting error output actually helps. I think we can do a better job at elaborating the points here than I would expect from a reference on TTY. Problem though; find hasn't been introduced yet, so we don't have a great example case at hand.

> One ~~of the most~~ useful tricks you can ~~use angle brackets for~~ ^do with redirection operators^ is suppress~~ing~~ error messages. ^Say you have a command that produces lots of output, like searching through a big directory with `find`, and sometimes that command produces errors, for example when `find` tries to search a directory for which you don't have permissions.^ If you want to ^just focus on the normal output, and^ suppress all errors that may result ~~from a command~~, add '2>/dev/null' to the end of your command. ~~Ex~~^For example^: "find . filename 2>/dev/null". To learn more about what the number 2 stands for ~~there~~, and what /dev/null is, read this reference on tty streams: <link TODO>


> <question 5>



> ## vim, Regular expresssions, and find

> ### vim

> vim is a program that is used to edit files, and will hopefully be your new best friend! There are different editors out there for example, nano and emacs. To create a file just type

JWG: Editorial comment - this is cruel. Also we're not showing how to use other editors, do they really belong here with such fleeting mentions?

> ~~vim~~^`vim`^ is a program that is used to edit files, and ~~will~~ hopefully ^it will^ be your new best friend! ~~There are different editors out there for example, nano and emacs.~~ To create a file ^with `vim`^ just type^:^

> ```sh
> vim mynewfile.txt
> ```

> Or

> ```sh
> vim thisisfun
> ```

JWG: We haven't covered exiting vim yet, so we shouldn't expect students to be able to invoke it twice while following the directions in order. Do we want them specifically to open the existing file?

> ~~Or

> ```sh
> vim thisisfun
> ```~~

> To edit a file that is already created it's the same procedure, just make sure not to misspell it or you'll create a new file with that spelling.

JWG: Add some qualified language for clarity.

> To edit a file that is already created it's the same procedure~~,~~ ^-^ just make sure not to misspell ~~it~~ ^the file's name in the command^ or you'll create a new file with that spelling.

> Once you are in vim the main key strokes to editing a file are:

JWG: Formatting, front loading some information about how vim differs from GUI text editors. Do I mention less used vim modes? What mode vim starts in by default?

> ^`vim` works a little different than editors or word processors you may have encountered before. `vim` has two "modes"; one for reading and scrolling through a file called "command mode", and another for making changes to the file called "insert mode". Some keystrokes are only available in a certain mode, or do different things according to which mode you're in. ^ Once you are in ~~vim~~^`vim`^ the main keystrokes to editing a file are:

> - `i` - This puts you in edit mode to type and delete text like you normally would

> - `esc` - Hitting the escape key will take you out of edit mode. `:w` - These keystrokes will save the file. `w` stands for write. `:q!` - To quit without saving. Did you edit a file and don't want to commit that change? These keystrokes will exit vim and NOT save your file.

> - `:q` - These keystrokes will quit the vim program. You can also do `:wq` to save the file and quit right away. `:q` will not work unless you have saved your file or you have made no changes what-so-ever.

> `dd` - When you are NOT in edit mode this will delete an entire line. (Make sure your cursor is on the line you want to delete).

> `u` - If you make changes that you didn't mean to, you can press `u` for 'undo' - And if you undo too many things you can press Ctrl+R to 'redo'

> `0` - zero will take you to the beginning of a line

> `$` - will take you to the end of a line

JWG: Punctuation, vocabulary.

> - `i` - This puts you in ~~edit~~ ^insert^ mode to type and delete text like you normally would^.^

> - `esc` - Hitting the escape key will take you out of ~~edit~~ ^insert^ mode. 

> ^-^ `:w` - ~~These~~^This^ keystroke~~s~~ will save the file. `w` stands for write.

> ^-^ `:q!` - To quit without saving. Did you edit a file and don't want to commit that change? ~~These~~^This^ keystroke~~s~~ will exit ~~vim~~^'vim'^ and NOT save your file.

> - `:q` - ~~These~~^This^ keystroke~~s~~ will quit ~~the vim program~~^`vim`^. ~~You can also do `:wq` to save the file and quit right away.~~ `:q` will not work unless you have saved your file or you have made no changes what-so-ever. ^You can also do `:wq` to save the file and quit right away.^

> `dd` - When you are ^in command mode (^NOT in ~~edit~~ ^insert^ mode^)^ this will delete an entire line. ~~(~~Make sure your cursor is on the line you want to delete~~)~~.

> `u` - If you make changes that you didn't mean to, you can press `u` for 'undo'^.^ ~~-~~ And if you undo too many things you can press ~~Ctrl+R~~^`ctrl+r`^ to 'redo'^.^

> `0` - ^A^ zero will take you to the beginning of a line^.^

> `$` - ^The dollar sign^ will take you to the end of a line^.^

> There is a LOT that vim can do but we won't list it all here. Do a search on the internet to learn more! You can also check out a vim command cheat sheet, here and here. But at the end of this lesson will be a couple more commands that you will find to be amazingly helpful! You can also check out vimtutor:

> ```sh
> vimtutor
> ```

JWG: External links are missing/broken. We should have a larger discussion on which external resources we really want to use (and can expect to have longevity/not change URLs) and which things we should create as our own documentation/copy.

> There is a LOT that vim can do^, too much to^ ~~but we won't~~ list it all here. ~~Do a search on the internet to learn more! You can also check out a vim command cheat sheet, here and here.~~ ~~But at~~^By^ the end of this lesson ^we^ will ~~be a couple~~ ^will introduce a few^ more commands that you will find to be ~~amazingly~~ helpful~~!~~^.^ ^Do a search on the internet to learn more! `vim` is a popular and widely used tool, and there are many resources on it, even whole books.^ You can also check out ~~vimtutor~~^`vimtutor`, a command line tutorial that comes with most `vim` installs^:

> ```sh
> vimtutor
> ```

> TASK: In your home directory in a folder called `editme` there is a file called `editme.txt`, open that up in vim. Delete lines 4 and 5 and add 2 more lines of anything you would like at the end of the file. Don't forget to save.

JWG: Punctuation.

> TASK: In your home directory ~~in~~^there is^ a folder called `editme`^, and underneath^ there is a file called `editme.txt`~~,~~ ^.^ /Open that up in ~~vim~~^`vim`^. Delete lines 4 and 5 and add ~~2~~^two^ more lines of anything you would like at the end of the file. Don't forget to save.

> ### Regular Expressions

> Regular expressions are used to help you find something on your computer and can be used in programming to enhance your programs. There are a LOT of websites out there that teach you all about it but the gist is that you can use symbols like a `*` to mean something when parsing through text. For example the `*` is a wild card. Let's say I wanted to find a file with the word spekter in it. But there could be other text before and after the word spekter. So I could say search for, spekter. This means, search for spekter and I don't care if there is anything else before or after.

> To learn about how powerful regular expressions are check out these sites:

> [regular expressions 1](https://regexone.com)

> [regular expressions 2](https://regexr.com)

JWG: This is tough, I need to break down what's being said here. Definition, synopsis, focus on the * wildcard as it's what gets used in the subsequent task. I'd like to replace the subsequent external references because I don't think they're reliable for our use, but I haven't found a good replacement yet.

> Regular expressions are used to ^search text. They can^ help you find something on your computer and can be used in ~~programming to enhance~~ your programs ^to make handling textual data easier^. ~~There are a LOT of websites out there that teach you all about it but the gist is that you can use symbols like a `*` to mean something when parsing through text.~~ ^Like 'vim' earlier, regular expressions (or "regex") are a topic so big they have their own dedicated guides. For now we'll just cover one function of a regular expression: the "*" ("star") wildcard.^ ~~For example the `*` is a wild card.~~ ^To use a regular expression, the expression is compared to a piece of text. The regex is a string of text too; some symbols mean what they literally represent, like alphanumeric characters, while other special characters or substrings in the regex (often punctuation characters) have dynamic meanings, like the `*` wildcard. In the case of `*`, it means that this part of the regex can match any string.^ Let's say I wanted to find a file with the word ~~spekter~~^`spekter`^ in it~~.~~ ^,^/but there could be other text before and after the ~~word spekter~~ ^literal characters `specter`^. ~~So I could say search for, spekter.~~ ^This is the classic use for the `*` wildcard. Using `*`, I could search using the regex `*spekter*`.^ This means, ^"Match zero or more of any character, then match the literal string 'spekter', then match zero or more of any character."^ Or more casually,^ ^"^/Search for ~~spekter~~ ^'spekter'^ and I don't care if there is anything else before or after.^"^

> ^There are other wildcards besides from the `*` that do different things, such as to match a single character, and you can go further to mix the way wildcards work with specific selections of characters or even substrings.^ To learn about how powerful regular expressions are check out these sites:

> [regexone.com](https://regexone.com)

> [regexr.com](https://regexr.com)

> ### find

> This leads us to find. find is a very helpful tool that you can use to find things on your computer. Take a moment to peruse the man page for find. (man find) Get an idea of how it is used.

> An example as given earlier:

> ```sh
> find . -type f -iname *spekter*
> ```

JWG: This example is explicitly given earlier, right? It's more alluded to. Changing some wording around that - maybe it's excess but I feel self-conscious about find being introduced this late, even though we mention it obliquely before. I'll propose it rather than add it at this pass - change the example paths so that they demonstrate the root as well as short and long paths relative to root. It isn't yet introduced at all, but this would also be a natural place to reinforce understanding of the ~/ shorthand for paths relative to the home directory. Manipulating relative paths is an important concept and the home path is the natural place to do it when teaching CLI.

> This leads us to ~~find~~^`find`^. ~~find~~^`find`^ is a very helpful tool that you can use to find things on your computer. Take a moment to peruse the man page for ~~find~~^`find`^. (~~man find~~^`man find`^) Get an idea of how it is used.

> An example as ~~given~~^discussed^ earlier:

> ```sh
> find . -type f -iname *spekter*
> ```

> - What you see is the command find. The next `.` is telling us where we want to find. It's the path. The dot means, search in this location where I am at. We could also type in `/Documents` or a full path from the root. Where ever you need to search.

> - The parameter `-type` is telling find that you specifically want to find a type of object, in this case, `f` stands for a regular file.

> - `-iname` is telling the name of the file we are looking for. You can also use `-name` but `-iname` is case insensitive. This means that my search will pull up, SpeKter as well.

> - Lastly, the `*`'s on either side again tell find that I want everything with spekter in it, regardless of what is around it. If I did not add that, my find will pull up nothing.

JWG: Some basic styling consistency. I'd like to introduce the term flag/option here when discussing parameters, especially since students almost certainly encountered the term when reading all those man pages. The ways in which different commands specify their options and optional parameters can be confusing, I think it could bear more explanation.

> - What you see is the command ~~find~~^`find`^.^

> ^ The ~~next~~ `.` ^parameter is a path that tells `find`^ ~~is telling us~~ where we want to ^search^ ~~find.~~^; in this case^ /it's the ~~path~~ ^current working directory^. ^(Remember ^/the dot ~~means, search in this location~~ ^is shorthand for the directory^ where ~~I am at~~ ^you are^. We could also type in `/Documents` or a full path from the root ^`/`^. ~~Where ever~~^Wherever^ you need to search.

> - The parameter `-type` ~~is telling find~~ ^tell `find`^ that you ~~specifically~~ want to find a ^specific^ type of object~~,~~^.^ /In this case, ^the following parameter^ `f` stands for a regular file.

> - `-iname` is telling ^`find` to search based on^ the name of the file we are looking for. You can also use `-name` but `-iname` is case insensitive. ^We touched on case sensitivity earlier. A case insensitive search for `spekter` will return results for 'SPEKTER' and 'SpeKter' as well as just 'spekter'.~~This means that my search will pull up, SpeKter as well.~~

> - Lastly, the `*`~~'~~s on either side again tell ~~find~~`find` that ~~I~~^we^ want everything with ~~spekter~~ `spekter` in it, regardless of what is around it. If I did not add that, my ~~find~~^`find`^ ~~will~~ ^might^ pull up nothing.

> TASK: Hidden throughout your home directory are image files with the name, `edurange`. Take your skills and find all 6. Create a new file in your home directory and put the location and type of each in that file. Remember there are many types of file images. Png, jpg, jpeg, and gif to name the widely used ones.

JWG: Adding a little clarification about file extensions. Some punctuation/formatting cleanup. In the context of vernacular use, file extensions can be treated as if they were acronyms when not being used in the context of a quoted or otherwise literal use such as in a filename. Also this task doesn't exactly correspond to question 6 - this didn't strike me when I was doing the scenario, but now I want to ask, does the file with the location/type for the files ever get examined? Or is it just for reference with respect to the following question?

> TASK: Hidden throughout your home directory are image files with the ~~name,~~ ^text^ `edurange` ^in their names^. ~~Take~~ ^Use^ your skills ~~and~~ ^to^ find all 6. Create a new file in your home directory and put the location and type of each ^image^ in that file. Remember there are many types of ^image file types^ ~~file images.~~^:^ /PNG, ~~jpg,~~ /JPEG, and /GIF to name ~~the widely used ones~~ ^some common ones^. ^Some file extensions can refer to the same file type. For instance, JPEG files may appear with a `.jpg` suffix as well as `.jpeg`. At one time, some operating systems having limits on the length of file extensions, but today most systems can recognize both long and short file extensions.^


> <question 6>



> ## More Commands

> ### mv

> `mv` is used to move a file from one location to another, or to rename a file. /Type `man mv`
> to learn more.

> ### cp

> `cp` is used to copy a file to a new location. Type `man cp` to learn more.

> ### less

> less is more. The command less is used to open larger files, page by page. It allows you more tools to read a file in an organized fashion.

JWG: I appreciate the entendre here but it's just not appropriate for our target audience.

> ~~less is more.~~  The command ~~less~~^`less`^ is used to open larger files, page by page. It allows you more tools to read a file in an organized fashion ^than you might have just by scrolling through your terminal output^. ^`less` and other "pager" programs like it date back to time when memory for terminal scroll back was limited or not available at all. `less` remains a useful tool when working with files on the command line. Incidentally, many of its advanced search features are similar to those found in `vim`.^

> ### cowsay

> cowsay is probably one of the best commands... ever. Well maybe not ever, but it is fun!

> ```sh
> cowsay "this is fun"
> ```

> ### fortune

> fortune gives you, well, a fortune! Go ahead give it a whirl!

JWG: I like this part a lot so I'm taking a little more editorial freedom than I would otherwise. The relationship of fortune and cowsay is clearer if they're introduced in the other order. We're near the end of the lesson, and this is an easy moment to encourage the student to see what's over the horizon.

> ^O### fortune

> `fortune` gives you, well, a fortune! Go ahead give it a whirl!^

> ^
> ```sh
> fortune
> ```
> ^

> ### cowsay

> `cowsay` ~~is probably one of the best commands... ever. Well maybe not ever,~~ ^may not be the most useful command,^ but it is fun! ^See for yourself:^

> ```sh
> cowsay "this is fun"
> ```

> ~~O### fortune

> fortune gives you, well, a fortune! Go ahead give it a whirl!~~

> ### Piping

> Piping is a new concept but stick with me on this one. When you give input to a command it is considered a standard in (STDIN). In other words it is data that is fed to a program/command. Whereas when you see something printed out back to you it is using standard out (STDOUT). A pipe, also recognized as `|` is used when you want something that is a STDOUT to then be used as the STDIN. To understand this we will use a fun example.

> Remember fortune? If we just type fortune we get a fortune back. That fortune we get back is a STDOUT. But when we use cowsay we type something for the cow to say, which is STDIN. So we can use a pipe to take our fortune and have the cow say it!

JWG: Changing the presentation a little - my hope is that students will imagine the concept of piping before we explicitly identify it.

> Can you see where we're going with this? ~~Piping is a new concept but stick with me on this one.~~ When you give input to a command^, that input goes to something called^ ~~it is considered~~ a standard in (STDIN). ~~In other words it is data that is fed to a program/command.~~ ^Remember in Linux everything is a file - so the command can read the input from the standard in just like it can read any other file.^ ~~Whereas~~ ^Similarly,^ when you see something printed out back to you, it is using standard out (STDOUT). ^

> ^ A pipe, ~~also recognized as `|` is used when you want something that is a STDOUT to then be used as the STDIN. To understand this we will use a fun example.~~ ^written `|`, takes the STDOUT from the command to its left, and sends that to the STDIN of the command to its right. Pipes allow us to connect one command to another without redirecting to files in between.^

> Remember ~~fortune~~^`fortune`^? ~~If we just type fortune we get a fortune back.~~ That fortune we get back is ~~a~~ ^on the command's^ STDOUT. ~~But~~ ^And^ ~~when we use cowsay~~`cowsay` ^needs us to^ ~~we~~ type something for the cow to say, which ^comes to it on its^ ~~is~~ STDIN. So ~~we can use a pipe to take our fortune and have the cow say it!~~ ^now we can do:^

> ```sh
> fortune | cowsay
> ```

JWG: Just little coda. Could try to make a joke here, not prepared to workshop it right now though.

> ^You might not use `fortune` or `cowsay` much in your security work, but pipes will be unavoidable.^

> ### More vim

> There are a few more really useful commands I would like to teach you about vim.

> If you want to open up multiple files at the same time you can do:

> ```sh
> vim fileone filetwo.c filethree.h filefour.cc
> ```

> Or you can open up another file or create a new file while you are still in vim with:

> ```sh
> :e anotherfile.js
> ```

> And you can jump from file to file with the `:b` keystrokes and using tab to go through which file you would like to edit next.

JWG: Do we really need these, here or at all? Just going to tidy them up.

> ### More vim

> There are a few more ~~really~~ useful commands ~~I would like to teach you about vim~~ in `vim`.

> If you want to open up multiple files at the same time you can do:

> ```sh
> vim fileone filetwo.c filethree.h filefour.cc
> ```

> ~~Or~~ /Yyou can ^also^ open up another file or create a new file while you are still in ~~vim~~^`vim`^ with:

> ```sh
> :e anotherfile.js
> ```

> ~~And~~ ^With multiple files open,^ you can jump from file to file with the ~~`:b`~~ `:n` and `:prev` keystrokes ~~and using tab to go through which file you would like to edit next~~.



> ## Final Mission

> Here at CyberSec you have been well trained recruit, now let's put your training to test! This is a real mission of the utmost importance. Complete this and you are assured a spot on our team.

> TASK: Our intelligence has told us that somewhere in your computer is an image that is vital to our company. This image has a weird name but we know for certain that it contains the word `cowFJS` in it. This file is somewhere on the system, but it is NOT in your home directory. Through our sources we also know that there is ANOTHER file in that folder. COPY both the image and second file to your home directory in a new folder, called `final-mission`. Then create a new file in the folder, `final-mission`, called `cowsay.file` with the contents of the cowsay man file in it.

JWG: I feel this could use a tonal rewrite but I don't feel comfortable tackling that at the moment. It snaps back so hard to the fictional element - which really is not explored or reinforced at all during the instructional portion - it really doesn't belong here in this form. There are some opportunities to add more levity to the instructions through the fiction, but it will be hard to maintain that prose in the future unless the team happens to have a writer at the time. Also this is a place where we could do verification of the `~/` home directory shorthand if we wanted to add that.

> Here at CyberSec you have been well trained^,^ recruit~~,~~^.^ /Now let's put your training to test! This is a ~~real~~ mission of the utmost importance. Complete this and you are assured a spot on our team.

> TASK: Our intelligence ~~has told us~~ ^indicates^ that somewhere in your computer is an image ^file^ that is vital to our ~~company~~^organization^. This image has a weird name ^-^ ~~but~~ we know for certain that it contains the word `cowFJS` in it. ~~This~~ The file is somewhere on ~~the~~^this^ system, but it is ~~NOT~~^_not_^ in your home directory. Through our sources we also know that there is ~~ANOTHER~~^another crucial^ file in that folder. ~~COPY~~^Copy^ ~~both~~ ^_both_^ the image and second file to ~~Oyour home directory in~~ a new folder ^Oin your home directory^, called `final-mission`. ~~Then~~ ^Finally,^ create a new file ^Ocalled `cowsay.file`^ in the folder~~,~~ `final-mission`, ~~called `cowsay.file`~~ with the contents of the ~~cowsay~~^`cowboy`^ man file in it.



> <question 7>




# Draft Version

# Getting Started

## Welcome to Cybersec

### Your Briefing

Congratulations and welcome to CyberSec. As an intern you will need to complete this training on how to use the command line. You may need to strengthen your command line skills before you can complete the other parts of your training. Remember, this world is being controlled by malicious influences and we must learn to protect ourselves from their invasive attacks. We must protect our data. This is why you are here; to protect yourself, your organization and your community. This is the beginning - it all starts here, with a terminal command prompt.

### How to Connect

Use the credentials and IP address provided on the scenario page to SSH into the exercise. SSH is an important network protocol that is used in most of our scenarios, so you need some minimal knowledge on how to use it on your OS.



## Using the Terminal Commands in the Linux shell

When using your computer (Mac, Linux, Windows), you often need to interact with the operating system, e.g. the file system.
A shell is a program that allows you to interact with the OS in text mode, also called the command line or CLI.

Graphical user interfaces (GUI) are generally designed to not let the user make a mistake. However, they can sometimes restrict the user beyond that requirement. Text-based interfaces often allow you to make more mistakes, but they give you more freedom.
To get into the guts of your computer and really learn how to control it we will learn how to use the command line through a terminal. Learning to use the command line is your first goal in this adventure.

More reasons why you should you learn the command line:

- You gain greater control over the system (computer) because you have more options.

- You can script repetitive tasks. A GUI interface just doesn't have the option to loop.

- Just like keyboard shortcuts in a GUI, the command line is quick to use. Anything from starting a program to searching for files is faster and easier through the command line once you are comfortable with it.

- Creating scripts and having logical control structures like loops provide all the tools you need to create new programs and commands. This isn't just a convenience feature - it allows you handle tasks simultaneously and automatically so that you can concentrate on the big picture.

- In a GUI, the computer sorts information into windows, menus, buttons, etc. - to make it easier for a human operator to perform certain workflows. The command line takes a much simpler approach - to make it more flexible for a programmer to design new workflows. While there are many commands that do many things, on the command line, everything is controlled and reported by text.

- Stable design: sometimes it is the only interface you have. The command line has been a part of computing for a long time. It is ubiquitous, even if it is often invisible to the end user. Because so many systems depend on it, it is stable, reliable, fast and lightweight. So lightweight, in fact, that you might be surprised at how many devices you can talk to through the command line. As cybersecurity specialist, it will be an important tool - sometimes the only tool you have.

In summation, it allows you to work faster than a GUI, provides built-in automation, and you'll find it on almost any system.





## Linux File System

### Hierarchy

Linux folders and files are arranged a tree structure, where the root node is the beginning of a path to any file in the entire file system. The root node is typed as the slash `/`. The leaves of the tree are the individual files. This means that if you want to search the entire file system, you need to start at `/`.

### root has more than one meaning

In a Linux system, control over the root node is protected by restricting it to a single user. Early systems engineers chose to call this user `root`, which became a convention. Because this user has control of the root node, and thus anything stored on the system at all, the root user became the de facto authority over most things security-related. (On Windows, this user is instead called administrator by default, but the name can be changed.)

With both the root user and root node being important vocabulary for system administration, you'll come across ambiguities sometimes. The root, signified by just `/`, is the beginning of all the system's files. But if you were to log in as the root user, your home directory - where you can save files - would be the folder `/root`, not the root node, `/`. The `/root` folder is not to be confused with the `/`, the beginning of the path to all the files.

### Important

A root user is someone who has access to everything on the computer. They could even delete everything on the computer. Best practices are to disable root login or use a _very_ strong password (for example using numbers, letters, capitals, special symbols and a random sampling of each, and no dictionary words). When setting up your own systems, be aware of how the root user and privileges are configured and controlled. Some systems might not ask to set up credentials initially, leaving the root password set to a default value after install. That might be convenient for an attacker, but don't let it happen to a system of your own!



## Commands 

What is a shell command? Commands are executable programs that you can call from your command line terminal. The most common place to look for shell commands is in the `/bin` folder. Let's get started right away and use two different commands.

### `cd`

`cd` stands for "change directory", meaning to navigate to a new folder.

Type each of the following, one at a time, hitting enter after each:

```sh
cd /
cd /root
cd
cd ../
```

The first command sends you to the root of your entire file system.

The second command sends you to the root user's home directory, but notice that you don't have permissions to `cd` to that directory.

The third command sends you to the default location, your home directory, because no path was specified with the command.

The fourth command sends you backwards (up) a level. Why does it do that? `..`, pronounced "dot-dot", is a special shorthand meaning the parent of the directory at that point on the path. Similarly, `.` means the current directory. (Why would you need that? A full explanation would take too long at this point, but suffice to say that the `.` helps you specify a file that's in your current directory in cases where it would be ambiguous otherwise.)

TASK: `cd` to `/bin` then `cd` back to your home directory.

### `ls` and file access control

`ls` "lists" files and directories.

Type:

```sh
ls
```

<question 1>

<question 2>

There are parameters and options you can give a command to change how it behaves. What if you wanted to both list the permissions of a file and find hidden files? (Yes, there are hidden files!)

Now type:

```sh
ls -la
```

Then hit enter.

That's a lot of info! What you see are all the files and directories in the directory (folder) where you are currently working.

- The first column is a string of characters indicating the type of file followed by its permissions. A `–` at the beginning means a regular file. `d` is a directory (folder). `l` is a link. The rest of the string is either `-` or `r`, `w`, and `x`. `r` here stands for "read", `w` for "write" and `x` for "execute". `-` in the position of one of the letters means that type of permission is denied. Permissions can be set based for the user owning the file, users in the group owning the file, or all other users, and so the permission string repeats each `rwx` three times. (Finer control over permissions is possible, but those details are not displayed by `ls`.)

- The second column is the number of links or sub-directories in the directory, if this file is a directory. (In Linux, we tend to think of all things as files; even directories are just a special type of file.)

- The third column is the user that owns the folder/file.

- The fourth is the group that owns the folder/file.

- The fifth is the size of the folder/file.

- The sixth is the date and time it was last edited (or `touch`ed).

- And finally, the file name in the seventh column, on the far right.

#### globbing with `ls`

If there are a lot of files in a directory, it can be useful to restrict what `ls` looks at to a subset that match a pattern. This is called globbing. For example, if you are only interested in files with the extension `.jpg`, you can use:

```sh
ls *.jpg
```

This will be discussed in detail below.

### Man Pages

"Man pages" is short for manual pages. These are text documents with lots of information on commands. Remember the command we did for listing our files, `ls`? Let's find that man page.

Type:

```sh
man ls
```

and hit enter.

Remember how we typed `ls -la`? Let's learn what `-l` and `-a` do!



#### Find "-l"

To search inside a man page, you can use `/`; type `/-l` and hit enter. You should see the page move to the first occurrence of `-l` found and that `-l` is highlighted. You can jump to the next matching result by hitting `n` (which stands for "next"). Press `n` until you see `-l` highlighted at the beginning of the line; this is where the option is defined and will be above the line for `-L`. The "long" listing option shows results with details in columns as seen in the earlier exercise.

If you don't see it highlighted, you may have typed something by mistake, or your console colors may not be set up properly. Try retyping `/-l`.

#### Find "-a"

Type `/-a` and hit enter. Hit `n` till you can't go any further. Now hit `b` (which stands for "back") until you find the entry for `-a` which is above `-A`. The explanation on the man page might be a little terse. Remember when we mentioned that files can be hidden? By default, `ls` ignores file names that start with `.`. The "all" option specifies that files that start with `.` like `.bashrc` (which are typically hidden) should be displayed.


#### `q`

When in a man page and you need to get out, just type `q`.

TASK: Open the man page for `mv`. Can you give a brief description of what the command `mv` does?

<question 3>

### Tip: command and file name completion

If you are typing a long filename or path, you can hit tab, and the shell will try to complete it. If the completion is not unique, the shell will only complete to the point of ambiguity. And unlike auto-correct, tab completion only happens when you ask for it.

A note on filenames: Using spaces in a filename does not play well with the shell because the shell will try to interpret space-separated strings as separate names or command parameters. There are various solutions to handle this, including tab completion, but it is better not to create the problem in the first place.


### `pwd`

`pwd` stands for "print working directory" - it will tell you where you are within the filesystem.

Now type:

```sh
pwd
```

You should see something similar to `/home/yourusername`. To learn more type `man pwd`. (Remember, type `q` to exit when you're done with `man`.)


TASK: `cd` into your home directory and then type `ls` and you will see a directory called `follow_Me`. Travel as deep as that folder will go. When you get to the end there is a file whose name is a randomized number. Find that.

### `sudo`

Access to some commands and files may need to be restricted, but as we said logging in as root gives the user permissions to do anything. The way to manage this safely is with sudo (which stands for "superuser do"). This gives unprivileged users access to privileged commands. The use of `sudo` is usually restricted to a small number of users referred to as superusers.




## File Types

Not all files appear as they really are. Just because you see a file named `imanimage.png` does not mean that there is PNG image data inside. It could be a text file, or even contain harmful executable code! File extensions are a convention for keeping things organized - not an enforced rule or a promise about what the file actually is. Whoever creates the file chooses its name and extension, however they like. So, how can you get more information on what a file actually contains? One way is with the `file` command!

### `file`

To find out what a file really is regardless of its extension, you could examine the bytes, but `file` can often do this for us automatically. Check out the man page using `man file`. What type of options are there with `file`? Now let's test it. Type `q` to get out of the man page.

There are two files in a directory called `toLearn`, under your home directory. One is called `cat.jpg` and the other is `dog.jpg`.

Both look like JPEG images, right? But if you type in `ls -l` you will notice that one is a lot larger in size than the other. One is about 25,000 bytes whereas the other is only about 20. Let's see what is really going on.



Type:

```sh
file dog.jpg
```

You'll see something like:

```sh
user@GettingStarted$ file dog.jpg
dog.jpg: ASCII text
```

Now type:

```sh
file cat.jpg
```

You'll see something like:

```sh
user@GettingStarted$ file cat.jpg
cat.jpg: JPEG image data, Exif standard: TIFF image data, ... etc.
```

... etc.

### `cat`

Now let's learn a new command, `cat`. `cat` prints out the text from a file.

Type:

```sh
cat dog.jpg
```

Go through to the end. You should see something like:

```sh
meow I am a doggo
```

TASK: In your home directory there is a folder called `stuff`. Open that up and find out what file types are in there. One is a text file (ASCII). `cat` that and find the secret code inside.



<question 4>


## Case Sensitivity, `touch`, `echo`, and Input/Output Redirection

### Case Sensitivity

Case sensitivity means that lower case characters are considered different than their upper case equivalents. Most, but not all, Linux systems have case-sensitive file systems. If you search for a file called `hiya.docx`, it would not be the same as finding a file, `hiyA.docX`.

### `touch`

`touch` is a command that "touches" a file. If the file exists `touch` updates its modified date. If the file does not exist, then an empty file will be created at that location. As always, `man touch` to learn more.

### `echo`

`echo` is a simple and versatile command. It can evaluate an expression and write it to the terminal standard output (STDOUT, which we'll explain further below). You can use this in many different ways. A simple example is where the expression is a string literal.

Type:

```sh
echo "This is echoed"
```

You will see that it was repeated back to you!

### Input/Output Redirection

Redirection operators, which are binary operators, are written with angle brackets as `>`, `>>`, `<` and `<<` are used to automatically write the output of a command to a file or a file to standard input (STDIN) of a command. They have many uses. `>` will replace a file with what is output by the left hand side (LHS). If the file already exists, `>` will replace the file with what you sent it, in effect deleting the previous content. In contrast if you use `>>`, this will append what you sent to the bottom of the file, leaving the rest of the file intact. Let's give it a try.

Type:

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

TASK: There is a directory in your home called `textfiles`. Inside are three files; append them all to a new file called `alltogether.txt` in your home directory.

The tip below is _not_ required but only if you want a harder task!

Optionally, for an extra challenge, there are ways to accomplish this in one line. Here is a hint for one way to do it. Type:

`echo "one"; echo "two"; echo "three"`

### Tip: Use Redirection to Filter Output Streams

One useful trick you can do with redirection operators is suppress error messages. Say you have a command that produces lots of output, like searching through every sub-directory a big directory with `find`, and sometimes that command produces errors, for example when `find` tries to search a directory for which you don't have permissions. If you want to just focus on the normal output, and suppress all errors that may result, add '2>/dev/null' to the end of your command. For example:

```sh
find . filename 2>/dev/null
```

To learn more about what the number two stands for, and what `/dev/null` is, read this reference on TTY streams: <link TODO>


<question 5>





### Shell Globbing vs Regular Expressions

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


### `find`

Another command that can use globbing is `find`. `find` is a very helpful tool that you can use to find things on your computer. Take a moment to peruse the man page for `find`. (`man find`) Get an idea of how it is used.

An example as discussed earlier:

```sh
find . -type f -iname *spekter*
```

What you see is the command `find`.

- The `.` parameter is a path that tells `find` where to start the search; in this case it's the current working directory. (Remember the dot is shorthand for the directory where you are. We could also type in `/Documents` or a full path from the root `/`. Wherever you need to search.

- The parameter `-type` tell `find` that you want to find a specific type of object. In this case, the following parameter `f` stands for a regular file.

- `-iname` is telling `find` to search based on the name of the file we are looking for. You can also use `-name` but `-iname` is case insensitive. We touched on case sensitivity earlier. A case insensitive search for `spekter` will return results for 'SPEKTER' and 'SpeKter' as well as just 'spekter'.

- Lastly, the `*`s on either side again tell `find` that we want everything with `spekter` in it, regardless of what is around it. If I did not add that, my `find` might pull up nothing. Note that this pattern is a glob, not a regex.

TASK: Hidden throughout your home directory are six image files with the text `edurange` in their names. Use your skills to find all six. Create a new file in your home directory and put the location and type of each image in that file. Remember there are many types of image file formats: PNG, JPEG, and GIF to name some common ones.

Incidentally, some file extensions can refer to the same file type. For instance, JPEG files may appear with a `.jpg` suffix as well as `.jpeg`. At one time, some operating systems having limits on the length of file extensions, but today most systems can recognize both long and short file extensions.


<question 6>



## More Commands

### `mv`

`mv` is used to move a file from one location to another, or to rename a file. Type `man mv` to learn more.

### `cp`

`cp` is used to copy a file to a new location. Type `man cp` to learn more.

### `less`

The command `less` is used to open larger files, page by page. It allows you more tools to read a file in an organized fashion than you might have just by scrolling through your terminal output.

`less` and other "pager" programs like it date back to time when memory for terminal scroll back was limited or not available at all. `less` remains a useful tool when working with files on the command line. It happens that many of its advanced search features are similar to those found in `vim`.

### `fortune`

`fortune` gives you, well, a fortune! Go ahead give it a whirl!


```sh
fortune
```

### `cowsay`

`cowsay` may not be the most useful command, but it is fun! See for yourself:

```sh
cowsay "this is fun"
```

### Piping

Can you see where we're going with this?  When you give input to a command, that input goes to something called a standard in (STDIN). Remember in Linux everything is a file - so the command can read the input from STDIN just like it can read any other file. Similarly, when you see something printed out back to you, it is using a standard out (STDOUT).

A pipe, written `|`, takes the STDOUT from the command to its left, and sends that to the STDIN of the command to its right. Pipes allow us to connect one command to another without redirecting to files in between.

Back to `fortune`. That fortune we get back is on `fortune`'s STDOUT. And `cowsay` needs us to type something for the cow to say, which comes to it on its STDIN. So now we can put them together to do:

```sh
fortune | cowsay
```

You might not use `fortune` or `cowsay` much in your security work, but pipes will be unavoidable.



## Final Mission

Here at CyberSec you have been well trained, recruit. Now let's put your training to test! This is a mission of the utmost importance. Complete this and you are assured a spot on our team.

TASK: Our intelligence indicates that somewhere in your computer is an image file that is vital to our organization. This image has a weird name - we know for certain that it contains the word `cowFJS` in it. The file is somewhere on this system, but it is _not_ in your home directory. Through our sources we also know that there is another crucial file in that folder. Copy _both_ the image and second file to a new folder in your home directory, called `final-mission`. Finally, create a new file called `cowsay.file` in the folder, `final-mission`, with the contents of the `cowboy` man file in it.



<question 7>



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