# 29 Liste „Problemverfolgung“ – Befunde und Umsetzungsplan

Stand 30.11.2026. Quelle: Liste „Problemverfolgung“ im Teams-Kanal eCommers SiSe → Shopentwicklung, 9 Einträge (Nr. 5–13, alle vom 27.11.2026, Status „Neu“). Gelesen per App (`problemverfolgung_lesen.py`), Anhänge (13 Bilder) im angemeldeten Chrome angesehen. Jeder Punkt geprüft gegen Code, lokalen Shop und Testbetrieb (`shop-test.meesenburg-service.de`).

## Kurzfassung

| Nr. | Thema | Art | Ursache (geprüft) | Wer | Aufwand |
|---|---|---|---|---|---|
| 6 | Mail/Telefon in der Kopfzeile führen auf `/mailto`, `/tel` | Fehler | Einstellungen lassen `tel:` nicht zu; im Testbetrieb stehen wörtlich `/mailto` und `/tel` als Link | Code + Admin | 0,25 PT |
| 7 | „per E-Mail“ auf „Schließzylinder Systeme“ geht an `info@sn-24.de` | Fehler | Inhalt aus dem JTL-Import (Kategorie 1328, Bereich „Top“); insgesamt 13 veröffentlichte Inhalte mit `@sn-24.de` bzw. `@sicherheitstechnik-nord.de`, dazu 3 Wawi-Kategorietexte | Daten | 0,25 PT (Skript) |
| 9 | Kategorieseiten: Bilder unterschiedlich groß | Frage | CSS: Hochformat-Bilder sprengen das quadratische Bildfeld der Karte, Titel und Preis rutschen nach unten | Code | 0,25 PT |
| 11 | Smartphone: Menü nimmt halben Bildschirm ein, Preis läuft rechts aus | Fehler | Menüleiste bricht auf 3 Zeilen um und bleibt beim Scrollen stehen (`position: sticky`, kein Menü-Knopf); Preisüberschrift zu groß für 375 px | Code | 1,5–2 PT |
| 8 | Links in Produktbeschreibungen im neuen Tab | Wunsch | heute gleicher Tab | Code | 0,25 PT |
| 10 | Gratisgeschenk: werbender Text und Fortschrittsbalken | Wunsch | heute nüchterner Satz, darunter leerer Bereich | Code | 0,5 PT |
| 12 | Startseite: Vorteile-Raster mit Lücke; Bilder im Baustein „Spalten“ zu groß | Frage | Vorteile fest 4 Spalten (6 Einträge → Lücke); Bild-Baustein hat keine Größen-Einstellung | Code + Admin | 0,75 PT |
| 5 | Eigenes Favicon („M“) | Wunsch | Datei liegt bei; heute Favicon des großen Shops | Code | 0,1 PT |
| 13 | PDFs ablegen (Preislisten), an Artikel hängen oder verlinken | Wunsch | Medienbibliothek nimmt nur Bilder; Preislisten liegen noch auf `sicherheitstechnik-nord.de` | Code + Admin | 2–3 PT |

**Summe Code: ≈ 6–7,5 PT.** Nichts davon braucht die Wawi; Nr. 7 ist reine Datenpflege (Vorschlag: einmal per Skript, dann ist es für alle 13 Inhalte erledigt).

## Befunde je Eintrag

**Nr. 6 – Mail/Telefon in der Kopfzeile (Fehler).** Im Testbetrieb (Chrome, 30.11.) haben die Kopfzeilen-Links die Adressen `/mailto` und `/tel`. `ContentService.SafeLink` erlaubt nur `/…`, `https` und `mailto:` – `tel:` wird abgelehnt, und das Feld im Admin gibt keinen Hinweis, wie man es richtig schreibt. Vorschlag: `tel:` erlauben (Einstellungen, Bausteine, Texte), im Admin eine eingegebene E-Mail-Adresse bzw. Telefonnummer automatisch zu `mailto:`/`tel:` machen (Leerzeichen raus, „0461 5808-3600“ → `tel:+4946158083600`). Danach den Test-Eintrag korrigieren (SN24-Team oder ich nach OK).

**Nr. 7 – `info@sn-24.de` (Fehler).** Kommt aus übernommenen JTL-Inhalten, nicht aus dem Code. Betroffen: 13 veröffentlichte Inhalte (u. a. Schließzylinder Systeme, „Zylinder kürzen/verlängern“, „Nachbestellungen“, „Rücksendungen“), mit vorbefüllten Betreff/Text („Team Sicherheitstechnik Nord“). Zwei Inhalte nennen persönliche Adressen (`k.petersen@…`) – bewusst? Vorschlag: einmaliges Ersetzen `info@sn-24.de` / `info@sicherheitstechnik-nord.de` → `sicherheit@meesenburg.de` und „Team Sicherheitstechnik Nord“ → „Team Meesenburg Sicherheit & Service“ in allen Inhalten (ohne neue Version, mit Protokoll); 3 Wawi-Kategorietexte (KESO 2000S Omega, Schließanlagen, Confidant) pflegt das SN24-Team in der Wawi. **Frage ans Team:** persönliche Adressen lassen?

