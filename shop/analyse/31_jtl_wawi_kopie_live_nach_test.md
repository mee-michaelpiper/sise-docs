# 31 – JTL-Wawi: Live-Datenbank auf die Testdatenbank kopieren

Stand 09.12.2026, M. Piper. Grundlage sind die JTL-Guide-Seiten (Links unten) und unsere Befunde zu c10330 (Live) und c22910 (Test) aus Bericht 13 und TODO. Ausgeführt wurde nichts. SQL-Version und DB-Größe auf c22910 waren am 09.12. nicht lesbar, weil der SSH-Schlüssel `jtl_admin` eine Passphrase braucht.

## Kurzfassung
- **Weg laut JTL:** Auf Live in der Wawi unter **Start › Datenbank** anmelden. Dann **Mandanten bearbeiten › Datenbank-Export** wählen; das erzeugt eine `.bak`. Auf Test unter **Start › Datenbank › Mandanten bearbeiten › DB-Import** einspielen. Bei Problemen geht beides auch per SSMS oder `BACKUP`/`RESTORE`.
- **Wichtigster Satz von JTL:** Vor der Weitergabe oder Nutzung einer Kopie muss *„jegliche Konfiguration für Datenabgleiche aus Ihrem Datenbank-Backup“* entfernt werden ([Datensicherung](https://guide.jtl-software.com/en/jtl-wawi/database/creating-a-data-backup-for-jtl-wawi/)). Sonst arbeitet die Testkopie gegen Live-Systeme: Shop, Marktplätze, Mail, Versand, Zahlung.
- **Bei uns zusätzlich:**
  - Das `sa`-Passwort auf c10330 ist unbekannt (J-23). Ohne sysadmin oder `db_backupoperator` gibt es kein Backup.
  - Die Kopie enthält alle Kundendaten. c22910 ist noch nicht gehärtet (TODO „c22910 härten“).

## Was JTL selbst dokumentiert

| Thema | Aussage | Quelle |
|---|---|---|
| Backup | Start › Datenbank, mit SQL-Benutzer anmelden, Mandant wählen, „Datenbank-Export“ erzeugt `.bak`. Option „Reorganisieren und Indizes neu erstellen“ vorher empfohlen. Keine Umlaute oder Sonderzeichen in Pfad und Dateiname | [Datensicherung für JTL-Wawi](https://guide.jtl-software.com/en/jtl-wawi/database/creating-a-data-backup-for-jtl-wawi/), [FAQ Datenbank](https://guide.jtl-software.com/en/jtl-wawi/database/faq-database/) |
| Automatisches Backup | Mit SQL Server Standard über den SQL-Agent. Bei Express per `sqlcmd` mit `BACKUP DATABASE … TO DISK` | [Datensicherung](https://guide.jtl-software.com/en/jtl-wawi/database/creating-a-data-backup-for-jtl-wawi/) |
| Wiederherstellen | Start › Datenbank › Mandant wählen › „DB-Import“ › `.bak` wählen. Warnung: kann zu Datenverlust führen | [Datenbank-Backup wieder einspielen](https://guide.jtl-software.com/en/jtl-wawi/database/restoring-a-database-backup/) |
| Manuell | `restore database eazybusiness from disk='…bak' with replace`. Bei Problemen über SSMS einspielen | [FAQ Datenbank](https://guide.jtl-software.com/en/jtl-wawi/database/faq-database/) |
| Hauptdatenbank | `eazybusiness` enthält die Mandantenverwaltung und den ersten Mandanten, weitere heißen `tenant_x`. Ein Backup der Hauptdatenbank lässt sich **nur als Hauptdatenbank** einspielen | [Datensicherung](https://guide.jtl-software.com/en/jtl-wawi/database/creating-a-data-backup-for-jtl-wawi/), [Mandantenverwaltung](https://guide.jtl-software.com/en/jtl-wawi/installation/general-information-on-company-management/) |
| Rechte danach | Meldung „Benutzer hat keine Rechte auf diesen Mandanten“: unter Admin › Benutzer/Rechte den Mandanten zuordnen | [FAQ Datenbank](https://guide.jtl-software.com/en/jtl-wawi/database/faq-database/) |
| Abgleiche entfernen | Vor dem Teilen *„jegliche Konfiguration für Datenabgleiche … entfernen“*. Genannt werden Online-Shops, Kassen, Marktplätze, JTL-Fulfillment, Vouchers, Kundencenter und API-Systeme mit Schreibzugriff | [Datensicherung](https://guide.jtl-software.com/en/jtl-wawi/database/creating-a-data-backup-for-jtl-wawi/) |
| Marktplätze | Ein Marktplatz-Konto (eBay, Amazon) darf nur **ein** Mandant nutzen | [Mandantenverwaltung](https://guide.jtl-software.com/en/jtl-wawi/installation/general-information-on-company-management/) |
| JTL-Worker | Pro Mandant unter Admin › JTL-Worker „Für diesen Mandanten aktivieren“ ausschalten | [Testshop mit Wawi verbinden](https://guide.jtl-software.com/en/jtl-shop/test-shop/connecting-a-test-shop-with-jtl-wawi/) und Worker-Hinweise im Guide |
| SQL Server | Empfohlen SQL Server 2022, Express bis 10 GB je Datenbank | [Datenbank](https://guide.jtl-software.com/en/jtl-wawi/database/), [Mandantenverwaltung](https://guide.jtl-software.com/en/jtl-wawi/installation/general-information-on-company-management/) |

**Nicht** in der JTL-Doku: eine Funktion „Mandant kopieren“ oder „Testmandant“, Regeln für Wawi-Version gegen DB-Version, Lizenzfragen bei Testkopien, Umgang mit REST-API-Registrierungen. Die Punkte dazu unten sind allgemeines SQL-Server-Wissen bzw. eigene Ableitung und als solche markiert.

## Ablauf für uns (Vorschlag)

**Vorher klären oder prüfen**
1. **Rechte auf c10330:** Ein Login mit `db_backupoperator` auf `eazybusiness` oder das sa-Passwort von ecomdata bzw. dem JTL-Partner besorgen (J-23). Unser `JtlSqlRead` reicht nicht.
2. **Versionen:** Gleiche Wawi-Version auf beiden Servern (Live 1.11.9). **Eigenes Wissen:** Wawi aktualisiert beim Anmelden das DB-Schema; eine ältere Wawi auf c22910 kann die Kopie nicht öffnen. SQL Server auf c22910 muss **gleich oder neuer** sein als auf c10330. Ein Backup lässt sich nicht auf einer älteren SQL-Server-Version einspielen (Microsoft-Regel).
3. **Größe:** Bei Express auf c22910 gilt die Grenze von 10 GB je Datenbank. Größe von `eazybusiness` auf c10330 lesen.
4. **Datenschutz:** In der Kopie stecken alle Kunden-, Adress- und Bestelldaten. c22910 erst härten (TODO „c22910 härten“: Firewall-Regeln „Any“, alte Konten). Entscheiden, ob anonymisiert wird (siehe unten).
5. **Zeitfenster:** Backup im laufenden Betrieb ist möglich (SQL-Online-Backup). Trotzdem nachts, wegen Last.

**Durchführen**
6. Auf c10330 ein Backup in eine Datei ohne Umlaute erstellen. Möglichst `COPY_ONLY`, damit die Sicherungskette der Live-Sicherung nicht verändert wird (eigenes Wissen). Danach Prüfsumme erzeugen.
7. Die Datei von c10330 nach c22910 kopieren. Beide haben SSH nur über node1, also z. B. `scp` über node1. Die Datei danach auf beiden Seiten und auf node1 löschen.
8. Auf c22910 die bisherige Test-DB sichern, dann per Wawi „DB-Import“ oder `RESTORE … WITH REPLACE` einspielen.
9. In der Wawi auf c22910 anmelden, Benutzerrechte für den Mandanten prüfen.

**Sofort nach dem Einspielen abschalten, vor jedem Worker-Start**

| Was | Warum | Wo |
|---|---|---|
| JTL-Worker für den Mandanten | Sonst laufen Abgleiche automatisch | Admin › JTL-Worker |
| Onlineshop-Anbindung **JTL-Shop (Timme)** | Sonst schreibt die Testkopie Artikel, Preise und Bestände in den **Live-Shop** oder holt Live-Bestellungen ab | Onlineshop › Abgleich-Einstellungen (Shop-URL und Sync-Passwort entfernen) |
| Marktplätze (eBay, Amazon, SCX) | Konto darf nur ein Mandant nutzen (JTL) | eazyAuction / Marktplatz-Einstellungen |
| E-Mail-Konten und automatischer Versand | Sonst bekommen echte Kunden Mails aus dem Test | Admin › E-Mail-Einstellungen bzw. SMTP-Daten leeren |
| Versanddienstleister (DHL, DPD, GLS, UPS) | Echte, kostenpflichtige Labels und Abholungen | Versand › Versandarten / Schnittstellen |
| Zahlungsanbieter (PayPal, Stripe-Abgleich) | Zahlungsabgleich oder Erstattung gegen echte Konten | Zahlungsabgleich-Konten |
| DATEV-, Fibu- und Bankabgleich | Doppelte Buchungen | Export-Einstellungen |
| JTL-Fulfillment, Kasse (POS), WMS, Kundencenter | Von JTL ausdrücklich genannt | jeweilige Einstellungen |
| **REST-API-Apps** (eigene Ableitung) | Die Registrierungen und App-Schlüssel stecken in der Datenbank. Nach der Kopie gelten auf Test **Live-Schlüssel**. Neu registrieren (`jtl_app_register.py`) und alte Einträge löschen | Admin › App-Registrierungen |
| Druck, Workflows, Ereignisse | Workflows können Mails, Exporte oder Webhooks auslösen | Admin › Workflows |

**Prüfen:** Danach den Worker nur einzeln und kontrolliert starten. Für den .NET-Shop auf Test die REST-Anbindung gegen c22910 prüfen; der REST-Dienst läuft dort heute nicht (TODO).

## Befund Testserver und Live-DB (09.12.2026, nur gelesen)
Quellen: SSH auf c22910 (Registry, Dienste, Prozesse, Platten, `sqlcmd` als mpiper) und Lese-Login über den Tunnel `jtl-sql` auf c10330 (`SERVERPROPERTY`, `sys.database_files`).

| # | Befund | Ursache | Lösung |
|---|---|---|---|
| T-1 | **Live-DB `eazybusiness` ist 54,6 GB groß** (54,2 GB belegt), Log 13,6 GB (0,1 GB belegt). Live läuft auf SQL Server 2022 **Standard**, 16.0.4275.2 (CU26) | Gewachsener Datenbestand (vermutlich viele Bilder in der DB, nicht geprüft) | – |
| T-2 | **c22910 hat SQL Server 2022 Express**, gleicher Build 16.0.4275.2 (CU26) | Testinstallation mit Gratis-Edition | Express erlaubt höchstens **10 GB je Datenbank**, die Live-Kopie lässt sich so **nicht einspielen**. Lösung: Edition auf **Developer** heben (kostenlos, nur für Entwicklung und Test erlaubt; Setup › Wartung › Edition-Upgrade) oder Standard-Lizenz. Gleicher Build, eine Versionshürde gibt es also nicht |
| T-3 | **Laufwerk C: nur 2,9 GB frei** von 100 GB | 4 alte Backups im SQL-Backup-Ordner (je 6,2–6,5 GB, `eazybusiness_1-7-11`/`1-9-8`, März bis Juni 2025, zusammen ca. 25 GB) plus Installation | Für Kopie + Einspielen werden ca. 55 GB Daten, Log und die `.bak` gebraucht: Platte bei ecomdata vergrößern (z. B. zweites Laufwerk 150 GB für Daten und Backup). Alte Backups nicht ungeprüft löschen: Sie stammen aus der Zeit der Dienstleister und enthalten vermutlich Produktivdaten (DSGVO, Vorfall) → erst entscheiden, ob sichern (Beweis) oder löschen |
| T-4 | **Nur eine Wawi-Installation** 1.10.12 in `C:\Program Files (x86)\JTL-Software\` (Juni 2025). Die „Beta“ ist **`JTL-SharpWawi.exe` („Neue Oberfläche (Beta)“)** aus derselben Installation, keine zweite Installation | JTL liefert die neue Oberfläche als Beta mit | Update 1.11.9 einfach drüber installieren, die Beta wird mit aktualisiert |
| T-5 | **Wawi läuft noch:** `JTL-SharpWawi` in Sitzung 2 (`useradmin`, getrennt seit 08.10.2026) und Sitzung 4 (`mpiper`) | Sitzung `useradmin` wurde am 12.10. nur getrennt, nicht abgemeldet | Vor dem Update beide Wawi beenden. Sitzung 2 abmelden (`logoff 2`), Sitzung 3 (`meesenburggmbh1`, getrennt seit 12.10.) ebenso |
| T-6 | **Kein Worker-Dienst** installiert. Worker 2.0 nur als Programm (Verknüpfung auf dem Desktop von `useradmin`), läuft nicht | – | Gut: Nach dem Einspielen startet nichts von selbst, solange niemand `JTL-Worker.exe` öffnet. Nach dem Update prüfen, ob der Installer einen Dienst angelegt hat |
| T-7 | **Dienst `JtlDbReader` auf „Automatisch“** (zurzeit gestoppt), startet `C:\Users\useradmin\Documents\jtl_db_reader\run_api.bat` | Custom-API der früheren Entwickler | Vor dem Einspielen auf **Deaktiviert** stellen. Sonst liefert sie nach einem Neustart Live-Daten über ihre API aus. Ordner vorher sichern (TODO „c22910 härten“ (1)) |
| T-8 | SQL-Agent deaktiviert | – | Gut: keine geplanten Aufträge |

## Datenbank verkleinern (10.12.2026, nur gelesen)
Quelle: Lese-Login über den Tunnel, `sys.partitions` und `sys.allocation_units` (die DMV `dm_db_partition_stats` darf der Login nicht lesen).

**86 % der Live-DB sind ein einziges Protokoll:** `dbo.tRestApiRequestLog` belegt **46,9 GB von 54,4 GB** (149,9 Mio. Zeilen, 13.01.–10.12.2026). Danach folgen `tFile` 2,8 GB, `tBild` 1,6 GB, `tAuftragPosition` 0,35 GB, Rest klein. **Ohne das REST-Protokoll sind es ca. 7,5 GB**, das passt unter die 10-GB-Grenze von Express.

REST-Aufrufe je Monat: Jan 3,2 Mio., Feb 2,9 Mio., Mär 0,9 Mio., Apr 1,3 Mio., **Mai 14,8 Mio., Jun 67,6 Mio.**, Jul 5,7 Mio., Aug 9,9 Mio., Sep 17,0 Mio., Okt 10,7 Mio., Nov 11,9 Mio., Dez (bis 10.) 3,9 Mio. In den letzten 30 Tagen kamen 12,0 Mio. Aufrufe (ca. 280 je Minute) von **App `kBenutzerApp = 32`**. Welche App das ist, ist noch nicht geprüft.

| # | Befund | Ursache | Lösung |
|---|---|---|---|
| T-9 | Live-DB 54 GB, davon 47 GB REST-Protokoll | JTL protokolliert jeden REST-Aufruf. Eine App fragt in hoher Frequenz ab (Polling), im Juni 2026 extrem (67,6 Mio.) | **Testkopie:** Das Protokoll nach dem Einspielen leeren (`TRUNCATE TABLE dbo.tRestApiRequestLog`), dann `DBCC SHRINKFILE`. Ergebnis ca. 7,5 GB, Express reicht, keine Developer-Edition nötig |
| T-10 | Einspielen braucht trotzdem kurz die volle Größe (54 GB + Log) | SQL Server stellt immer die ganze Datei wieder her, Leeren geht erst danach | **Zwischenschritt auf einem Rechner mit Platz:** dort einspielen, Protokoll leeren, verkleinern, neu sichern (mit Komprimierung) → kleine `.bak` (geschätzt 3–5 GB) auf c22910 einspielen. Möglichkeiten: (a) auf c10330 als zweite DB `eazybusiness_kopie` (Live-Server, braucht OK und freien Platz dort, nicht geprüft), (b) eine kurzzeitige Azure-VM mit SQL Server Developer, (c) lokal im Container (Produktivdaten auf dem Notebook, DSGVO: eher nein) |
| T-11 | REST-Protokoll ist **Beweismittel** (IP, Pfad, App, Zeit je Aufruf seit 13.01.2026, also auch über den Vorfallzeitraum) | – | **Auf Live nicht löschen**, bevor es gesichert und ausgewertet ist: Juni-Spitze, App 32, fremde IPs. Danach auf Live eine Aufbewahrungsfrist klären (bei JTL nachfragen, ob es eine Einstellung gibt). Sonst wächst die DB um ca. 1 GB je Woche und jede Sicherung wird unnötig groß |

## Schnellster Weg nach Plattenerweiterung (16.12.2026)
- SSH auf c22910 (Port 50022 über node1) war am 16.12. **zu**, RDP offen → vermutlich Neustart nach der Plattenerweiterung, sshd nicht gestartet (nicht geprüft).
- `tRestApiRequestLog` hat nur einen **ausgehenden** Fremdschlüssel (auf `tRestApiRegistrationRequest`), wird von nichts referenziert → `TRUNCATE` geht (Live gelesen 16.12.). Live: Kompatibilität 160, Recovery FULL.
- Skript: `~/repos/tools/jtl-tools/siseshop/sql/03_testkopie_einspielen.sql` (Einspielen mit MOVE auf das neue Laufwerk, RECOVERY SIMPLE, TRUNCATE, SHRINK, Server-Sperre auf c22910).
- Reihenfolge: Edition Developer (sonst Abbruch bei 10 GB) → `.bak` komprimiert erzeugen und kopieren → Wawi-Clients/Worker/JtlDbReader aus → Skript → Wawi 1.11.9 installieren → Wawi öffnen und Abschaltliste.

## Stand c22910 vor dem Einspielen (16.12.2026, per SSH gelesen)
- SSH ging nicht: Windows-Regel `OpenSSH-Server-In-TCP` stand wieder auf **Port 22, Remote Any** (Ursache unbekannt, vermutlich Update/Paketwechsel). Von M. Piper zurückgesetzt auf 50022 + nur node1 (wie `jtl-ssh/02_c22910_admin_ssh.ps1`). Bei Ausfall zuerst diese Regel prüfen.
- C: 200 GB, 144,7 GB frei. SQL **Developer Edition** 16.0.4275.2 (Upgrade erledigt). Wawi noch **1.10.12**.
- `JtlDbReader` deaktiviert, SQL-Agent deaktiviert, keine Wawi-Prozesse, nur Sitzung `mpiper`.
- SQL-Backup-Ordner leer (die 4 alten Backups von 2025 sind weg; ob vorher gesichert, offen).
- Live-Sicherung über das JTL-Datenbank-Tool: 55 GB unkomprimiert, mit 7-Zip „Normal“ ca. 62 % (ca. 34 GB).
- `C22910\mpiper` ist seit 16.12.2026 **sysadmin** (Windows-Anmeldung, `sqlcmd -E` per SSH). Einzige Benutzer-DB: `eazybusiness` (8,1 GB, FULL, Kompatibilität 160).

- 16.12.: **Wawi 1.11.9** installiert (alle Programme 1.11.9.0, `JTL-Wawi.exe` der alten Oberfläche gibt es nicht mehr, nur `JTL-SharpWawi.exe`). Weiterhin kein JTL-Dienst, keine geplante Aufgabe, kein Autostart. `JtlDbReader` und SQL-Agent deaktiviert.
- 16.12.: **Alte Test-DB gesichert** (Stand DB 1.10.12.0): `MSSQL\Backup\eazybusiness_test_alt_vor_livekopie_20261216.bak`, 3,97 GB, COPY_ONLY + COMPRESSION + CHECKSUM, VERIFYONLY gültig. Löschen, sobald die Live-Kopie läuft (M. Piper).
- Alte Test-Backups von 2025 hat M. Piper gelöscht; für die Beweissicherung nicht nötig (Entscheidung 16.12.2026).

- 16.12. **Live-Kopie eingespielt** (per SSH als `C22910\mpiper`, sysadmin): Sicherung aus dem JTL-Datenbank-Tool (`eazybusiness_1-11-9-0_20261216015506_….bak`, 57,9 GB, Live 15:11 Uhr), mit 7-Zip „Normal“ auf 6,9 GB gepackt, per `scp -3` c10330 → c22910 in 10 min (SHA256 auf beiden Seiten gleich), entpackt. RESTORE 17:23–17:24 (28 s), Version **1.11.9.0**, RECOVERY SIMPLE, `tRestApiRequestLog` geleert, Daten 9,0 GB (7,4 GB belegt), Log 1,1 GB. 54.690 Aufträge, letzter 16.12.2026 14:51. Frei auf C: danach 79,6 GB.
- Offen: Abschaltliste unten vor dem ersten Arbeiten in der Wawi; Aufräumen der Dateien `C:\tmp\*.bak/*.7z` auf c22910 **und c10330** (Produktivdaten); alte Test-Sicherung löschen, wenn die Kopie läuft.

## Was in der Kopie tatsächlich eingerichtet ist (16.12.2026, Test-DB gelesen, ohne Zugangsdaten)
| Bereich | Stand | Risiko auf Test | Maßnahme |
|---|---|---|---|
| Onlineshop (`tShop`) | 1 Shop: kShop 5 „sicherheit.meesenburg.com“ → `https://sicherheit.meesenburg.com` (= node1, Python-Backend), nicht gesperrt | Abgleich schreibt Bestand/Artikel nach node1 bzw. holt Aufträge | URL ungültig machen oder Shop sperren |
| E-Mail (`tEMailEinstellung`) | 1 SMTP-Konto (externer Mailserver, Port 465) | Workflows/Versand mailen echte Kunden an | SMTP-Server ungültig machen |
| Workflows (`tWorkflow`) | 12, u. a. „Rechnung mailen [goe-bl]“, „Rechnung erstellen [goe-bl]“, „Versand & Rechnung erstellen“; 8 mit Zeitplan | Zeitgesteuerte laufen nur über den Worker (läuft nicht); Ereignis-Workflows feuern beim Arbeiten im Client | mit kaputtem SMTP harmlos; bei Bedarf löschen |
| Zahlungsabgleich | 2 Module eingerichtet | holt Umsätze nur beim manuellen Abgleich/Worker | nicht ausführen |
| REST-App | 1 abgeschlossene Registrierung: **`kBenutzerApp 32` = `icsWebshop/v1`** (13.01.2026, IP 79.200.133.76) – das ist die App mit 280 Aufrufen/min auf Live (T-9) | REST-Dienst auf Test nicht installiert | – |
| Marktplätze/SCX, Ticket-Postfächer, Versand-Plattformen, DATEV | nichts eingerichtet | – | – |
| JTL-Worker (`tWorkerInfo`) | alle Optionen 0, kein Dienst | – | Worker-Programm nicht starten |

## Abgleiche nach dem Einspielen sicher aus (Nachtrag 09.12.2026)
**Gibt es eine Automatik zum Entfernen?** In der JTL-Doku nicht. Dort steht nur die Anweisung, die Konfiguration „zu entfernen“, ohne Werkzeug. Ein „Mandant kopieren“ oder „Testmandant“ beschreibt JTL nicht. Ein eigenes SQL-Skript ist möglich. Tabellen- und Spaltennamen müssen vorher lesend gegen das Schema geprüft werden (noch nicht gemacht).

**Grundsatz:** Abgleiche laufen nur, wenn sie jemand auslöst. Das geschieht automatisch über den **JTL-Worker** oder von Hand in einem geöffneten Wawi-Client (Abgleich-Knopf, Workflows bei Ereignissen). Bevor die Kopie erstmals geöffnet wird, muss deshalb beides verhindert sein.

Reihenfolge auf c22910:
1. **Vor dem Einspielen den Worker-Dienst stoppen und auf „Deaktiviert“ stellen**, ebenso einen REST-Dienst (Windows-Dienste, Name per `Get-Service *JTL*` prüfen). Die Einstellung „für diesen Mandanten aktivieren“ steht **in der Datenbank** und kommt mit der Kopie als „an“ aus Live. Deshalb muss der Dienst selbst aus sein.
2. **Ausgehenden Verkehr sperren**, solange aufgeräumt wird (stärkster Schutz, falls etwas übersehen wurde). Windows-Firewall: ausgehend blockieren für SMTP (25/465/587), HTTPS/HTTP zum JTL-Shop (Timme) und zu den Marktplätzen. Oder ausgehend ganz sperren außer RDP/SSH-Antworten. Ob die Wawi-Anmeldung ohne Internet geht (Lizenzprüfung), ist nicht geprüft.
3. **Andere Anmeldungen verhindern:** Niemand darf sich parallel per RDP mit einem Wawi-Client am Testserver anmelden, bis aufgeräumt ist (Konten `useradmin`, `meesenburggmbh1`).
4. Einspielen, dann **einmal** die Wawi öffnen und in dieser Reihenfolge abschalten:
   - Admin › JTL-Worker: „Für diesen Mandanten aktivieren“ aus.
   - Admin › Workflows: alle Workflows deaktivieren (sie verschicken Mails, exportieren, rufen Webhooks).
   - Onlineshop-Anbindungen (JTL-Shop Timme): Shop deaktivieren bzw. URL und Sync-Passwort leeren.
   - Marktplätze und SCX (eBay, Amazon …): Konten deaktivieren. Laut JTL darf ein Marktplatz-Konto nur ein Mandant nutzen; sonst kann der Test Live-Aufträge abholen.
   - E-Mail-Konten: SMTP-Server auf einen ungültigen Wert oder ein Testpostfach umstellen.
   - Versand-Schnittstellen (DHL, DPD, GLS, UPS), Zahlungsabgleich (PayPal, Stripe, Bank), DATEV/Fibu, JTL-Fulfillment, POS, WMS, Kundencenter: abschalten bzw. Zugangsdaten leeren.
   - App-Registrierungen (REST): Live-Apps löschen, Test-App neu registrieren.
5. Erst danach die Sperre aus Schritt 2 lösen und den Worker bei Bedarf **nur ohne** die abgeschalteten Abgleiche wieder starten.

## Anonymisieren?
- **(a) Volle Kopie:** Realistisch, ideal für Konfigurator- und Kontotests. Dafür liegen echte Personendaten auf einem schwächer geschützten Server. Das braucht Zugriffsbeschränkung und muss ins Verzeichnis der Verarbeitungstätigkeiten (DSGVO, Vorfall-Kontext Bericht 10).
- **(b) Kopie mit Anonymisierung:** Nach dem Restore ein SQL-Skript ausführen, das Namen, E-Mail, Telefon und Adressen in Kunden-, Adress- und Auftragstabellen überschreibt. Artikel, Preise und Bestände bleiben echt. Diese Variante empfehle ich. Das Skript muss vorher gegen das Schema geprüft werden.
- **(c) Nur Stammdaten:** Artikel, Kategorien und Preise. Das ist mit `.bak` nicht sauber möglich und braucht einen eigenen Export.

## Offene Punkte
- sa- oder Backup-Recht auf c10330 (ecomdata oder JTL-Partner fragen).
- SQL-Version, Edition und freier Platz auf c22910, Wawi-Version auf c22910: mit dem Schlüssel `jtl_admin` lesen (Passphrase: M. Piper).
- Größe von `eazybusiness` auf c10330.
- Entscheidung (a), (b) oder (c).

## Quellen
- [JTL-Guide: Datensicherung für JTL-Wawi](https://guide.jtl-software.com/en/jtl-wawi/database/creating-a-data-backup-for-jtl-wawi/) (deutsch: [Datensicherung einrichten](https://guide.jtl-software.com/jtl-wawi/datenbank/datensicherung-fuer-jtl-wawi-einrichten/))
- [JTL-Guide: Datenbank-Backup wieder einspielen](https://guide.jtl-software.com/en/jtl-wawi/database/restoring-a-database-backup/) (deutsch: [Datenbank-Backup wieder einspielen](https://guide.jtl-software.com/jtl-wawi/datenbank/datenbank-backup-wieder-einspielen/))
- [JTL-Guide: FAQ Datenbank](https://guide.jtl-software.com/en/jtl-wawi/database/faq-database/)
- [JTL-Guide: Datenbankverwaltung](https://guide.jtl-software.com/en/jtl-wawi/database/database-administration/)
- [JTL-Guide: Allgemeines zur Mandantenverwaltung](https://guide.jtl-software.com/en/jtl-wawi/installation/general-information-on-company-management/)
- [JTL-Guide: Datenbank (Übersicht, SQL-Server-Empfehlung)](https://guide.jtl-software.com/en/jtl-wawi/database/)
- [JTL-Guide: Testshop mit JTL-Wawi verbinden](https://guide.jtl-software.com/en/jtl-shop/test-shop/connecting-a-test-shop-with-jtl-wawi/)
- [JTL-Guide: Tipps zur SQL-Server-Wartung](https://guide.jtl-software.com/en/jtl-wawi/installation/tips-for-sql-server-maintenance/)
