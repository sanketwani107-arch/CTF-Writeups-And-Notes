# 1) Linux Commands :
Linux commands are used to communicate directly with operating system (kernel).  
∴ It is faster than graphical interface.

---

## - The Purpose of Linux Commands :

**1) Speed & Efficiency :**  
We are able to move, rename or delete the multiple files within a single command.

**2) Remote Server Management :**  
Almost web servers & cloud systems in the world work on a Linux OS & it will be controlled by terminal commands (e.g., AWS, Google Cloud).

**3) Automation :**  
We are able to automate the work by Bash scripting.  
∴ Bash scripting is the commands stored in one single file & it will be used to complete repetitive works (e.g., daily backup & daily logs checking etc.).

**4) Low Resource Usage :**  
Terminal uses very low RAM & CPU, so system works fast.

**5) Deep Control or Troubleshooting :**  
The commands are very best for checking & fixing the system's hidden settings, network issues, permissions & background processes.

---

## Basic Linux Commands

**1. `ls` :** It is used to see the files & folders in current folder.

**2. `cd` :** It is used for changing the directory (like one folder to another folder travel).

**3. `pwd` :** It is used to print working directory.  
∴ Working directory means working folder.

**4. `cat` :** Is used to show the in-between file code on terminal.

**5. `find` :** Is used to find the file by its name, size & properties.

**6. `file` :** It is used to check the 'Type' of file (e.g., text, image & executable file).

**7. `chmod` :** Is used to change the permission of file (e.g., read, write & execute).

**8. `grep` :** It will be used to search any specific word or pattern in output.

**9. `du` :** Shows current folder & its subfolder size.  
* **Types :**
  * `du -b` : Shows exact size in bytes.
  * `du -h` : Shows size in human readable form (MB, KB, GB).
  * `du -a` : Shows individual file size also with folders.
  * `du -sh` : Shows the total summary size of specific one folder.

# OverTheWire Bandit (Levels 0 to 7)

- **Level 0 -> 1:** Used `ls` and `cat readme` to read the password file.
- **Level 1 -> 2:** Used `cat ./-` to read a file named `-`.
- **Level 2 -> 3:** Used `cat "spaces in this filename"` for filenames with spaces.
- **Level 3 -> 4:** Used 'cd inhere'to get in folder,then use 'find'to show hidden file and last 'cat (the hidden file name)'.
- **Level 4 -> 5:** Went inside `inhere` folder and checked files one by one using `file` command (like `file ./-file00`, `file ./-file01`, etc.) to find the ASCII text file, then read it with `cat`.
- **Level 5 -> 6:** Used `find inhere -size 1033c` to locate the file, then read it with `cat`.
- **Level 6 -> 7:** Used `find / -user bandit7 -group bandit6 -size 33c` to locate the file across the server and read it with `cat`.
- **Level 7 -> 8:** Used `grep millionth data.txt` to find the password next to the word `millionth`.
- **Level 8 -> 9:** Used `sort data.txt | uniq -u` to find the only line that occurs once.
