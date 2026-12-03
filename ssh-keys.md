# SSH keys (Week 5)

## What SSH is
 SSH(secure shell) is a way to get on a terminal from another computer through encrypted network it uses public and private key to establish a secure connection

## Public key vs private key (the padlock picture)
- Public key: a key which is stored in server and is like a padlock for the server             where it lives: it lives on the server
- Private key: a secure and private key which is used to open the padlock             where it lives: stays on your computer
- Why a public key can't be used to log in: public key is stored an the server and everyone has a copy of it so its needs a private key to login

## Making a key pair
- Command: ssh-keygen -t ed25519 -C "bikul-macbook"
- What -t ed25519 and -C mean: -t ed25519 is a type of key which is very secure and -C means comment 
- Why I set a passphrase: passphrase encrypts the private key so even if its gets stolen its no use
- The 2 files it made, and their permissions (and why they differ): ed25519 is where private key is stored and only has read and write permission for the user and ed25519.pub stores the public key and everyone has read permssion to it but only the owner has write permission

## Inside the keys
- The 3 parts of the public key line: type, key, comment
- The first line of a private key, and why GitHub scans for it: "-----BEGIN OPENSSH PRIVATE KEY-----" github scans for it to prevent to warn you or block the push
- Fingerprint: "ssh-keygen -lf ~/.ssh/id_ed25519.pub" , and what it's for: the fingerprint is a short ID for comparing keys, e.g. checking it's the same key AWS shows.
- known_hosts: it stores every ssh server's fingerprint you have connected to 

## Rules
- never share the key
- keep it 600
- one key per device
- use a passphrase
- If a private key leaks: create a new key can replace it everywhere its used its can rotate

## Logging in with my key (Week 5, day 2)

### authorized_keys
- What it is: it is a file holding list of public keys that user accepts
- Where it lives: it lives on the .ssh on the users home directory
- Why I used >> and not >: >> adds the public key to the authorized kep file while > replaces it
- What's in mine (2 lines: whose, and which key types): In mine I have multipass padlock which is RSA and the macbooks with is ed25519

### The first attempt
- What happened when I ran ssh ubuntu@<IP> before adding my key: I was refused, Permission denied (publickey), because my key wasn't in authorized_keys yet.
- What (publickey) in the error means: the server only allows key logins. No passwords at all.

### Getting my key onto the VM
- Why ssh-copy-id couldn't work: because ti need a password to word and i cannot use it
- Command to copy the key file into the VM: multipass transfer ~/.ssh/id_ed25519.pub lab:/home/ubuntu/mac-key.pub
- Command to add it to the list: cat ~/mac-key.pub >> ~/.ssh/authorized_keys
- Why I deleted mac-key.pub afterwards: because its no use and i can login to my VM on my own device

### Logging in
- Command: ssh ubuntu@<IP>
- The passphrase it asked for is: it unlocks your private key on the Mac. It's never sent to the server; the server only checks the key proof.

### Proof in the logs
- Command: sudo journalctl -u ssh --since "10 min ago" | grep -i accepted
- How I knew which login was mine: I can match my fingerprint and my key type aswell
- What 192.168.252.1 is: it's your Mac's address on Multipass's private network, where the Mac acts as the VM's router.

## Shortcut file and agent (Week 5, day 3)
- ~/.ssh/config: it stores long ssh command so you dont have to type it everytime and in it host refers to the nickname for the serve and HostName the actual Ip address of the server and user the username you want to login as and identityfile is the private ssh key used for authentication
- Why the file is 600 
SSH configuration may contain sensitive information, such as private key paths and server usernames. SSH also checks permissions to prevent other users from accessing sensitive SSH files.
- What ssh-agent and UseKeychain do, and the risk (lock your Mac)
ssh-agent is a background program that securely manages your SSH private keys while you are logged in. UseKeychain is a macOS-specific SSH configuration option. It allows macOS SSH to use the Apple Keychain to store and retrieve your SSH private key's passphrase. If someone gets access to your unlocked Mac, they may be able to use your already-unlocked SSH agent to authenticate to remote servers.
- ssh -v shows:
The -v option means verbose mode. It displays detailed information about what SSH is doing during a connection.