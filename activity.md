Acttivity -1
part 1

man ls
Description:shows the manual (documentation) for the ls command, which is used to list directory contents
(edluri@akshaya-30:~) $
a.out desktop documents hello.c
    
man ls -c

Description: sort and display files by their status change time (ctime) instead of the default modification time (mtime)
(edluri@akshaya-30:~) $
$ ls -c
hi Downloads hash.txt hellooo.txt Desktop


man ls -d

Description: Lists only directory entries themselves, not their contents (e.g., ls -d /etc just shows /etc).
(edluri@akshaya-30:~) $
$ ls -d */
Desktop/ Documents/ Downloads/


man ls -f

Description: Displays directory contents unsorted (as they are stored). Also implies -a (show hidden files).
(edluri@akshaya-30:~) $
$ ls -f
file2.txt folder/ file1.txt


man ls -z

Description: Shows SELinux security context for files (useful in security-enabled systems).
(edluri@akshaya-30:~) $
$ ls -z
unconfined_u:object_r:user_home_t:s0 file1.txt

---

Other commands to explore

whoami -> Prints your current logged-in username.
pwd -> Shows the current working directory.
cd -> Changes directory.
cd / -> Moves you to the root directory.
cd .. -> Moves you one level up (to the parent directory).
cd <path> -> Moves you to the specified path.

---

Activity 2 -> tree command options
Using man tree:

tree -a -> Shows all files including hidden ones (those starting with .).
(edluri@akshaya-30:~) $
$ tree -a
.hiddenfolder
file.txt

tree -d -> Lists only directories.
(edluri@akshaya-30:~) $
$ tree -d
folder1
folder2

tree -u -> Shows the file owner's username.
(edluri@akshaya-30:~) $
$ tree -u
drwxr-xr-x user folder1

tree -p -> Shows permissions (rwx) for each file/directory.
(edluri@akshaya-30:~) $
$ tree -p
drwxr-xr-x folder1
-rw-r--r-- file1.txt              