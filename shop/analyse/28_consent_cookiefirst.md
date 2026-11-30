# 28 Cookie-Einwilligung: CookieFirst oder eigene Lösung?

Stand 27.11.2026. Anlass: In einer Mail kam die Anforderung, das Consent-Tool CookieFirst einzubinden. Gemeint sind ein Skript als erstes Element jeder Seite und ein Platzhalter für die Cookie-Richtlinie, mit Link auf CookieFirst. Die Frage von M. Piper: Warum ein fremdes Tool, wenn der .NET-Shop schon eine eigene Einwilligung hat?

## Ergebnis

**Empfehlung: Bei der eigenen Lösung bleiben und sie um vier Punkte ergänzen. Aufwand etwa 1,5–2 PT.**
- **CookieFirst** bringt vor allem Komfort: Cookie-Scanner, automatisch erzeugte Richtlinie, Einwilligungsprotokoll, IAB TCF.
- **Den Google-zertifizierten CMP** (Consent-Management-Plattform) verlangt Google laut eigener Hilfeseite von **Publishern**, also Websites, die Google-Werbung *ausspielen* (AdSense, Ad Manager). Der Shop *schaltet* Werbung (Google Ads) und misst Statistik (GA4). Dafür muss er die Einwilligung über **Consent Mode v2** an Google melden. Das macht unsere Lösung schon.
  - **Nicht abschließend geprüft:** ob Google bei Werbetreibenden einen zertifizierten CMP verlangt. Die Quellen dazu stammen überwiegend von CMP-Anbietern. Vor dem Livegang mit Google Ads bitte in den aktuellen Google-Ads-Richtlinien bzw. beim Google-Ansprechpartner bestätigen lassen.
- **Datenschutz-Lücke außerhalb des Banners:** Der Shop lädt die **Google Fonts** von Google-Servern, ohne Einwilligung. Laut LG München I (Urteil vom 20.01.2022, 3 O 17493/20) ist das abmahnfähig. Das ändert auch CookieFirst nicht, wir sollten es sofort beheben.

## Was wir schon haben (`wwwroot/js/consent.js`, `App.razor`)

| Anforderung | Stand |
|---|---|
| Kein Google-Skript und kein Cookie vor der Einwilligung (TDDDG § 25) | ✔ gtag wird erst nach „Statistik“ bzw. „Marketing“ geladen |
| „Ablehnen“ gleichwertig zu „Alle akzeptieren“, keine vorausgewählten Haken | ✔ „Nur notwendige“, „Auswahl speichern“, „Alle akzeptieren“; Haken leer |
| Kategorien (Notwendig, Statistik, Marketing) | ✔ nur angezeigt, wenn eine Google-ID gepflegt ist |
| Hinweis auf Drittland (USA), Link zur Datenschutzerklärung | ✔ |
| Widerruf jederzeit, Google-Cookies werden gelöscht | ✔ „Cookie-Einstellungen“ in der Fußzeile, Neuladen ohne Skript |
| Google Consent Mode v2 (`ad_user_data`, `ad_personalization`, `analytics_storage`, `ad_storage`) | ✔ Variante „Basic“: Google lädt erst nach Einwilligung |
| Seitenaufrufe bei Blazor-Navigation | ✔ |
| Aktiv erst, wenn Google-IDs in den Shop-Einstellungen gepflegt sind | ✔ ohne IDs gibt es keinen Banner, weil der Shop dann keine einwilligungspflichtigen Cookies setzt |

## Vergleich

| | CookieFirst | Eigene Lösung (heute + Ergänzungen) |
|---|---|---|
| Rechtliche Grundfunktionen (Opt-in, Ablehnen, Widerruf) | ✔ | ✔ |
| Consent Mode v2 | ✔ Google-zertifizierter CMP | ✔ selbst umgesetzt (Basic) |
| IAB TCF 2.2 (für Werbenetzwerke, Programmatic) | ✔ | ✘ nicht nötig, solange nur Google Ads/GA4 |
| Cookie-Scanner und automatische Cookie-Richtlinie | ✔ | ✘ → Ergänzung 3: Liste im Code, wir kennen alle Cookies |
| Nachweis der Einwilligung (Art. 7 Abs. 1 DSGVO) | ✔ Protokoll beim Anbieter | ✘ → Ergänzung 2: Protokoll in Mongo |
| Zwei-Klick für YouTube/Vimeo | je nach Einstellung | ✘ → Ergänzung 4 |
| Laden | Skript eines Dritten als **erstes** Element, blockiert den Seitenaufbau | im Shop, kein Fremdaufruf, Server-Rendering bleibt schnell (SEO-Prüfliste: Antwortzeit) |
| Daten | Aufrufe an CookieFirst bei jedem Seitenbesuch (Niederlande) | bleiben bei uns |
| Optik und Texte | Anbieter-Design, „erstellt von CookieFirst“-Link auf der Richtlinienseite | Shop-Design (DESIGN_SHOP), Texte frei |
| Kosten | laut Website ab 19 €/Monat je Domain; Test- und Livedomain ggf. getrennt | einmalig etwa 1,5–2 PT |
| Pflege | Anbieter scannt, wir prüfen | neue Dienste von Hand in die Liste. Selten, denn der Shop bindet nur Google, Stripe (Kasse) und YouTube/Vimeo (Videos) ein |

