# Kultur.Konvoi – Homepage-Relaunch

**Konzept für Struktur, automatisierte Inhalte (Social Feed und Events) und die Spendenstrategie**
Stand: 07.12.2026 · Quellen: kulturkonvoi.com, Presse, Instagram sowie die internen Canva-Dokumente „OnePager_KulturKonvoi_Master“ (51 Seiten) und „Übersicht Kultur.Konvoi“ (15 Seiten) · Prototyp: [`index.html`](./index.html). Die Datei lässt sich direkt im Browser öffnen.

---

## 1. Analyse der aktuellen Seite (kulturkonvoi.com)

### Technik

| Bereich | Befund |
|---|---|
| CMS | **WordPress** mit eigenem Theme `kulturkonvoi` (klassisches PHP-Theme, kein Block-Theme) |
| Plugins | GS Logo Slider (Partnerlogos), Contact Form 7 + Honeypot, Cookie Notice, Collapse-O-Matic (FAQ), WP Show Posts, Advanced Backgrounds (Parallax/Video) |
| JavaScript | **jQuery wird zweimal geladen**: 1.9.1 über den Google-CDN (Version von 2013, vor jeder Cookie-Einwilligung → DSGVO-Risiko, IP geht an Google) und 3.7.1 aus WordPress. Dazu Modernizr, ein eigener Slider und Swiper. |
| Typografie / Farben | Manrope (selbst gehostet ✓); Petrol `#1C4850`, Cyan `#00B8C6`, Hellcyan `#81EFF2`, Akzent Rot `#cb0819`, Gelb `#ffc900` |
| Mehrsprachigkeit | DE/EN über eigene Seiten (`/en/…`), hreflang ist gesetzt ✓ |
| Hero-Video | `KulturKonvoi_Trailer_Color_NoSound.mp4` mit **22,8 MB**: auf dem Handy viel zu groß |
| SEO | **Keine Meta-Description, keine Open-Graph-Tags** (geteilte Links auf LinkedIn/WhatsApp ohne Vorschau), keine strukturierten Daten (Event-Schema) |

### Inhalt und Struktur

Startseite heute: Video-Hero → „Wir machen was Schönes.“ → Newsletter → 3 Projekt-Teaser → Partnerlogos → Spendenverwendung → Werte → „Mach mit“ → Zahlen → Bankverbindung → Kontakt.

**Die größten Schwachstellen:**

1. **Vier verschiedene Spendenkonten auf einer Website.** Das ist das wichtigste Problem:
   - Startseite, Mental Health-Camp, FAQ (unten): *Kultur.Konvoi gUG*, Frankfurter Sparkasse (DE70 5005 0201 0200 8543 56)
   - VoiceOn, FAQ „steuerlich absetzbar“: *European Utopia e.V.*, GLS Bank (DE02 4306 0967 1112 6290 00)
   - Konvois: *Nicht reden. Machen! e.V.*, Rheinhessen Sparkasse (DE60 5535 0010 0200 1326 52)
   - In der Presse zusätzlich noch *Bamberg:UA e.V.* (Konvois 2024)

   → Wer spenden will, weiß nicht, an wen. Das kostet Vertrauen und Spenden.
   Auch im OnePager stehen für denselben Zweck zwei Konten: Der „Rettungswagen-Konvoi 2026“ läuft über die gUG, der „Rettungswagen-Konvoi Jänner 2027“ über *Nicht reden. Machen! e.V.*
2. **Keine Online-Spende.** Es gibt weder PayPal noch Karte oder Lastschrift, nur IBAN zum Abtippen.
3. **Der Newsletter-Block ist leer.** Es gibt eine Überschrift „Bleib verbunden.“, aber kein Formular.
4. **Keine Links zu Social Media.** Instagram und LinkedIn sind nirgends verlinkt, obwohl die FAQ dazu auffordert, den Kanälen zu folgen.
5. **Die Events-Seite ist eine händisch gepflegte HTML-Tabelle.** Der einzige „aktuelle“ Termin (Taubertal, 07.08.2026) ist vorbei. Die Seite wirkt dadurch eingeschlafen, obwohl ihr 2026 über 15 Auftritte hattet.
6. **Widersprüchliche Zahlen:** Die Startseite nennt 25 VoiceOn-Sessions 2025, die VoiceOn-Seite 32. Die interne Übersicht klärt das auf: **32 VoiceOns von Januar 2025 bis März 2026** (13 in Stadien, 10 auf Festivals, 9 auf Kongressen). Die Website muss also den Zeitraum korrekt angeben. Neu im Prototyp:
   - **Reichweite nach Kanal:** 142.400 Menschen in Stadien, 100.000 auf Festivals, 5.000 auf Kongressen. Social Media: Borussia 200.000, Bochum 100.000, SAP Garden 30.000 usw.
   - Gesamtzahl live: **350.000** (bestätigt). Die Aufschlüsselung (zusammen 247.400) wird auf der Website als „davon u. a.“ gezeigt.
