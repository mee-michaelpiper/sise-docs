# 32 – ZUGFeRD/XRechnung aus JTL-Wawi 1.11.9: Validierungsfehler BR-CO-09, BR-S-08, BR-CO-13

Stand 15.12.2026. Anlass: Mail mit drei Beiträgen aus dem JTL-Forum (Threads 250150, 249995, 249845). Gelesen am 15.12.2026; alle Beiträge stammen von Nutzern oder Servicepartnern, **keiner von JTL**, keine Antwort ist als Lösung markiert.

## Ergebnis

- **Einfluss ist möglich.** Die XML wird in der Wawi aus einer editierbaren Vorlage erzeugt: Vorlagenset „Rechnung“, Reiter „Exportieren“ für die XRechnung, Reiter „ZUGFeRD“ für das hybride PDF. Die Syntax ist Liquid-artig (`assign`, `Round`, `Nummer`, `Plus`). Dass die Vorlage in 1.11 anpassbar ist, zeigt ein Nutzer in Thread 250150 mit Wawi 1.11.11.
- **Zwei verschiedene Ursachen:**
  - BR-CO-09 ist ein Datenfehler bei der USt-IdNr.
  - BR-S-08 und BR-CO-13 sind der bekannte Rundungsfehler.
- **Von JTL gibt es für 1.11 keine Korrektur.** Laut einem im Forum zitierten Support-Text (250150 #4) ist der Fehler in 2.0.7, 2.1.2 und 2.2.0 behoben. Nutzer melden ihn aber weiter in 2.2.2. Offenes Ticket: WAWI-91864 bzw. WAWI-90776.
- **Die 2.0.3-Vorlage passt nicht zu 1.11.** Vermutung: Sie nutzt Felder des 2.x-Datenmodells, die es in 1.11 nicht gibt. Deshalb ist der Versand abgebrochen. Besser die vorhandene 1.11-Vorlage gezielt ändern.

## Die drei Regeln

Die Regeltexte stammen aus EN 16931; ich habe sie nicht in der KoSIT-Liste nachgeschlagen, sondern aus dem Wissen über die Norm erklärt.

| Regel | Bedeutung | Ursache bei uns (vermutet) | Lösung |
|---|---|---|---|
| BR-CO-09 | Jede USt-IdNr. (Verkäufer BT-31, Käufer BT-48, Steuervertreter BT-63) muss mit dem Ländercode beginnen, z. B. `DE…`; Griechenland `EL` | USt-IdNr. ohne `DE`, mit Leerzeichen, oder die Steuernummer steht im Feld mit `schemeID="VA"` | Firmendaten und USt-IdNr. des Kunden prüfen (`DE123456789`, ohne Leerzeichen). In der Vorlage prüfen, ob die Steuernummer mit `schemeID="FC"` und die USt-IdNr. mit `schemeID="VA"` ausgegeben wird |
| BR-S-08 | Je Steuersatz (Kategorie S) gilt: Bemessungsgrundlage BT-116 = Summe der Positionsnettos BT-131 + Zuschläge − Abschläge auf Belegebene | Positionen werden mit 2 Stellen ausgegeben, die Summen kommen ungerundet aus 4 Stellen (250150 #4) | Kopfsummen in der Vorlage aus den gerundeten Positionen bilden |
| BR-CO-13 | Netto gesamt BT-109 = Summe der Positionen BT-106 − Abschläge BT-107 + Zuschläge BT-108 | dieselbe | dieselbe |

## Mögliche Änderung der Vorlage

Vorgeschlagen ist sie in Thread 249995 #12 für 2.x; auf die 1.11-Vorlage übertragen und dort getestet ist sie nicht.

1. Vorher die ganze Vorlage als Textdatei sichern (beide Reiter).
2. Die Position auf 2 Stellen runden und die Summe daraus bilden:
   - `{%- assign lineTotalBT131 = position.TotalNetPrice | Round: 2 -%}`
   - `<ram:LineTotalAmount>{{ lineTotalBT131 | Nummer: '0.00', 'en-US' }}</ram:LineTotalAmount>`
   - `{%- assign sumOfInvoiceineNetAmountBT131 = lineTotalBT131 | Plus: sumOfInvoiceineNetAmountBT131 -%}`
3. Daraus der Reihe nach ableiten:
   - BT-116 je Steuersatz, aus den Positionen und den Zu- und Abschlägen;
   - die Steuer = Runden(BT-116 × Satz, 2);
   - BT-109, BT-110, BT-112 und BT-115 aus diesen Werten.
4. Nicht pauschal alle `'0.0000'` durch `'0.00'` ersetzen. Einzelpreis und Menge dürfen mehr Stellen haben, und nur die Anzeige zu kürzen erzeugt neue Fehler (BR-CO-10).
5. Den Reiter „ZUGFeRD“ genauso ändern; er enthält meist denselben Block.

**Fachliches Risiko:** Danach kann die XML im Cent-Bereich von PDF und Wawi abweichen, bei Steuer und Brutto. Seit 2025 gilt bei der E-Rechnung der strukturierte Teil als maßgeblich. Ein Betrag, der vom Zahlbetrag oder vom offenen Posten abweicht, betrifft Buchhaltung, Zahlungsabgleich und Vorsteuer beim Kunden. Deshalb vor dem Einsatz mit der Buchhaltung abstimmen.

## Optionen

| Option | Folge |
|---|---|
| A: Nur die Daten korrigieren (BR-CO-09) | Ohne Risiko, sofort möglich. Die Rundungsfehler bleiben |
| B: Die 1.11-Vorlage gezielt ändern (siehe oben) | Die Validierung wird grün. Mögliche Cent-Abweichungen zwischen XML und PDF; mit Buchhaltung abstimmen und erst auf dem Test-Server prüfen (Wawi-Kopie, Bericht 31) |
| C: Wawi-Update auf 2.x (siehe TODO „Wawi-Update ≥ 2.1“) | Laut Support behoben. Nutzer melden den Fehler aber weiter in 2.2.2, und das Update ist ein großer Schritt |
| D: Zusatzprogramm eines Anbieters (im Forum genannt, nicht geprüft) | Kosten, und ein fremder Anbieter verarbeitet Rechnungsdaten |

Empfehlung: A sofort umsetzen. B nur auf dem Testsystem, mit 3 bis 5 fehlerhaften Rechnungen aus der Live-Wawi und dem KoSIT-Validator oder dem E-Rechnungs-Validator von service-bw.

## Was für B gebraucht wird

- Der Text der aktuellen Vorlage, beide Reiter.
- 2 bis 3 fehlerhafte Rechnungen als XML, mit dem Prüfbericht.
- Daraus liefere ich einen fertigen Austausch-Block für die 1.11-Vorlage.

## Prüfung in der Live-Wawi (15.12.2026, nur lesend)

Gelesen über `JtlSqlRead` (Lese-Login, Transaktion wird zurückgerollt). Zeitraum: Rechnungen 2026 ohne Stornos und Entwürfe, zusammen 2.871, davon 2.840 im Inland.

### BR-CO-09: Die Ursache liegt bei unserer eigenen USt-IdNr.

| Befund | Ursache | Lösung |
|---|---|---|
| **Alle 2.871 Rechnungen 2026** (seit 2025: 6.513) enthalten unsere USt-IdNr. mit einem **Leerzeichen am Anfang** (`" DE…"`, 12 statt 11 Zeichen) | Firma 6 „Meesenburg GmbH, Abt. SN-24“ in den Firmendaten (`dbo.tFirmaUStIdNr`). Die Vorlage gibt BT-31 ohne Bereinigung aus (Zeile 483: `{{ Report.ValueAddedTaxId }}`), bei Kunden entfernt sie dagegen die Leerzeichen | (a) Leerzeichen in den Firmendaten der Wawi löschen (Admin › Firmen), das ist die eigentliche Ursache. (b) Zusätzlich in der Vorlage `\| Replace: " ", ""`, weil jede Rechnung die Nummer als Kopie speichert (`tRechnung.cUstId`) und ältere Rechnungen sie sonst beim erneuten Senden mitbringen |
| Kunden: 457 Rechnungen 2026 tragen eine Kunden-USt-IdNr. 62 davon (29 Kunden) haben Leerzeichen, 9 (3 Kunden aus der Schweiz) Punkte bzw. Bindestriche (`CHE-…`), eine (Kunde 1330590-28112025) besteht nur aus Ziffern | – | **Kein Handlungsbedarf für BR-CO-09.** Die Vorlage entfernt Leerzeichen, `/`, `-` und `\|`; reine Ziffern gehen als Steuernummer (`FC`) raus. Leerzeichen trotzdem nach und nach in den Kundendaten bereinigen |

Andere Firmen in der Wawi: Firma 4 „Safety-HH.de“ hat einen Text statt einer USt-IdNr. (25 Zeichen, beginnt mit „Kle…“). Sie hat 2025/2026 keine Rechnungen gestellt.

### BR-S-08 und BR-CO-13: Rundung, dazu fehlende Rabattpositionen

Die Rechnungen habe ich mit der Logik der Vorlage nachgerechnet (Sichten `Report.Invoice`, `Report.InvoicePosition`, `Report.TotalsInvoice`).

| Befund | Anzahl 2026 | Ursache | Lösung im Vorschlag |
|---|---|---|---|
| **Negative Artikelpositionen fehlen ganz in der XML**, z. B. „Sonderrabatt von 10 %“, „Händlerrabatt von 20 %“ | **382 Rechnungen**, Abweichung bis 2.949,60 € | Typ `Item` mit negativem Preis landet im auskommentierten `else`-Zweig (Vorlage Z. ~1019). Nur `Coupon`, `SinglePurposeVoucherRedemption` und Freipositionen (`''`) werden Nachlass | `Item` wie eine Freiposition als Nachlass (BT-92) ausgeben |
| Kopfsumme weicht im Cent-Bereich ab | 42 Rechnungen (BR-CO-13), etwa 118 je Steuersatz (BR-S-08) | Positionen haben 4 Nachkommastellen, die Wawi bildet die Summen ungerundet | Positionen auf 2 Stellen runden und die Abweichung je Steuersatz als Zu- bzw. Abschlag „Rundungsdifferenz“ ausgleichen |
| BT-131 mit 4 Stellen | 2.648 Rechnungen | `Nummer: '0.0000'` | 2 Stellen (BR-DEC-23) |
| Nachlass nimmt den Einzelpreis statt des Gesamtbetrags | 2026 keine Menge ≠ 1 | `NetPricePerUnit` | `TotalNetPrice`, gerundet |

**Warum Ausgleich statt Neuberechnung:** Netto je Steuersatz, Steuer und Brutto bleiben genau wie in der Wawi und im PDF. Der Kunde zahlt also den Betrag, der in der XML steht. Die Lösung aus dem Forum, alle Summen aus gerundeten Positionen neu zu bilden, ließe 2026 bei 1.072 Steuersätzen Netto und Steuer um bis zu 7 Cent vom PDF abweichen.

**Nachgerechnet mit dem Vorschlag:** 2.844 Steuersätze in 2.840 Rechnungen. 1.770 brauchen keinen Ausgleich, 1.072 einen von höchstens 7 Cent. Bei 5 Cent Grenze blieben 2 Fehler, deshalb steht die Grenze bei **10 Cent**. Größere Abweichungen gleicht die Vorlage absichtlich nicht aus; sie sind echte Fehler und sollen bei der Prüfung auffallen.

### Restrisiken (keine Fehler, die gemeldet wurden)

- In 228 von 2.839 Steuersätzen 2026 ist die Steuer der Wawi um 1 Cent anders als Runden(Basis × Satz). Strenge Prüfer melden das als BR-S-09. Heute wird es nicht gemeldet, vermutlich wegen einer Toleranz; nicht geprüft.
- BT-112 ist Netto plus Steuer. In 449 Rechnungen weicht das um 1 Cent vom Brutto der Wawi bzw. des PDFs ab. Das war schon vorher so und bleibt so; Ursache ist die Rechnung der Wawi selbst.
- Die Vorlage ist nicht mit JTLs Liquid-Engine getestet. Ich habe nur geprüft, dass alle `if`, `for` und `comment` geschlossen sind.

### Vorschlag einspielen (nur auf der Test-Wawi, danach live mit OK)

Dateien in `referenz/jtl-xrechnung/`: Original, Vorschlag, `aenderung.diff`.

1. In der Wawi Vorlagenset „Rechnung 2.0 (*)“ › XRechnung 3.0 CII › Vorlage bearbeiten. Den bisherigen Inhalt sichern; die Sicherung vom 15.12. liegt als `…_original_2026-12-15.liquid` vor.
2. Inhalt von `xrechnung_3_0_cii_body_vorschlag.liquid` einfügen und speichern.
3. Prüfen mit 4 Rechnungen: eine ohne Rabatt, eine mit „Sonderrabatt“, eine mit Gutschein, eine mit vielen Positionen und Cent-Abweichung. Jeweils XML erzeugen und mit dem KoSIT-Validator bzw. erechnungsvalidator.service-bw.de prüfen. Netto, Steuer und Brutto mit dem PDF vergleichen.
4. Den Leerzeichen-Fehler in den Firmendaten unabhängig davon beheben.

## Quellen

- https://forum.jtl-software.de/threads/jtl-wawi-2-2-2-zugferd-xrechnung-weiterhin-fehlerhaft-br-co-10-und-br-s-08-rundungsfehler.250150/ – Ursache Rundung, Support-Zitat zu 1.11, Tickets WAWI-90776, WAWI-91864, WAWI-86919
- https://forum.jtl-software.de/threads/xrechnung-validieren.249995/ – #12 Vorlagenblock, Prüfung in der Wawi unter „Verkauf“, WAWI-80914
- https://forum.jtl-software.de/threads/xrechnung-zugferd-die-fuenf-fehler-die-fast-immer-durchfallen-und-was-die-meldung-bedeutet.249845/ – #18 dieselbe Fehlerkombination mit 1.11.9, ohne Antwort; `fx:Version` leer (WAWI-86919, abgewiesen)
- JTL-FAQ (nicht gelesen): https://guide.jtl-software.com/jtl-wawi/verkauf/faq-zu-e-rechnungen-in-jtl-wawi/

## Test 16.12.2026: Rechnung 17041964 noch mit alter Vorlage

Michael hat am 16.12. den Vorschlag als neue Vorlage angelegt: kVorlage 1387 (`zugferd/template/xml`, 09:06) mit Eintrag 1388 im Vorlagenset 56 (08:59). Inhaltlich identisch mit `xrechnung_3_0_cii_body_vorschlag.liquid`, nur die Kopfkommentare unterscheiden sich (per Diff geprüft).

Rechnung 17041964 (erstellt 16.12. 11:12, PayPal, JTL-Shop) enthält im PDF `xrechnung.xml`, die **aus der alten Vorlage 1385** stammt:
- `LineTotalAmount` mit 4 Stellen (120.5462), Kopf 120.55 → BR-DEC-23, BR-CO-10, BR-S-08 wie vorher;
- BT-19 `ReceivableSpecifiedTradeAccountingAccount` = 0 (Original Z. 1179).

Ursache: Im Vorlagenset 56 stehen jetzt **zwei** XRechnung-Einträge (1386 → alte 1385, 1388 → neue 1387). Fürs Einbetten ins PDF nimmt die Wawi weiter die alte. Lösung: In der Wawi den neuen Eintrag als Standard setzen oder den alten deaktivieren bzw. entfernen; danach die Rechnung neu ausgeben und erneut prüfen.

Erledigt: Die USt-IdNr. der Firma 6 ist jetzt ohne Leerzeichen (`tFirmaUStIdNr`: 11 Zeichen), BR-CO-09 ist damit unabhängig von der Vorlage behoben.

Weitere Punkte in der XML (beide Vorlagen gleich, keine gemeldeten Fehler):

| Punkt | Ursache | Lösung |
|---|---|---|
| Zahlungsart Code 57 („Dauerauftrag“) mit unserer IBAN, obwohl per PayPal bezahlt (fällig 0,00) | Vorlage Z. 763 fest `57` mit Firmen-IBAN | Bei bezahlten Rechnungen unkritisch; sauberer: Code je Zahlungsart (58 Überweisung, 68 Online-Zahlung) |
| BT-85 Kontoinhaber = Bankname („Nord Ostsee Sparkasse“) | Z. 775 `Report.Company.BankName` | Firmenname einsetzen |
| IBAN doppelt in `IBANID` und `ProprietaryID` | Z. 773/777 | `ProprietaryID` weglassen |
| BT-19 Buchungsreferenz „0“ | Z. 1179 | Element weglassen, wenn leer/0 |
| BT-10 Käuferreferenz mit Leerzeichen vor dem Wert | Zeilenumbruch vor `<![CDATA[` (Z. 418) | `{%- -%}` bzw. Umbruch entfernen |