## Vorschläge (Best Practice)

1. **Google Fonts selbst ausliefern (Pflicht, sofort).** Roboto und Rubik als Dateien in `wwwroot/fonts`, `fonts.googleapis.com` entfernen. Das betrifft auch das Admin und gilt unabhängig vom Banner. Aufwand 0,25 PT.
2. **Einwilligungsprotokoll.** Jede Entscheidung als anonymer Datensatz in Mongo: Zufalls-ID aus dem Einwilligungs-Cookie, Zeitpunkt, Version des Banners, gewählte Kategorien. Keine IP-Adresse, Löschung nach 3 Jahren. So lässt sich die Einwilligung nach Art. 7 Abs. 1 DSGVO nachweisen. Aufwand 0,5 PT.
3. **Cookie-Richtlinie aus dem Code.** Eine Liste aller Cookies mit Zweck, Speicherdauer und Anbieter (`shop_consent`, Warenkorb, Kundenkonto, Anmeldeschutz, Stripe an der Kasse, Google). Sie wird als Tabelle auf der Datenschutzseite bzw. einer Seite „Cookie-Richtlinie“ ausgegeben. Neue Dienste kommen an einer Stelle dazu, der Banner liest dieselbe Liste. Aufwand 0,5 PT.
4. **Zwei-Klick für Videos.** YouTube- und Vimeo-Bausteine zeigen zuerst ein Vorschaubild mit Hinweis. Das iframe lädt erst nach Klick bzw. mit der Kategorie „Externe Medien“ im Banner. Aufwand 0,5 PT.
5. **Kleinigkeiten:**
   - Banner-Version hochzählen, wenn sich Kategorien oder Texte ändern; dann wird neu gefragt (Feld `v` ist schon da).
   - „Cookie-Einstellungen“ in der Fußzeile als Knopf statt `href="#"` (SEO-Prüfliste, Barrierefreiheit).
   - Fokus im Banner halten (Tastatur).
   - Laufzeit des Einwilligungs-Cookies einheitlich festlegen, heute 180 Tage.

**CookieFirst würde ich nur nehmen, wenn mindestens eins davon eintritt:**
- weitere Werbenetzwerke mit IAB TCF (Programmatic, Affiliate);
- viele wechselnde Marketing-Skripte, die das Marketing selbst einbinden will;
- die Rechtsabteilung verlangt ausdrücklich ein zertifiziertes Tool mit Anbieterhaftung.

**Zum laufenden JTL-Shop (`sicherheit.meesenburg.com`):** Die Mail bezieht sich auf die heutige Live-Domain. Der JTL-Shop 5 hat einen eigenen Consent-Manager. Für die Zeit bis zum Wechsel könnte CookieFirst dort eine Übergangslösung sein. Für den .NET-Shop brauchen wir es nicht.

## Offene Fragen
- **An den Absender der Mail:** Warum CookieFirst? Gibt es eine Vorgabe von Google, der Agentur oder der Rechtsberatung, oder ist es nur eine Empfehlung?
- **An die Rechtsberatung bzw. den Datenschutz:** Reichen Protokoll in Mongo und eine selbst gepflegte Cookie-Liste aus? (Üblich: ja.)
- **An Google Ads (Account-Betreuung):** Ist für einen Werbetreibenden ohne Ad-Ausspielung Consent Mode v2 ohne zertifizierten CMP ausreichend?