7. **Kaum Bewegung:** Es gibt keine aktuellen Beiträge, keine Presse und keinen Hinweis darauf, was gerade passiert.

---

## 2. Neue Startseite: Sektionen

Jede Sektion hat eine Aufgabe. Die Reihenfolge folgt dem Weg *Emotion → Beweis → Aktualität → Handlung*.

| # | Sektion | Aufgabe | Daten |
|---|---|---|---|
| 1 | **Header** (sticky) mit rotem **„♥ Spenden“-Button** | Spenden ist immer einen Klick entfernt | statisch |
| 2 | **Hero**: Trailer-Video + „Wir machen was Schönes.“ + **Karte „Nächster Termin“ mit Countdown** | Emotion und sofort sichtbare Aktivität | Event-Feed |
| 3 | **Laufband** (Cyan): nächster Termin + Kennzahlen | Bewegung, Aktualität | Event-Feed |
| 4 | **Wirkung**: 4 animierte Zahlen + Reichweite nach Kanal (Live und Social) mit Stand-Datum | Glaubwürdigkeit, Argument für Sponsoren | CMS-Felder (eine Quelle!) |
| 5 | **Projekte**: 3 große Bildkarten, jede mit eigenem **Spenden-Link**, der den Zweck vorauswählt | Orientierung, Spenden mit Zweck | CMS |
| 6 | **Events**: kommende Termine (Filter Stadion/Festival/Konferenz/Camp, „+ Kalender“ als .ics, Tickets) + **automatischer Rückblick** | Aktualität, Besuch vor Ort | Event-Feed |
| 7 | **„Was gerade passiert.“**: Social Wall aus LinkedIn, Instagram und Presse, filterbar | Bewegung auf der Seite, soziale Bestätigung | Social-Feed |
| 8 | **VoiceOn buchen** (B2B): Formate als Tabs (Stadion ~8 Min., Festival, Konferenz/VoiceOn.plus 18–20 Min., Weihnachtsfeier), Technik in einem Satz, Referenzen | Anfragen von Vereinen, Festivals, Unternehmen | CMS |
| 8b | **Videothek „Sieh selbst.“**: echte YouTube-Videos aus dem OnePager (SC Freiburg, Mainz 05, SAP Garden, Security-Konferenz …), laden erst beim Klick | Emotion, Beweis | CMS (Video-IDs) |
| 9 | **Spenden**: Formular mit Beträgen, einmalig/monatlich, Zweck, PayPal/Karte/GiroCode, Spendenbarometer | Umsatz | Spendentool |
| 9b | **Presse „Darüber wird gesprochen.“**: 8 Berichte als Karten (Medium, Titel, Link) | Glaubwürdigkeit | CMS (Artikel-URL eintragen) |
| 10 | **Partner**: Logo-Laufband | Vertrauen | CMS |
| 10b | **„Unser Warum“**: „God gave Rock'n'Roll to us – we give it back“, Kernteam (3 Personen, ehrenamtlich und selbstfinanziert), Künstler*innen-Netzwerk, Herkunft 2024 | Persönlichkeit, Vertrauen | CMS |
| 11 | **Mitmachen / Partner werden / Newsletter** (mit Interessen-Auswahl) | Community aufbauen | Newsletter-Tool → CRM |
| 12 | **Footer** mit Social-Icons und Transparenz-Link | | statisch |

Auf dem Handy erscheint zusätzlich ein **Spenden-Button am unteren Rand**, sobald der Hero verlassen ist (über der Spendensektion wird er ausgeblendet).

---

