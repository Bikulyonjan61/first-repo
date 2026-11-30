# VM Setup: Week 4

## 1. Install
- Command I used to install Multipass:
    brew install --cask multipass
- How I checked it worked:
    multipass list
    multipass shell lab
    lsb_release -a
    whoami

## 2. Launch the VM
- My launch command:
    multipass launch --name lab --cpus 2 --memory 2G --disk 10G
- What each flag does: 
    --name: name of vm
    --cpus: cpu core allocation for vm
    --memory: memory allocation
    --disk: space allocation
- Commands to start, enter, stop the VM:
    start: multipass start lab
    enter: multipass shell lab
    stop: multipass stop lab

## 3. What I found inside
- Ubuntu version and chip type (aarch64 = arm64):
    by typing lsb_release -a i can see the verison, Ubuntu 26.04.1 LTS
    uname -m shows the architecture it use that is aarch64
- VM IP vs Mac IP:
    both ips are different in different network. VM 192.168.252.2 vs Mac 192.168.1.69
- Why they are different:
    they are different because vm is on multipass own private network and mac acts as the router

## 4. Linux folder layout
- /etc:config file for the whole system
- /var/log: it has data that changes such as cloud-init.log and auth.log
- /home: users personal folder
- /usr and why /bin -> usr/bin: installed program and their files. /bin is a link (shortcut) to /usr/bin"
- /proc: short for processes prints live info from the kernel when you read it

## 5. What I learned
- Why /proc/meminfo is 0 bytes but shows numbers: 
    because it is not stored in disk but in kernel and while opeing kernel creates the answer it is live data written by kernel.
- "Everything is a file" means:
    Linux makes every system information look like a normal file
- MemFree vs MemAvailable:
    MemFree: ram nobody is using.
    MemAvailabe: ram that can be used when a program needs it
    
## 6. Checking a server (Upskill Day 3)
- uptime shows: shows time since the VM has started         load average 0.04, 0.01, 0.00 means: shows how busy cpu has been in 1,5 and 15 min
- With 2 CPUs, a load of 2 means: the cpu is fully busy
- How I found who the 2nd "user" was (3 commands): using loginctl list-sessions it shoes me the current active sessions
- timedatectl: local vs UTC, and what NTP does: local means my local time that is nepal timezone time and UTC means world clock time and NTP means Network Time Protocol used to synchronize time over a network
- Why companies set servers to UTC: because local time varries from places and UTC is a world time same everywhere
- Changing the time zone: sudo timedatectl set-timezone UTC or sudo timedatectl set-timezone Asia/Kathmandu
- Changing the hostname (command + the 2 files that hold it): sudo hostnamectl set-hostname bikul. 2 files that holds hostname is cat /etc/hostname and cat /etc/hosts
- Why my prompt didn't change, and the fix: exec bash (bash reads the name when it starts)
- Why /etc/hosts might be reset after reboot: because cloud-init manages it

## 7. Working faster (Upskill Day 5)
- nano: save / exit / search keys:  save- ctrl+o, exit- ctrl+x and search key- ctrl+w
- less: / vs ? when searching, G and g: less: / searches forward,? backward, G: end , g: start
- Why /var/log/syslog was out of date, and where the real logs are: In modern Ubuntu system logs are kept in systemd and only a copy is kept in /var/log/syslog
- journalctl -u <service> --since "1 hour ago": this command shows the system logs related to <service> in last 1 hour
- Dotfiles (.bashrc, .bash_history): these are hidden files .bashrc runs everytime bash starts and .bash_history stores the command previous executed in the terminal
- history, !!, sudo !!, Ctrl+R: history shows all the command i have typed since the start of VM, !! re-runs the last command, sudo !! re-runs the previous command as admin, ctrl+R: shows the past commands
- Tab once vs Tab twice: tab once: fills the incomeplete command and tab twice shows several files that start with that
- Why never type a password into a command:    because it is stored in history and anyone with access can view it