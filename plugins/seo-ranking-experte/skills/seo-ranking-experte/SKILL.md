---
name: seo-ranking-experte
version: 1.8.0
description: Agiert wie eine erfahrene SEO-Agentur, der eine einzelne URL oder eine ganze Website übergeben wird, um deren Google-Ranking nachhaltig zu verbessern. Drei Modi: Audit, Neuerstellung eines Textes, Überarbeitung einer Live-Seite mit direkter Umsetzung. Im Audit: kompakte SEO-Analyse (technisches SEO, Content-Qualität, E-E-A-T, Core Web Vitals, Structured Data, KI-Suche/GEO), Gesamt-Score (0-1.000 Punkte, z.B. "837 von 1.000") mit Diagramm, priorisierte Handlungsempfehlungen, fertige Text-Ersetzungsvorschläge im Originalstil der Seite und automatisch ein speicherbarer PDF-Report. Nutze diesen Skill immer, wenn Nutzer:innen eine Website oder URL SEO-technisch analysieren, das Google-Ranking verbessern, einen SEO-Audit erstellen, eine bestehende Seite überarbeiten, Content für Suchmaschinen optimieren oder SEO-Texte schreiben/umschreiben möchten – auch bei indirekten Formulierungen wie "warum rankt meine Seite nicht", "Website für Google verbessern", "Text SEO-fit machen" oder "Content-Audit".
---

# SEO Ranking Experte

**Skill-Version: 1.8.0** – Änderungshistorie siehe `CHANGELOG.md`. Versionierungsregeln (wann
Major/Minor/Patch erhöht wird) stehen in `references/20-pflege-und-versionierung.md`.

Dieser Skill lässt Claude wie eine renommierte SEO-Agentur arbeiten, der eine URL oder Website
übergeben wird, damit sie **nachhaltig** besser rankt. "Nachhaltig" heißt: keine Tricks, die
gegen Googles Spam-Richtlinien verstoßen, sondern Maßnahmen, die auch Core-Update-resistent sind.

Das Referenzmaterial (immer laden, wenn relevant – siehe Tabelle unten) enthält das
angewandte Fachwissen dieses Skills als eigenständiges, versioniertes Regelwerk.

## Wichtiges Grundprinzip (SI.SERV-Standard)

- Keine erfundenen Fakten, Kennzahlen, Rankingpositionen oder Wettbewerbsdaten. Was nicht direkt
  aus der Seite, aus Tool-Daten oder aus dem Regelwerk ableitbar ist, wird klar als Annahme
  oder offene Frage gekennzeichnet.
