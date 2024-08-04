**[Back to** [Getting Started](https://github.com/edurange/edurange3/wiki/Individual-Scenarios:-Getting-Started)**]**

# This is a legacy document and not for general use

---

# Getting Started 2.0
# Section 1

## Welcome to Cybersec

### Your Briefing

Congratulations and welcome to CyberSec. As an intern you will need to complete this training on how to use the command line. You may need to strengthen your command line skills before you can complete the other parts of your training. Remember, this world is being controlled by malicious corporations and individuals and we must learn to protect ourselves from their invasive attacks. We must protect our data. This is why you are here. To protect yourself, your company and your community. And it all starts here, at the beginning, with a terminal command prompt.

### How to Connect

Use the credentials and IP Address provided on the scenario page to SSH into the exercise

### About the Shell

A shell is a program that allows you to interact with the OS in text mode, also called the command line interface or CLI.
 	 
Graphical user interfaces (GUI) are generally designed to help the user avoid mistakes. However, they can sometimes restrict the user beyond that requirement. Text-based interfaces often cause more mistakes, but they give you more freedom. In essence, it allows you to work faster than a GUI, provides built-in automation, and you'll find it on almost any system.

To get into the guts of your computer and really learn how to control it we will learn how to use the command line through a terminal. Learning to use the command line is your first goal in this adventure.

## Linux File System

### Hierarchy

Linux folders and files are arranged like an upside down tree, where the slash / is called the root node, or beginning, of all your files in the entire computer. The root is the base of the tree and as you go down it keeps splitting into branches and leaves, the leaves being a file and the branches being folders. This means that if you want to search the entire file system, you need to start at /

![linux-filesystem-hierarchy](https://github.com/user-attachments/assets/988c0748-9afd-4e72-bf48-da595f3fbd69)


### Important
A root user is someone who has access to everything on the computer. They could even delete everything in a computer. It is best practice to disable login as root or use a VERY strong password. For example, using numbers, letters, capitals, special symbols and a random sampling of each, and no dictionary words.

## Commands

What is a command? Commands are executable programs that you can call from your command-line terminal. The most common place to look for bash commands is in the /bin folder. Let's get started right away and use two different commands.

### pwd

The `pwd` command will give you the current working directory. This tells you where you are in the Linux file system in the form of a list of folders you went through to get to where you are now, with each folder separated by a '/'. The less files you've gone through, the shorter the list.

Task: Type `pwd` into the prompt and answer question 1.

Question 1: What is the full path of your directory when you typed the pwd command? (It should start with a /)

### man
There are parameters and options you can give a command to change how it behaves. What if you want more information about a file than regular ls gives you? Or even different information entirely? Man pages is a great place to find these options. Man pages is short for manual pages. These are text documents with lots of information on commands including the definition of a command, the different options and parameters, and the syntax expected for that command.
 
Type `man ls` and hit enter.

To search for a specific word, hit / and start typing. Press q to exit the manual page.

Question 2: What is the syntax (synopsis) for the command ls? 

### cd

cd stands for "change directory", also known as navigating to a new folder. Simply type cd and the name of the folder you would like to navigate to. You can use cd to navigate to the /bin folder by typing cd /bin.

Use cd to change into the directory called followMe.

Question 3: What is the path of your directory after changing into the directory followMe?

### cd ..

You can use `cd ..` to move backwards one directory, or just `cd` by itself to move all the way back to your home directory. 

Task: Type `cd ..` into the prompt and answer question 4.

Question 4: What is your full file path after typing `cd ..`? 

### ls

ls lists the files and directories of the directory you are currently in. Unlike cd, ls is a complete command on its own, so while you can add options to the command, it does not require any filename or letters after it.

Question 5: How many files are in the account home directory?

Task: Change into the directory followMe. Continue traveling into the directory followMe as far as you can go (using cd). At the end there is a file. 

Question 6: What is the name of the file?

### ls hidden files

Hidden files begin with a '.' and are not displayed unless you specify an option with the `ls` command.

Task: View the manual entry for the `ls` command again. Scroll through the manual to find the option that will not ignore files that start with a '.' and answer question 6.

Question 7: How many HIDDEN FILES are in the view directory?

### ls chained commands

You can chain options for a single command. So, for example, you could include both the options for long listing and listing hidden files by simply adding each option after the `ls` command.

Task: Type this chained command now. You should now see all files and folders, including those that are hidden, and all of the details about them. Answer question 8.

Question 8: How many HIDDEN DIRECTORIES are in the home directory? (. and .. don't count) 

# Section 2

## File Types

Not all files appear as they really are. Just because you see a file named imanimage.png does not mean that there is PNG image data inside. It could be a text file, or even contain harmful executable code! File extensions are a convention for keeping things organized - not an enforced rule or a promise about what the file actually is. Whoever creates the file chooses its name and extension however they like. So, how can you get more information on what a file actually contains? One way is with the file command!

### A Note About Files

If you are typing a long filename or path, you can hit tab, and the shell will try to complete it. If the completion is not unique, the shell will only complete to the point of ambiguity.
 	 
Additionally, using spaces in a filename does not play well with the shell. There are various solutions to handle this, including tab completion, but it is better not to create the problem in the first place.

### file

Sometimes the extension of a file (e.g. .jpg, .txt, .png) is not telling the truth about what format the file really is. To find out what a file really is, regardless of its extension, use the command file. Check out the man page for file. Notice that file has a similar syntax to cd:

`file [option] [file you want to analyze]`

The * symbol is often used with the command file. Try it out!

Question 1: How many files and directories are in your home directory?

There is a folder in your home directory called /toLearn that contains two files. One is called cat.jpg and the other is dog.jpg

Question 2: What type of file is dog.jpg? 

### cat

Now let's learn a new command, cat. cat prints out the text from a file.

Type `cat dog.jpg`

You should see something like: `meow I am a doggo`

Question 3: What is the secret code in the text file in the directory called stuff? (Make sure to check that the file is a .txt file first!)

### Input/Output Redirection

Redirection operators, written with angle brackets as `>`, `>>`, `<` and `<<`, are used to automatically write the output of a command to a file or a file to standard input (STDIN) of a command. They have many uses. `>` will replace a file with what is output by the left hand side. If the file already exists, `>` will replace the file with what you sent it, in effect deleting the previous content. In contrast if you use `>>`, this will append what you sent to the bottom of the file, leaving the rest of the file intact. 

### echo

echo will copy what you write as the output (STDOUT). You can use this in many different ways.

Type `echo "This is echoed"`

You will see that it was repeated back to you!

echo can be used to quickly create a new file with information in it from the command line through the use of redirection operators. By typing something like `echo "content" > file` you can create a new file, `file`, with the contents, `content`.

TASK: There is a folder in your home directory called textfiles. Inside are three files. Use these files to answer question 4.

Question 4: What command or list of commands would you use to append (combine) the three files in the textfiles directory into one file called alltogether.txt? 

### touch

touch is a command that ‘touches' a file. If the file exists it updates its modified date. If the file does not exist, then the file will be created with nothing in it. man touch to learn more.

Task: 'touch' the file dog.jpg.

### find

find is a very helpful tool that you can use to find things on your computer. Take a moment to peruse the man page for find, (`man find`) and get an idea of how it is used.

Some quick pointers:

* `type` allows you to specify the type of file you are searching for (e.g. f for regular files, d for directories)
     * ex: `find -type d` 
* `-name` specifies that you're searching by name 
     * ex: `find -name *spekter*`
* `'.'` tells it to search in the current directory and its sub-directories
     * ex: `find . -name *spekter*`
* `-iname` is the same as -name but is case insensitive
     * ex: `find . -iname *SPEKTER*`

Question 5: What are the names of the regular files in the account home directory?

### Globbing

Globbing is a way to search or filter certain filenames, and is known more generally as pattern matching; glob patterns are one of several pattern matching tools you'll have available on the command line. They can be used with many shell commands, e.g. ls, cat.
 	 
The `*` is considered a wildcard in the pattern and can match any string. For example, if I wanted to find a file with the substring `spekter` in it, then I could use `*spekter*`. This means, "Match zero or more characters before, then match the literal string 'spekter', then match zero or more characters after." Or more casually, "Search for 'spekter' and I don't care if there is anything else before or after." This would match any of the following:
 	 
  	spekter
  	spekters
  	allspekters

TASK: Hidden throughout your home directory are image files with the name 'edurange'. Use your skills to find them. Create a new file called imgplace.txt in your home directory and put the location and type of each in that file. Please enter the file names as a comma separated list, e.g. ("file1.jpg, file2.png, file3.gif").

Question 6: What are the filenames of the six image files hidden in your home directory that contain edurange in the name? 

### Test Your Knowledge

Here at CyberSec you have been well trained, recruit. Now let's put your training to the test! 

TASK: Our intelligence has told us that somewhere in your computer is an image that is vital to our company. This image has a weird name but we know for certain that it contains the word 'cowFJS' in it. This file is somewhere on the system, but it is NOT in your home directory.

Question 8: What is the absolute path of the directory containing the file that has 'cowFJS' in its name? (Just the path to the directory, no filename) 

# Section 3

## More Commands

### grep

The grep command is very similar to the find command, however, instead of searching for files, grep searches for lines within files that contain the string you specify. grep stands for Globally search for a Regular Expression and Print it out. The general syntax of the command is 

`grep "string" [filename(s)]`

Some options for grep include case insensitivity (`-i`), only print the filename that contains the string (`-l`), print out line numbers along with the matching criteria (`-n`), and print lines that do not match the criteria (`-v`).

Question : What file(s) contain the string "[string]"?

### Piping

When you give input to a command, that input goes to something called a standard in (STDIN). Remember, in Linux everything is a file, so the command can read the input from STDIN just like it can read any other file. Similarly, when you see something printed out back to you, it is using a standard out (STDOUT).
 	 
A pipe, written `|`, takes the STDOUT from the command to its left, and sends that to the STDIN of the command to its right. Pipes allow us to connect one command to another without redirecting to files in between.

### sort

The sort command is a very useful tool that is used to sort lines of text files. It is very handy for sorting lists that are out of order. It can sort specific columns or entire lines alphabetically, numerically, or even in reverse order. There are many more uses for sort that you can discover through the man page, but for now we will be focusing on these features. 

sort on its own will, by default, sort the list in alphabetical order according to the first letter of each line (lowercase characters are listed before uppercase letters). The option `-r` sorts the list in reverse order, and the option `-n` will sort the list numerically. You can sort a specific column using the `-k` option and the number of the column you want to sort.

You can also use the sort command to organize files in the shell through the use of a pipe!

Task: Using ls, sort, and a pipe, organize the files in the account home directory in reverse alphabetical order. It should look like:

`[command you want to act as the input] | [command you want to take the input]`

### uniq

The uniq command is used to reduce the number of repeated lines that are printed while viewing a file, and, as a result, it is very often used with sort (using a pipe). It only prints the first instance of the line with duplicates, and does not print any of the duplicates after the first instance. The syntax of the uniq command, used with the sort command, would look like this: `sort [file] | uniq`

### cowsay

cowsay is probably one of the best commands... ever. Well maybe not ever, but it is fun!

Task: type `cowsay "this is fun"`

### fortune

fortune gives you, well, a fortune! Go ahead, give it a whirl!

Bonus Question: What was your fortune?

Task: Try using a pipe to print your fortune with cowsay! It should look like

`[command you want to act as the input] | [command you want to take the input]`

Question 1: What command did you use to print your fortune with cowsay?

### mv and cp

Change into the manipulate directory and run the list (`ls`) command to view the files in this directory.

### mv

mv is used to move a file from one location to another, or to rename a file. Type man mv to learn more.

Question 2: What would you type to rename 'file1.txt' to 'renamed_file1.txt'?

Task: Use the `mv` command to rename `file1.txt` to `renamed_file1.txt`. Be sure to be exact!

### cp

cp is used to copy a file to a new location. It works very similarly to mv. Type man cp to learn more

Task: Use the `cp` command to copy `file2.txt` to `copied_file2.txt`. Type the following into the prompt for the flag: `sudo manflag`

Question 3: What is the flag you discovered by running `sudo manflag` in the manipulate directory? (You must complete both the mv task and the cp task to get the flag.)

Go back to your home directory, and then go to the permissions directory.

### chmod

Helpful Resource: http://linuxcommand.org/lc3_lts0090.php 

chmod modifies file access rights for the owner, group, and the user. 
The format of chmod is:  
`chmod [owner permissions] [group permissions] [user permissions]`

The permissions are represented by three letters:
* r - read
* w - write
* x - execute

where the letters typed for each option represent the permissions that person has. For each permission you don't want a category to have, put a '-' in the place of the letter.  For example, a command that would give the owner full permissions, the group reading and writing permissions, and the user only reading permissions would look like this: 
`chmod -rwxrw-r-- [filename]`

Alternatively, sometimes permissions can be represented using numbers:
     0 - none
     1 - execute only
     2 - write only
     3 - write and execute
     4 - read only
     5 - read and execute
     6 - read and write
     7 - read, write, and execute

In this case you would type three numbers in a row, with each individual number representing the permission for one of the three categories.
 e.g. `chmod 777 [filename]`

This example would give everyone permission to read, write, and execute the file.

![vkxuqbatopk21](https://github.com/user-attachments/assets/09a59d97-30fe-43ea-ba51-3dc9708b4776)

Task: 
1. Copy the `perm1.txt` to `copied_perm1.txt`. 
1. Use the `chmod` command to change the permissions of `copied_perm1.txt` to:
     1. Owner = Read + Write
     1. Group = Read + Write
     1. User = No permissions
1. Copy the `perm2.txt` to `copied_perm2.txt`
1. Use the `chmod` command to change the permissions of `copied_perm2.txt` to:
     1. Owner = Read + Write + Execute
     1. Group = Read + Write
     1. User = Read only

Type the following into the terminal for the flag: `sudo perflag`

Question 4: What is the flag you discovered by running `sudo perflag` in the permissions directory? 