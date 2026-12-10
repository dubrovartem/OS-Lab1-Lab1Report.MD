# Report on Lab1
## Task1.Part1
### 1) Log in to the system as root.

---

### 2) Use the passwd command to change the password. Examine the basic
parameters of the command. What system file does it change *?

#### Solution 
Command: passwd (changes your own password) or passwd username (changes another user's password as root).

Basic parameters:

-l (lock): Locks the password of the named account.

-u (unlock): Unlocks the password of the named account.

-d (delete): Deletes a user's password (makes it empty).

-e (expire): Immediately expires the password, forcing the user to change it at next login.

-S (status): Displays account password status information.

System file changed: /etc/shadow (which stores encrypted user passwords and password expiration details) and /etc/passwd (on older systems or when updating basic account metadata).

### 3) Determine the users registered in the system, as well as what commands they
execute. What additional information can be gleaned from the command
execution?

#### Solution
Registered users: View /etc/passwd (each line represents a user):
cat /etc/passwd

![alt text](image-1.png)

cut -d: -f1 /etc/passwd

![alt text](image-2.png)

Logged-in users and their current commands: Use w or who -u.

w
Additional information gleaned from w:
System uptime and current time.
Number of currently logged-in users.
System load averages (for the past 1, 5, and 15 minutes).

For each user: username (USER), terminal name (TTY), remote host/IP (FROM), login time (LOGIN@), idle time (IDLE), JCPU time (time used by all processes attached to the tty), PCPU time (time used by the current process), and the exact command currently running (WHAT).

### 4) Change personal information about yourself.

#### Solution
Use the chfn (change finger information) command:
chfn

![alt text](image-3.png)

This interactively prompts you to update your Full Name, Office/Room Number, Office Phone, and Home Phone (stored in the GECOS field of /etc/passwd).

### 5) Become familiar with the Linux help system and the man and info commands.
Get help on the previously discussed commands, define and describe any two
keys for these commands. Give examples.

#### Solution
Commands: man passwd, info passwd, man w, man chfn.

Two keys (options) for man:
-k (apropos): Searches the short manual page descriptions for a keyword.
Example: man -k password

![alt text](image-5.png)

-f (whatis): Displays a one-line summary of the specified command.
Example: man -f passwd

![alt text](image-4.png)

Two keys (options) for info:
-f <filename>: Specifies a particular info file to visit.
Example: info -f coreutils

![alt text](image-6.png)

-w (where): Prints the physical file location of the info documentation instead of opening it.
Example: info -w ls

![alt text](image-7.png)

### 6) Explore the more and less commands using the help system. View the contents
of files .bash* using commands.

#### Solution
Help commands: man more, man less, less --help.

Viewing .bash* files:
more ~/.bash*

![alt text](image-8.png)

less ~/.bash*

![alt text](image-9.png)

### 7) * Describe in plans that you are working on laboratory work 1. Tip: You should
read the documentation for the finger command.

#### Solution
According to man finger, the finger command displays the contents of a ~/.plan file in the user's home directory.

Command to create the plan:
echo "Working on laboratory work 1" > ~/.plan
Verify with: finger $USER

![alt text](image-10.png)

### 8) * List the contents of the home directory using the ls command, define its files
and directories. Hint: Use the help system to familiarize yourself with the ls
command.

#### Solution
Command:
ls -la ~
How to define files vs. directories in the output: Look at the very first character of the permissions column (leftmost character on each line):
d indicates a directory (e.g., drwxr-xr-x ... Desktop).

- indicates a regular file (e.g., -rw-r--r-- ... .bashrc).

l indicates a symbolic link.

![alt text](image-11.png)

## Task1.Part2
### 1) Examine the tree command. Master the technique of applying a template, for
example, display all files that contain a character c, or files that contain a
specific sequence of characters. List subdirectories of the root directory up to
and including the second nesting level.

#### Solution
Display files containing the character c:
tree -P "*c*"

![alt text](image-12.png)

Display files containing a specific sequence (e.g., bash):
tree -P "*bash*"

![alt text](image-13.png)

List subdirectories of / up to the second nesting level:
tree -d -L 2 /
(-d lists directories only; -L 2 limits depth to 2 levels).

![alt text](image-14.png)

![alt text](image-15.png)

### 2) What command can be used to determine the type of file (for example, text or
binary)? Give an example.