## 3. Automatische Inhalte

### 3.1 Prinzip: eigene JSON-Endpunkte statt fremder Einbettungen

Die Seite holt sich Inhalte aus **zwei eigenen Endpunkten**, die serverseitig gecacht werden:

```
/wp-json/kk/v1/events   → Termine (aus WordPress)
/wp-json/kk/v1/feed     → Social- und Presse-Beiträge (aus Aggregator/Automation)
```

So bindet man Inhalte von LinkedIn und Instagram ein, ohne deren iframes oder Skripte zu laden:
- **DSGVO:** Beim Seitenaufruf werden keine Cookies von Dritten gesetzt und kein Tracking ausgelöst. Es ist kein Consent-Banner für den Feed nötig.
- **Geschwindigkeit:** Statt 5 iframes wird eine einzige kleine JSON-Datei geladen.
- **Design:** Alle Karten sehen nach Kultur.Konvoi aus und nicht nach LinkedIn-Widget.
- **Ausfallsicher:** Fällt eine API aus, zeigt die Seite die zuletzt gecachten Beiträge.

Der Prototyp nutzt genau dieses Datenformat (die Daten sind in `index.html` eingebettet).

### 3.2 LinkedIn

Die Unternehmensseite gibt es: **[linkedin.com/company/kultur-konvoi](https://www.linkedin.com/company/kultur-konvoi)**. Sie ist im Prototyp verlinkt („LinkedIn folgen“, Footer, LinkedIn-Karten der Social Wall). Viele Beiträge laufen aber über Profile von Personen (Rüdiger Linhof, Team, Partner), und **LinkedIn gibt Beiträge von Personenprofilen technisch nicht automatisch für Websites frei**.

Empfehlung:

1. **Die Unternehmensseite ist die Quelle für die Website.** Team-Beiträge dort reposten oder direkt dort veröffentlichen. Nur Beiträge der Unternehmensseite lassen sich automatisch abrufen.
2. **Abrufen über einen Social-Aggregator**, der LinkedIn-Unternehmensseiten und Instagram unterstützt und einen JSON- oder API-Export bietet, z. B. **Walls.io** (Österreich, DSGVO-orientiert), **Curator.io** oder **Juicer**. Der Aggregator wird regelmäßig abgefragt, das Ergebnis landet in `/kk/v1/feed`.
   - Alternative ohne Abo: **n8n / Make**-Workflow mit der LinkedIn Community Management API. Das braucht eine LinkedIn-App mit Freigabe, ist also aufwendiger.
3. **Persönliche Posts kuratieren:** Ein Feld „Beitrags-URL“ im WordPress-Backend bzw. im KK-CRM. Wer im Team einen guten Post sieht (Rüdiger, Partner, Presse), trägt nur die URL ein. Vorschaubild und Text werden automatisch aus den Open-Graph-Daten gezogen. Das gilt auch für **Presseartikel** (FCN, SC Freiburg, The European usw.).

### 3.3 Instagram (@kultur.konvoi)

- Das Konto muss ein **Business- oder Creator-Konto** sein, das mit einer Facebook-Seite verknüpft ist. Dann liefert die **Instagram Graph API** Bilder, Reels-Cover und Captions.
- Über den Aggregator (siehe oben) oder direkt per Cronjob. **Bilder lokal zwischenspeichern**, weil die Bild-URLs von Instagram ablaufen.
- **Moderation:** Neue Beiträge erscheinen automatisch. Ein Schalter „ausblenden“ pro Beitrag im Backend genügt.

### 3.4 Events: eine Quelle für alles

**WordPress Custom Post Type „Event“** (z. B. mit ACF-Feldern) ersetzt die HTML-Tabelle:

| Feld | Beispiel |
|---|---|
| Titel | VoiceOn SC Freiburg |
| Datum von / bis | 04.04.2026 |
| Format (Taxonomie) | Stadion / Festival / Konferenz / Camp / Konvoi |
| Ort | Europa-Park Stadion, Freiburg |
| Schalte nach | Lviv |
| Partner (Relation) | SC Freiburg |
| Ticket-/Stream-Link | … |
| Bild | … |
| öffentlich? | ja / intern |

Was die neue Lösung automatisch erledigt:
- **Kommend und Rückblick werden nach Datum sortiert.** Ein Termin muss nie wieder von Hand verschoben werden.
- Der **„Nächster Termin“-Countdown** im Hero und das Laufband werden automatisch befüllt.
- Pro Termin ein **„+ Kalender“-Button** (.ics). Optional ein abonnierbarer Kalender-Feed (`/events.ics`) für Presse und Partner.
- Strukturierte Daten nach **schema.org/Event** (JSON-LD) machen die Termine bei Google auffindbar.
- Nach dem Termin entsteht automatisch eine **Rückblick-Karte**: Social-Posts mit dem Event-Hashtag werden dem Event zugeordnet.
- Wenn das Team lieber in **Google Kalender** plant: ein eigener Kalender „KK öffentlich“, den WordPress stündlich einliest. Dann pflegt niemand doppelt.
- Ticket-Events (z. B. Connect-Sommerfest) bleiben auf **Eventbrite**. Der Link wird im Event hinterlegt.

---

## 4. Spendenstrategie

### 4.1 Grundsatz: ein Konto, ein Formular, viele Zwecke

**Problem:** Vier Empfänger mit vier IBANs verwirren Spender und Spenderinnen, erschweren die Buchhaltung und machen Spenden-Tracking unmöglich.

**Lösung:**
1. **Entschieden: Alle Spenden gehen an den Kultur.Konvoi e.V.** Das Konto steht noch nicht fest. Im Prototyp ist die IBAN deshalb ein Platzhalter, und der GiroCode wird erzeugt, sobald IBAN und BIC eingetragen sind (eine Stelle im Code: `BANK`). Mit der Steuerberatung prüfen, ob die Satzungszwecke des e.V. alle Projekte abdecken (z. B. Kunst und Kultur, Völkerverständigung, Jugendhilfe, Hilfe für Kriegsopfer).
2. **Projekte werden über den Spendenzweck unterschieden, nicht über das Konto:** „Konvoi Rettungswagen“, „Mental Health-Camp“, „VoiceOn“, „wo am nötigsten“.
3. Die Partnervereine (*European Utopia e.V.*, *Nicht reden. Machen! e.V.*) bleiben **vorerst außen vor**. Auf der neuen Website erscheint nur noch das Konto des Kultur.Konvoi e.V.; die alten IBANs werden entfernt, sobald das neue Konto steht.

### 4.2 Zahlungswege

| Weg | Warum | Umsetzung |
|---|---|---|
| **PayPal** | Bekannt, schnell, viele haben ein Konto. Bei Events und auf dem Handy die meistgenutzte Option. | **PayPal-Spendenbutton** (Hosted Donate Button) mit Betrag und Zweck als Parameter. Als gemeinnützige Organisation bei PayPal **verifizieren lassen**: dafür gibt es ermäßigte Transaktionsgebühren (aktuelle Konditionen bei PayPal prüfen). |
| **Karte / Apple Pay / Google Pay / SEPA-Lastschrift** | Für alle ohne PayPal. Lastschrift ist die Basis für **Dauerspenden**. | Über ein Spendentool für Non-Profits, z. B. **Twingle** oder **FundraisingBox** (deutsche Anbieter mit PayPal, Lastschrift, Karte, automatischen Zuwendungsbestätigungen und Dauerspenden), alternativ **Stripe** direkt. |
| **Überweisung mit GiroCode** | Für Größere und Ältere. Der **QR-Code füllt IBAN, Betrag und Zweck in der Banking-App automatisch aus**, ohne Tippfehler. | EPC-QR-Standard, im Prototyp schon umgesetzt (wird aus Betrag und Zweck erzeugt). |
| **betterplace.org** (optional) | Reichweite, Vertrauen, Aktionen für Spenden-Challenges. | Als **zusätzlicher** Kanal für Kampagnen, nicht als Hauptformular. |

**Empfehlung:**
- **Phase 1 (sofort, ~1 Tag, sobald das e.V.-Konto steht):** ein Konto, PayPal-Button, GiroCode, eine Spendenseite `/spenden`, alle alten IBANs entfernen.
- **Phase 2 (4–6 Wochen):** Spendentool (Twingle oder FundraisingBox) als eingebettetes Formular für alle Zahlungswege, **Dauerspende „Konvoi-Crew“** und automatische Zuwendungsbestätigungen.

### 4.3 VoiceOn-Events in Spenden umwandeln

Bei VoiceOn sitzen **350.000 Menschen live** im Publikum. Das ist euer stärkster Hebel:

- **QR-Code auf der Stadionleinwand** während der Live-Schalte, mit Link auf `kulturkonvoi.com/spenden?quelle=scf-2026-04&zweck=voiceon`. Die Spendenseite erkennt den Parameter und zeigt einen Gruß zum Event („Danke, Freiburg!“).
- **Live-Spendenbarometer pro Event** auf der Leinwand und auf der Website.
- **Kurze URL** für Moderation und Stadionsprecher: `kulturkonvoi.com/freiburg`
- Über die Event-Parameter in der Spenden-URL lässt sich auswerten, **welches Event wie viel gebracht hat**. Das sind starke Argumente für Partner und Sponsoren.

### 4.4 VoiceOn-Buchungen als zweite Einnahmequelle

Der OnePager zeigt bereits ein starkes Modell: **Jede Buchung wird in Wirkung übersetzt.** Beispiel VoiceOn Christmas:
4.500 € = 4 Camp-Patenschaften · 8.500 € = ein halber Rettungswagen · 15.000 € = ein halbes SurfCamp.

Auf der Website:
- Die Formate stehen mit dieser „Buchung = Wirkung“-Logik im Bereich **VoiceOn buchen** (im Prototyp beim Tab „Weihnachtsfeier“ umgesetzt).
- Eigene Unterseite **„Für Unternehmen“** mit Paketen: VoiceOn-Buchung, Rettungswagen-Patenschaft (17.000 €), Camp-Patenschaften (1.125 € je Jugendlichem). Mit Anfrageformular, das direkt ins KK-CRM schreibt.
- Den Kunden-Vorschlägen im OnePager (Konferenzen, Städte, Vereine) liegen dieselben Bausteine zugrunde. Auf die Website gehören nur die **allgemeinen Formate und veröffentlichte Referenzen**, keine Kundennamen aus Angeboten oder Kontaktlisten.

### 4.5 Spenden-Erlebnis (Conversion)

- **Vorauswahl 50 €** (Ankereffekt), dazu 25 / 100 / 250 € und ein freier Betrag.
- **Wirkungs-Hinweise am Betrag**, berechnet aus echten Zahlen aus dem OnePager:
  - Rettungswagen: **~17.000 €** (15.000–20.000 €). Der erste Wagen war 14 Monate bei Bachmut im Einsatz und hat **über 1.400 Menschen** gerettet, im Schnitt **4 pro Tag**. Ein Hinweis lautet etwa „250 € sind 1,5 % eines Rettungswagens“.
  - **Über 1.000 Bewerbungen auf rund 70 Plätze** in drei Camps (Juni 2025, September 2025, Mai 2026; Frankreich und Portugal). Die Lücke zwischen Bedarf und Plätzen ist ein starker Spendenaufruf: „Jede Patenschaft holt eine*n mehr ans Meer.“
  - Camp-Patenschaft: **~1.125 €** pro Jugendlichem (4.500 € = 4 Patenschaften), ein ganzes SurfCamp kostet ~30.000 €. Programm: 6 Wochen Online-Vorbereitung mit der Klitschko Foundation (Flourish-Projekt) und 2 Wochen SurfCamp.
  - Überschüsse gehen laut OnePager in **Stromgeneratoren für den Winter**. Das ist ein guter Text für „wo am dringendsten gebraucht“.
- **Monatlich als Option direkt oben**, nicht versteckt. Dauerspenden sind planbar und viel mehr wert.
- **Projektkarten führen direkt zum Formular**, der Zweck ist schon gewählt.
- **Spendenbarometer** für ein konkretes Ziel, nämlich den **Konvoi im Januar 2027** bzw. „Rettungswagen Nr. 19 – 17.000 €“: Konkrete Ziele werden deutlich besser angenommen als allgemeine Bitten. Hinweis „Mitfahren möglich“ auf der Konvoi-Seite.
- **Vertrauen:** **Kernteam ehrenamtlich und selbstfinanziert** (aus der internen Übersicht). Das ist eines der stärksten Spendenargumente überhaupt, sofern es öffentlich genannt werden darf. Dazu gemeinnützig, Spendenbescheinigung, jährlicher Wirkungsbericht und eine Seite **„Transparenz“** (Mittelverwendung, Freistellungsbescheid, Ansprechpartner). Eine Initiative wie die *Initiative Transparente Zivilgesellschaft* bietet sich dafür an.
- **Bis 300 €** genügt für das Finanzamt der Kontoauszug oder PayPal-Beleg (vereinfachter Zuwendungsnachweis). Darüber wird die Zuwendungsbestätigung automatisch verschickt.

### 4.6 Nach der Spende: Bindung über das KK-CRM

Hier schließt sich der Kreis zum **KK-CRM-Prototyp** in diesem Repository:

1. Danke-Seite mit einem persönlichen Video von Rüdiger (30 Sek.) und der Frage „Erzähl's weiter“ (Teilen-Buttons).
2. Spende per Webhook (Spendentool/PayPal) → **Kontakt im CRM** mit Rolle „Spender*in“, Zweck, Quelle (z. B. Event).
3. Automatische Strecke: Danke-Mail → nach 4 Wochen ein Update zum Projekt („Rettungswagen Nr. 19 ist unterwegs“) → Einladung zum nächsten VoiceOn in der Nähe.
4. Ab einem Schwellenwert (z. B. > 500 € oder Unternehmensspende) bekommt das Team eine **Benachrichtigung im CRM** für den persönlichen Kontakt (passt zur Benachrichtigungsfunktion des CRM-Prototyps).

### 4.7 Datenschutz

- Das PayPal- bzw. Spendentool-Widget wird **erst beim Klick** geladen. So bleibt der Seitenaufruf ohne Cookies von Dritten.
- jQuery vom Google-CDN entfernen, Fonts weiterhin selbst hosten.
- YouTube-Videos per Zwei-Klick-Lösung über youtube-nocookie.com einbinden, Vorschaubilder lokal speichern.
- In der Datenschutzerklärung die Zahlungsanbieter, den Newsletter-Anbieter und den Social-Aggregator nennen.

---

## 5. Technische Umsetzung

**Empfehlung: WordPress behalten, Theme neu bauen.** Das Team kennt das Backend, Inhalte und URLs bleiben erhalten (gut für SEO).

- Neues schlankes Theme auf Basis des Prototyps (Vanilla-JS, kein jQuery). Ziel: Lighthouse Performance > 90.
- **Plugins reduzieren:** Logo-Slider, Collapse-O-Matic und Advanced Backgrounds entfallen (ist jetzt im Theme). Contact Form 7 bleibt oder wird durch das CRM-Formular ersetzt.
- Hero-Video auf **~3–4 MB** komprimieren (H.264/WebM, 720p, 15 Sek. Loop) und ein Standbild für schwache Verbindungen hinterlegen.
- Meta-Description, Open-Graph-Bilder pro Seite (für schöne LinkedIn-Vorschauen!) und JSON-LD für Organisation und Events ergänzen.
- **Eine Quelle für Kennzahlen** (Options-Seite im Backend), damit nicht wieder 25 vs. 32 Sessions auf verschiedenen Seiten stehen.

### Fahrplan

| Phase | Dauer | Inhalt |
|---|---|---|
| 0 – Sofortmaßnahmen | 1–2 Tage | Konten vereinheitlichen, PayPal-Button, Social-Links, Newsletter-Formular reparieren, OG-Tags, jQuery-CDN entfernen |
| 1 – Fundament | 2–3 Wochen | Neues Theme, Event-Post-Type, Spendenseite mit GiroCode |
| 2 – Bewegung | 2 Wochen | LinkedIn-Unternehmensseite, Aggregator, Feed-Endpunkt, Social Wall |
| 3 – Fundraising | 4–6 Wochen | Spendentool mit Dauerspende, Event-QR-Kampagnen, CRM-Anbindung, Transparenzseite |

### Entscheidungen (Stand 07.12.2026)

| # | Frage | Stand |
|---|---|---|
| 1 | Spendenempfänger | ✅ **Kultur.Konvoi e.V.** allein · ⏳ Konto noch offen (im Prototyp Platzhalter) |
| 2 | Partnervereine (European Utopia, Nicht reden. Machen!) | ✅ vorerst außen vor |
| 3 | Spendentool (Twingle, FundraisingBox oder Stripe) | ⏳ offen |
| 4 | LinkedIn | ✅ Unternehmensseite vorhanden: linkedin.com/company/kultur-konvoi, im Prototyp verlinkt |
| 5 | Zahlen aus dem OnePager (17.000 € / 1.125 €), Konvoi-Datum Januar 2027 | ✅ bleiben als **Platzhalter** drin (gelb markiert) |
| 6 | Künstler*innen-Namen und Konzept-PDFs öffentlich | ✅ ja und ja |
| 7 | Pressestimmen | ✅ aus der Canva-„Übersicht Kultur.Konvoi“ (Seite 12) übernommen: 8 Berichte (ARD/BR, egoFM, Börse am Sonntag, kicker, Bochum Journal, Media Sportservice, esb-online, Sportschau/SWR) als eigene Sektion „Darüber wird gesprochen.“ |
| 8 | Impressum und Footer | ✅ wechseln zum **Kultur.Konvoi e.V.** (Impressum, Datenschutzerklärung und Footer anpassen; Adresse prüfen) |
| 9 | Reichweite live | ✅ **350.000**, Aufschlüsselung als „davon u. a.“ |

**Noch zu klären:**
- Kontoverbindung des e.V.
- Spendentool
- Vereinsadresse des e.V. für Footer und Impressum (im Prototyp vorerst Kaiserstraße 69, Frankfurt, markiert)

---

## 6. Hinweise zum Prototyp

- Bilder, Logo, Video und Partnerlogos werden **direkt von kulturkonvoi.com** geladen.
- Echte Daten: Kennzahlen, Projekttexte, alle Termine 2026 im Rückblick, Konvoi Januar 2027, VoiceOn-Formate, Technik, Referenzen, Videos, Kosten pro Rettungswagen und Camp-Patenschaft (aus dem OnePager), Ansprechpartnerinnen, Partner.
- **Gelb markiert = Platzhalter:** Konvoi-Datum Januar 2027, weitere Termine 2027, Kosten pro Rettungswagen und Camp-Patenschaft samt Wirkungshinweisen, Spendenbarometer, PayPal-Button-ID, IBAN des e.V. Die Social-Karten verlinken auf echte Instagram-Posts und Presseartikel, ihre Texte sind aber formuliert und werden im Livebetrieb vom Feed ersetzt.
- Der GiroCode-QR wird im Browser aus Betrag und Zweck erzeugt (lädt eine kleine QR-Bibliothek von jsDelivr).

### Quellen der Recherche
- kulturkonvoi.com (Startseite, Projekte, Events, FAQ, Sponsoring, Über uns). Analysiert am 07.12.2026.
- [Instagram @kultur.konvoi](https://www.instagram.com/kultur.konvoi/)
- [1. FC Nürnberg – VoiceOn Live-Schalte nach Charkiw](https://www.fcn.de/news/artikel/mit-kulturkonvoi-und-voiceon-live-schalte-im-stadionprogramm-nach-charkiw)
- [SC Freiburg – Zeichen der Solidarität für Lviv](https://www.scfreiburg.com/aktuell/nachrichten/verein/2025/26/zeichen-der-solidaritaet-fuer-freiburgs-partnerstadt-lviv/)
- [BundesligaWIRKT – VoiceOn for Ukraine geht in die zweite Runde](https://bundesliga-wirkt.de/voiceon-for-ukraine-geht-in-die-zweite-runde)
- [The European – Kultur.Konvoi: mehr als ein Hilfsprojekt](https://www.theeuropean.de/politik/ukraine-kulturkonvoi-mehr-ein-als-hilfsprojekt)
- [Bamberg:UA – Kultur.Konvoi (2024)](https://bamberg-ua.de/2024/10/07/kultur-konvoi-2-2/)
- Canva-OnePager „OnePager_KulturKonvoi_Master“ (intern, 51 Seiten)
- Canva „Übersicht Kultur.Konvoi“ (intern, 15 Seiten, Stand März 2026)
- [Eventbrite – Kultur.Konvoi Connect Sommerfest](https://www.eventbrite.de/e/kulturkonvoi-connect-sommerfest-bei-pripares-tickets-1991977692902)
