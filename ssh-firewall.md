# SSH hardening and firewall (Week 5)

## Locking down SSH
- Where the real PasswordAuthentication setting was, and who wrote it:
    It is stored in /etc/ssh/sshd_config and additional config files are also stored in /etc/ssh/sshd_config.d and it is written by cloudinit or system or admin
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
    I used command sudo sshd -T | grep passwordauthentication which showed me passwordauthentication no which tells that passwords are refused.