# My command cheat sheet

## Level 5 → 6: what did ! do in your find command?
- ! is used to represent not so when you find a file that is not executable you write ! -executable

## Level 6 → 7: what does 2>/dev/null do, and why did you need it?
- It is used to remove permission errors when searching thorugh a server. 2> redirects errors to /dev/null and /dev/null is like a black hole which takes all the errors and permission denies

## Level 7 → 8: which command finds a word inside a big file?
- grep can be used to find words in a big file

## Level 8 → 9: why did you need sort before uniq?
- we need sort to sort out things in a file and uniq helps to find uniq lines or words. uniq compare the lines next to each other so if line 3 and line 10 are same it does not notice it which is why we use sort to sort out.

## Level 9 → 10: what does strings do to a binary file?
- it helps get readable text from a binary fileg

## Level 10 → 11: what does base64 -d do?
- decodes base64 text back to original data, d stands for decode

## Level 11 → 12: what was done to the text, and what does tr 'A-Za-z' 'N-ZA-Mn-za-m' do?
- moved every alphabet 13 places from it, so we piped cat file.txt into tr 'A-Za-z' 'N-ZA-Mn-za-m' which rotates A-Z and a-z 13 postion form it

## Level 12 → 13: how did file, xxd -r and the unpack loop get you the password?
-  file command was used to know the type of file than xxd -r was used to turn back text into real file, than we peeled off each layer each layer gave us another file hexdump → gzip → bzip2 → gzip → tar → tar → bzip2 → tar → gzip → text

## Week 4: how do I create, enter and stop my VM?
- to create a VM multipass launch --name myvm --cpus 2 --memory 4G --disk 20G with 2 cpu cores 4g ram and 20gb disk space and to enter first start the VM (multipass start lab) than enter the shell (multipass shell lab) to stop exit it and enter multipass stop lab

## Week 4: how do I find out what a program is and where it lives? (which, type, ls -l /bin)
- which: shows the location of the program
type: shows if a command is built into bash (like cd) or a program file (like cat)
ls -l /bin: lists file in /bin with details

## Week 4: what is a process, and how do I see its parent? (ps -o pid,ppid,cmd, htop)
- a process is a program while it is running; Linux gives each one a number (PID)
pid: process id
ppid: parent process id
ps: display running processed
htop: provide an interactive view of running program

## Week 4: what's the difference between apt update, apt upgrade and apt list --upgradable?
- apt update downloads a fresh catalogue from the warehouse, apt upgrades a program to the latest version and apt list --upgradable shows the list of program that can be upgraded

## Week 4: apt show vs apt policy vs dpkg -L: what does each tell me?
- apt show: Displays package information, description, dependencies, and version.
- apt policy: Shows installed versions and available versions from repositories.
- dpkg -L: Lists all files installed by a particular package.

## Week 4: apt remove vs apt purge?
- apt remove: uninstalls the program but keeps its configiration files
apt purge: uninstalls the program with its configuration files

## Week 4: how do I add a user, add them to a group, and take them out again?
- to add user: sudo adduser name
add to a group: sudo usermod -aG developers user
to take them out:sudo gpasswd -d bikul developers

## Week 4: how do I delete a user safely without leaving orphaned files?
- first check what they own: sudo find / -user bikul 2>/dev/null
- then delete, keeping a backup: sudo deluser --remove-home --backup-to /root bikul

## Week 4: what do r, w and x mean on a folder (not a file)?
- In a folder
r: can list the content of the foler
w: can create, rename modify and delete content in a folder
x: can cd into the folder

## Week 4: what do chmod 775, chmod g+s and chmod +t do?
- chmod 775 means a user can read write and execute a file, group can also do the same but other users can only read and execute
chmod g+s: Sets the SGID bit so new files and directories inherit the directory's group.
chmod +t: allows only the owner of the file to delete it

## Week 4: how do I make a shared team folder? (the 4 steps)
- step 1: create a team
sudo groupadd team

step 2: add users
sudo usermod -aG team user1
sudo usermod -aG team user2

step 3: create a shared folder
sudo mkdir /shared

step 4: set permissions
sudo chmod 2775 /shared
sudo chgrp team /shared

## Week 4: what does capital X do in chmod -R o+rX?
- Capital X adds execute permission only to directories and files that already have execute permission for someone.

## Week 4: why use sudo visudo instead of editing /etc/sudoers directly?
- because visudo checks the edit before saving it because if anything wrong happens nobody can use sudo.

## Week 4: which logs show who used sudo and what apt installed?
-/var/log/auth.log: Records authentication activities, including sudo commands and their users.
/var/log/apt/history.log: Records package installation, removal, and upgrade activities.
/var/log/dpkg.log: Records detailed package installation and removal events.