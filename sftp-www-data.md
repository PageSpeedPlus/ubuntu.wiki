# How To Enable SFTP for www-data Without Shell Access on Ubuntu 18.04

Aktiviere den Login mit `www-data` 

    usermod -s /bin/bash www-data

Change the ownership on the  `/var/www`  directory to  **www-data**.

```
chown -R www-data:www-data /var/www
```

Now that the directory structure is in place, we can configure the SSH server itself.

## Restricting Access to One Directory

In this step, we'll modify the SSH server configuration to disallow terminal access for  **sammyfiles**  but allow file transfer access.

Open the SSH server configuration file using  `nano`  or your favorite text editor.

```
nano /etc/ssh/sshd_config
```

Scroll to the very bottom of the file and append the following configuration snippet:

```
Match User www-data
ForceCommand internal-sftp
PasswordAuthentication yes
ChrootDirectory /var/sftp
PermitTunnel no
AllowAgentForwarding no
AllowTcpForwarding no
X11Forwarding no
```

To apply the configuration changes, restart the service.

```
systemctl restart sshd
```

You have now configured the SSH server to restrict access to file transfer only for  **www-data**. The last step is testing the configuration to make sure it works as intended.