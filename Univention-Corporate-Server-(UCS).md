# [Univention Corporate Server (UCS)](https://www.univention.de/produkte/ucs/)

Univention Corporate Server (UCS) ist die innovative Basis, um Serveranwendungen und ganze IT-Infrastrukturen wirtschaftlich zu betreiben und einfach zu administrieren. UCS eignet sich optimal für das Management verteilter, heterogener und virtualisierter IT-Umgebungen, egal ob Sie Microsoft Windows, Mac OS X oder Linux-Systeme einsetzen.

Download: [Univention Corporate Server ISO](https://updates.software-univention.de/download/images/UCS-Installation-amd64.iso) oder [VMWare, VirtualBox, KVM Image etc.](https://www.univention.de/download/download-ucs/)

* [ONLYOFFICE Document Server mit Nextcloud](https://www.univention.de/produkte/univention-app-center/onlyoffice-document-server-mit-nextcloud/)

## ONLYOFFICE Document Server mit Nextcloud

Was die Industrie braucht, bekommt sie! Beliebte kostenlose Dienste wie Google Drive, die das Teilen und Bearbeiten von Dokumenten kombinieren, haben seit Langem einen hohen Wert für Studenten, Freelancer und Unternehmen. Größere Unternehmen streben jedoch vor allem in Bezug auf Verantwortung und Entwicklung nach mehr Sicherheit und Integration. Aus dieser Lücke entstanden Kombos von On-Premise-Lösungen für die interne Zusammenarbeit.

Bereits 2017 haben wir eine Integrations-App für Nextcloud entwickelt, mit der Sie direkt in der Nextcloud-Schnittstelle Dateien bearbeiten und so zusammenarbeiten können, dass Daten zwischen den Editoren und der Cloud-Plattform übertragen werden. In dieser Kombination waren OOXML-basierte Editoren (mit DOCX, XLSX und PPTX im Kern) zum Erfolg bestimmt, da der Markt nur Optionen anbot, die hauptsächlich für ODF-Dateien konzipiert waren.

Die Unplugged-Natur von Open Source wiederum unterstützte die App-Entwicklung weitestgehend. Heute wird die ONLYOFFICE-Nextcloud-Combo bereits von einer Reihe von bekannten Namen aus verschiedenen Bereichen verwendet, wie  [WayRay](https://wayray.com/),  [Promotion Santé Wallis](https://www.promotionsantevalais.ch/de/uber-103.html),  [Inblay](https://www.inblay.mx/)  und vielen anderen.

### [![Screenshot vom ONLYOFFICE Online Editor](https://www.univention.de/wp-content/uploads/2018/11/document_editor_nextcloud-591x337.png "Screenshot vom ONLYOFFICE Online Editor")](https://www.univention.de/wp-content/uploads/2018/11/document_editor_nextcloud.png)

### So funktioniert die Integration von ONLYOFFICE-Nextcloud

Die drei Hauptkomponenten sind ONLYOFFICE Document Server zur Bearbeitung vor Dokumenten, Nextcloud Server zur Verwaltung und Freigabe von Dokumenten und die Integrations-App (Konnektor) zur Übertragung von Dokumenten zwischen dem Editor und dem Speicher. Lassen Sie uns kurz die Rolle des letzteren in diesem System erläutern.

#### Datenaustausch

ONLYOFFICE und Nextcloud sind in verschiedenen Sprachen (Node JS/JS und PHP, entsprechend) geschrieben und bestehen aus unterschiedlichen Formaten und Methoden, wodurch sich die Apps auf dem User-Server technisch völlig fremd sind. Ein Datenaustausch ist daher unmöglich, es sei denn, er wird konvertiert und neu strukturiert, um den Formaten des Gegenübers zu entsprechen. Deshalb brauchten wir die spezifische App, die als Brücke zwischen den beiden Applikationen dient.

#### Management & Konfiguration

Grob gesagt stellt die Integrations-App Ihrem System Folgendes zur Verfügung:

-   Eine Konfigurationseinheit (Einstellungsverzeichnis) zur Verwaltung des Datentransports zwischen den Instanzen ONLYOFFICE und Nextcloud;
-   Eine spezielle Seite, um die Editoren innerhalb der Benutzeroberfläche unterzubringen;
-   Eine Reihe von Oberflächenelementen zur Verarbeitung von Aktionen;
-   Handler, um das Speichern und Teilen von Dateien sowie anderer Operationen zu unterstützen.

#### Kompatibilität von ONLYOFFICE und Nextcloud

Da sowohl ONLYOFFICE als auch Nextcloud Features und Änderungen in den neuen Versionen hinzufügen, modernisieren wir die App stetig, damit sie die neuen Datenformate beider Dienste weiterhin erkennt.

Außerdem unterstützen wir bei jeder Aktualisierung nicht nur die neuesten Versionen, sondern auch alle vorherigen Generationen. So war es beispielsweise bei der Aktualisierung einer App für Nextcloud 13 entscheidend, dass sie noch vollständig mit Nextcloud 12, 11, 10 und so weiter funktioniert.

### ONLYOFFICE-Nextcloud vorkonfiguriert in der UCS-Umgebung

Im Univention Corporate Server funktioniert das ONLYOFFICE-Nextcloud-System ähnlich wie anderswo, d. h. über eine Integrationsanwendung. Die vorkonfigurierte Umgebung erfordert jedoch viel weniger Routine für die Installation, Konfiguration und Updates und ist für Administratoren mehr UX-optimiert.

Der Installationsprozess ist weitgehend automatisiert, da die Einstellungen vorkonfiguriert sind. Wenn es sich um ein Update handelt, werden die zusätzlichen Konfigurationsdaten (Skripte, Adressen und Domänen) automatisch aus den alten Versionen übernommen.

### Weitere Erweiterungsmöglichkeiten mit Univention App Center Apps

Darüber hinaus können andere in UCS arbeitende Apps die Vorteile der ONLYOFFICE-Nextcloud-Kombination noch zusätzlich ergänzen. So können Sie beispielsweise den Datentransfer zwischen den Diensten domänenweit mit  [Let’s Encrypt](https://www.univention.de/produkte/univention-app-center/app-katalog/letsencrypt/)  weiter absichern. Let’s Encrypt stellt dem Server automatisch aktualisierte SSL/TLS-Zertifikate zur Verfügung.

### Eine Sharing-Plattform und kollaborative Office-Suite für UCS-Anwender: Vorteile und Anforderungen

Mit ONLYOFFICE und Nextcloud in UCS erhalten Sie eine ausgeklügelte Kombination aus einer Sharing-Plattform und einer kollaborativen Office-Suite, die sicher und skalierbar ist sowie alle gängigen Dokumentenformate verarbeitet.

Die weitgehend automatisierte Plattform erfordert eine minimale manuelle Konfiguration. Dies ist von besonderem Vorteil für Unternehmen mit begrenztem technischen Personal wie z. B. Schulen.

Um allen Anforderungen gerecht zu werden, bietet ONLYOFFICE zwei Versionen an. Erstens die kostenlose Open-Source-Version für kleine und mittlere Teams für bis zu 20 Sitzungen. Zweiten, die geschäftsspezifische Integration Edition, die flexibel in der Anzahl der Benutzer ist und mehr professionelle Funktionalität bietet.

* [ONLYOFFICE Document Server mit Nextcloud](https://www.univention.de/produkte/univention-app-center/onlyoffice-document-server-mit-nextcloud/)
* [How to install Nextcloud integrated with ONLYOFFICE using Univention Virtual Appliance](https://www.howtoforge.com/tutorial/how-to-install-nextcloud-integrated-with-onlyoffice-using-univention-virtual-appliance/)

## Wie kann man ONLYOFFICE in Nextcloud integrieren?

1. Software-Anforderungen
2. Installation von ONLYOFFICE Document Server v.4.2.2
3. Eigene Cloud/Nextcloud ONLYOFFICE Integrations-App aktivieren
4. Eigene Cloud/Nextcloud ONLYOFFICE Integrations-App konfigurieren
5. Erste Schritte mit ONLYOFFICE

Nextcloud ist ein Fork des eigenen Cloud-Projekts, das Ihnen die Möglichkeit bietet, einen Cloud-Speicherdienst auszuführen, den Sie selbst verwalten und kontrollieren. Außerdem können Sie seine Funktionalität mit verschiedenen Apps aus dem Nextcloud App Store erweitern. Vor kurzem wurde diese Sammlung mit einer neuen App - ONLYOFFICE - aktualisiert, die es Benutzern ermöglicht, Nextcloud, wie z.B. ownCloud, mit Online-Dokumenteneditoren von ONLYOFFICE zu integrieren, um Textdokumente, Tabellenkalkulationen und Präsentationen einfach zu erstellen, zu bearbeiten und zusammenzuarbeiten.

### Software-Anforderungen

- Nextcloud Version 11.0.2 oder höher. Um es zu installieren, folgen Sie den Anweisungen hier.
- ONLYOFFICE Document Server Version 4.2 oder höher.
- OwnCloud/Nextcloud ONLYOFFICE Integration App.

### Installation von ONLYOFFICE Document Server

Um die neueste Version von ONLYOFFICE Document Server zu installieren, können Sie die Pakete .deb oder.rpm oder ein offizielles Docker-Image verwenden. Der einfachste Weg ist die Verwendung von Docker.

Bevor Sie mit der Installation beginnen, stellen Sie sicher, dass Ihre Maschine die folgenden Systemanforderungen erfüllt:

- CPU: Dual-Core 2 GHz oder besser
- RAM: 4 GB oder mehr
- Festplatte: mindestens 2 GB freier Speicherplatz
- Mindestens 2 GB Swap
- Betriebssystem: amd64 Linux-Distribution mit Kernel-Version 3.10 oder höher
- Docker: Version 1.10 oder höher

Führen Sie dann Docker aus und führen Sie den folgenden Befehl aus:

`docker run -i -t -d -p 80:80 onlyoffice/documentserver`

Dadurch wird Document Server und alle Abhängigkeiten, die es benötigt, installiert. Führen Sie ONLYOFFICE in Ihrem Browser aus, um die Funktion zu überprüfen.

`Dokumentenserver läuft`

Bitte beachten Sie, dass ONLYOFFICE Document Server und Nextcloud auf verschiedenen Rechnern installiert sein müssen, da es sonst zu Integrationsproblemen kommen kann.

### Aktivieren der Integrationsapp Eigene Cloud/Nextcloud ONLYOFFICE aktivieren

Laden Sie die Integrationsapp ownCloud/Nextcloud ONLYOFFICE von GitHub herunter und legen Sie sie in das Verzeichnis /apps auf Ihrem Nextcloud-Server:

cd apps / 
git clone https://github.com/ONLYOFFICE/onlyoffice-owncloud.git onlyoffice

Rufen Sie Nextcloud auf, öffnen Sie die Seite mit nicht aktivierten Apps und klicken Sie auf Aktivieren für die Anwendung ONLYOFFICE.

### Nächste Cloud-Apps

- Eigene Cloud/Nextcloud ONLYOFFICE Integrations-App konfigurieren
- Öffnen Sie die Nextcloud Admin-Einstellungen, gehen Sie zum Abschnitt ONLYOFFICE und geben Sie die Adresse des 
- Server mit installiertem ONLYOFFICE Document Server:

https://<documentserver>>

### Nächste Cloud ONLYOFFICE-Integrationsanwendung

Wenn Sie die Document Server-URL aus dem Browser kopieren, fügen Sie bitte nicht /welcome/ hinzu.

### Erste Schritte mit ONLYOFFICE

Um Ihr Dokument zu bearbeiten, wählen Sie einfach die Option Öffnen in ONLYOFFICE aus dem Menü des entsprechenden Dokuments.

### Erste Schritte mit ONLYOFFICE

Um ein neues Textdokument, eine neue Kalkulationstabelle oder eine neue Präsentation zu erstellen, klicken Sie auf die Schaltfläche + oben in der Nextcloud-Schnittstelle und wählen Sie einen geeigneten Dateityp aus.