#### Solution
Command: file
Examples:
file ~/.bashrc      # Output: ASCII text

![alt text](image-16.png)

file /bin/ls        # Output: ELF 64-bit LSB pie executable... (binary)

![alt text](image-17.png)

### 3) Master the skills of navigating the file system using relative and absolute paths.
How can you go back to your home directory from anywhere in the filesystem?

#### Solution
Absolute path: Starts from root / (e.g., cd /var/log).

![alt text](image-18.png)

Relative path: Starts from current directory (e.g., cd ../Documents or cd ./test).

![alt text](image-19.png)

Return to home directory from anywhere: Run cd (with no arguments) or cd ~.

![alt text](image-20.png)

### 4) Become familiar with the various options for the ls command. Give examples
of listing directories using different keys. Explain the information displayed on
the terminal using the -l and -a switches.

#### Solution
Examples:
ls -lh (long format with human-readable file sizes like KB, MB).

![alt text](image-21.png)

ls -lt (sort by modification time, newest first).

![alt text](image-22.png)

ls -lS (sort by file size, largest first).

![alt text](image-23.png)

ls -R (recursively list subdirectories).

![alt text](image-24.png)

![alt text](image-25.png)

Explanation of ls -la:
-a shows all files, including hidden files starting with a dot (. and .., .bashrc, etc.).
-l uses the long listing format, displaying 7 columns from left to right:
File type and permissions (e.g., -rw-r--r--).
Number of hard links pointing to the inode.
Owner username.
Group name.
File size in bytes.
Last modification date and time.
File or directory name.
### 5) Perform the following sequence of operations:
- create a subdirectory in the home directory;
- in this subdirectory create a file containing information about directories
located in the root directory (using I/O redirection operations);
- view the created file;
- copy the created file to your home directory using relative and absolute
addressing.
- delete the previously created subdirectory with the file requesting removal;
- delete the file copied to the home directory.

#### Solution
1. Create a subdirectory in the home directory
mkdir ~/my_subdir

![alt text](image-26.png)

