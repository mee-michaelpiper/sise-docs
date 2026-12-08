# Fragen an das SN24-Team vor dem Go-live des neuen Shops

Stand 08.12.2026 · M. Piper

Diese Punkte brauchen wir **vor dem Go-live**. Ohne Antwort setzen wir den **Vorschlag** um. Bitte je Punkt kurz antworten: „ok“, „anders: …“ oder einen Namen, wer es klärt.

## A. Blockiert den Go-live

| Nr | Frage | Warum jetzt | Vorschlag |
|---|---|---|---|
| 1 | **Datenschutzerklärung:** Wer ergänzt die Abschnitte zu Chat (Userlike/Lime Connect), Trusted Shops (Trustbadge, Bewertungseinladung) und Google (Tag Manager, Analytics, Ads)? | Alle drei Dienste sind im Shop eingebaut und laden nach Zustimmung. Ohne Text in der Datenschutzerklärung dürfen wir sie nicht einschalten. | Text vom Händlerbund bzw. von der/dem Datenschutzbeauftragten. Bis dahin bleiben die Dienste live aus. |
| 2 | **Cookie-Banner:** Bleibt es bei CookieFirst? Wenn ja: Wer hat den Zugang und trägt die Domains und Dienste ein? | CookieFirst läuft nur auf Domains, die im CookieFirst-Konto stehen (Test: shop-test…, live: sicherheit.meesenburg.com). Chat und Trusted Shops gehören in „Funktional“, Google in „Statistik/Marketing“. | Ja, CookieFirst. Zugang an M. Piper, wir tragen es gemeinsam ein und testen im Testshop. |
| 3 | **Google (Nr. 18):** Die Excel-Datei mit dem Umsetzungsplan kam defekt an. Bitte neu schicken (gern als Link oder ZIP). | Ohne Plan wissen wir nicht, welche Ereignisse (z. B. Warenkorb, Kauf mit Wert) und welche Konten (GTM-Container, Ads-Conversion) gelten. | Neu senden. Bis dahin: GTM mit Seitenaufrufen nach Zustimmung (schon eingebaut). |
| 4 | **PayPal direkt (F-20):** Wer stellt die PayPal-API-Zugangsdaten des eigenen Kontos bereit (Live und Sandbox)? | Laut Workshop gewünscht (ohne Stripe-Gebühr, „Sofort per PayPal“-Knopf), aber noch nicht gebaut. Wir brauchen die Zugangsdaten zum Bauen und Testen. | Buchhaltung legt eine REST-App im PayPal-Konto an und gibt die Zugangsdaten an IT (Key Vault, nicht per Mail). Andernfalls Start mit PayPal über Stripe. |
| 5 | **Kundenkonten (F-17):** Wann kommt der einmalige Export der JTL-Kundenkonten (Kundennummer, E-Mail, Passwort-Hash, Kundengruppe)? | Laut Workshop gibt es die Konten ab dem ersten Tag. Die Anmeldung ist gebaut, die Übernahme wartet auf den Export. | Export durch Meesenburg (wie am 04.11. beschlossen). Format stimmen wir mit IT ab. |
| 6 | **Kategorie-Rabatte des Stripe-Shops (F-01/E-N):** 207 Artikel sind dort 10–35 % günstiger als in der Wawi. Sollen diese Preise weiter gelten? | Der neue Shop nimmt die Wawi-Preise. Ohne Entscheidung werden diese Artikel am Go-live-Tag sichtbar teurer. | Rabatte als Sonderpreise in die Wawi übernehmen, wo gewollt. Sonst gelten die Wawi-Preise. Liste kommt von uns. |

## B. Vor dem Go-live klären (sonst gilt der Vorschlag)

| Nr | Frage | Vorschlag |
|---|---|---|
| 7 | **Trusted Shops:** Die TS-ID (Trustbadge, Käuferschutz, Bewertungseinladung nach dem Kauf) tragen wir erst live ein, weil sonst jede Testbestellung eine Einladung auslöst. Einverstanden? Sind Produktbewertungen (je Artikel) gewünscht? | TS-ID am Go-live-Tag eintragen. Produktbewertungen erst nach dem Start (brauchen Artikel-Adresse, Bild und GTIN je Position). |
| 8 | **Chat:** Der Chat-Knopf erscheint nur, wenn jemand im Userlike angemeldet ist. Ist das so gewollt, oder soll er immer erscheinen und außerhalb der Zeiten eine Nachricht aufnehmen? | Nur bei Anwesenheit (so ist es heute eingestellt). Die Einstellung liegt im Userlike-Konto, nicht im Shop. |
| 9 | **Lieferländer (F-15):** Im Workshop wurde „weltweit mit Ausschlüssen“ beschlossen, gebaut ist das noch nicht. Reicht zum Start Deutschland? Welche Länder sollen später ausgeschlossen werden, und wer klärt die Umsatzsteuer im Ausland? | Start mit Deutschland, Ausland als nächster Schritt nach dem Go-live. |
| 10 | **Vorkasse:** Zahlungserinnerung nach 7 Tagen, Hinweis an den Innendienst nach 14 Tagen, kein automatisches Storno. So in Ordnung? | So lassen. |
| 11 | **Artikel-Sichtbarkeit (F-06/F-07):** 933 Artikel sind in der Wawi für den Shop frei, waren im Stripe-Shop aber ausgeblendet. 79 sichtbare Artikel haben in der Wawi keinen Preis. | Ausgeblendete bleiben aus (Liste im Admin unter „Vergleich Stripe-Shop“). Artikel ohne Preis zeigt der Shop nicht. |
| 12 | **Inhalte:** (a) Fußzeile mit Siegeln veröffentlichen: Sind die Logos aktuell und dürfen wir sie zeigen? (b) In 2 Inhalten steht eine persönliche Mailadresse (k.petersen@…). Soll dort die Sammeladresse stehen? (c) Sollen auch Shop-interne Links in einem neuen Tab öffnen? (d) Favicon bitte als SVG oder ab 512 px. | (a) Fachbereich prüft, dann veröffentlichen. (b) Sammeladresse sicherheit@meesenburg.de. (c) Nein, nur externe Links. (d) Datei schicken. |
| 13 | **Absender der Mails (F-26):** Ist das Postfach sicherheit@meesenburg.de eingerichtet und für den Shop zum Senden freigegeben? | IT richtet es ein bzw. gibt es frei. |

## Antworten

| Nr | Antwort | Von | Datum |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |
| 6 | | | |
| 7 | | | |
| 8 | | | |
| 9 | | | |
| 10 | | | |
| 11 | | | |
| 12 | | | |
| 13 | | | |
