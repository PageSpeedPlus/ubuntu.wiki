## Creating a New User
Once you are logged in as root, we're prepared to add the new user account that we will use to log in from now on.

`adduser ubuntu`

## Granting Administrative Privileges
As root, run this command to add your new user to the sudo group (substitute the highlighted word with your new user):

`usermod -aG sudo ubuntu`

### Zum Benutzer `ubuntu` wechseln

`su ubuntu`

### Root Privilegien erhalten

`sudo -s`

Geben Sie nun das Passwort des Benutzer `ubuntu` ein

## Deaktivieren Sie Ihr Root-Konto.

Wenn Sie aus irgendeinem Grund Ihr Root-Konto aktiviert haben und es wieder deaktivieren möchten, verwenden Sie den folgenden Befehl im Terminal.....

`sudo passwd -dl root`

## Create the RSA Key Pair
The first step is to create a key pair on the client machine (usually your computer):

`ssh-keygen -b 4096`


## Copying Public Key Using `ssh-copy-id`

`ssh-copy-id username@remote_host`

You may see the following message:

Output
The authenticity of host '203.0.113.1 (203.0.113.1)' can't be established.
ECDSA key fingerprint is fd:fd:d4:f9:77:fe:73:84:e1:55:00:ad:d6:6d:22:fe.
Are you sure you want to continue connecting (yes/no)? yes
This means that your local computer does not recognize the remote host. This will happen the first time you connect to a new host. Type "yes" and press ENTER to continue.

Next, the utility will scan your local account for the id_rsa.pub key that we created earlier. When it finds the key, it will prompt you for the password of the remote user's account:

Output
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
username@203.0.113.1's password:
Type in the password (your typing will not be displayed for security purposes) and press ENTER. The utility will connect to the account on the remote host using the password you provided. It will then copy the contents of your ~/.ssh/id_rsa.pub key into a file in the remote account's home ~/.ssh directory called authorized_keys.

You should see the following output:

Output
Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'username@203.0.113.1'"
and check to make sure that only the key(s) you wanted were added.
At this point, your id_rsa.pub key has been uploaded to the remote account. You can continue on to Step 3.


## If the Root Account Uses SSH Key Authentication
If you logged in to your root account using SSH keys, then password authentication is disabled for SSH. You will need to add a copy of your local public key to the new user's `~/.ssh/authorized_keys` file to log in successfully.

Since your public key is already in the root account's `~/.ssh/authorized_keys` file on the server, we can copy that file and directory structure to our new user account in our existing session.

The simplest way to copy the files with the correct ownership and permissions is with the `rsync `command. This will copy the root user's `.ssh` directory, preserve the permissions, and modify the file owners, all in a single command. Make sure to change the highlighted portions of the command below to match your regular user's name:

Note: The rsync command treats sources and destinations that end with a trailing slash differently than those without a trailing slash. When using rsync below, be sure that the source directory (`~/.ssh`) does not include a trailing slash (check to make sure you are not using `~/.ssh/`).

If you accidentally add a trailing slash to the command, rsync will copy the contents of the root account's `~/.ssh` directory to the sudo user's home directory instead of copying the entire `~/.ssh` directory structure. The files will be in the wrong location and SSH will not be able to find and use them.

`rsync --archive --chown=sammy:sammy ~/.ssh /home/sammy`

Now, open up a new terminal session and using SSH with your new username:

`ssh sammy@your_server_ip`

You should be logged in to the new user account without using a password. Remember, if you need to run a command with administrative privileges, type sudo before it like this:

`sudo command_to_run`

You will be prompted for your regular user password when using sudo for the first time each session (and periodically afterwards).