2. Create a file containing info about directories in / using I/O redirection
ls -ld /*/ > ~/my_subdir/root_dirs.txt

![alt text](image-27.png)

3. View the created file
cat ~/my_subdir/root_dirs.txt

![alt text](image-28.png)

4. Copy the created file to home directory using relative and absolute addressing
(Assuming current directory is ~):
cp my_subdir/root_dirs.txt ./root_dirs_rel.txt

![alt text](image-29.png)

cp /home/$USER/my_subdir/root_dirs.txt /home/$USER/root_dirs_abs.txt

![alt text](image-30.png)

5. Delete the previously created subdirectory with the file requesting removal (-i prompts confirmation)
rm -ri ~/my_subdir

![alt text](image-31.png)

6. Delete the file(s) copied to the home directory
rm ~/root_dirs_rel.txt ~/root_dirs_abs.txt

![alt text](image-32.png)

### 6) Perform the following sequence of operations:
- create a subdirectory test in the home directory;
- copy the .bash_history file to this directory while changing its name to
labwork2;
- create a hard and soft link to the labwork2 file in the test subdirectory;
- how to define soft and hard link, what do these
concepts;
- change the data by opening a symbolic link. What changes will happen and
why
- rename the hard link file to hard_lnk_labwork2;
- rename the soft link file to symb_lnk_labwork2 file;
- then delete the labwork2. What changes have occurred and why?

#### Solution
1. Create subdirectory test in home directory
mkdir ~/test

![alt text](image-33.png)

2. Copy .bash_history to test as labwork2
cp ~/.bash_history ~/test/labwork2

![alt text](image-34.png)

3. Create a hard and soft link to labwork2 in ~/test
ln ~/test/labwork2 ~/test/hard_link
ln -s ~/test/labwork2 ~/test/soft_link

![alt text](image-35.png)

Definitions:
Hard link: An additional directory entry pointing directly to the exact same inode (physical data on disk) as the original file. Both names are equal peers.
Soft (symbolic) link: A special small file that stores the text path pointing to the target filename (like a shortcut).
Change data by opening the symbolic link (nano ~/test/soft_link). What happens and why?
The contents of labwork2 (and hard_link) are updated because the operating system transparently redirects read/write operations on a symbolic link to its target file.
Rename the hard link and soft link
mv ~/test/hard_link ~/test/hard_lnk_labwork2
mv ~/test/soft_link ~/test/symb_lnk_labwork2
Delete labwork2
rm ~/test/labwork2

![alt text](image-36.png)

What changes occurred after deleting labwork2 and why?
hard_lnk_labwork2 remains completely intact and readable because deleting labwork2 only removed one directory pointer; the underlying inode and data remain on disk until the hard link count drops to zero.
symb_lnk_labwork2 becomes a broken (dangling) link and cannot be opened because it points to the path labwork2, which no longer exists.

### 7) Using the locate utility, find all files that contain the squid and traceroute
sequence.

#### Solution
locate squid
locate traceroute
Or combined in one command using regex:
locate -r 'squid\|traceroute'

![alt text](image-37.png)

(Note: Run updatedb as root if the locate database has not been initialized yet).

### 8) Determine which partitions are mounted in the system, as well as the types of
these partitions.

#### Solution
mount | column -t

![alt text](image-38.png)

![alt text](image-39.png)

Or more cleanly with lsblk or df:
lsblk -f

![alt text](image-40.png)

df -hT

![alt text](image-41.png)

(In df -hT, the Type column shows filesystem types such as ext4, xfs, vfat, tmpfs, etc.).

### 9) Count the number of lines containing a given sequence of characters in a given
file.

#### Solution
grep -c "sequence" filename
(The -c flag counts matching lines).

![alt text](image-42.png)

### 10) Using the find command, find all files in the /etc directory containing the
host character sequence.

#### Solution
find /etc -type f -name "*host*"

![alt text](image-43.png)

### 11) List all objects in /etc that contain the ss character sequence. How can I
duplicate a similar command using a bunch of grep?

#### Solution
Using ls / shell wildcard:
ls -d /etc/*ss*

![alt text](image-44.png)

Duplicating with ls and grep:
ls -a /etc | grep "ss"

![alt text](image-45.png)

### 12) Organize a screen-by-screen print of the contents of the /etc directory. Hint:
You must use stream redirection operations.

#### Solution
Using a pipe (|, which redirects standard output of one command into standard input of another):
ls -la /etc | less

![alt text](image-46.png)

or:
ls -la /etc | more

![alt text](image-47.png)

(Alternatively, using file I/O redirection > and <):
ls -la /etc > /tmp/etc_list.txt && less < /tmp/etc_list.txt
_
### 13) What are the types of devices and how to determine the type of device? Give
examples.

#### Solution
Two main types of device files (located in /dev):
Block devices (b): Transfer data in fixed-size blocks and support random access/buffering (e.g., hard drives, SSDs, USB flash drives).
Character devices (c): Transfer data sequentially one character/byte at a time without buffering (e.g., keyboards, mice, terminals, serial ports).
How to determine: Run ls -l /dev and check the first character of the permissions column:
ls -l /dev/sda /dev/tty1

![alt text](image-48.png)

### 14) How to determine the type of file in the system, what types of files are there?

#### Solution
How to determine:

Inspect the first character in ls -l output (identifies the structural filesystem object type).

Run file <filename> (inspects file headers/magic numbers to identify data format: text, ELF executable, PNG image, etc.).

The 7 standard Linux file types (shown as the first character in ls -l):

- : Regular file (text, binary, images, archives)

d : Directory

l : Symbolic (soft) link

b : Block device file

c : Character device file

p : Named pipe (FIFO)

s : Local domain socket

### 15) * List the first 5 directory files that were recently accessed in the /etc
directory.

#### Solution
ls -ltud /etc/*/ | head -n 5

![alt text](image-49.png)

-l: Long listing format.
-t: Sort by time (newest first).
-u: Use access time (atime) instead of modification time.
-d /etc/*/: List only directories inside /etc themselves rather than their contents.
| head -n 5: Display only the first 5 results.
