# 30 – Design-Abgleich Stripe-Shop gegenüber .NET-Shop (08.12.2026)

**Anlass:** Laut M. Piper (08.12.2026) ist der Stripe-Shop (SvelteKit + Strapi auf node1) die Design-Grundlage für den .NET-Shop.
**Quelle:** Screenshots per Tunnel zu node1 (`~/repos/tools/ops-tools/siseshop/stripe_shop_ansehen.py`) und Headless-Chrome mit 1440 px Breite, Strapi `api/global` für Fußzeile und Links. Bilder unter `anhang/30_design_abgleich/`.

## Ergebnis vorab
- **Fußzeile:** umgesetzt in Shop 0.3.7 / Admin 0.2.11. Sie hat jetzt den Aufbau des Stripe-Shops, mit echten Links, Zeiten und Social Media. Die bisherige Vorlage bleibt als „Kompakt“ wählbar. Neu ist der Baustein „Links mit Symbolen“.
- **Restliche Seiten:** Kopf, Navigation und Artikelseite sind sich schon ähnlich. Unterschiede gibt es bei Startseite, Flächenfarben und der Knopffarbe Orange. Die Knopffarbe ist eine **Entscheidung**, weil `DESIGN_SHOP.md` heute „Blau-Knöpfe, Rot nur Angebote/Fehler“ vorgibt.

## Unterschiede je Bereich (Befund, Ursache, Lösung)

