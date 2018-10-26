# Docker Compose installieren

Obwohl wir Docker Compose aus den offiziellen Ubuntu-Repositories installieren können, ist es mehrere kleinere Versionen hinter der neuesten Version, so dass wir Docker Compose aus dem Docker's GitHub-Repository installieren werden. Der untenstehende Befehl unterscheidet sich geringfügig von dem, den du auf der Seite Veröffentlichungen findest. Indem Sie das Flag `-o` verwenden, um zuerst die Ausgabedatei anzugeben und nicht die Ausgabe umzuleiten, vermeidet diese Syntax, dass Sie auf einen Fehler stoßen, der bei der Verwendung von `sudo` verursacht wird.

Wir werden die aktuelle Version überprüfen und gegebenenfalls im untenstehenden Befehl aktualisieren:

```bash
curl -L https://github.com/docker/compose/releases/download/1.21.2/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
```
Als nächstes werden wir die Berechtigungen festlegen:

```bash
chmod +x /usr/local/bin/docker-compose
```

Dann werden wir überprüfen, ob die Installation erfolgreich war, indem wir die Version überprüfen:

```bash
docker-compose --version
```

Dadurch wird die von uns installierte Version ausgedruckt:

**Output:**

```bash
docker-compose Version 1.21.2, Build a13347171
```

[https://www.digitalocean.com/community/tutorials/how-to-install-docker-compose-on-ubuntu-18-04](https://www.digitalocean.com/community/tutorials/how-to-install-docker-compose-on-ubuntu-18-04)