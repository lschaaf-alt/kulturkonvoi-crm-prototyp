# Kultur.Konvoi – Homepage-Relaunch

**Konzept für Struktur, automatisierte Inhalte (Social Feed und Events) und die Spendenstrategie**
Stand: 07.12.2026 · Prototyp: [`index.html`](./index.html). Die Datei lässt sich direkt im Browser öffnen.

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
2. **Keine Online-Spende.** Es gibt weder PayPal noch Karte oder Lastschrift, nur IBAN zum Abtippen.
3. **Der Newsletter-Block ist leer.** Es gibt eine Überschrift „Bleib verbunden.“, aber kein Formular.
4. **Keine Links zu Social Media.** Instagram und LinkedIn sind nirgends verlinkt, obwohl die FAQ dazu auffordert, den Kanälen zu folgen.
5. **Die Events-Seite ist eine händisch gepflegte HTML-Tabelle.** Der einzige „aktuelle“ Termin (Taubertal, 07.08.2026) ist vorbei. Die Seite wirkt dadurch eingeschlafen, obwohl ihr 2026 über 15 Auftritte hattet.
6. **Widersprüchliche Zahlen:** Die Startseite nennt 25 VoiceOn-Sessions 2025, die VoiceOn-Seite 32.
7. **Kaum Bewegung:** Es gibt keine aktuellen Beiträge, keine Presse und keinen Hinweis darauf, was gerade passiert.

---

## 2. Neue Startseite: Sektionen

Jede Sektion hat eine Aufgabe. Die Reihenfolge folgt dem Weg *Emotion → Beweis → Aktualität → Handlung*.

| # | Sektion | Aufgabe | Daten |
|---|---|---|---|
| 1 | **Header** (sticky) mit rotem **„♥ Spenden“-Button** | Spenden ist immer einen Klick entfernt | statisch |
| 2 | **Hero**: Trailer-Video + „Wir machen was Schönes.“ + **Karte „Nächster Termin“ mit Countdown** | Emotion und sofort sichtbare Aktivität | Event-Feed |
| 3 | **Laufband** (Cyan): nächster Termin + Kennzahlen | Bewegung, Aktualität | Event-Feed |
| 4 | **Wirkung**: 4 animierte Zahlen | Glaubwürdigkeit | CMS-Felder (eine Quelle!) |
| 5 | **Projekte**: 3 große Bildkarten, jede mit eigenem **Spenden-Link**, der den Zweck vorauswählt | Orientierung, Spenden mit Zweck | CMS |
| 6 | **Events**: kommende Termine (Filter Stadion/Festival/Konferenz/Camp, „+ Kalender“ als .ics, Tickets) + **automatischer Rückblick** | Aktualität, Besuch vor Ort | Event-Feed |
| 7 | **„Was gerade passiert.“**: Social Wall aus LinkedIn, Instagram und Presse, filterbar | Bewegung auf der Seite, soziale Bestätigung | Social-Feed |
| 8 | **VoiceOn buchen** (B2B): Zitat, Reichweitenzahlen, Ansprechpartnerinnen | Anfragen von Vereinen, Festivals, Unternehmen | CMS |
| 9 | **Spenden**: Formular mit Beträgen, einmalig/monatlich, Zweck, PayPal/Karte/GiroCode, Spendenbarometer | Umsatz | Spendentool |
| 10 | **Partner**: Logo-Laufband | Vertrauen | CMS |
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

Die Recherche hat ergeben: **Es gibt keine offizielle LinkedIn-Unternehmensseite von Kultur.Konvoi.** Die Beiträge laufen über Profile von Personen (Rüdiger Linhof, Team, Partner). Das ist wichtig, weil **LinkedIn Beiträge von Personenprofilen technisch nicht automatisch für Websites freigibt**.

Empfehlung in zwei Stufen:

1. **Sofort: Unternehmensseite „Kultur.Konvoi“ auf LinkedIn anlegen.** Team-Beiträge dort reposten oder direkt dort veröffentlichen. Unternehmensseiten lassen sich automatisch abrufen.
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
1. **Einen Spendenempfänger festlegen**, sinnvollerweise die **Kultur.Konvoi gUG**, sofern ihr Freistellungsbescheid alle Projektzwecke abdeckt (z. B. Kunst und Kultur, Völkerverständigung, Jugendhilfe, Hilfe für Kriegsopfer bzw. Katastrophenhilfe). → **Mit Steuerberatung abklären.**
2. **Projekte werden über den Spendenzweck unterschieden, nicht über das Konto:** „Konvoi Rettungswagen“, „Mental Health-Camp“, „VoiceOn“, „wo am nötigsten“.
3. Wenn ein Partnerverein ein Projekt operativ trägt (z. B. *Nicht reden. Machen! e.V.* für Fahrzeuge): **intern weiterleiten** (Mittelweitergabe an steuerbegünstigte Körperschaften nach § 58 Nr. 1 AO), aber **nicht als zweite IBAN öffentlich zeigen**. Bestehende Konten laufen aus und verschwinden von der Website.

