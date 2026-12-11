# SSH hardening and firewall (Week 5)

## Locking down SSH
- Where the real PasswordAuthentication setting was, and who wrote it:
    It is stored in 60-cloudimg-settings.conf and was written by cloud image
- Why my file is called 10-hardening.conf:
    it is 10 as sshd uses the first value it finds, so 10- is read before 60- and wins. and its hardening describes it purpose improving ssh security and conf tells that its a config file
- What each of my 4 lines does:
    PasswordAuthentication no = no pw logins
    KbdInteractiveAuthentication no = Closes a second password-style door
    PermitRootLogin no = Nobody can SSH in as root, not even with a key
    PubkeyAuthentication yes = Keys allowed, written down on purpose
- sshd -t vs sshd -T:
    sshd -t test configuration syntax and checks for errors and sshd -T it displays the effective SSH configuration after processing configuration files
- What the typo showed me (error, exit code, what a restart would have done):
    it showed me error on 10-hardening.conf file, on which line the error is what the error is and exit code 255 which is it failed and if i had restarted ssh will refuse to start and i cant get in on my own server
- The 3 safety rules:
    keep existing ssh session open
    validate before restarting
    test a second connection
- How I proved passwords are refused:
    I used command sudo sshd -T | grep passwordauthentication which showed me passwordauthentication no than i used ssh -o PubkeyAuthentication=no lab → Permission denied (publickey) and checked it

## Ports and firewalls
- A port is like a door through which a program uses the internet for ssh its 22 and for HTTPS its 443
- What ss -tlnp showed on my VM (each line, who it is, who can reach it):
    ss -tlnp shows which doors are open to the outside world in my VM, Here the first 2 127.0.0.54:53  and 127.0.0.53:53 are systemd-resolver and DNS helper and can be reached by the VM itself and 0.0.0.0:22 and [::]:22 are both sshd and can be reachable my anyone
- 0.0.0.0 vs 127.0.0.53, what each means:
    0.0.0.0 is the sshd which listens on every address a machine has and 127.0.0.53 is the DNS helper like local host in /etc/hosts
- A firewall / ufw is: a firewall /ufw is a guard which allows inky the authorized to access a program    On AWS it's called: security groups
- ufw defaults (incoming / outgoing) and why:ufw incloming is drop which means denied and outgoing is acceped because no visitor gets in unless a rule is added but the user can reachout freely (apt update, curl)
- If I enabled ufw with no rules: (your answers to the 3 questions): ufw blocks unauthorired access and if i turn it on with no rule, i will also be blocked as im not added to the rule, if my current session is closed i will be blocked 