## DHParams Datei (Diffie–Hellman key exchange)

Der Pfad zur `dhparams.pem` Datei muss in der Webserver Konfiguration hinterlegt sein. Der Standart Pfad lautet: `/etc/nginx/ssl/dhparams.pem`

Existiert die Datei nicht, wird sie wie folgt erstellt: 

```bash
openssl dhparam -out /etc/nginx/ssl/dhparams.pem 4096
```

Erst danach erfolgt der Eintrag in der Webserver Konfiguration:

```bash
nano /etc/nginx/nginx.conf
```

Beispiel Webserver Konfiguration:

```nginx-conf
```