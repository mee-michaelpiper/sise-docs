# Nr. 22 – Artikel mit versteckten Inhalten in der Wawi-Beschreibung

Stand 16.12.2026, gelesen mit `JtlSqlRead` aus `dbo.tArtikelBeschreibung` (kPlattform 1 = Wawi-Standard), nur lesend.
„Im Shop“ = Artikel ist in `dbo.tArtikelShop` dem Webshop zugeordnet.

## A) Sichtbar doppelte Bilder (versteckte `-5000px`-Blöcke) – 34 Artikel, alle ABUS Bravus

Die Beschreibung enthält das Bild „Bravus Intellitec System“ mehrfach, davon die Kopien in unsichtbaren
`<span style="left:-5000px; width:1px; height:1px; overflow:hidden; position:absolute">`. Im JTL-Shop unsichtbar,
in unserem Shop sichtbar (der Sanitizer entfernt `style`).

| Art.-Nr. | Bezeichnung | Im Shop |
|---|---|---|
| B3L410MX | Abus Bravus Doppelzylinder 3000 MX modular inkl. 3 Schlüssel | ja |
| B3L430MX | Abus Bravus Knaufzylinder 3000 MX modular inkl. 3 Schlüssel | ja |
| B3L452MX | Abus Bravus Halbzylinder 3000 MX modular inkl. 3 Schlüssel | ja |
| B3L410MX3 | Abus Bravus 3000 MX modular | nein |
| B3L410MX3-01 | … 1x Halbzylinder einzelschließend | nein |
| B3L410MX3-02 | … 1x Knaufzylinder einzelschließend | nein |
| B3L410MX3-03 | … 1x Doppelzylinder einzelschließend | nein |
| B3L410MX3-04 | … 2x Knaufzylinder gleichschließend | nein |
| B3L410MX3-05 | … 1x Knauf- 1x Halbzylinder gleichschließend | nein |
| B3L410MX3-06 | … 1x Doppel- 1x Knaufzylinder gleichschließend | nein |
| B3L410MX3-07 | … 1x Doppel- 1x Halbzylinder gleichschließend | nein |
| B3L410MX3-08 | … 2x Knauf- 1x Halbzylinder gleichschließend | nein |
| B3L410MX3-09 | … 1x Knauf- 2x Halbzylinder gleichschließend | nein |
| B3L410MX3-10 | … 3x Halbzylinder gleichschließend | nein |
| B3L410MX3-11 | … 3x Knaufzylinder gleichschließend | nein |
| B3L410MX3-12 | … 1x Doppel- 1x Knauf- 1x Halbzylinder gleichschließend | nein |
| B3L410MX3-13 | … 2x Doppelzylinder gleichschließend | nein |
| B3L410MX3-14 | … 1x Doppel- 2x Knaufzylinder gleichschließend | nein |
| B3L410MX3-15 | … 1x Doppel- 2x Halbzylinder gleichschließend | nein |
| B3L410MX3-16 | … 2x Knauf- 2x Halbzylinder gleichschließend | nein |
| B3L410MX3-17 | … 4x Knaufzylinder gleichschließend | nein |
| B3L410MX3-18 | … 4x Halbzylinder gleichschließend | nein |
| BravusDZ.2000.Anl | Abus Bravus Doppelzylinder 2000 | nein |
| BravusDZ.3000.Anl | Abus Bravus Doppelzylinder 3000 | nein |
| BravusDZ.3500.Anl | Abus Bravus Doppelzylinder 3500 MX Magnet | nein |
| BravusDZ.4000.Anl | Abus Bravus Doppelzylinder 4000 | nein |
| BravusHZ.2000.Anl | Abus Bravus Halbzylinder 2000 | nein |
| BravusHZ.3000.Anl | Abus Bravus Halbzylinder 3000 | nein |
| BravusHZ.3500.Anl | Abus Bravus Halbzylinder 3500 MX Magnet | nein |
| BravusHZ.4000.Anl | Abus Bravus Halbzylinder 4000 | nein |
| BravusDKZ.2000.Anl | Abus Bravus Knaufzylinder 2000 | nein |
| BravusDKZ.3000.Anl | Abus Bravus Knaufzylinder 3000 | nein |
| BravusDKZ.3500.Anl | Abus Bravus Knaufzylinder 3500 MX Magnet | nein |
| BravusDKZ.4000.Anl | Abus Bravus Knaufzylinder 4000 | nein |