### 4.2 Zahlungswege

| Weg | Warum | Umsetzung |
|---|---|---|
| **PayPal** | Bekannt, schnell, viele haben ein Konto. Bei Events und auf dem Handy die meistgenutzte Option. | **PayPal-Spendenbutton** (Hosted Donate Button) mit Betrag und Zweck als Parameter. Als gemeinnützige Organisation bei PayPal **verifizieren lassen**: dafür gibt es ermäßigte Transaktionsgebühren (aktuelle Konditionen bei PayPal prüfen). |
| **Karte / Apple Pay / Google Pay / SEPA-Lastschrift** | Für alle ohne PayPal. Lastschrift ist die Basis für **Dauerspenden**. | Über ein Spendentool für Non-Profits, z. B. **Twingle** oder **FundraisingBox** (deutsche Anbieter mit PayPal, Lastschrift, Karte, automatischen Zuwendungsbestätigungen und Dauerspenden), alternativ **Stripe** direkt. |
| **Überweisung mit GiroCode** | Für Größere und Ältere. Der **QR-Code füllt IBAN, Betrag und Zweck in der Banking-App automatisch aus**, ohne Tippfehler. | EPC-QR-Standard, im Prototyp schon umgesetzt (wird aus Betrag und Zweck erzeugt). |
| **betterplace.org** (optional) | Reichweite, Vertrauen, Aktionen für Spenden-Challenges. | Als **zusätzlicher** Kanal für Kampagnen, nicht als Hauptformular. |

**Empfehlung:**
- **Phase 1 (sofort, ~1 Tag):** ein Konto, PayPal-Button, GiroCode, eine Spendenseite `/spenden`, alle alten IBANs entfernen.
- **Phase 2 (4–6 Wochen):** Spendentool (Twingle oder FundraisingBox) als eingebettetes Formular für alle Zahlungswege, **Dauerspende „Konvoi-Crew“** und automatische Zuwendungsbestätigungen.

### 4.3 VoiceOn-Events in Spenden umwandeln

Bei VoiceOn sitzen **350.000 Menschen live** im Publikum. Das ist euer stärkster Hebel:

- **QR-Code auf der Stadionleinwand** während der Live-Schalte, mit Link auf `kulturkonvoi.com/spenden?quelle=scf-2026-04&zweck=voiceon`. Die Spendenseite erkennt den Parameter und zeigt einen Gruß zum Event („Danke, Freiburg!“).
- **Live-Spendenbarometer pro Event** auf der Leinwand und auf der Website.
- **Kurze URL** für Moderation und Stadionsprecher: `kulturkonvoi.com/freiburg`
- Über die Event-Parameter in der Spenden-URL lässt sich auswerten, **welches Event wie viel gebracht hat**. Das sind starke Argumente für Partner und Sponsoren.

### 4.4 Spenden-Erlebnis (Conversion)

- **Vorauswahl 50 €** (Ankereffekt), dazu 25 / 100 / 250 € und ein freier Betrag.
- **Wirkungs-Hinweise am Betrag:** „100 € = …“. **Nur mit echten Kalkulationen befüllen.** Im Prototyp sind die Texte als *Beispiel* markiert.
- **Monatlich als Option direkt oben**, nicht versteckt. Dauerspenden sind planbar und viel mehr wert.
- **Projektkarten führen direkt zum Formular**, der Zweck ist schon gewählt.
- **Spendenbarometer** für ein konkretes Ziel („Rettungswagen Nr. 19“): Konkrete Ziele werden deutlich besser angenommen als allgemeine Bitten.
- **Vertrauen:** gemeinnützig, Spendenbescheinigung, jährlicher Wirkungsbericht und eine Seite **„Transparenz“** (Mittelverwendung, Freistellungsbescheid, Ansprechpartner). Eine Initiative wie die *Initiative Transparente Zivilgesellschaft* bietet sich dafür an.
- **Bis 300 €** genügt für das Finanzamt der Kontoauszug oder PayPal-Beleg (vereinfachter Zuwendungsnachweis). Darüber wird die Zuwendungsbestätigung automatisch verschickt.

