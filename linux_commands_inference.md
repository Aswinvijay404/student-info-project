# Linux Basic Commands Inference

Name: Aswin Vijay  
Roll Number: 15  

---

## 1. Setup and Directory Creation

Command: mkdir ev4  
Created a new directory named ev4.

Command: cd ev4  
Changed the current working directory to ev4.  
Resultant Path: /c/Users/aswin/ev4

Command: mkdir 15  
Created a directory named 15 (my roll number).

Command: cd 15  
Entered the directory 15.  
Resultant Path: /c/Users/aswin/ev4/15

---

## 2. Navigation Commands

Command: cd -  
Switched back to the previous directory (ev4).  
Resultant Path: /c/Users/aswin/ev4

Command: cd -  
Toggled back to the directory I was in before (15).  
Resultant Path: /c/Users/aswin/ev4/15

Command: cd .  
No change occurred since . represents the current directory.  
Resultant Path: /c/Users/aswin/ev4/15

Command: cd ..  
Moved one level up to the parent directory (ev4).  
Resultant Path: /c/Users/aswin/ev4

Command: cd ~  
Moved to the home directory of the user.  
Resultant Path: /c/Users/aswin

Command: cd /  
Moved to the root directory.  
Resultant Path: /

Command: ls -l  
Listed files and directories with detailed information.  
Resultant Path: /

Command: cd media  
Error: No such file or directory.

Understanding:  
The media directory exists in native Linux systems but is not available in Git Bash on Windows.

Command: cd  
Returned to the home directory.  
Resultant Path: /c/Users/aswin

Command: pwd  
Printed the absolute path of the current working directory.  
Output: /c/Users/aswin

Command: cd media  
Error: No such file or directory.

Command: cd /media  
Error: Directory not found in Git Bash environment.

Command: ls -l  
Listed files in the current directory.

Command: cd ~/ev4/15  
Navigated back to the working directory.  
Resultant Path: /c/Users/aswin/ev4/15

---

## 3. File and Directory Management

(Current Path: /c/Users/aswin/ev4/15)

Command: mkdir emptydummy  
Created directory emptydummy.

Command: mkdir dummy  
Created directory dummy.

Command: cd dummy  
Entered the directory dummy.  
Resultant Path: /c/Users/aswin/ev4/15/dummy

Command: touch file1  
Created an empty file named file1.

Command: touch file2  
Created an empty file named file2.

Command: ls -l  
Displayed the files in the directory.

Command: rm -i file2  
Removed file2 after user confirmation.

Command: cd ..  
Moved back to the parent directory.

Command: rm emptydummy  
Failed because rm cannot remove directories.

Command: rmdir emptydummy  
Successfully removed the directory since it was empty.

Command: rmdir dummy  
Failed because the directory was not empty.

Command: rm -r dummy  
Recursively removed the dummy directory and its contents.

---

## 4. File Content and Redirection (I/O)

Command: cat > file1.txt  
Created a file with content: *My first line*.

Command: cat > file2.txt  
Created a file with content: *Hello Second line*.

Command: cat > file3.txt  
Created a file with content: *Hello line*.

Command: cat file1.txt file2.txt > file_combined.txt  
Combined contents of file1.txt and file2.txt into file_combined.txt.

Command: cat file_combined.txt  
Displayed the combined file content.

Command: cat file3.txt >> file_combined.txt  
Appended content of file3.txt to file_combined.txt.

Command: cat file_combined.txt  
Displayed updated combined content.

Command: grep -i hello file*  
Searched and displayed all lines containing the word “hello” (case-insensitive).

Command: cp file1.txt ~/ev4  
Copied file1.txt to the ev4 directory.

Command: mv file_combined.txt combined  
Renamed file_combined.txt to combined.

---

## 5. Permissions (chmod)

### Method A: Symbolic Mode

Command: chmod u+x combined  
Added execute permission for the owner.

Observation:  
Permission change may not visibly reflect in Git Bash.

Command: chmod g-r combined  
Removed read permission for the group.

### Method B: Numeric (Octal) Mode

Command: chmod 777 combined  
Assigned full permissions (read, write, execute) to user, group, and others.

Understanding:
Git Bash on Windows uses the NTFS file system, which does not fully support Linux permission bits. These permission changes work correctly on native Linux systems.

---

## 6. User Management (sudo)

Command: sudo useradd alice  
Creates a new user named alice (requires administrator access).

Command: sudo passwd alice  
Sets a password for the user alice.

Command: sudo userdel alice  
Deletes the user account alice.

Note:  
These commands cannot be executed in Git Bash due to system restrictions and are studied conceptually.

---

## 7. Communication

Command: write alice  
Used to send real-time messages to another logged-in user.

Understanding:  
The write command allows communication between users logged into the same system.  
Message permissions can be enabled or disabled using mesg y or mesg n.

---