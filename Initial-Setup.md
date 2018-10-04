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