| # | Bereich | Stripe-Shop | .NET-Shop heute | Ursache | Lösung / Vorschlag |
|---|---|---|---|---|---|
| 1 | Fußzeile | hell, 4 Logo-Bereiche, Kontakt mit Symbolen, 3 Linklisten, Navy-Leiste mit © und Social | dunkel, nur Pflichtlinks; Bausteine nur Entwurf | Vorlage hatte nur Logos, Fußzeile nie veröffentlicht | ✅ 0.3.7: Vorlage „Wie im Stripe-Shop“, heller Bereich, Symbole. Marketing muss sie im Test **veröffentlichen** |
| 2 | Oberste Leiste | links Standorte/Service/News/Kontakt/FAQ/B2B/Nettopreise, rechts Mail, Telefon, WhatsApp mit Symbolen | nur Links | Symbole fehlten bisher | Symbole sind jetzt da (`/img/icons/`). Kontakt rechts in der Kopfleiste ergänzen (Einstellungsfeld oder fest), kleiner Folgeschritt |
| 3 | Startseite oben | großes Foto (Gebäude) mit dunkler Überlagerung, weiße H1, Knopf **orange** „Zum Konfigurator“, Vertrauenszeile (VdS-Werkspartner, 4,92 Trusted Shops, Express-Fertigung, Weltweiter Versand) | Banner mit Blau-Verlauf | anderer Baustein (`hero`) | Variante „Foto mit Überlagerung“ für den Startbereich plus Vertrauenszeile mit Symbolen (Baustein `iconlinks` in Weiß wiederverwendbar) |
| 4 | Zielgruppen | 2 Karten Privat/Gewerbe mit Foto, Liste, Knopf | – | fehlt | mit Spalten + Bild + Text + Knopf schon heute baubar; besser als eigener Kartenbaustein |
| 5 | Kennzahlen „Warum Kunden uns vertrauen“ | orange Kacheln (2.200+ Kunden, 4,92★) auf Foto, darunter 6 Vorteile mit orangen Rund-Symbolen | Kennzahlen/Vorteile ohne Symbole, Navy | Farbe und Symbole | Vorteile um Symbol erweitern; Farbe siehe #8 |
| 6 | Konfigurator-Teaser | Navy-Fläche „In 3 Schritten“, Systemkacheln KESO/dormakaba/BKS/ABUS | Kategorie-Kacheln | fehlt | Baustein „Schritte“ oder Banner-Variante auf Navy |
| 7 | Flächen | Seitengrund hellgrau (ca. #e5e5e5), Karten grau mit Rahmen | weiß bzw. #f6f7f9, Karten weiß | andere Grundpalette | Vorschlag: Grund `#eceef2` (wie neue Fußzeile), Karten weiß behalten (besserer Kontrast, Lesbarkeit) |
| 8 | Knopffarbe | Hauptaktion **orange** (ca. #d0421a), sonst Navy | blau, Rot nur Angebote/Fehler | `DESIGN_SHOP.md` §2/§5 | **Entscheidung nötig:** (a) Orange nur für die eine Hauptaktion je Seite (Konfigurator, In den Warenkorb) oder (b) bei Blau bleiben. Bei (a) Kontrast prüfen: Weiß auf #d0421a ≈ 4,6:1, reicht für AA |
| 9 | Artikelseite | rechts Kasten „Ihre Auswahl“ mit Navy-Kopf und Häkchen je Option, Optionen als Bildkacheln | Optionen und Preis „Artikel + Auswahl“ (0.3.3/0.3.4) | – | Zusammenfassung „Ihre Auswahl“ mit Häkchen als Vorbild für die Preisbox prüfen |
| 10 | Konfigurator-Start | Navy-Kasten „Hilfe bei der Auswahl? → Umfrage starten“, Filterleiste | Entscheidungshelfer vorhanden | – | Teaser-Kasten im gleichen Stil über die Systemliste |
| 11 | Cookie-Banner | CookieFirst-Dialog mittig | eigener Banner / CookieFirst | – | keine Änderung (Bericht 28) |

## Fußzeile im Detail (umgesetzt)
- **Zeile 1:** Versandarten (DHL, DPD, GLS, UPS, Direktversand, meineinkauf), Sicherheit & Zertifizierungen (KESO VdS-Partner + Text), Vertrauen & Kundenschutz (Händlerbund, Trusted Shops → /trusted-shops-siegel, FairCommerce), Zahlungsarten (Mastercard, Visa, PayPal, Rechnung, Vorkasse).
- **Zeile 2:** Onlineshop (Telefon, WhatsApp, Mail, Bürozeiten) und Fachmarkt Flensburg (Telefon, Mail, Öffnungszeiten, Anfahrt), Produktinformationen (9), Service (11), Mehr über uns (5), Social Media (Facebook, YouTube, LinkedIn, Instagram).
- **Link-Abgleich** (Strapi-Ziel → .NET-Shop): `/kontakt` (Nachbestellung) → `/onlineshop-kontakt`; `/ruecksendungen-reklamationen` → `/ruecksendungen-reklamationen-neue-adresse`; `/upload-formular` → `/sicherungskarte-hochladen`; `/configurator` → `/konfigurator`; die beiden Anleitungen → `…-1` (veröffentlichte Fassungen). Impressum, AGB, Widerrufsrecht und Datenschutz stehen nur in der dunklen Leiste (keine Doppelung). Newsletter entfällt (gibt es im .NET-Shop nicht).
- Lokal geprüft am 08.12.2026: alle 26 internen Ziele HTTP 200, 375 px ohne waagerechten Überlauf.
- **Offen:** Mobil ist die Fußzeile lang (ca. 2 660 px bei 375 px). Vorschlag: Linklisten auf dem Handy zuklappbar (wie Stripe-Shop/übliche Shops). Bezahlarten mit dem echten Angebot abgleichen (heute Vorkasse und Stripe: Karte/Wallet, PayPal und Rechnung nur nennen, wenn angeboten).

## Entscheidungen (M. Piper, 09.12.2026)
1. **Farben bleiben wie gehabt** (#7, #8): kein Orange, kein grauer Seitengrund. `DESIGN_SHOP.md` bleibt bei Blau-Knöpfen.
2. Vorbild ist der Stripe-Shop für **Stil und Anordnung**: Alles soll sich im Seiteninhalt-Editor in dieser Art zusammenstellen lassen (Bausteine, Ausrichtung, Linklisten, Symbole).
3. **Startseite baut das SN24-Team selbst** im Editor. Die Reihenfolge #2/#3/#5/#6 ist damit keine Aufgabe für uns. Wir liefern nur fehlende Bausteine und Gestaltungsoptionen.
4. Nächster Bedarf (09.12.2026): Linksammlung unten auf der Test-Startseite sieht aus wie rohe Links (Textbaustein mit `<b>` und `<div><a>`). Ein Knopf soll sich unter mehreren Spalten mittig setzen lassen.