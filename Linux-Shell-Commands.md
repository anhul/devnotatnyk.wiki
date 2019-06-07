## What is Shell
Shell is a macro processor which allows for an interactive or non-interactive command execution.
The terminal window contains **shell**, and shell allows you by use of commands to interact with your computer, hence retrieve or store data, process information and various other simple or even extremely complex tasks. 

## Creating files
Creates new empty file.
```
touch file1.txt
```
Creates new file and writes the specified line of text.
```
echo text_line > file1.txt
 or
echo "text_line" > file1.txt
```
Appends the line of text to the file.
```
echo "next_line" >> file1.txt
```
## Printing folder content
Lists only hidden files in a folder
```
ls -ld .?*
```