## B) Versteckte Leerstellen (`display:none`) – 23 Artikel, harmlos

Versteckt ist jeweils nur ein Leerzeichen (`&nbsp;`), meist Reste aus Word (`mso-hide: all`). In unserem Shop wird
daraus höchstens eine leere Zeile, keine doppelten Inhalte. Bereinigung optional.

| Art.-Nr. | Bezeichnung | Im Shop | Stelle |
|---|---|---|---|
| 81F15_O² | Keso 8000 Omega² Doppelzylinder 81.F15 Ultra | ja | Beschreibung |
| 82.J37 | Keso 8000 Omega² Vorhängeschloss 7 mm | ja | Kurzbeschreibung |
| 82.J37_O³ | Keso 8000 Omega³ Vorhängeschloss 7 mm | ja | Kurzbeschreibung |
| ka_ex_BMZ 1031 | Kaba experT pluS Verschlusszylinder BMZ 1031 | ja | Beschreibung |
| ka_ex_DZ | Kaba experT pluS Doppelzylinder | ja | Beschreibung |
| ka_ex_HZ_B | Kaba experT pluS Halbzylinder VdS B | ja | Beschreibung |
| S4K3_ES1 | IKON S4K3 ES1 Feuerschutzbeschlag | ja | Beschreibung |
| S4K6_FS | IKON 4K6 VAR=FS Feuerschutzbeschlag | ja | Beschreibung |
| 10000 | Lupuscam LE100 Überwachungskamera | nein | Beschreibung |
| 10151 - 10153 | Überwachungskamera LUPUSNIGHT LE191 | nein | Beschreibung |
| 10300 | Überwachungskamera Geodome LE300 | nein | Beschreibung |
| 10301 | Überwachungskamera Geodome LE301 | nein | Beschreibung |
| 10323 | Überwachungskamera GEODOME LE335 | nein | Beschreibung |
| 10330 | Überwachungskamera GEODOME LE330 | nein | Beschreibung |
| 109008 | Lupusnet NVR CUBE 8 | nein | Beschreibung |
| 109016 | Lupusnet NVR CUBE16 | nein | Beschreibung |
| 109032 | Lupusnet NVR CUBE 32 | nein | Beschreibung |
| 10902 | Lupusnet HD LE902 Netzwerkserver mit WLAN | nein | Beschreibung |
| 10981 | Lupusnet HD LE981 PoE | nein | Beschreibung |
| 10982 | Lupusnet HD LE982 PoE | nein | Beschreibung |
| 10990 | Lupusnet HD LE990B 360 Grad | nein | Beschreibung |
| 11006 - 11009 | Lupuset002 mit 4 x 139 Nachtsichtkameras | nein | Beschreibung |
| 11908-11932 | Lupusnet Pro NVR Software | nein | Beschreibung |

## Abfrage

```sql
SELECT a.cArtNr, ab.cName,
  (SELECT COUNT(*) FROM dbo.tArtikelShop s WHERE s.kArtikel = a.kArtikel) AS shops
FROM dbo.tArtikelBeschreibung ab JOIN dbo.tArtikel a ON a.kArtikel = ab.kArtikel
WHERE ab.kPlattform = 1
  AND (ab.cBeschreibung LIKE '%-5000px%'
    OR ab.cBeschreibung LIKE '%display: none%' OR ab.cBeschreibung LIKE '%display:none%'
    OR ab.cKurzBeschreibung LIKE '%display: none%' OR ab.cKurzBeschreibung LIKE '%display:none%')
ORDER BY a.cArtNr;
```
Hinweis: Ein breiteres `LIKE '%display:%none%'` liefert ~25 Fehltreffer (z. B. MB-Artikel, `display:` und später `none` an anderer Stelle).
