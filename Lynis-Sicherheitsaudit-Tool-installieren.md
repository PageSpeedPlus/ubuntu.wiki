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