Quellen:
- [Google: Help with the EU user consent policy](https://www.google.com/about/company/user-consent-policy-help/)
- [Google: CookieFirst CMP-Profil](https://services.google.com/fh/files/misc/cookiefirst_cmp_profile.pdf)
- [cookiefirst.com](https://cookiefirst.com/)
- [Consently: CookieFirst Review 2026](https://consently.net/blog/cookiefirst-review)

## Entscheidung und Umsetzung (27.11.2026)

**Entscheidung (M. Piper):**
- **CookieFirst wird eingesetzt.** Es läuft schon auf meesenburg.com, das Marketing hat es ausgewählt, Texte und Cookie-Liste pflegen andere Abteilungen dort.
- **Die eigene Lösung bleibt umschaltbar** und wird nach den Vorschlägen 1–5 ausgebaut.
- **Das Team möchte den Google Tag Manager.**

**Umgesetzt:**
- **Schalter** in Admin → Shop-Einstellungen → „Google-Dienste und Cookie-Abfrage“: „Eigene Cookie-Abfrage“ oder „CookieFirst“, mit Skript-Adresse. Die Adresse wird geprüft: nur `https://consent.cookiefirst.com/sites/…/consent.js`; fremde Adressen lehnt die API ab (getestet).
- **CookieFirst-Modus:** Das CookieFirst-Skript ist das erste Skript im Kopf. Die Seite `/cookie-richtlinie` zeigt den CookieFirst-Platzhalter samt geforderter Quellenangabe, die Fußzeile „Cookie-Einstellungen“ öffnet `CookieFirst.openPanel()`.
- **Google Tag Manager (GTM-…):** Er lädt **erst nach Zustimmung** zu Statistik oder Marketing (VG Hannover, 19.03.2025, 10 A 5385/22), in beiden Modi über `tracking.js`. Consent Mode v2 startet mit „abgelehnt“, danach kommt die tatsächliche Auswahl.
  - Ohne GTM-Id lädt gtag mit der Analytics- bzw. Ads-Id wie bisher.
  - Mit CookieFirst gelten die Kategorien `performance` als Statistik und `advertising` als Marketing (Ereignisse `cf_consent_loaded` und `cf_consent`).
- **Vorschlag 1:** Roboto und Rubik liegen unter `wwwroot/fonts`. Es gibt keinen Aufruf an `fonts.googleapis.com` mehr (getestet).
- **Vorschlag 2:** Einwilligungsprotokoll in der Collection `consent_log` (Zufalls-Id, Version, Auswahl, Zeitpunkt, keine IP, 3 Jahre per Ablauf-Index). Getestet.
- **Vorschlag 3:** Cookie-Liste im Code (`CookieCatalog`), dazu die Seite `/cookie-richtlinie`. Die Tabelle passt sich den eingetragenen Diensten an. Die SEO-Prüfung ergab: eine H1, Canonical, BreadcrumbList.
- **Vorschlag 4:** Zwei-Klick für YouTube und Vimeo. Vor dem Klick gibt es keine Anfrage, danach `youtube-nocookie.com` mit Autoplay. Für Nutzer ohne JavaScript und für Crawler bleibt ein Link zum Video. Getestet auf `/Keso-8000-Doppelzylinder`.
- **Vorschlag 5:**
  - Banner-Version 2: Alle werden einmal neu gefragt.
  - „Cookie-Einstellungen“ ist ein Knopf.
  - Der Fokus bleibt im Banner, der erste Knopf bekommt den Fokus.
  - Der Admin (`/shop-admin`) lädt weder Banner noch Google.

**Getestet (lokal, Chrome):**
- **Eigene Abfrage mit Test-GTM:** Vor der Zustimmung gibt es keine Anfrage an Google. Nach „nur Statistik“ lädt `gtm.js`, Consent Mode steht auf `analytics_storage` granted, die Werbung bleibt denied. Der Widerruf lädt die Seite neu, danach ist kein GTM mehr geladen.
- **CookieFirst:** Das Skript lädt als erstes. Banner und Richtlinie zeigt CookieFirst auf `localhost` **nicht** an, vermutlich weil die Domain im CookieFirst-Konto nicht eingetragen ist; eine Meldung gab es nicht.

**Für die Testversion bzw. das Marketing:**
- In CookieFirst die Domain `shop-test.meesenburg-service.de`, später die Live-Domain, eintragen bzw. freigeben.
- „Google Consent Mode“ in CookieFirst einschalten.
- Die Kategorien Statistik/Marketing den Diensten zuordnen.
- Im Tag Manager für Seitenaufrufe den Trigger „Verlaufsänderung“ nutzen. Der Shop wechselt Seiten ohne Neuladen.
