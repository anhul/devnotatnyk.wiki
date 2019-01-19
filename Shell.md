Environment variables:
$DISPLAY	display number
$HOME		home directory

Wildcards:
* - represents zero or more characters
? - represents a single character
[] - represents a range of characters

Regular expressions:
^	Matches the beginning of lines.
$	Matches the end of lines.
.	Matches any single character.
*	Matches zero or more occurrences of the previous character
[chars]	Matches any one of the characters given in chars, where chars is a sequence of characters. You can use the - character to indicate a range of characters.
e.g:
[0-9]	Matches any digit from the range  
\<word\>	Matches a separate word 

Piping and redirection
>    Redirect STDOUT to a file.
>>   Append STDOUT to the end of a file.
2>   Redirect the STDERR to a file.
<    Pass the contents of a file to a program as STDIN.
|    Feed the STDOUT of the program on the left as STDIN to the program on the right. 
"command" > "file"	write command log to the specified file
"command" >> "file"	append command log to the specified file

man <command>		long help
<command> --help	short help
man -k <search term>    search for man pages containing the search term

pwd	current directory
ls	list of the content
ls -a	hidden content
ls -l	long list
ls -al	long list of all files and directories
ls -al | more	long list with the possibility to scrol window
ls -al | less	long list with scrolling
more <file>	makes it possible to view file content from a shell	
cd ~	home directory
cd	home directory
cd /	root directory
cd ..	back
cd -	previous directory

!!	execute a previous command (useful wheh some extention is added: e.g !! -c)

mkdir <dir> 	create directory
rm <file>	remove file
rmdir <dir>	remove empty directory
rm -r <dir>	remove directory and all content
cp <file> <dirpath>	copy the file to the directory
mv <file> <dirpath>	move the file to the ditectory
	<dirpath> .	current directory
chmod <mode> <file>	change file permissions
	<mode>	 e.g. 777, +-rwx, ugo+-rwx
	-R	for all content in the folder


df -hT	shows a file system info
du -h <file/dir_name>	a size of the item
sudo fdisk -l <disk>	list disk partitions

su	login as a super user
su <username> 	login as a common user
touch <newfilename>	creates new file
Ctrl+Z+bg	move program execution to the background
dpkg --get-selections	lists all installed packages
dpkg --get-selections > <file>	save the list of all installed packages to the file

sudo apt-get update	updates list of software available in the repository
     apt-cache search <regex>	displays available information about installed
                                and installable packages. It works with local cache basing on the'update' command results
sudo apt-get install <program>	installs specified program
sudo apt-get remove <program>	removes specified program
sudo apt-get remove --purge <program>	removes specified program together with configurations
sudo apt-get autoremove		removes dependencies of the deleted programs
sudo apt-get clean	removes local copies of the downloaded software
sudo add-apt-repository ppa:maarten-baert/simplescreenrecorder	add new software repository

apt-get update && apt-get -y upgrade && apt-get -y dist-upgrade upgrades all the system

sudo shutdown -h now	shut down computer 
sudo poweroff	shut down computer
sudo shutdown -r now	restarts computer
sudo reboot	restarts computer

which <program> 	shows where a program is installed
whatis <program>	gives short description of the program purpose
alias 	list all defined aliases
expr <math expr with spaces>	calculates math expression

find <start directory> -name <part or full name>	finds the file
find <start directory> -mtime -1	shows files modified in last 24 hours
find -maxdepth 1 -name <part or full name>

grep <string> <file>		search for the string in the specified file (string can be in quotes or without them) 
grep -i <string> <file>		case insensitive search
grep <string> <file_pattern>   	search in files which names correspond the <file_pattern>
grep -n <string> <file>		print number of the matching line in the file
grep -c <string> <file> 	print count of the matching lines, output supressed
grep -w <string> <file>		search for the separate word in a file
grep -A <n> <string> <file>	search for the string and print also <n> lines after the matching line
grep -B <n> <string> <file>     search for the string and print also <n> lines before the matching line
grep -C <n> <string> <file>     search for the string and print also <n> lines before and after the matching line
grep -r <string> *		search for the string recursively in all files (in current dir and subdirs)
grep -v <string> *		print the lines of all files in the current dir which do not contain specified string
grep -l <string> *		print all files in the current dir containing the string
grep -o <string> <file>		search for the string in the file and print only the matched (non-empty) parts of a matching line, with each such part on a separate output line.
grep -ob <string> <file>	search for the string in the file and print only the matched parts of a matching line and possition of a part in the line	
grep -wo <word> <file> | wc -l	print a number of matching words in a file

wc -w <file>	print number of words in a file
wc -l <file>	print number of lines in a file
wc -m <file>	print number of symbols in a file
wc -c <file>	print number of bytes in a file
wc <file1> <fileN> print mentioned above things for one or more files
wc 		process the stdin input (use CTRL+D to signal about the end of the STDIN)

head <file>	shows 10 first lines in the file
tail <file>	shows 10 last lines in the file
head/tail -<number> <file>	shows specified number of lines 

sudo ufw status		shows status of the firewall

tar -xvf <archive>	untar archive to the current directory
tar -xjf <bzip2 archive>	untar bz2 archive to the current directory
unzip <zip archive>	unzip zip archive to the current directory
unzip <zip archive> -d <destination>	unzip zip archive to the destination directory

ln -s <target file or dir> <symlink>	creates symbolic link to the target file or directory

lsb_release -a	shows Linux version

gnome-open <file>	opens the file using default program for this file type
gnome-terminal		launches terminal

ifconfig	prints properties of the network interfaces

date	shows current date and tab

crontab -l	prints content of the cron file
crontab -e	opens crontab for editing
crontab -r	removes user cron file
27 23 27 8 4 DISPLAY=:0 gedit	an example how to run an application GUI 

exec bash      refresh bash console