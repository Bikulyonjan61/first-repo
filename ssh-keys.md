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