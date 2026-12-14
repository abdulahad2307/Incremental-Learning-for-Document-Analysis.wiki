### To Access HPC Cluster

1. Get specific cluster access from supervisor and accept invitation via following steps
    1. Login in https://portal.hpc.fau.de/
    2. Go to User -> Pending invitations -> You will find the specific clusters access invitations -> Open and accept it
2. For connecting to the HPC systems an SSH key pair is required. Set SSH via following steps: https://doc.nhr.fau.de/access/ssh-command-line/#generating-an-ssh-key-pair
    1. To check existing SSH files: `ls -al ~/.ssh`
    2. Create SSH Key: `ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_nhr_fau`
    3. You will be asked to enter a passphrase (YOU ARE REQUIRED TO USE A STRONG PASSPHRASE)
    4. Two key will generated:
        1. A private key `~/.ssh/id_ed25519_nhr_fau` (must be kept secret and local to the machine)
        2. A public key `~/.ssh/id_ed25519_nhr_fau.pub` (has to be uploaded to the HPC portal)
3. Upload SSH public key to the HPC Portal:
    1. Copying RSA public key to clipboard: `cat ~/.ssh/id_ed25519_nhr_fau.pub | pbcopy`
    2. Go to User -> Active accounts -> Go to desire accounts -> Click Add new SSH key -> Set an Alias and Paste the Key Content -> Click Submit
    3. It can take up to two hours until the key has been distributed to all HPC systems.
4. Configuring connection settings:
    1. Set SSH config (`~/.ssh/config`) with the template given in this url: https://doc.nhr.fau.de/access/ssh-command-line/
    2. Replace <HPC ACCOUNT> by the HPC account, as listed in the HPC portal under, Your accounts > Active accounts.
    3. Change the path to the private SSH key at IdentityFile
    4. Check connection: `ssh csnhr.nhr.fau.de` and use your passpharase.