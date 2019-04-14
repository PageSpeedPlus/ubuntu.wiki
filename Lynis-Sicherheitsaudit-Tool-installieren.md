Lynis ist ein Open-Source-Sicherheitsaudit-Tool für UNIX-Derivate wie Linux, macOS, BSD, Solaris, AIX und andere, das von Cisofy entwickelt wurde. Es führt einen umfangreichen Health Scan Ihrer Systeme durch, um die Systemhärtung und Compliance-Tests zu unterstützen.

## Lynis installieren

Download Repository-Schlüssel :

```bash
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys C80E383C3DE9F082E01391A0366C67DE91CA5D5F
```
### `apt-transport-https` installieren

```bash
apt install apt-transport-https
```

## Lynis-Repository hinzufügen :

```bash
echo "deb https://packages.cisofy.com/community/lynis/deb/ stable main" | sudo tee /etc/apt/sources.list.d/cisofy-lynis.list
```

## Aktualisieren Sie Ihre Paketliste und installieren Lynis.

```bash
apt update && apt install lynis
```

## Audit des laufenden Systems

```bash
lynis audit system
```

[https://kb.virtubox.net/knowledgebase/running-security-audit-debian-ubuntu-lynis/](https://kb.virtubox.net/knowledgebase/running-security-audit-debian-ubuntu-lynis/)

Now you can scan your system for rootkits by running:
lynis audit system

Lynis will perform a few checks and then stops to give you some time to read the results. Press [ENTER] to continue with the scan. At the end, it will show you a summary of the scan.

To run Lynis non-interactively, start it with the --quick option:

lynis --quick

Run Lynis every night a 3:00h.
To run Lynis automatically at night, use crontab -e and add:

0 3 * * * /usr/local/bin/lynis --quick 2>&1 | mail -s "lynis output of my server" you@yourdomain.com)

Replace the email address with your real address.

