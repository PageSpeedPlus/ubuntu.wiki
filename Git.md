## Einrichten von Git

Nachdem Sie nun Git installiert haben, sollten Sie es so konfigurieren, dass die erzeugten Commit-Meldungen Ihre korrekten Informationen enthalten.

Dies kann mit dem Befehl `git config` erreicht werden. Insbesondere müssen wir unseren Namen und unsere E-Mail-Adresse angeben, da Git diese Informationen in jeden Commit einbindet, den wir durchführen. Wir können weitermachen und diese Informationen durch Eingabe hinzufügen:

```bash
git config --global user.name "Your Name"
git config --global user.email "youremail@domain.com"
```

Wir können alle Konfigurationselemente sehen, die durch Tippen eingestellt wurden:

```bash
git config --list
```
**Output:**
```bash
user.name=Your Name
user.email=youremail@domain.com
```

Die von Ihnen eingegebenen Informationen werden in Ihrer Git-Konfigurationsdatei gespeichert, die Sie optional mit einem solchen Texteditor von Hand bearbeiten können:

```bash
nano ~/.gitconfig
~/.gitconfig contents
[user]
  name = Your Name
  email = youremail@domain.com
```

Es gibt viele andere Optionen, die Sie einstellen können, aber das sind die beiden wesentlichen, die benötigt werden. Wenn Sie diesen Schritt überspringen, werden Sie wahrscheinlich Warnungen sehen, wenn Sie sich auf Git festlegen. Das macht Ihnen mehr Arbeit, denn dann müssen Sie die Commits, die Sie mit den korrigierten Informationen gemacht haben, überarbeiten.


* [https://www.digitalocean.com/community/tutorials/how-to-use-git-effectively](https://www.digitalocean.com/community/tutorials/how-to-use-git-effectively)