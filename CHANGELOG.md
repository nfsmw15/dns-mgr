# Changelog

Alle wichtigen Änderungen an dns-mgr werden in dieser Datei dokumentiert.

Das Format basiert auf [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
das Projekt folgt [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.11.4] - 2027-01-01

### Behoben
- **`add-mail` kündigte MTA-STS auch ohne Policy an.** Der `_mta-sts`-Record bekam eine selbst erzeugte ID (Zeitstempel), auch wenn in Mailcow für die Domain gar keine Policy existierte. Live gesehen bei spie-wittlich.de: `_mta-sts` stand seit August 2026 im DNS, die Policy wurde erst am 2027-01-01 angelegt. Jetzt fragt `add-mail` die Mailcow-Datenbank (wie `update-mta-sts`): Gibt es eine aktive Policy, wird `_mta-sts` mit deren ID gesetzt; sonst wird kein `_mta-sts` gesetzt (ein vorhandener entfernt) und ein Hinweis zum Anlegen in Mailcow ausgegeben. Ist Mailcow per SSH nicht erreichbar, bleibt `_mta-sts` unverändert.

### Hinzugefügt
- `update-mta-sts` meldet Mail-Domains, deren `_mta-sts` gesetzt ist, die in Mailcow aber keine aktive Policy haben. `update-mta-sts --prune` löscht diese Records.

## [0.11.3] - 2027-01-01

### Behoben
- **MTA-STS-Policy, Webmail und Autoconfig waren über IPv6 nicht erreichbar.** `add-mail` setzte die AAAA-Records von `autoconfig`, `autodiscover`, `webmail` und `mta-sts` auf `MAILCOW_IPV6`. Über IPv6 landeten diese Namen damit direkt bei Mailcow statt bei Traefik, und Mailcow hat nur das Zertifikat von `MAIL_HOSTNAME`. Live bestätigt: `mta-sts.stoffbluete.de` lieferte über IPv4 die Policy, über IPv6 das Zertifikat `CN=mail.nfsmw15.de` — wer die Policy per IPv6 holt (u.a. Google), bekam sie nicht, `mode: enforce` griff dort also nicht. Jetzt zeigen diese vier Namen per AAAA auf `TRAEFIK_IPV6`; nur `mail.<domain>` zeigt weiter auf Mailcow (SMTP/IMAP laufen nicht über Traefik).
- `_autodiscover._tcp`-SRV zeigte auf `mail.<domain>` (über IPv6 falsches Zertifikat) — jetzt auf `MAIL_HOSTNAME`.

### Hinzugefügt
- `fix-mail-records [--dry-run]` korrigiert beides einmalig bei bestehenden Mail-Domains.

## [0.11.2] - 2027-01-01

### Geändert
- **`HETZNER_PRIMARY_IP` nimmt mehrere Adressen an** (Leerzeichen oder Komma getrennt), z.B. `"94.130.50.108 2a01:4f8:10b:f101::119"`. Neue sekundäre Zonen bei Hetzner bekommen alle Adressen als Primary, damit Hetzner auch über IPv6 abgleichen kann. Eine Zone gilt als eigene, wenn eine dieser Adressen eingetragen ist (Vorgabe fürs Löschen und für `hetzner-sync`). Ohne Angabe gilt weiter `PUBLIC_IPV4`.

## [0.11.1] - 2027-01-01

### Behoben
- **`add-mail` setzte den MX auf `mail.<domain>` statt auf `MAIL_HOSTNAME`.** An Mailcow wird nur das Zertifikat von `MAIL_HOSTNAME` verteilt; der MX passte damit weder zum Zertifikat noch zu einer MTA-STS-Policy mit `mx: <MAIL_HOSTNAME>`. Bei `mode: enforce` verweigern Server, die MTA-STS beachten, dann die Zustellung. Neue Domains bekommen jetzt den richtigen MX, bestehende Zonen müssen einmalig umgestellt werden.
  Ist MTA-STS in Mailcow aktiv, muss auch der `mx:`-Eintrag der Policy auf `MAIL_HOSTNAME` zeigen. Die TLSA-Records unter `_25._tcp.mail.<domain>` der übrigen Domains werden damit nicht mehr gebraucht, schaden aber nicht.
- `add-mail` bricht ab, wenn `MAIL_HOSTNAME` nicht gesetzt ist — sonst entstünde der MX `10 .`.
- `hetzner_has_secondary_ns` liest per Here-String statt aus einer Pipe: `grep -q` konnte unter `pipefail` über SIGPIPE fälschlich „kein Hetzner-NS“ melden.

## [0.11.0] - 2027-01-01

### Hinzugefügt
- **Hetzner Secondary DNS per API:** Ist `HCLOUD_TOKEN` gesetzt, wird jede neue PowerDNS-Zone automatisch als sekundäre Zone bei Hetzner angelegt. Bisher musste das von Hand passieren; ohne die Zone antworten Hetzners Nameserver mit `REFUSED` und die DENIC lehnt die Delegation ab (live aufgetreten bei `foxwave.de`). Beim Löschen einer kompletten Zone wird die sekundäre Zone mit entfernt.
- `hetzner-sync [<domain>] [--dry-run]` legt fehlende sekundäre Zonen nachträglich an.

### Behoben
- Beispielconfig, `init-config` und READMEs nannten `helium`/`oxygen`/`hydrogen` als Nameserver. Die bedienen nur primäre Zonen bei Hetzner; für eigene Zonen per AXFR sind es `ns1.first-ns.de`, `robotns2.second-ns.de` und `robotns3.second-ns.com`.
- READMEs: `allow-axfr-ips` fehlte in der PowerDNS-Konfiguration.

## [0.10.1] - 2026-12-21

### Behoben
- **Menü: Umlaute und Pfeile fehlten oder erschienen als Bytesalat**, wenn die SSH-Sitzung ohne UTF-8-Locale läuft (`LANG=C`/POSIX, live auf „traefik“). Die Punkte „Änderungen übernehmen“ und „Abbrechen“ waren dadurch leer. Das Menü schaltet jetzt bei Bedarf auf `C.UTF-8` um.
- Menü: zu lange Hinweistexte wurden abgeschnitten — gekürzt.
- Menü: ESC im Hauptmenü beendete sofort das ganze Menü — wer wie in den Untermenüs mit ESC „zurück“ wollte, fiel heraus. Jetzt kommt erst eine Rückfrage.
- Menü: Ein unerwarteter Fehler in einem Menüpunkt beendete wegen `set -e` das ganze Menü. Jeder Menüpunkt läuft jetzt in einer Subshell; bei einem Fehler gibt es eine Meldung und es geht zurück ins Hauptmenü.
- Menü: Beim Entfernen kam die Rückfrage von `remove` als Textzeile im Terminal, man schien aus dem Menü zu fallen. Das Menü fragt jetzt selbst im Dialog und nennt dabei, was genau gelöscht wird (nur Traefik-Config / Records in der übergeordneten Zone / komplette Zone — bei letzterem ist „Nein“ vorausgewählt). `remove` läuft danach mit `--force`.
- `remove`: Die Rückfrage bei einer Domain ohne DNS-Zone lautete „(keine DNS-Zone gefunden) und Traefik-Config löschen?“ — jetzt „Keine DNS-Zone für <domain> gefunden. Nur die Traefik-Config löschen?“.

## [0.10.0] - 2026-12-21

### Hinzugefügt
- **Menü (whiptail):** `dns-mgr` ohne Argumente im Terminal bzw. `dns-mgr menu`. Deckt Dienst anlegen/ändern/entfernen, Cert-Targets (anzeigen, anlegen, ändern, löschen, SSH-Zugang), Zertifikate deployen und eine Übersicht ab. Das Menü fragt nur Werte ab und ruft am Ende die normalen Befehle auf; vor dem Ausführen zeigt es den fertigen Befehl zur Bestätigung. „Dienst ändern“ wählt die Domain aus den vorhandenen Traefik-Configs, belegt die aktuellen Werte vor und markiert Änderungen mit `*`. Für Basic-Auth genügen Benutzer und Passwort (Hash per `openssl passwd -apr1`). Beim Anlegen eines Cert-Targets lässt sich die Domain aus `acme.json` auswählen.
- Ohne Terminal (Cron, Pipes) zeigt `dns-mgr` ohne Argumente wie bisher die Hilfe.

### Geändert
- Das Auslesen der aktuellen Werte in `edit` ist in eine eigene Funktion `edit_load_current` ausgelagert, damit das Menü sie mitnutzt. Am Verhalten von `edit` ändert sich nichts.

## [0.9.1] - 2026-12-20

### Geändert
- `cert-target list` zeigt nur noch die Targets. Bisher hing wie bei `cert-list` die komplette Zertifikatsliste aus `acme.json` dran (live rund 50 Einträge). `cert-list` zeigt weiter beides.

## [0.9.0] - 2026-12-20

### Hinzugefügt
- **Cert-Targets per Befehl verwalten:** `dns-mgr cert-target add|edit|remove|list|ssh-setup`. Bisher ging das nur durch Anpassen von `CERT_TARGETS` in `dns-mgr.conf`. Die per Befehl angelegten Targets landen in einer eigenen Datei (`cert-targets.conf` neben der Config, Pfad über `CERT_TARGETS_FILE` änderbar). `dns-mgr.conf` wird nie umgeschrieben. Targets aus `CERT_TARGETS` gelten weiter, haben bei gleichem Namen Vorrang und werden per `cert-target` nicht geändert.
- `add` und `edit` mit neuem Host richten den SSH-Key-Login auf `root@<host>` ein: Verbindung testen, bei Bedarf Key erzeugen, per `ssh-copy-id` übertragen. Geht das nicht (z.B. root-Login per Passwort gesperrt), wird der Public Key zum manuellen Eintragen ausgegeben. Anschließend läuft ein Test-Deploy. Beides abschaltbar mit `--no-ssh-setup` / `--no-deploy`.
- Eingaben werden geprüft: absolute Pfade, oktale Rechte, kein `:` in Feldern (sprengt sonst das Speicherformat), Warnung wenn die Domain noch nicht in `acme.json` steht.
- `cert-list` zeigt die Quelle jedes Targets (`dns-mgr.conf` oder `cert-target`).

## [0.8.4] - 2026-12-20

### Behoben
- **`remove` ließ bei Subdomains die DNS-Records stehen.** Der Befehl prüfte nur, ob es eine eigene Zone mit dem Namen der Domain gibt (z.B. `mdm.nfsmw15.de`). Liegt die Subdomain in einer übergeordneten Zone (`nfsmw15.de`), meldete er „Zone nicht gefunden“, und A/AAAA blieben stehen. Traefik-Config und pfSense-Override wurden dagegen korrekt entfernt. Jetzt werden in diesem Fall die A/AAAA-Records der Subdomain und von `www.<sub>` aus der übergeordneten Zone gelöscht, wie beim Aufräumen in `hestia-sync`. Die übergeordnete Zone und andere Records auf dem Namen bleiben erhalten. Die Rückfrage nennt jetzt, was genau gelöscht wird.

## [0.8.3] - 2026-12-20

### Hinzugefügt
- `add-service --ipv4=<ip>` setzt den A-Record auf eine andere öffentliche IP als `PUBLIC_IPV4` (z.B. Dienste auf WAN2/WAN3). `edit --ipv4=<ip>` ändert ihn nachträglich; die Vorschau von `edit` zeigt den neuen A-Record mit an.

### Behoben
- **`edit` setzte den A-Record auf `PUBLIC_IPV4` zurück.** `edit` ruft intern `add-service` auf, gab den bestehenden A-Record aber nicht weiter. Dienste auf einer anderen öffentlichen IP verloren dadurch bei jedem `edit` ihre IP. Live aufgetreten bei `turn.nfsmw15.de` (.79 → .108). Jetzt wird der aktuelle A-Record per `--ipv4=` durchgereicht und bleibt erhalten.
- **`deploy-certs` zählte erfolgreiche Targets als „übersprungen“.** Die letzte Zeile von `cert_deploy_target` (`[[ $target_name == "mailcow" ]] && …`) lieferte für alle anderen Targets Exit-Status 1. Betraf coturn, mumble, headwind usw. Die Zertifikate wurden trotzdem korrekt deployt, nur die Zusammenfassung war falsch.

## [0.8.2] - 2026-11-07

### Hinzugefügt
- **`edit` kennt Extra-Pfade:** `--extra-path=/pfad:ip:port[:insecure]` fügt einen hinzu (gleicher Pfad wird ersetzt), `--no-extra-path=/pfad` bzw. `--no-extra-paths` entfernt einen bzw. alle. Die Anzeige von `edit <domain>` listet vorhandene Extra-Pfade mit auf.
- **Englische Dokumentation** als `README.en.md`, mit Sprachumschalter in beiden READMEs. Dazu ein Hinweis, welche Komponenten zwingend sind (PowerDNS + Traefik) und welche optional (HestiaCP, Mailcow, pfSense).

### Geändert
- `LICENSE` enthält jetzt den vollständigen, unveränderten AGPL-3.0-Text statt nur des Lizenzhinweises — GitHub erkennt die Lizenz dadurch korrekt (vorher „Other“). Der Copyright-Hinweis steht weiterhin im Script-Header und in der README.

### Behoben
- **`add-service --extra-path` erzeugte eine kaputte Traefik-Config.** Der Extra-Router wurde per `cat >>` ans Dateiende gehängt — also unterhalb von `services:` statt unter `routers:`, gefolgt von einem zweiten `services:`-Key. Traefik las den Router dadurch als ungültigen Service bzw. verwarf den Haupt-Service. Fix: `write_traefik_http` baut Extra-Router und -Services jetzt direkt in die jeweiligen Blöcke ein. Bestehende, von Hand korrigierte Configs (z.B. `cp-nfsmw15-de.yml` mit `-pma`-Router) werden beim Auslesen erkannt.
- **`edit` löschte Extra-Pfade.** `edit` schreibt die Traefik-Config komplett neu, gab vorhandene Extra-Pfade aber nicht weiter — jeder `edit`-Aufruf entfernte z.B. den phpMyAdmin-Router. Jetzt werden sie aus der YAML gelesen und beibehalten.
- **Extra-Pfade umgingen `--basic-auth`.** Der Extra-Router hatte keine Middlewares, ein Passwortschutz der Hauptroute galt für den Pfad also nicht. Extra-Router erben jetzt `https-forward`, `hsts` (falls aktiv) und die Basic-Auth der Hauptroute.
- `--extra-path` bei `--no-traefik`/`--type=tcp` hängte Router an eine nicht existierende bzw. die TCP-Config an — wird jetzt mit Warnung ignoriert. Ungültige Angaben (ohne führendes `/`, fehlender Port) brechen mit Fehlermeldung ab.
- Fehlten `MAILCOW_IP` oder `HESTIA_IP` komplett in der Config (statt leer gesetzt), brach das Script wegen `set -u` schon beim Start ab — auch bei Befehlen, die weder HestiaCP noch Mailcow nutzen.

## [0.8.1] - 2026-11-07

### Behoben
- **`hestia-sync` löschte Zonen, obwohl in HestiaCP nichts entfernt wurde.** Lieferte `v-list-web-domains` für einen User kurzzeitig keine gültige Antwort (Timeout, laufendes Hestia-Backup, Fehlertext statt JSON), landete der User mit leerer Domainliste (bzw. per `|| continue` gar nicht) im aktuellen Stand — alle seine Domains galten als entfernt. Folge: Traefik-Configs und pfSense-Overrides gelöscht, dedizierte Zonen ohne MX komplett gelöscht und im nächsten Lauf (5 min später) leer neu angelegt, wobei manuell gesetzte Records (SRV, TXT, …) verloren gingen. Live mehrfach aufgetreten (u.a. `alexstrasza.org` am 2026-10-09 und 2026-10-22). Fix: Antwort wird jetzt auf HTTP 200 und ein JSON-Objekt geprüft; schlägt das fehl, werden die zuletzt bekannten Domains des Users übernommen. Zusätzlich bricht der Sync bei leerer Userliste ab.
- **Automatisches Löschen einer dedizierten Zone ist deutlich strenger.** Statt nur auf MX-Records zu prüfen, wird die Zone nur noch gelöscht, wenn sie ausschließlich die von `add-web` angelegten Records enthält (SOA/NS am Apex, A/AAAA am Apex und `www`). Andernfalls werden nur diese Web-Records entfernt und die Zone mit SRV-, TXT-, Subdomain- und Mail-Records bleibt erhalten. `zone_has_mx` wurde dafür durch `zone_foreign_records` ersetzt.

## [0.8.0] - 2026-09-08

### Hinzugefügt
- **Benachrichtigungen (ntfy, E-Mail und/oder Matrix) für Ereignisse aus unbeaufsichtigten Cron-Läufen.** `hestia-sync` und `sync-split-dns` liefen bisher komplett lautlos — Fehler und Aufräumaktionen landeten nur in Log-Dateien, die im Praxisbetrieb nicht regelmäßig geprüft werden. Neu: `NTFY_URL`/`NTFY_TOKEN`, `NOTIFY_SMTP_URL`/`NOTIFY_MAIL_TO`/... sowie `MATRIX_HOMESERVER`/`MATRIX_TOKEN`/`MATRIX_ROOM_ID` in `dns-mgr.conf` (alle Kanäle unabhängig voneinander, auch gleichzeitig nutzbar; E-Mail per `curl --url smtp(s)://...`, Matrix per `PUT` auf die Client-Server-API — kein zusätzliches Paket nötig). Ausgelöst bei: nicht erreichbaren Backends (HestiaCP/pfSense), automatisch gelöschten PowerDNS-Zonen (siehe unten), sowie einer Traefik-`Host()`-Regel ohne zugehörige PowerDNS-Zone (mit einfachem Dedup über `${STATE_DIR}/split-dns-orphans`, damit nicht bei jedem Cron-Lauf erneut benachrichtigt wird). Neuer Befehl `notify-test` schickt eine Testnachricht über alle konfigurierten Kanäle.
- **`hestia-sync` räumt beim Löschen einer HestiaCP-Domain jetzt auch DNS-Records auf, nicht mehr nur die Traefik-Config und den pfSense-Override.** War die Domain eine Subdomain einer geteilten Zone, werden ihre eigenen A/AAAA(+`www.`)-Records entfernt (Mail-Records liegen auf eigenen Namen und sind nie betroffen). War die Domain selbst eine dedizierte Zone, wird die komplette Zone gelöscht — aber nur wenn `zone_has_mx` keinen MX-Record mehr findet; sonst bleibt sie wie bisher erhalten.

### Behoben
- **`sync-split-dns` schrieb Overrides für Domains ohne aktive PowerDNS-Zone nach pfSense — u.a. für längst gelöschte Domains und für IP-Adressen aus `Host()`-Regeln.** Die Funktion las ausschließlich die aktuell vorhandenen Traefik-`*.yml`-Dateien als Quelle der Wahrheit und übernahm jede darin gefundene `Host(\`...\`)`-Regel ungeprüft als "soll"-Override — unabhängig davon, ob dafür überhaupt noch eine lebende PowerDNS-Zone existierte. Fand `get_zone_for_domain` keine Zone (z.B. bei einer verwaisten Traefik-Config einer längst gelöschten Domain, oder wenn eine Traefik-Regel direkt auf eine IP statt eine Domain matcht), rechnete ein Fallback die letzten beiden Punkt-getrennten Labels als vermeintliche Zone — bei einer IP wie `192.168.1.104` ergab das Datenmüll-Einträge wie Host `192.168` / Zone `1.104`. Live reproduziert: verwaiste Domain aus einem HestiaCP-Fehleintrag (ohne TLD) sowie zwei IP-basierte Traefik-Regeln erschienen als gültige pfSense-Overrides, obwohl die zugrundeliegenden Domains/Zonen gar nicht mehr existierten. Fix: Domains ohne aktuell existierende PowerDNS-Zone werden übersprungen statt geraten — der bestehende Cleanup-Mechanismus (entfernt `dns-mgr:`-Overrides, die nicht mehr im Soll-Zustand sind) räumt dadurch beim nächsten Lauf auch bereits vorhandene Fehleinträge dieser Art automatisch ab.
- **`hestia-sync` löschte bei einer in HestiaCP entfernten Domain nur die Traefik-Config, nie den zugehörigen pfSense Split-DNS-Override** — anders als der manuelle `remove`-Befehl, der beides tut. Jede über Hestia gelöschte Domain hätte dadurch dauerhaft einen verwaisten Override in pfSense hinterlassen. Fix: `pfsense_delete_override` wird jetzt auch im automatischen Removal-Pfad aufgerufen.

## [0.7.5] - 2026-08-23

### Behoben
- **`sync-split-dns` duplizierte statt zu aktualisieren, wenn ein bestehender Override kein `host`-Array-Element gesetzt hat.** Manuell über die pfSense-GUI angelegte Overrides mit leerem Host-Feld (typisch für Domain-weite Overrides ohne Subdomain) speichern das `host`-Element offenbar teils gar nicht (statt eines leeren Strings) — `$hh['host']` liefert dann `null`. Der PHP-Abgleich beim Setzen/Löschen nutzte strikten Vergleich `$hh['host']===$h` mit `$h=''`; `null === ''` ist in PHP `false`, wodurch der bestehende Eintrag nie gefunden und stattdessen ein zweiter, widersprüchlicher Override mit gleichem Host+Domain aber neuer IP angelegt wurde. Im Live-Betrieb reproduziert: `sync-split-dns` duplizierte 4 zuvor manuell angelegte Domain-Overrides statt sie zu aktualisieren. Fix: `(isset(\$hh['host'])?\$hh['host']:'')===\$h` statt `\$hh['host']===\$h` in allen vier betroffenen `foreach`-Abgleichen (`pfsense_set_override`, `pfsense_delete_override`, sowie `set_php`/`del_php` in `sync-split-dns`).

## [0.7.4] - 2026-08-23

### Behoben
- **`sync-split-dns` brach kommentarlos ab, sobald `TRAEFIK_CONF_DIR` eine Config ohne `url:`-Zeile enthielt** (z.B. `hsts.yml`, das reine Middleware-Definitionen ohne Backend enthält). Die Backend-IP-Extraktion (`grep ... | head -1 | grep ... | head -1`) lieferte in dem Fall keinen Treffer, wodurch die Pipeline unter `set -euo pipefail` einen Exit-Code ungleich 0 zurückgab — als eigenständige Zuweisung (kein `local var=$(...)`, sondern separates `local var; var=$(...)`) beendete das unter `set -e` sofort das ganze Script, ohne jede Fehlermeldung. Der identische Grep zwei Zeilen weiter unten hatte bereits ein absicherndes `|| true`, dieser hier war schlicht übersehen worden. Fix: `|| true` ergänzt.

## [0.7.3] - 2026-08-23

### Behoben
- **pfSense Split-DNS: Overrides wurden nie tatsächlich gespeichert.** Alle sechs `exec_php`-PHP-Snippets (`pfsense_set_override`, `pfsense_delete_override`, sowie `list_php`/`set_php`/`del_php` in `sync-split-dns` und `list_php` in `list-split-dns`) griffen auf `$config` zu, ohne es per `global $config;` zu importieren. `eval()` läuft innerhalb der `exec_php()`-Methode der pfSense-Server-Klasse — ohne `global $config;` erzeugt PHP dadurch eine rein lokale, für den Aufruf isolierte Kopie: der PHP-Code lief fehlerfrei durch und meldete `'ok'`, aber `write_config()` sah nach wie vor den unveränderten echten globalen `$config` und schrieb die Änderung nie weg. Ein `add-service`-Aufruf meldete dadurch "erfolgreich gesetzt", aber `list-split-dns` zeigte danach weiterhin 0 Einträge. Per lokalem PHP-Test verifiziert (`eval()`-Scoping-Verhalten innerhalb einer Klassenmethode) und im Live-Test gegen echtes pfSense bestätigt. Fix: `global \$config;` an den Anfang jedes betroffenen Snippets.
- Damit sind jetzt alle drei aufeinanderfolgenden Bugs behoben, die die pfSense-Integration seit Einführung komplett unbenutzbar gemacht hatten (siehe auch 0.7.2: Auth-Mechanismus und Response-Parsing).

## [0.7.2] - 2026-08-23

### Behoben
- **pfSense Split-DNS: XML-RPC-Auth funktionierte nie.** `pfsense_exec_php()` schickte Benutzername/Passwort als zusätzliche XML-RPC-Parameter — pfSenses server-seitige `auth()`-Methode liest Zugangsdaten aber ausschließlich aus HTTP-Basic-Auth-Headern (`$_SERVER['PHP_AUTH_USER']`/`PHP_AUTH_PW`), niemals aus XML-RPC-Parametern. `exec_php()` nimmt server-seitig zudem nur genau einen Parameter entgegen (den PHP-Code), nicht drei. Jeder Aufruf schlug dadurch unabhängig von den Zugangsdaten mit "Authentication failed: Invalid username or password" fehl — bestätigt gegen pfSenses eigenen `xmlrpc_client.inc` (baut die Request-URL als `https://user:pass@host/xmlrpc.php`). Fix: `curl -u "${PFSENSE_USER}:${PFSENSE_PASS}"` für Basic Auth, nur noch der PHP-Code als einziger `<param>`.
- **pfSense Split-DNS: Erfolgsantworten wurden als Fehler gemeldet.** Die von pfSense per `echo` im PHP-Code ausgegebene Antwort (z.B. `'ok'`, `'deleted'`, JSON) landet unverpackt VOR dem eigentlichen `<methodResponse>` in der HTTP-Antwort, nicht in einem `<string>`-Element darin (da `$toreturn` nicht gesetzt wird). Die bisherige Extraktion (`grep -oP '(?<=<string>)[^<]+'`) fand dadurch nie etwas, wodurch `pfsense_set_override`/`pfsense_delete_override`/`sync-split-dns` selbst bei technisch erfolgreichem Aufruf immer eine leere Antwort sahen und "fehlgeschlagen" loggten — obwohl der Override serverseitig korrekt gesetzt wurde. Fix: Antwort ab dem XML-Prolog (`<?xml...`) abschneiden statt nach `<string>` zu suchen.
- Beide Bugs wurden nie in echtem Betrieb bemerkt, da die pfSense-Integration bis dato nicht aktiv genutzt wurde — beim ersten Live-Test aufgefallen und gegen pfSenses eigenen Quellcode (`xmlrpc.php`, `xmlrpc_client.inc`) verifiziert.

## [0.7.1] - 2026-08-16

### Hinzugefügt
- `list`: Jede PowerDNS-Zone wird jetzt mit ihrer Herkunft markiert (`[hestia]`, `[mailcow]`, `[hestia+mailcow]` oder `[manuell]`), abgeleitet aus den Sync-State-Dateien `hestia-domains.json`/`mailcow-domains.json`. Beantwortet die Frage "wurde dieser Eintrag automatisch von hestia-sync/mailcow-sync angelegt oder manuell per add-web/add-service?" ohne die State-Dateien von Hand durchsuchen zu müssen — gleichzeitig die zentrale Anlaufstelle, um überhaupt erst zu sehen welche Domains es gibt (Voraussetzung für `edit <domain>`).

## [0.7.0] - 2026-08-16

### Hinzugefügt
- Neuer Befehl `edit <domain> [optionen]`: Liest die bestehende Konfiguration eines `add-service`-Eintrags (Backend-IP/-Port, IPv6, `--insecure`, `--prefix`, `--strip-prefix`, `--basic-auth`, `--redirect`) aus PowerDNS und der Traefik-YAML und ändert nur die explizit angegebenen Werte — alles andere bleibt unverändert erhalten. Erspart das fehleranfällige Rekonstruieren des kompletten ursprünglichen `add-service`-Befehls aus dem Gedächtnis beim Ändern bestehender Einträge. Ohne zusätzliche Optionen zeigt der Befehl nur die aktuelle Konfiguration an (Dry-Run).

## [0.6.3] - 2026-08-09

### Behoben
- `remove_traefik_config`: Die Schleife nutzte `[[ -f "$f" ]] && rm -f "$f" && log ...` als letzte Anweisung. Existierte die zuletzt geprüfte Datei (typischerweise `<name>-tcp.yml`, die fast nie existiert) nicht, lieferte `[[ -f "$f" ]]` Exit-Code 1 — und da das der letzte ausgeführte Befehl der Funktion war, gab auch die Funktion selbst 1 zurück. Wegen `set -euo pipefail` brach `hestia-sync` dadurch bei **jedem** entfernten HestiaCP-Domain sofort ab, bevor `$HESTIA_STATE` aktualisiert wurde — mit der Folge, dass die State-Datei dauerhaft veraltet blieb (nachweislich seit 2026-05-01 unverändert), bei jedem Sync-Lauf dieselben längst existierenden Domains erneut als "neu" erkannt und komplett neu provisioniert wurden, und dadurch unnötig SOA-Serials hochgezählt sowie NOTIFY/AXFR an alle Secondaries ausgelöst wurden. `remove_traefik_config` gibt jetzt zuverlässig `0` zurück, unabhängig davon ob die geprüften Dateien existieren.

## [0.6.2] - 2026-08-09

### Geändert
- `mailcow-sync`: Verbindungstest und Domainliste riefen bisher zweimal identisch `GET /get/domain/all` auf (einmal nur für den HTTP-Status, einmal für den Body). Zusammengefasst zu einem einzigen Request — Fehlerbehandlung (nicht erreichbar / falscher Key / ungültige Antwort) unverändert, jetzt explizit statt sich auf den `curl -f`-Seiteneffekt des entfernten zweiten Requests zu verlassen.
- Empfohlenes und tatsächlich einzurichtendes Cron-Intervall für `mailcow-sync` von `* * * * *` auf `*/5 * * * *` reduziert (README) — analog zu `hestia-sync` in 0.6.1.
- Lastabschätzung: vorher 1.440 Läufe/Tag × 2 Requests = 2.880 Requests/Tag, nachher 288 Läufe/Tag × 1 Request = 288 Requests/Tag — Reduktion um 90%. Die State-Datei `mailcow-domains.json` wird dadurch ebenfalls nur noch 288 statt 1.440 Mal täglich geschrieben.

## [0.6.1] - 2026-08-09

### Geändert
- `hestia-sync`: Verbindungstest und User-Abfrage riefen bisher zweimal identisch `v-list-users` auf (einmal nur für den HTTP-Status, einmal für den Body). Zusammengefasst zu einem einzigen Request — halbiert die Hestia-API-Last pro Sync-Lauf, Fehlerbehandlung (nicht erreichbar / HTTP-Fehler / ungültiges JSON) unverändert.
- Empfohlenes Cron-Intervall für `hestia-sync` von `* * * * *` auf `*/5 * * * *` reduziert (README + eingebauter Hilfetext) — auf einem produktiven HestiaCP-Server führte die minütliche Abfrage (inkl. Hestia-interner `v-check-access-key`/Sudo-Aufrufe pro User) zu unnötig hoher journald-Schreiblast. `mailcow-sync` bleibt unverändert bei `* * * * *`.

## [0.6.0] - 2026-08-09

### Hinzugefügt
- **DANE/TLSA für Mailcow-SMTP**: `deploy-certs`/`watch-certs` berechnen bei jedem erfolgreichen Deployment des `mailcow`-Cert-Targets automatisch einen `TLSA 3 1 1`-Record (DANE-EE, SPKI, SHA-256 — RFC 7671) aus dem aktuellen SMTP-Zertifikat und tragen ihn unter `_25._tcp.mail.<domain>` für jede bekannte Mail-Domain ein. Läuft komplett im bestehenden Zertifikats-Automatismus mit, keine manuelle Pflege bei Zertifikatserneuerung nötig. Wirkungslos (aber unschädlich) auf Zonen ohne aktives DNSSEC, da DANE-Validierung laut RFC 7672 eine DNSSEC-validierte Zone voraussetzt — kann also gefahrlos für alle Mail-Domains gepflegt werden, auch bevor DNSSEC dort aktiv ist.
- Neue Hilfsfunktion `publish_mailcow_tlsa`: läuft nur nach tatsächlich erfolgreichem Zertifikats-Deployment (nicht bei SSH/SCP-Fehlern), damit der TLSA-Record nie auf ein noch nicht live deploytes Zertifikat zeigt — DANE ist fail-closed, ein vorzeitiger TLSA-Eintrag wäre schlimmer als gar keiner.

## [0.5.1] - 2026-08-09

### Behoben
- `enable-dnssec`: PowerDNS liefert `dnskey`/`ds` nur als reine RDATA ohne Owner/TTL/Class/Type. Ausgabe erweitert um das volle DNSKEY-RR im Presentation-Format — die meisten Registrare (u.a. INWX) erwarten primär das DNSKEY und berechnen den DS-Record selbst daraus.

### Hinzugefügt
- Neuer Befehl `fix-soa <domain>`: Korrigiert die SOA einer bestehenden Zone auf den konfigurierten Wert. Betrifft Zonen, die vor dns-mgr existierten (z.B. per `add-mail` nur ergänzt statt über `create_zone` angelegt) und dadurch noch PowerDNS' Platzhalter-SOA `a.misconfigured.dns.server.invalid.` tragen.

## [0.5.0] - 2026-08-09

### Hinzugefügt
- Neuer Befehl `enable-dnssec <domain>`: Aktiviert DNSSEC-Signing für eine PowerDNS-Zone (Combined Signing Key, Algorithmus ECDSAP256SHA256) über die PowerDNS-API und gibt den fertigen DS-Record zum manuellen Eintrag beim Registrar (z.B. INWX) aus. Bewusst ein einmaliger, manuell angestoßener Befehl ohne Cron-Anbindung — PowerDNS rotiert Keys nicht automatisch, der DS-Record bleibt nach dem einmaligen Eintrag stabil, solange kein manuelles Key-Rollover erfolgt. Erkennt bereits aktive Keys und zeigt in dem Fall nur deren DS-Record erneut an, statt einen weiteren Key anzulegen.

## [0.4.4] - 2026-08-08

### Behoben
- `rebuild_mailcow_san_route`/`write_traefik_http_san`: Der SAN-Sammelrouter `mailcow-all` setzte kein `serversTransport: insecure`. Da das Mailcow-Backend per IP (`https://192.168.1.106:443`) statt Hostname angesprochen wird, sendet Traefik kein SNI (bei IP-Zielen laut RFC 6066 nicht zulässig), Mailcows nginx liefert dadurch das falsche/Default-Zertifikat aus, Traefik lehnt die Backend-Verbindung ab → `Internal Server Error`, obwohl der direkte Zugriff auf Mailcow funktioniert. `write_traefik_http_san` unterstützt jetzt wie `write_traefik_http` ein `--insecure`-Flag, `rebuild_mailcow_san_route` nutzt es. Zusätzlich fehlten dem SAN-Router die `middlewares` (`https-forward`, `hsts`) der Einzelrouter (`mail-<domain>`) — beide Router matchen dieselben Hosts und müssen sich daher identisch verhalten, unabhängig davon welcher bei Traefik den Zuschlag bekommt.

### Technisch
- Neue Hilfsfunktion `atomic_write_traefik`: Traefik-Configs (`write_traefik_http`, `write_traefik_http_san`) werden jetzt über Temp-Datei + `mv` atomar geschrieben statt per `cat > datei.yml`, inkl. optionaler YAML-Validierung (falls `python3`+`pyyaml` vorhanden) vor dem Ersetzen — verhindert dass Traefiks `watch: true` eine angeschnittene Datei einliest.

## [0.4.3] - 2026-06-20

### Behoben
- `cert_deploy_target`: Mailcow legt für SNI-Verbindungen pro Domain einen eigenen Zertifikatspfad an (`data/assets/ssl/<domain>/cert.pem`), der unabhängig vom global per `CERT_TARGETS` deployten `cert.pem`/`key.pem` ist und von Dovecot/Postfix bei einer SNI-Verbindung bevorzugt wird. Dieser Pfad wurde bisher nie aktualisiert, wodurch Mailcow live ein nie erneuertes, irgendwann abgelaufenes Zertifikat auslieferte — unabhängig davon, wie aktuell der global deployte Cert war. Nach jedem Deploy wird jetzt automatisch ein Symlink von `<main_domain>/cert.pem` bzw. `key.pem` auf den globalen Cert/Key gesetzt, falls dieses Verzeichnis auf dem Zielhost existiert.

## [0.4.2] - 2026-06-20

### Behoben
- `cert_deploy_target`: Fehlschläge bei `scp`/`ssh` zum Zielhost (z.B. nicht erreichbar) wurden bisher fälschlich als `Unverändert — kein Neustart` gemeldet und in der Gesamtsumme als erfolgreich gezählt. Ursache: `set -e` greift nicht innerhalb von `if`-Bedingungen, daher lief die Funktion nach einem fehlgeschlagenen Transfer einfach weiter und landete im "kein Update nötig"-Zweig. Exit-Codes von `scp`/`ssh` werden jetzt explizit geprüft; bei Fehlschlag wird gewarnt und das Target als übersprungen gezählt.

## [0.4.1] - 2026-06-20

### Behoben
- `watch-certs`: `moved_to`-Event ergänzt — Traefik/lego schreibt `acme.json` atomar (Temp-Datei schreiben, dann `rename()` auf den finalen Namen). Der Watcher horchte bisher nur auf `close_write`, das ausschließlich auf den Temp-Dateinamen feuert und vom Filter verworfen wird. Dadurch wurde das eigentlich relevante Event nie empfangen und neue Zertifikate nie automatisch deployt.

## [0.4.0] - 2026-05-28

### Hinzugefügt
- **Split-DNS über pfSense Unbound** (optional): Beim Anlegen eines Dienstes mit `add-web` oder `add-service` wird automatisch ein Unbound Host Override in pfSense gesetzt, sodass LAN-Clients die Domain direkt zur internen Backend-IP auflösen — ohne NAT-Loopback.
- Neuer Befehl `sync-split-dns`: Liest alle bestehenden Traefik-Configs aus `TRAEFIK_CONF_DIR` und gleicht die Unbound Host Overrides in pfSense vollständig ab (hinzufügen, aktualisieren, veraltete entfernen). Ideal um bestehende Dienste nachzurüsten.
- Neuer Befehl `list-split-dns`: Zeigt alle aktuellen Unbound Host Overrides in pfSense tabellarisch an.
- Drei neue Config-Variablen: `PFSENSE_HOST`, `PFSENSE_USER`, `PFSENSE_PASS` — das Feature wird stillschweigend übersprungen wenn `PFSENSE_HOST` leer ist, kein Pflichtfeld.
- `remove` löscht den zugehörigen pfSense Host Override automatisch mit.
- **HSTS (HTTP Strict Transport Security)**: Neuer Befehl `enable-hsts` schreibt eine gemeinsame Traefik-Middleware und trägt sie in alle bestehenden Routen ein. Neuer Befehl `disable-hsts` als Notausstieg.
- Drei neue Config-Variablen: `HSTS_MAX_AGE`, `HSTS_SUBDOMAINS`, `HSTS_PRELOAD` — leer = deaktiviert.
- Neuer Befehl `check-https` (als Skript): Prüft alle Traefik-Domains ob HTTP korrekt auf HTTPS weiterleitet — Voraussetzung vor HSTS-Aktivierung.

### Technisch
- Split-DNS nutzt das eingebaute XML-RPC von pfSense CE (`/xmlrpc.php`) — kein zusätzliches Paket nötig. Authentifizierung über Admin-User und Passwort.
- HSTS unterstützt beide Traefik YAML-Formate (inline `[middleware]` und Listenformat `- middleware`).

### Infrastruktur-Setup (einmalig, nicht im Script)
- **Traefik** (`traefik.yml`): `forwardedHeaders.trustedIPs` auf Localhost gesetzt — verhindert dass Clients `X-Forwarded-For` Headers fälschen können.
- **HestiaCP nginx** (`/etc/nginx/conf.d/cloudflare.inc`): Traefik-IP als vertrauenswürdiger Proxy eingetragen, `real_ip_header` auf `X-Forwarded-For` umgestellt. PHP und nginx-Logs sehen ab sofort die echte Client-IP statt der Traefik-IP — AWStats und andere Log-Auswertungen funktionieren wieder korrekt.

## [0.3.0] - 2026-04-10

### Hinzugefügt
- `add-service` unterstützt jetzt zusätzliche Traefik-Middleware-Optionen:
  - `--prefix=/pfad`: Pfad dem Request voranstellen (z.B. `/phpmyadmin`)
  - `--strip-prefix=/pfad`: Pfad aus dem Request entfernen bevor er ans Backend geht
  - `--basic-auth=user:hash`: HTTP Basic Authentication vorschalten
  - `--redirect=https://ziel`: URL-Weiterleitung
  - `--internal`: DNS zeigt auf interne Backend-IP, kein Traefik — nur über VPN erreichbar (z.B. Drucker, interne Dienste)
  - `--extra-path=/pfad:ip:port[:insecure]`: Zusätzlichen Pfad mit separatem Backend zur bestehenden Route hinzufügen (z.B. phpMyAdmin unter cp.domain.tld/phpmyadmin)
- `CERT_TARGETS` unterstützt jetzt optionale Felder für Eigentümer und Dateiberechtigungen: `owner:group:cert-mode:key-mode` — damit können Zertifikate direkt mit den korrekten Rechten deployt werden (z.B. `root:mumble-server:0640:0640` für Mumble)

### Behoben
- `remove`: URL wird automatisch bereinigt — `https://`, `http://` und trailing `/` werden entfernt
- `deploy-certs`: Dateiberechtigungen und Eigentümer werden nach dem Kopieren korrekt gesetzt — vorher wurden Zertifikate immer als `root:root` mit `0644`/`0600` deployt

## [0.2.0] - 2026-04-10

### Hinzugefügt
- Neuer Befehl `update-mta-sts`: Liest MTA-STS IDs direkt aus der Mailcow-Datenbank per SSH und aktualisiert die PowerDNS TXT-Records automatisch

### Behoben
- Zonen werden jetzt als `Master` statt `Native` angelegt — PowerDNS sendet dadurch automatisch NOTIFY an alle Secondary Nameserver bei Änderungen (z.B. ACME-Challenge Records). Ohne NOTIFY konnten Let's Encrypt Challenges fehlschlagen, weil Secondary NS die Records nicht rechtzeitig synchronisierten.

## [0.1.0] - 2026-04-08

### Hinzugefügt
- Initiale Veröffentlichung
- Befehle: `add-web`, `add-mail`, `add-service`, `add-srv`, `remove`
- Befehle: `mailcow-sync`, `hestia-sync`
- Befehle: `deploy-certs`, `watch-certs`, `cert-list`, `list`, `init-config`
- PowerDNS API Integration
- Traefik Konfigurationsgenerierung
- Automatisches SAN-Zertifikat für Mailcow
- Let's Encrypt DNS-01 Challenge über PowerDNS
