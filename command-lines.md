USERNAME & PASSWORD FOR KALI VM: kali

Use this prompt in the terminal to activate bandit LEVEL 0:

ssh bandit0@bandit.labs.overthewire.org \-p 2220

whoami    is a command that tells you who you are on the device (your username)

pwd   is a command used to ask  the “where am I?” question when you want to locate your path within the system. pwd  in full is printing work directory.

clear    is a command used to clear the terminal. You can also use the shortcut     ctrl \+ L     to do the same thing

echo    is a command used to output specific text that is provided.

cat is a command used to basically print contents into a file, and dump them in text format straight into your terminal. (shows content in your file)

QUICK REFENCES FOR CAT

Normal filename      cat filename

Filename that starts with a dash          cat ./-   (this tells the shell “this is a path in the current folder” so it’s not mistaken for a command flag

Filename with spaces       cat “filename with spaces”   (quotes keep the whole name together)

Filename that starts with special characters \--        cat \-- “--filename--"     

Filename with spaces & special characters (combine the last two above tricks)           cat "./--spaces in this filename--"

Hidden filename (usually starts with a .)       cat . . . Hiding-from-you  (first, use the ls-la command to locate the hidden file)

When you are looking for a file that starts with a dash, you can use:

cat ./-       or

\-- \-        (double dash)

cd          is a command for changing directory, mostly in folders. If you want to access a file, it acts like double tapping to enter the folder.

If you typed   cd documents     command and entered into the documents folder, but wanted to go back to the parent folder (the folder that holds the documents folder), put in         cd ..      to go back.

To move up two levels, input     cd ../..  (in Linux) or      cd ..\\..   (in Windows).

To stay in the current folder, input     cd .

To go back to your home folder, input      cd \~

To jump straight into your subfolder in your home folder from anywhere, simply combine \~ with  path folder. If you are in a subfolder in the Music folder, but want to go directly to the Documents folder, you input      cd \~/Documents       and you jump straight into Documents folder.

mkdir        is a command used to create one or more directories or folders.

nano         is a command used to bring out a terminal-based typing editor. It can also be used to create a file if the file name didn’t exist. For example, if you type     nano notes.txt      but there is no file called notes, it will create the file called notes, then open the text editor for you to type in. While typing, use the Control button with a letter (usually indicated at the bottom) to either save, edit, copy, exit the file etc.

touch      is a command used to create a single empty files or multiple files at once. It can also be used to create a file inside a folder or directory, so long as the folder exists. If there is a folder called documents, you can type in      touch documents/notes.txt    to create a notes file inside the document.

cp         is a command used to copy files. It can also be used to duplicate a file and rename it. For example, writing the command        cp notes.txt backup.txt      creates a duplicate of the notes files then renames the file to backup.

mv        is a command used to move a file from one folder to another. It can also be used to rename the file. For example, if you write the command       mv notes.txt backup.txt        the notes file has been renamed to backup.

rm         is a command used to remove a file.

rmdir     is a command used to remove a directory, so long as nothing is in there.

ls is a command used to list what is in the current folder.

\-l is a command used to give a long format of details like the size, owner, permissions, date etc.

\-a is a command used to force the list (ls) to show hidden files too.

By combining \-l and \-a, you get \-la as a shortcut.


reset is a command used to reset the terminal

&    is a command used to run a prompt in the background, especially if it takes too long or you want to continue using the terminal without interrupting the output. It is usually put at the end of a command. (This is in Linux. In Windows Powershell,  it is used to separate commands)

&&    is used in between two commands, signaling the terminal to deal with the 1st command, then move on to the 2nd after the former one has been completed.

find      is a command used to search for files by their name.

find .  is a command used to search specific files (those that you have specific details about them) inside the current folder, especially if there are decoy folders scattered across subfolders. 

find / is a command used to search your entire system. 

. in find means “current directory”. While / in find means “root of the entire filesystem”

Example; if there are decoy folders in a current folder, but the file you are looking for has the following facts \-    It's **human-readable** 

  It's exactly **1033 bytes** in size 

  It's **not executable**

Then you can use the find criteria in this format; 

cd inhere

find . \-size 1033c \-not \-executable

After narrowing it down, cat the file as usual.

You can use \- when marking the start of an option for the find command. It’s how find command distinguishes “this is an instruction for me” from “this is a plain value or filename”

Example is; if a file in the system is owned by user bandit7, owned by group bandit6, and is exactly 33 bytes by size, then the command to search in the system is:  find / \-user bandit7 \-group bandit6 \-size 33c 2\>/dev/null

The c in the 33 bytes means “count in bytes”

The 2\>/dev/null is used to silence all error messages especially if you don’t have permission to look inside many system folders.

grep is a command used to search for contents inside a file to capture line that have specific words or patterns. For exa, if a file named letter.txt has a lot of contents, but you are looking for a statement like “I love you“ and the word that is provided for you is “love”, then you will use the command as      grep love letter.txt        grep means “search through letter.txt and print out only the line(s) that contain the word love”

sort is a command used to put all lines inside a file in alphabetical order

\| is a command called a pipe. It is used to chain two commands in one line by taking an output of a command to the left, and feeding it to the input of the command on your right instead of printing it to the screen first.

uniq is a command used to spot only duplicate lines, especially if identical lines are sitting next to each other.

\-u is command showing the unique lines only. By combining uniq with \-u, it forms the command   uniq \-u  which shows only the unique ones.

strings is a command used to scan through a file and pulls out only the human-readable text sequences buried in it.

^ command is used to indicate “the beginning of a line”. So if you have a file called data.txt that has few human-readable parts, and the line starts with \===, you can indicate it is as:

strings data.txt \| grep '^==='

Use the command  ping localhost   or  ping \[your IP address like 192.168.56.1\]  to run a ping test. You can also use your local name of the device to run a ping test

ping localhost

ping 192.168.56.1

ping Rasheed

Use the command  tracert   to run a traceroute test (just like what you did with ping)

base64 is a command tool used to handle base64 encoding/decoding. It turns any data (images, files, txt) into a string made up of letters, numbers and symbols. It’s default way of decoding is:

base64 \[option\] \[file\]

for encoding, it is basically base64 \[file\]. 

Exa; if a file is called data.txt, it’s encoding prompt will be   base64 data.txt    . This is the usual prompt we use to read files. For decoding, it will be    base64 \-d data.txt      .

\-d is a command used to decode files that are in base64 format. These are files that are not readable and scrambled in this way, so to read them, use the command.

ROT13 means every alphabet is shifted by 13 positions. Exa; A when shifted by 13 positions, becomes N. B becomes O, C becomes P and so on.

tr is a command tool that means to translate, by swapping one set of character for another set

‘A-Za-z’ is a command meaning “from” set – every letter in the aphabet both in upper and lower cases, in the order from upper ones first, then lower ones.

‘N-ZA-Mn-za-m’ is a command meaning “to” set – the same letters, but reordered to represent the ROT13 shift:

N-Z – first 13 letters of the “from” set which have been rotated.

A-M – last 13 letters that have been rotated.

The same applies for n-z and a-m in lower cases.

\< is a command used to feed the contents of a file as if it were typed. So if a file had contents that are ROT13, then after inputing the   tr ‘A-Za-z’ ‘N-ZA-Mn-za-m’     command, you put the \< to feed the contents of the file into the command to give out feedback in a readable manner. This should look like this:     tr ‘A-Za-z’ ‘N-ZA-Mn-za-m’ \<data.txt

\>    is a command meaning ‘redirection operator’, it takes the command output and writes it into a file instead of printing it into the screen. It usually overwrites contents inside a file, especially if the content already exists.

\>\>     is a command used to put the command output into a file,but instead of replacing it, it adds onto the existing content. 

file   is a command used to inspect a file’s actual content and reports what kind of data it really is \[e.g gzip compressed data, bzip2 compressed data or POSIX tar archive\]

When working with a hexdump (a way of displaying a file’s raw data using hexadecimal \[base-16\] numbers instead of its normal form), which is compressed several times, you have to use a scratch folder since your home directory has limited space to do so.

mkdir is a command meaning ‘make directory’ used to create a new empty folder.

cp is a command meaning copy.

xxd is a tool that converts between raw binary & hex-text representation.

\-r is a command meaning reverse

mv is a tool meaning ‘move’. If used in this format   mv oldname newname    this can be used to rename a file, by moving the file to a new name in the same location.

gunzip is a tool used to decompress a gz (gzip) file, restoring it to its original form

bunzip2 is a tool used to decompress a bz2 (bzip2) file.

tar \-xvf filename is a tool used to extracts a tar archive.    \-x     is a tool used to extract,    \-v     is a tool meaning verbose\[print out names of files as it extracts them so you can see what appeared\], and       \-f     is a tool meaning ‘the next thing I type is the filename to operate on’

Password for level 0: bandit0

Password located for level 0-1 is 6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR

Password for level 1-2 is:

PK8fYLZg2hnHSz83plBL1iEPKdD3QToB

Password for level 2-3 is:

7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME

Password for level 3-4 is:

xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq

file command tells you what kind of file sth is without opening it. This is useful if you are looking for a specific file in a directory full of files.

Running a file ./\* command runs the file check against every item in the folder at once.

Password for level 4-5 is:

6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG

Password for level 5-6 is:

pXa26xhMWaC2SvDotA4r9EgZkulOeSBW

Password for level 6-7 is:  
Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3

Password for level 7-8 is:

VR1ljMayciFxbnUokuQmJFw6QC9VKtub

Password for level 8-9 is:

EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl

Password for level 9-10 is:

B0s2khmbT9u0geKuOoVGW3JZKhndE3BG

Password for level 10-11 is:

pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro

Password for level 11-12 is:

GROozWPO8QyN0mGrjUkID0WCYkZiQxrN

Password for level 12-13 is:  
qQYQiHOBPR8zR61qxYqX45quvihF2uzk