**Nr. 9 – Bildgrößen auf Kategorieseiten.** Nicht die Bilder sind falsch, sondern das Kartenlayout: `.shop-card-image` hat `aspect-ratio: 1/1`, das Bild nur `max-height: 100%` – bei Hochformat (Schlüssel, Werkzeugmuffe) wächst das Feld mit. Lösung im CSS (Bild absolut im festen Feld, `object-fit: contain`). **Antwort an das Team: in der Wawi muss nichts skaliert werden.**

**Nr. 11 – Smartphone.** Zwei Ursachen: (a) die Menüleiste hat auf schmalen Bildschirmen keinen Menü-Knopf, bricht auf drei Zeilen um und klebt beim Scrollen oben; (b) die Preisüberschrift („Preis wie konfiguriert: 116,50 €“) ist für 375 px zu groß, Zeile mit Menge/Warenkorb läuft rechts über den Rand. Vorschlag nach dem JTL-Beispiel: unter 900 px kompakte Kopfzeile (Menü-Knopf ☰, Logo, Konto, Warenkorb, darunter Suche), Kategorien in einer ausklappbaren Seitenleiste; Kopfzeile beim Herunterscrollen ausblenden, beim Hochscrollen wieder zeigen; Preisblock auf der Artikelseite für schmale Bildschirme kleiner und umbrechend. Danach alle Hauptseiten bei 375 px prüfen (Start, Kategorie, Artikel mit Konfigurator, Warenkorb, Kasse).

**Nr. 8 – Neuer Tab.** Vorschlag (übliche Praxis, auch für SEO unkritisch): Links auf **fremde** Seiten und auf Dateien (PDF) öffnen im neuen Tab (`target="_blank" rel="noopener"`), Links innerhalb des Shops bleiben im selben Tab – sonst sammeln Kunden beim Stöbern viele Tabs, und „Zurück“ funktioniert nicht. Gilt für Produktbeschreibungen, Merkmal-Seiten und Inhalte. **Frage ans Team:** auch shop-interne Links im neuen Tab?

**Nr. 10 – Gratisgeschenk.** Text wie vorgeschlagen („Nur noch 188,55 € bis zu Ihrem Gratisgeschenk!“), Fortschrittsbalken (11,45 € von 200 €), leeren Bereich darunter entfernen; ab Erreichen: „Geschafft – wählen Sie Ihr Geschenk“. Gleiches Muster auch für „versandkostenfrei ab …“ (Daten liegen schon vor).

**Nr. 12 – Startseite.** (a) Vorteile-Baustein: Spaltenzahl wählbar (Auto/2/3/4) bzw. automatisch so, dass keine Lücke bleibt (6 Einträge → 3 Spalten); „untereinander“ als Option „Liste“. (b) Bild-Baustein: Einstellung „Höhe“ (klein/mittel/groß bzw. Seitenverhältnis 16:9, 4:3, 1:1) mit Zuschnitt `object-fit: cover` – die Bilder müssen nicht vorher bearbeitet werden. Beides im Admin-Paket (Inhalte-Editor) und im Shop.

**Nr. 5 – Favicon.** Datei aus dem Anhang (blaues „M“, 32 px) als `favicon.png`/`favicon.ico` sowie in größeren Größen (180 px Apple, 192/512 px) – für saubere Größen bitte das Motiv als SVG oder ≥ 512 px vom Marketing.

**Nr. 13 – PDFs.** Heute fehlt eine Dateiablage für Dokumente. Vorschlag „Dateien“ im Admin (Medienbibliothek erweitert um PDF, Excel, Word):
- Hochladen, fester sprechender Link `/dateien/{name}.pdf` – beim **Ersetzen bleibt der Link gleich** (wichtig für Preislisten, die jährlich neu kommen)
- Link kopieren für Inhalte und Wawi-Texte; Auswahl im Inhalte-Editor (Knopf/Link-Baustein)
- an Artikel hängen: unter „SEO → Artikel → Extras“ eigene Downloads neben den Wawi-Mediendateien (offen seit P6, TODO-SEO)
- Ablage in Azure Blob (`sise-shop/dateien/`), Berechtigung „Inhalte pflegen“
- Übergang: die Preislisten auf `sicherheitstechnik-nord.de` kopiert der Shop schon jetzt automatisch, sobald sie in Inhalten/Wawi-Texten verlinkt sind (27.11.2026) – dauerhaft pflegbar werden sie erst mit „Dateien“

## Vorgeschlagene Reihenfolge

1. **Schnell und sichtbar (≈ 1 PT, ein Deploy):** Nr. 6, 9, 8, 5 und das Ersetzen der Mailadressen (Nr. 7) – behebt alle gemeldeten Fehler außer Mobil.
2. **Smartphone (≈ 2 PT):** Nr. 11, danach Mobil-Durchgang über alle Hauptseiten.
3. **Verkauf/Startseite (≈ 1,25 PT):** Nr. 10 und 12.
4. **Dateien (≈ 2–3 PT):** Nr. 13.

Admin-Änderungen (Nr. 6 Hinweis/Umwandlung, Nr. 12, Nr. 13) kommen über das Paket `Meesenburg.SiseShop.Admin` ins Portal (ES-Web) – je Stufe neue Paketversion, dann Version in ES-Web anheben.

## Rückmeldung in der Liste

Nach Umsetzung je Eintrag Status „Erledigt“ setzen (löst den Teams-Flow aus) und in der Beschreibung kurz nennen, ab welcher Version es im Test steht. Status setzen kann die App (Sites.Selected write) – nur nach OK.
