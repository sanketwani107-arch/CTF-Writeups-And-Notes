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

10. **`man`**: Help book — used to read the manual of any command.
    * e.g., `man grep` (`q` for exit)

11. **`grep`**: To find a specific word in a file.
    * e.g., `grep "pass" file.txt`
    * `-i` : Matches both uppercase & lowercase letters.
      * e.g., `grep -i "pass" data.txt` (matches `pass`, `PASS`, `Pass`)
    * `-v` : Shows lines which do not contain the word.
      * e.g., `grep -v "error" log.txt` (shows all lines except `"error"`)
    * `-r` (Recursive search): Searches all files inside the folder at once.
      * e.g., `grep -r "password" ./folder/` (searches all files in folder to find `"password"`)

12. **`sort`**: Used to arrange strings or lines into ascending, descending, or alphabetical order.
    * `-r` : Reverse order (largest to smallest).
      * e.g., `sort -r names.txt`
    * `-n` : Sorts numbers properly by value instead of text.
    * `-u` : Unique sort — sorts lines & removes duplicates at the same time.

13. **`uniq`**: Filters duplicates (always use `sort` first).
    * `-u` : Unique sort — shows lines that appear only once.
      * e.g., `sort data.txt | uniq -u`
    * `-d` : Shows only lines that appeared multiple times.
      * e.g., `sort data.txt | uniq -d`
    * `-c` : Displays the count of how many times each line repeats.
      * e.g., `sort data.txt | uniq -c`

14. **`strings`**: Used to extract readable text from binary files.
    * `-n 8` : Prints only words that are at least 8 characters long.
      * e.g., `strings -n 8 data.bin`

15. **`base64`**: Used to encode & decode text.
    * `-d` : Decodes base64 encoded text back into normal readable text.
      * e.g., `base64 -d encoded.txt`

16. **`tr`**: Used to replace or delete characters.
    * `-d` : Deletes specific characters.
      * e.g., `echo "pass123" | tr -d '0-9'` (deletes all digits, leaving `'pass'`)
    * `'a-z' 'A-Z'` : Converts lowercase letters to uppercase form.
      * e.g., `echo "bandit" | tr 'a-z' 'A-Z'` (Output: `BANDIT`)

17. **`tar`**: Used to archive multiple files & extract files.
    * e.g., `tar -xvf box.tar` (Output: `file1.txt` & `file2.txt` extracted from `box.tar`)

18. **`gzip`**: Used to compress or decompress the size of any `.gz` file.
    * e.g., `gzip -d note.txt.gz` (Output: `note.txt.gz` decompressed to `note.txt`)

19. **`bzip2`**: Used to tightly compress & decompress any `.bz2` file.
    * e.g., `bzip2 -d note.txt.bz2` (Output: `note.txt.bz2` decompressed into normal `note.txt` form)

20. **`xxd`**: Used to convert a file into hexadecimal (`0-9` & `a-f`) format and back to normal form.
    * e.g., `echo "hi" | xxd` (Output: `00000000: 6869 0a  hi.`, convert back to normal form using `xxd -r`)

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