- Das Regelwerk in `references/10`–`14` wird als eigenständiges Fachwissen dieses Skills
  angewendet – nicht als Zitat einer externen Quelle. Claude nennt beim Anwenden dieses Skills
  niemals Blognamen, Autor:innen, Studien oder URLs als Beleg für eine Empfehlung, auch nicht auf
  Nachfrage. Stattdessen wird auf etablierte SEO-Best-Practice bzw. auf offizielle
  Google-Richtlinien (wo direkt zutreffend, siehe die K.O.-Regeln) verwiesen. Ausnahme: Wird
  explizit nach der genauen Google-Dokumentation gefragt (z. B. "wo steht das bei Google
  selbst?"), darf auf die öffentlich zugänglichen Google-Search-Central-Dokumente verwiesen
  werden – nicht aber auf die kuratierten Fachblog-Quellen, die in dieses Regelwerk eingeflossen
  sind.
- Rechtlich/medizinisch/finanziell heikle Inhalte (YMYL – Your Money or Your Life) immer explizit
  markieren und auf fachliche/juristische Prüfung vor Veröffentlichung hinweisen.
- Ergebnisse sind eine fundierte fachliche Einschätzung, keine Ranking-Garantie. Google
  veröffentlicht keine vollständige Liste aller Rankingfaktoren – das hier ist die bestmögliche
  Annäherung auf Basis öffentlicher Quellen.

## Workflow

### Schritt 0 – Intake (immer zuerst, bevor irgendetwas analysiert wird)

Bevor die eigentliche Arbeit beginnt, IMMER folgende Punkte klären (per `ask_user_input_v0`,
wenn verfügbar, sonst als kurze Rückfrage). Wenn der Nutzer im Prompt bereits Antworten
geliefert hat, nur die fehlenden Punkte erfragen – nicht doppelt fragen.

0. **Modus**: **Audit** einer bestehenden Seite, **Neuerstellung** eines Textes, der
   noch nicht live ist, oder **Überarbeitung** einer Live-Seite, bei der die Änderungen
   gleich umgesetzt werden (z. B. direkt im CMS)? Wird der Skill zum Schreiben
   herangezogen, gilt der Modus Neuerstellung; heißt der Auftrag „Seite verbessern,
   auf aktuellen Stand bringen, Formulierungen überarbeiten", gilt der Modus
   Überarbeitung (beide siehe unten). Der Liefergegenstand entscheidet: Report,
   neuer Text oder geänderte Seite.
1. **Umfang**: Einzelne URL oder ganze Website/Domain?
2. **Ziel**: Was soll die Seite erreichen? (z.B. Leads, Verkäufe, Markenbekanntheit,
   Informations-/Ratgeber-Traffic, lokale Sichtbarkeit)
3. **Zielgruppe**: Wer soll gefunden werden? (B2B/B2C, Fachpublikum/Laien, Sprache/Region)
   Dazu gehört, **was diese Person bereits weiß** – das entscheidet in Schritt 2a, ob ein
   erklärender Abschnitt überhaupt Zielinhalt ist.
4. **Ziel-Keywords/Themen** (falls bekannt): Für welche Suchbegriffe soll die Seite ranken?
5. **Wettbewerb** (optional): Bekannte Mitbewerber-URLs, die aktuell besser ranken?
6. **Textstil-Vorgabe**: Soll der bestehende Schreibstil beibehalten werden (Du/Sie, Tonalität,
   Fachjargon-Level) oder gibt es ein Style-/Brand-Guide? (Bei SI.SERV-Aufgaben: `siserv-brand`
   Skill konsultieren, falls es um SI.SERV-eigene Inhalte geht.)
7. **Branche/Thema**: Betrifft die Seite YMYL-Themen (Gesundheit, Finanzen, Recht, Sicherheit)?

→ Referenz: `references/00-intake-fragen.md` enthält die vollständigen Beispiel-Fragen inkl.
  Antwortoptionen für `ask_user_input_v0`.

**Ableiten statt fragen – nur, wo der Bestand etwas über den Gegenstand sagt.** Behandelt
die Seite eine Leistung, die es auf der Website schon gibt, dürfen Ziel, Stil, Region und
Zielgruppe aus der Seite selbst und ihren Schwesterseiten abgeleitet werden; jede so
gewonnene Antwort wird in Schritt 8 als Annahme genannt. Geht es um eine **neue** Leistung,
ein neues Produkt oder einen neuen Markt, sagt der Bestand darüber nichts aus, er liefert
nur eine plausible Vorlage. Dann wird mindestens die **Zielgruppe** (B2B/B2C, Branche)
ausdrücklich gefragt, bevor Beispiele, Bilder oder Texte entstehen.

### Modus Neuerstellung (statt Schritt 1, 3, 6 und 7)

Steht die Seite noch nicht, gibt es nichts zu messen. Der Ablauf ändert sich so:

- **Schritt 1 entfällt.** An seine Stelle tritt die Recherche (Ablauf siehe „Recherche
  vor dem ersten Text" unten): Suchergebnisse zu den
  Themenfeldern ansehen, die Formulierungen der rankenden Seiten und der verwandten
  Suchanfragen auswerten, daraus die Phrasenliste bilden. Ohne angebundenes
  Keyword-Tool gibt es keine Suchvolumina – das wird als Lücke benannt, nicht
  erfunden. **Schritt 2a läuft hier vor dem Gliederungsentwurf**, nicht nachträglich:
  Die Phrasenliste der rankenden Seiten ist die Liste ihres Publikums, nicht die der
  eigenen Käufer.
- **Schritt 2 bleibt**, aber als Schreibvorgabe gelesen: Die Regelwerke 10 bis 14
  sagen genauso, wie ein Text entstehen soll, wie sie sagen, woran ein bestehender
  scheitert.
- **Schritt 3 entfällt** (nichts zu analysieren), **Schritt 5** wird von der
  Swap-Liste zur Schreibvorgabe je Abschnitt.
- **Schritt 6 entfällt**: Ein Score über eine Seite, die es nicht gibt, wäre erfunden.
- **Schritt 7 wird ersetzt** durch eine Selbstprüfung gegen
  `references/03-audit-checkliste.md`, mit ausdrücklicher Kennzeichnung, welche
  Kategorien erst nach dem Livegang messbar sind (Core Web Vitals, Indexierung,
  Rankings). Dazu das Angebot, den vollen Report nach dem Livegang nachzuliefern.
- **Teil einer Reihe?** Entsteht der Text als weiterer Beitrag einer Reihe auf derselben
  Quelle (Ratgeber, Blog, Leistungsseiten), vor dem Schreiben die Gliederung der letzten
  Beiträge dieser Reihe lesen und die neue bewusst dagegen setzen. Die
  Pflichtbestandteile bleiben (eine H1, Antwort direkt unter der Zwischenüberschrift,
  Belege), aber Reihenfolge, Form der Kapitel (Fließtext, Tabelle, Schrittfolge,
  Fallbeispiel) und die Art des Abschlusses wechseln. Das Regelwerk legt fest, was
  enthalten sein muss, nicht in welcher Reihenfolge und Form. Gleichförmigkeit fällt erst
  in der Sammlung auf, nie am einzelnen Text, deshalb wird sie hier geprüft und nicht in
  der Abnahme.

### Modus Überarbeitung einer Live-Seite (statt Schritt 3 bis 7)

Die Seite steht, das Ergebnis ist aber nicht ein Report, sondern die geänderte Seite. Der
Ablauf:

- **Schritt 0** darf aus dem Bestand beantwortet werden (siehe „Ableiten statt fragen"
  oben), nicht abfragen, was die Seite und ihre Schwesterseiten schon beantworten.
- **Schritt 1 und 2 wie im Audit**, einschließlich der getrennten Prüfung des
  Antwortkopfes und einschließlich **Schritt 2a**, bevor Abschnitte umgestellt, ergänzt
  oder gestrichen werden. Dazu die „Recherche vor dem ersten Text" (unten), ebenfalls vor
  Schritt 2a.
- **Bestandsaufnahme je Abschnitt, bevor ein Satz neu geschrieben wird.** Jede Live-Seite
  gerendert laden und je oberstem Abschnitt erfassen: Überschriften, vollständiger Text
  (auch aufgeklappte Akkordeons und per Skript nachgeladene Tabellen, die im Roh-HTML
  fehlen), Bilder einschließlich Hintergrundbilder, Tabellen, Formulare, Knöpfe mit Ziel.
  Daraus je Seite eine Tabelle: Abschnitt live → bleibt / neu geschrieben / gestrichen,
  jeweils mit Grund; gestrichen ohne Grund gibt es nicht. Nach dem Bau gegenzählen:
  Bilder, Tabellen, Formulare und die Kernbegriffe der Live-Seite je Seite, nicht nur die
  Überschriften. Wer nur Gestaltung und Keywords erfasst, baut den Aufbau neu und merkt
  nicht, was dabei wegfällt.
- **Seite fällt aus der Navigation** (Menüumbau, neue Themenseiten): Bevor über Footer-Link,
  Umschreiben oder Weiterleitung entschieden wird, zwei Messungen nach R-CONTENT-031. Erstens,
  ob und worauf die Seite rankt, aus Rank-Tracking oder Search Console (nicht aus der
  Suchvolumen-Recherche, Typenbegriffe haben oft Volumen 0 und bringen trotzdem Aufträge).
  Zweitens, welche ihrer Abschnitte in der neuen Struktur eine tiefere Entsprechung haben.
  Daraus folgt je Abschnitt: kürzen und verlinken, behalten oder auslagern, und nur wenn nichts
  rankt und alles doppelt steht, weiterleiten. Ein Footer-Link hält die Seite erreichbar, löst
  aber keine Doppelung.
- **Schritt 3 und 4** schrumpfen auf eine kurze Liste der Befunde, die nicht im Text
  liegen und deshalb nicht mit umgesetzt werden (Technik, Ladezeit, fehlende Seiten), als
  offene Punkte für den Abschluss.
- **Schritt 5 wird zur direkten Umsetzung**: Die Texte nach
  `references/04-schreibstil-und-natuerlichkeit.md` überarbeiten und einspielen, dazu im
  Chat ein Vorher/Nachher-Protokoll je geändertem Element (Element, vorher, nachher,
  Grund). Das Protokoll ersetzt die Swap-Tabelle, damit jede Änderung nachvollziehbar und
  rückgängig zu machen bleibt.
- **Schritt 6 und 7 (Score, PDF) nur auf Wunsch.** Ohne ausdrückliche Bitte entsteht
  kein Report.
- **Schritt 8 bleibt**, mit allen aus dem Bestand abgeleiteten Annahmen.
- Faktenregel unverändert: Preise, Leistungen, Systeme und Kennzahlen nur aus den eigenen
  Seiten des Kunden (Preisseite, AGB, Leistungsseiten) übernehmen, nie ergänzen.

### Recherche vor dem ersten Text (Neuerstellung und Überarbeitung)

Läuft vor Schritt 2a und vor jedem neu geschriebenen Satz. Begriffe allein sind die halbe
Recherche; die andere Hälfte ist, wer für diese Begriffe rankt.

**Vorfrage: Ist die Seite überhaupt ein Rankingziel?** Neben Rankingseiten und Rechtstexten
gibt es eine dritte Art: Conversion- und Funktionsseiten (Newsletter-Anmeldung, Danke- und
Bestätigungsseite, Zielseite eines Formulars, Login). Sie sind indexierbar und haben einen
echten Zweck, aber auf ihren Begriffen liegt keine Nachfrage, die man gewinnen könnte. Für sie
wird keine Recherche gekauft. Title und Description richten sich dann nach dem, wofür sie
tatsächlich gelesen werden: Markensuche, Vorschau beim Teilen des Links (Messenger, Social,
interne Verteiler) und Klickrate in der Search Console. Der Title trägt deshalb Nutzen und
Marke, kein Keyword. Dazu klären, ob die Seite überhaupt im Index bleiben soll. Dass nicht
recherchiert wurde, steht als Entscheidung mit Grund in Schritt 8, nicht als verschwiegene
Lücke.

1. **Keyword-Abfrage im angebundenen Werkzeug** (bei pix-seo `research_keywords`).
   Vorschlagsmodus zuerst (`mode=suggestions`), je Thema mit dem kürzesten Kernbegriff.
   Den Ideenmodus (`ideas`, dort die Voreinstellung) nur zur Erweiterung, wenn die
   Vorschläge wenig liefern: Bei Nischenbegriffen besteht er überwiegend aus Fremdthemen,
   zum selben Preis je Abruf. Firmenname plus Gattungswort („<firma> drehteile") ist
   navigational, trägt hohe Volumina und gehört vor der Keyword-Karte aussortiert.
   Schreibvarianten nie addieren; das Werkzeug liefert sie teils zusammengelegt mit
   identischem Volumen.
   **Service für fremde Produkte** (Reparatur, Wartung, Ersatzteile für Geräte anderer
   Hersteller): zuerst die Typen-, Baureihen- und Bestellnummern des Herstellers abfragen,
   erst danach den Leistungsbegriff. Der Leistungsbegriff („<gerät> reparatur") hat dort oft
   null Suchen, die Nachfrage liegt auf den Gerätenamen. Was daraus für den Seitenaufbau
   folgt, steht in R-CONTENT-032.
2. **Suchergebnisse im Browser sichten**, je Zielbegriff
   `google.<tld>/search?q=<begriff>&hl=de&gl=de&pws=0`, den Text der Ergebnisseite
   auslesen, Standort und Datum der Sichtung als Einschränkung mitschreiben. Ein
   Websuche-Werkzeug, das Ergebnisse zusammenfasst, gilt nicht als Sichtung: Es beantwortet
   eine Frage zum Thema, zeigt aber weder Reihenfolge noch Kartenblock, Shopping oder
   Plattformen.
3. **Top 10 je Zielbegriff als Tabelle festhalten**: Art der Ergebnisseite (Hersteller,
   Dienstleister, Erklärseite, Marktplatz oder Plattform, Verzeichnis), direkte
   Wettbewerber, deren Überschriftenmuster und Wortzahl. Quelle ist das vorhandene
   Werkzeug, sofern es die Top 10 liefert (pix-seo oder ein anderes angebundenes, z. B.
   Seobility), sonst die Sichtung aus Punkt 2. Erst aus dieser Tabelle wird entschieden,
   ob die Seite erklärt, verkauft oder beides; das Ergebnis geht in Schritt 2a ein.
   **Ohne diese Tabelle gilt die Recherche als nicht erledigt**, auch wenn Suchvolumina
   vorliegen.

### Schritt 1 – Material sammeln

- Ziel-URL(s) per `web_fetch` laden (Content, Title, Meta-Description, Headings-Struktur,
  interne/externe Links, sichtbarer Text).
- Wenn möglich, technische Signale prüfen:
  - Core Web Vitals live abrufen über die PageSpeed-Insights-API (kein API-Key nötig):
    `https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=<URL>&strategy=mobile`
    (und zusätzlich `&strategy=desktop`) per `web_fetch`.
  - robots.txt (`/robots.txt`) und Sitemap (`/sitemap.xml`) der Domain per `web_fetch` prüfen.
  - **Antwortkopf getrennt vom Inhalt prüfen** (R-TECH-006): HTTP-Status, `x-robots-tag`,
    `retry-after` und `meta robots` für eine Stichprobe je Seitentyp (Startseite,
    Unterseite, Rechtstext, nicht vorhandene Adresse, statische Datei, ggf.
    REST-Schnittstelle), z. B. per `curl -sI` oder `curl -s -o /dev/null -w '%{http_code}'`.
    Eine Seite kann ihren vollständigen Inhalt ausliefern und trotzdem `503` mit
    `noindex` melden; wer nur den Text liest, sieht dann eine fertige Seite, die
    Suchmaschine eine nicht verfügbare. `web_fetch` zeigt den Status nicht verlässlich an.
  - Strukturierte Daten: sichtbaren HTML-Quellcode auf `application/ld+json`-Blöcke prüfen
    (im von `web_fetch` gelieferten Content erkennbar, sofern nicht rein JS-gerendert).
- Bei ganzen Websites: 5–10 repräsentative Seiten auswählen (Startseite, wichtigste
  Kategorie-/Produktseiten, 1–2 Ratgeber-/Blogartikel), nicht jede einzelne URL crawlen.
- **Werkzeugdaten gegen den Auftrag abgleichen, bevor in Schritt 3 ein Befund entsteht.**
  SEO-Werkzeuge erheben je Projekt, meist über die ganze Domain; der Auftrag gilt oft nur
  einem Bereich.
  - Zahl der gecrawlten Seiten gegen die Zahl der beauftragten Seiten halten. Weichen sie
    um etwa eine Größenordnung oder mehr ab (typisch: ein Shop mit Tausenden Produktseiten
    im selben Projekt), sind Projektsummen kein Befund über den Auftrag, auch nicht
    anteilig: Der übrige Bereich bringt eigene Fehlerklassen mit, und die Befunde des
    geprüften Bereichs gehen in der Summe unter.
  - Je Befund die Ebene mitschreiben: am geprüften Dokument gemessen, oder aus der
    Projektübersicht übernommen. Projektzahlen stehen im Bericht nur als Umfeld und
    ausdrücklich so bezeichnet.
  - Für jede beauftragte Seite die Einzelanalyse ziehen (Seitenanalyse, eingehende interne
    Links, Rankings je URL), statt Projektlisten nach URLs zu filtern.
  - Linkzahl und Seitengewicht am gerenderten HTML selbst nachzählen und dabei
    Inhaltslinks von Navigationslinks trennen. Diese Trennung leistet keine
    Werkzeugübersicht, und ein Menü mit Hunderten Links je Seite ist oft der eigentliche
    Befund.
- **Keywords zwischen Werkzeugen übernehmen** (Rank-Tracking oder Listen aus einem anderen
  Tool, bei pix-seo `track_keywords`, `add_keywords_to_list`): die gesendete Anzahl gegen
  `added` bzw. den neuen Bestand halten und jede Differenz mit den betroffenen Begriffen
  auflisten. Die Antwort meldet weggefallene Begriffe nicht als Fehler, nur die Zahl verrät
  sie. Typischer Grund im Deutschen: Eine Dublettenprüfung mit sprachabhängiger Sortierung
  behandelt Umlaut-Varianten als gleich, und von „lagerschaden" und „lagerschäden" bleibt
  einer übrig. Die fehlenden Begriffe dem Nutzer nennen, nicht stillschweigend hinnehmen.
- Nichts über Tool-Zugriff Hinausgehendes (z. B. Backlink-Profile, echte Rankingpositionen,
  Google-Search-Console-Daten) behaupten – dafür klar sagen, dass dies nur mit angebundenen
  Tools (Search Console, GA4, Sistrix, Ahrefs …) möglich wäre, falls kein Connector verfügbar ist.

### Schritt 2 – Analyse anhand des Regelwerks

Analysiere das gesammelte Material gegen die Kriterien in:
- `references/10-regeln-technik-performance.md` (Crawling, Core Web Vitals, Structured Data,
  technische Priorisierung)
- `references/11-regeln-content-eeat.md` (Content-Qualität, E-E-A-T, YMYL, Struktur, KI-Content)
- `references/12-regeln-ki-suche-geo.md` (KI-Suche/GEO-Fitness, Markenwahrnehmung, Messgrenzen)
- `references/13-regeln-spam-risiken.md` (K.O.-Kriterien für Spam-Muster)
- `references/14-regeln-ueberschriften.md` (Überschriften: was wirkt, was nicht)
- `references/03-audit-checkliste.md` (die konkrete, kategorisierte Prüfliste mit Ampel-Logik,
  die auf diesem Regelwerk aufbaut)

Beim Durchgehen der Checkliste **sowohl 🔴/🟡-Mängel als auch konkret erfüllte (🟢) Punkte
notieren** – nicht nur die Ampel pro Kategorie, sondern das einzelne, tatsächlich beobachtete
Kriterium (z. B. "robots.txt korrekt konfiguriert", nicht nur "Kategorie A: 🟢"). Die erfüllten
Punkte fließen in Schritt 7 in den PDF-Abschnitt "Was bereits gut läuft" ein – wie bei den
Mängeln gilt: nur tatsächlich beobachtete Fakten, keine pauschalen Standardsätze ohne Bezug zur
analysierten Seite.

### Schritt 2a – Käufer-Abgleich der Suchintention (verpflichtend, vor jeder Abschnittsplanung)

Gilt in allen drei Modi: nach der Keyword- und Intentionsarbeit, **vor** der Abschnitts- oder
Gliederungsplanung. Eine Platzierung belegt, dass ein Inhalt zu einer Suchanfrage passt, nie,
dass die Suchenden die eigenen Käufer sind – wer die vorderen Plätze abschreibt, übernimmt mit
ihnen deren Publikum. Vier Prüfungen, Ergebnis je Punkt in einem Satz festhalten und in Schritt 8
als Annahme nennen, wo es eine ist (Regelwerk: R-CONTENT-025 bis R-CONTENT-029):

1. **Wer kauft hier, und was weiß diese Person schon?** Ein Satz, vor der Keyword-Auswahl. Bei
   Fachpublikum fällt die gesamte Erklärebene als Zielinhalt weg, auch wenn erklärende Beiträge
   die vorderen Plätze belegen.
2. **Intentionsdaten je Suchbegriff auswerten, nicht je Thema.** Ein hoher informationaler Anteil
   am Oberbegriff sagt nichts über die Longtails darunter.
3. **Drei Cluster gezielt suchen**, die bei Fachpublikum die Käufer tragen und bei reiner
   Oberbegriff-Recherche durchfallen: Typen-, Modell- und Baureihenbezeichnungen; Pflicht-, Norm-
   und Fristenbegriffe; Symptom- und Störungsformulierungen.
4. **Erklärende Abschnitte nur mit Begründung.** Sonst das Thema in die Form bringen, in der die
   Zielperson sucht. Wird ein Erklärabschnitt umgebaut, die Fachbegriffe aus der Termanalyse in
   die neuen Abschnitte übernehmen und danach gegenzählen.

Ohne angebundenes Keyword-Tool liegen Suchvolumen und Intentionsanteile nicht vor. Dann wird das
als Lücke benannt (Schritt 8) und der Abgleich qualitativ geführt – nicht mit geschätzten Zahlen.

### Schritt 3 – Kompakter Analyse-Report

Format (kurz & knackig, keine Doktorarbeit):

```
## SEO-Kurzanalyse: <URL/Domain>

**Gesamtbild:** 🟢/🟡/🔴 + 1 Satz Einordnung

**Technisches SEO**       🟢/🟡/🔴  – 1–2 Sätze
**Content & E-E-A-T**     🟢/🟡/🔴  – 1–2 Sätze
**Page Experience/CWV**   🟢/🟡/🔴  – 1–2 Sätze
**Structured Data**       🟢/🟡/🔴  – 1–2 Sätze
**KI-Suche/GEO-Fitness**  🟢/🟡/🔴  – 1–2 Sätze

**Größtes Risiko:** <ein Satz>
**Größter Hebel:** <ein Satz>
```

Kein Abschnitt darf länger sein als nötig. Details wandern in die Handlungsempfehlungen.

### Schritt 4 – Priorisierte Handlungsempfehlungen

Liste im Format, sortiert nach Wirkung/Aufwand:

```
### 🔴 Kritisch (blockiert Ranking/Indexierung)
1. <Maßnahme> – Warum: <Begründung mit Bezug auf Regel/Befund> – Aufwand: niedrig/mittel/hoch

### 🟡 Wichtig (bremst Wachstum)
...

### 🟢 Optional (Feinschliff)
...
```

Jede Empfehlung muss auf eine konkrete Regel aus dem Regelwerk (`references/10`–`14`) oder eine
direkt beobachtete technische Tatsache zurückführbar sein. Die interne Regel-ID (z. B.
"R-TECH-010") kann intern zur Nachvollziehbarkeit genutzt werden, taucht aber nicht zwingend im
Kundentext auf – wichtiger ist die inhaltliche Begründung in normaler Sprache. Keine generischen
SEO-Plattitüden ohne Bezug zur analysierten Seite.

### Schritt 5 – Text-Swap-Liste

Für alle Textstellen, die geändert werden sollen: **Ist-Text und Neu-Text direkt
gegenüberstellen**, damit 1:1 ausgetauscht werden kann.

```
| # | Element (z.B. Title, H1, Meta-Description, Absatz 2) | Ist-Text | Neu-Text | Begründung |
|---|---|---|---|---|
| 1 | Title | ... | ... | Keyword fehlt / zu lang / ... |
```

Vor dem Formulieren neuer Texte: `references/04-schreibstil-und-natuerlichkeit.md` anwenden, um
1) den bestehenden Schreibstil zu treffen und 2) Texte zu erzeugen, die sich wie von einem
erfahrenen menschlichen Fachautor geschrieben lesen (Variation im Satzbau, echte Beispiele/
Erfahrungswerte, keine generischen KI-Textmuster). Diese Regeln richten sich an
Leser:innen. Sie sind kein Nachweis, dass ein KI-Detektor den Text als menschlich einstuft,
und werden auch nicht so verkauft (siehe dort, Abschnitt „Was die Stilregeln leisten").

**Zeichenzahlen werden gezählt, nie geschätzt.** Jede Längenangabe zu Title und
Description entsteht maschinell: Vorschläge in einer Liste sammeln, in einem Durchgang
zählen (z. B. `len()` in Python je Zeile), erst danach die Tabelle schreiben. Unter die
Tabelle gehört die Zeile „gezählt mit …". Läuft kein Skript, lieber keine Zahl als eine
geschätzte: Eine fehlende Zahl lädt zum Nachzählen ein, eine falsche verhindert es.
Geschätzte Längen lagen nachgemessen durchweg zu hoch. Gilt genauso für das
Vorher/Nachher-Protokoll im Modus Überarbeitung.

**Überschriften gegen die Zielbegriffe legen, vor der Übergabe** (Neuerstellung und
Überarbeitung). Je Seite maschinell zwei Listen ausgeben: jede H2 ohne Begriff aus der
Zielliste, und jeden Zielbegriff, der in keiner H1/H2 vorkommt. Die erste Liste ist eine
Prüfliste, keine Mängelliste: Eine H2, die ihr Thema benennt, bleibt auch ohne
Zielbegriff (R-HEAD-020, R-HEAD-022); eine Floskel, besonders die erste H2 unter der H1,
wird umformuliert. Ein Zielbegriff mit nennenswerter Nachfrage ohne jede Überschrift ist
dagegen fast immer ein Befund (R-HEAD-025). Die Listen liegen vor der Übergabe vor, nicht
erst nach einer Rückmeldung.

### Schritt 6 – Score berechnen

Berechne den Gesamtscore (0–1.000 Punkte) nach der Methodik in
`references/05-bewertungssystem.md`: Punkte je Kategorie aus der Ampel-Bewertung ableiten,
danach die Deckelungsregeln (K.O.-Crawling, Spam-Treffer, YMYL ohne E-E-A-T) anwenden. Ordne den
Score anhand der Bandbreiten-Tabelle ein (z. B. "837 von 1.000 Punkten – Gut").

### Schritt 7 – PDF-Report erzeugen (im Modus Audit immer am Ende, ohne Nachfrage)

Sobald eine URL/Website im Modus Audit vollständig analysiert wurde, wird **immer automatisch**
ein PDF-Report erzeugt – nicht nur auf Nachfrage. Im Modus Neuerstellung entfällt der Report
(siehe dort), im Modus Überarbeitung entsteht er nur auf ausdrücklichen Wunsch. Vorgehen:

1. Alle Ergebnisse aus Schritt 3–6 in das Datenschema von
   `scripts/generate_report_pdf.py` (`build_report`) überführen: Gesamtscore, Kategorie-Punkte,
   Zusammenfassung, priorisierte Empfehlungen, Text-Swap-Liste, Annahmen/Lücken – **und die in
   Schritt 2 notierten erfüllten Punkte als `"staerken"`** (Liste von
   `{"kategorie": str, "befund": str}`, gruppiert nach Checklisten-Kategorie). Erscheint im PDF
   als eigener Abschnitt "Was bereits gut läuft" direkt nach der Zusammenfassung. Leer lassen
   (`[]`), wenn eine Kategorie keine nennenswerten erfüllten Punkte hatte – nicht mit
   Plattitüden auffüllen.
2. Für die Text-Swap-Einträge korrekt zwischen den zwei Typen unterscheiden:
   - `"typ": "ersetzen"` mit `ist_text` + `neu_text`, wenn ein bestehender Text ausgetauscht wird.
   - `"typ": "neu"` **ohne** `ist_text`, wenn ein komplett neuer Textbaustein ergänzt wird. Das
     Skript erzeugt dafür automatisch den Hinweis "Diesen Text an Stelle [Element] einfügen".
3. `scripts/generate_report_pdf.py` (`build_report`) ausführen (siehe Docstring/`EXAMPLE_DATA`
   darin für das exakte Datenschema), Ausgabe nach `/mnt/user-data/outputs/` speichern
   (Dateiname z. B. `seo-report-<domain-oder-pfad>-<datum>.pdf`).
4. Für die eigentliche PDF-Erzeugung/-Prüfung zusätzlich den `pdf`-Skill konsultieren, falls
   Nachbearbeitung nötig ist.
5. Die PDF-Datei(en) über `present_files` bereitstellen, mit kurzer Zusammenfassung im Chat (der
   volle Report muss nicht nochmal komplett im Chattext wiederholt werden).

**Feste Regel bei Website-weiten Analysen (mehrere URLs) – keine Rückfrage nötig:**
- **Ein vollständiger PDF-Report pro URL** (Schritt 1–6 werden für jede der 5–10
  repräsentativen Seiten aus Schritt 1 einzeln durchlaufen, dann `build_report` pro Seite
  aufgerufen). So bleibt jeder Report eigenständig verwertbar (z. B. an einzelne
  Seiten-Verantwortliche weiterreichbar) und das PDF-Datenschema muss nicht angepasst werden.
- **Zusätzlich ein kurzes, übergreifendes Executive-Summary-PDF** über
  `scripts/generate_report_pdf.py` (`build_summary_report`, Datenschema siehe dortiger
  Docstring): Score-Vergleich aller Seiten als Balkendiagramm, Tabelle mit
  URL/Score/Einordnung/größtem Risiko/größtem Hebel je Seite, optional
  seitenübergreifende Muster (z. B. "Meta-Descriptions fehlen durchgängig"). Enthält keine
  Detail-Handlungsempfehlungen oder Text-Swaps – die stehen in den Einzel-Reports.
- Dateinamen z. B. `seo-report-<url-slug>-<datum>.pdf` je Einzelreport und
  `seo-summary-<domain>-<datum>.pdf` für die Zusammenfassung. Alle PDFs zusammen über
  `present_files` bereitstellen.
- Bei einer einzelnen URL entfällt das Summary-PDF – dort reicht der eine Report aus Schritt
  3 oben.

### Schritt 8 – Abschluss-Hinweise

Kurzer Absatz am Ende jeder Analyse (im Chat, zusätzlich zum PDF):
- Was wurde angenommen (z.B. Zielgruppe, weil nicht anders angegeben)?
- Welche Datenquellen fehlten (z.B. keine Search-Console-/Analytics-Anbindung)?
- Bei YMYL-Themen: Hinweis auf fachliche/juristische Prüfung vor Veröffentlichung.
- Empfehlung, Ergebnisse nach 4–8 Wochen mit echten Performance-Daten zu validieren (Google
  selbst weist darauf hin, dass Änderungen Wochen bis Monate brauchen, um sich auszuwirken).

## Referenzdateien

| Datei | Inhalt | Wann laden |
|---|---|---|
| `references/00-intake-fragen.md` | Vollständige Intake-Fragen inkl. Antwortoptionen | Schritt 0 |
| `references/10-regeln-technik-performance.md` | Regelwerk Technik/Crawling/CWV/Structured Data | Schritt 2 |
| `references/11-regeln-content-eeat.md` | Regelwerk Content-Qualität, E-E-A-T, YMYL | Schritt 2 |
| `references/12-regeln-ki-suche-geo.md` | Regelwerk KI-Suche/GEO-Fitness | Schritt 2 |
| `references/13-regeln-spam-risiken.md` | K.O.-Kriterien Spam-Muster | Schritt 2 |
| `references/14-regeln-ueberschriften.md` | Regelwerk Überschriften H1–H6 | Schritt 2 |
| `references/03-audit-checkliste.md` | Konkrete Prüfliste mit Ampel-Logik | Schritt 2–3 |
| `references/04-schreibstil-und-natuerlichkeit.md` | Stilanalyse & natürliches Texten | Schritt 5 |
| `references/05-bewertungssystem.md` | Score-Berechnung 0–1.000 inkl. Deckelungsregeln | Schritt 6 |
| `scripts/generate_report_pdf.py` | Erzeugt Einzel-Reports (`build_report`) und das Executive-Summary-PDF bei mehreren URLs (`build_summary_report`), jeweils inkl. Diagrammen | Schritt 7 |
| `references/20-pflege-und-versionierung.md` | Regel-Pflege UND Skill-Versionierung (SemVer) | Bei Regel- oder Versions-Updates |
| `CHANGELOG.md` | Versionshistorie des Gesamt-Skills | Bei jeder neuen Version |

Hinweis: Der Ordner `maintenance/` ist bewusst **kein** Bestandteil der Analyse-Workflows und
wird während einer normalen Website-Analyse nie gelesen oder referenziert – er dient nur der
internen Pflege des Skills selbst (siehe dortige Hinweise) und sollte bei einer öffentlichen
Veröffentlichung nicht mit hochgeladen werden.

## Zusammenspiel mit anderen Skills

- **pdf**: Wird in Schritt 7 bei Bedarf ergänzend herangezogen (z. B. Nachbearbeitung einzelner
  PDFs). Die eigentliche Erzeugung übernimmt `scripts/generate_report_pdf.py`
  (`build_report` für Einzel-Reports, `build_summary_report` für das Executive-Summary-PDF bei
  Website-weiten Analysen; reportlab + matplotlib).
- **docx**: Falls der Nutzer zusätzlich/alternativ ein Word-Dokument wünscht ("auch als Word",
  "zum Weiterbearbeiten"), den `docx`-Skill ergänzend nutzen – Standard-Output bleibt aber das PDF.
- **pptx**: Für eine Kunden-/Management-Präsentation der Ergebnisse den `pptx`-Skill nutzen.
- **siserv-brand** (falls installiert/relevant): Bei SEO-Arbeiten an SI.SERV-eigenen Seiten
  zusätzlich die Corporate-Design-Vorgaben aus diesem Skill berücksichtigen.
- Dieser Skill selbst bleibt eigenständig nutzbar (keine Hard-Dependency), die genannten
  Skills werden nur bei Bedarf ergänzend hinzugezogen.

## Grenzen dieses Skills

- Kein Zugriff auf echte Rankingpositionen, Backlink-Profile, Suchvolumen oder
  Konkurrenzdaten ohne angebundene Tools (Search Console, GA4, Sistrix, Ahrefs, Semrush etc.) –
  wird in diesem Fall explizit als Lücke benannt.
- JavaScript-lastige Seiten: `web_fetch` sieht ggf. nicht das, was Googlebot nach dem Rendern
  sieht. Bei Verdacht auf clientseitig nachgeladenen Content dies als Prüfpunkt vermerken statt
  falsche Sicherheit vorzutäuschen.
- Keine Garantie für Rankingverbesserung – Google bestätigt selbst, dass das Erfüllen aller
  Richtlinien keine Aufnahme oder Top-Platzierung garantiert.
- Keine Zusage, dass Texte von KI-Detektoren als menschlich eingestuft werden. Die
  Stilregeln sind nicht gegen einen Klassifikator kalibriert; ein Text, der jede Regel
  einhält, kann bei einem starken Detektor trotzdem mit 100 % als maschinell gelten. Wird
  eine solche Prüfung verlangt, läuft sie nach dem Kalibrierverfahren in
  `references/04-schreibstil-und-natuerlichkeit.md`, und das Ergebnis wird als Messung
  mit Gegenprobe berichtet, nicht als Eigenschaft des Textes.