### 4.5 Nach der Spende: Bindung über das KK-CRM

Hier schließt sich der Kreis zum **KK-CRM-Prototyp** in diesem Repository:

1. Danke-Seite mit einem persönlichen Video von Rüdiger (30 Sek.) und der Frage „Erzähl's weiter“ (Teilen-Buttons).
2. Spende per Webhook (Spendentool/PayPal) → **Kontakt im CRM** mit Rolle „Spender*in“, Zweck, Quelle (z. B. Event).
3. Automatische Strecke: Danke-Mail → nach 4 Wochen ein Update zum Projekt („Rettungswagen Nr. 19 ist unterwegs“) → Einladung zum nächsten VoiceOn in der Nähe.
4. Ab einem Schwellenwert (z. B. > 500 € oder Unternehmensspende) bekommt das Team eine **Benachrichtigung im CRM** für den persönlichen Kontakt (passt zur Benachrichtigungsfunktion des CRM-Prototyps).

### 4.6 Datenschutz

- Das PayPal- bzw. Spendentool-Widget wird **erst beim Klick** geladen. So bleibt der Seitenaufruf ohne Cookies von Dritten.
- jQuery vom Google-CDN entfernen, Fonts weiterhin selbst hosten.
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

### Offene Entscheidungen

1. Welcher Rechtsträger empfängt künftig alle Spenden (gUG oder e.V.)? Deckt der Freistellungsbescheid alle Zwecke ab?
2. Wie soll mit *European Utopia e.V.* und *Nicht reden. Machen! e.V.* umgegangen werden (Mittelweitergabe oder Kooperationsvertrag)?
3. Welches Spendentool soll es werden (Twingle, FundraisingBox oder Stripe)?
4. Wer legt die LinkedIn-Unternehmensseite an und betreut sie?
5. Echte Wirkungsbeträge: Was kostet ein Camp-Platz, was ein Rettungswagen inklusive Überführung?

---

## 6. Hinweise zum Prototyp

- Bilder, Logo, Video und Partnerlogos werden **direkt von kulturkonvoi.com** geladen.
- Echte Daten: Kennzahlen, Projekttexte, alle Termine 2026 im Rückblick, Ansprechpartnerinnen, Partner.
- **Gelb markiert = Platzhalter:** kommende Termine (für 2027 gibt es noch keine öffentlichen Termine), Social-Karten (Texte als Beispiel, Links führen zum echten Instagram-Profil bzw. zu den echten Presseartikeln), Spendenbarometer, Wirkungsbeträge, PayPal-Button-ID.
- Der GiroCode-QR wird im Browser aus Betrag und Zweck erzeugt (lädt eine kleine QR-Bibliothek von jsDelivr).

### Quellen der Recherche
- kulturkonvoi.com (Startseite, Projekte, Events, FAQ, Sponsoring, Über uns). Analysiert am 07.12.2026.
- [Instagram @kultur.konvoi](https://www.instagram.com/kultur.konvoi/)
- [1. FC Nürnberg – VoiceOn Live-Schalte nach Charkiw](https://www.fcn.de/news/artikel/mit-kulturkonvoi-und-voiceon-live-schalte-im-stadionprogramm-nach-charkiw)
- [SC Freiburg – Zeichen der Solidarität für Lviv](https://www.scfreiburg.com/aktuell/nachrichten/verein/2025/26/zeichen-der-solidaritaet-fuer-freiburgs-partnerstadt-lviv/)
- [BundesligaWIRKT – VoiceOn for Ukraine geht in die zweite Runde](https://bundesliga-wirkt.de/voiceon-for-ukraine-geht-in-die-zweite-runde)
- [The European – Kultur.Konvoi: mehr als ein Hilfsprojekt](https://www.theeuropean.de/politik/ukraine-kulturkonvoi-mehr-ein-als-hilfsprojekt)
- [Bamberg:UA – Kultur.Konvoi (2024)](https://bamberg-ua.de/2024/10/07/kultur-konvoi-2-2/)
- [Eventbrite – Kultur.Konvoi Connect Sommerfest](https://www.eventbrite.de/e/kulturkonvoi-connect-sommerfest-bei-pripares-tickets-1991977692902)
