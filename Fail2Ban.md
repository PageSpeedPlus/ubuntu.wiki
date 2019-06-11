![Fail2Ban Logo](http://www.fail2ban.org/fail2ban_logo.png)

* [Fail2Ban - Offizielle Webseite](http://www.fail2ban.org/wiki/index.php/Main_Page)
* [Fail2Ban - GitHub](https://github.com/fail2ban/fail2ban)

## Konfig neu laden

`fail2ban-client reload`

## Jail & Actions ausgeben

`fail2ban-client -d`

## Jail Status abfragen

```bash
fail2ban-client status sshd
fail2ban-client status nginx-http-auth
fail2ban-client status nginx-botsearch
fail2ban-client status php-url-fopen
fail2ban-client status monit
fail2ban-client status postfix
fail2ban-client status ee-wordpress
```