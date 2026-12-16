# AUREN Pocket — Handbuch

**Dokumentversion:** 1.1  
**Produktstand:** AUREN Pocket v1.5.0 — *Clarity & Accessibility Update* (Veröffentlicht)  
**Dokumentstand:** 2026-12-13  
**Sprache:** Deutsch  
**Produktadresse:** https://aurenpocket.ai.studio

---

## 1. Was ist AUREN Pocket?

AUREN Pocket ist ein **Local-First-Reflexionsbegleiter für Orientierung, Selbstführung und bewusste Entwicklung**.

Die Anwendung hilft Dir, Wahrnehmungen, Gedanken, Entscheidungen, Beziehungen, Konsequenzen und Handlungsspielräume strukturiert zu betrachten. AUREN Pocket liefert dabei keine fertigen Urteile über Dich oder Deine Situation.

Die Grundhaltung lässt sich in drei Sätzen zusammenfassen:

> **Orientierung statt Antworten.**  
> **Reflexion statt Belehrung.**  
> **Der Mensch bleibt verantwortlich.**

AUREN Pocket strukturiert. Es interpretiert nicht für Dich, entscheidet nicht für Dich und ersetzt keine professionelle Beratung, Therapie oder Diagnostik.

---

## 2. Das Wichtigste vor dem Start

### 2.1 Local First

Deine **persönlichen Reflexionsdaten** werden lokal im Speicher Deines Webbrowsers gehalten.

Das bedeutet insbesondere:

- kein Nutzerkonto ist erforderlich;
- es gibt keine automatische Synchronisierung Deiner persönlichen Reflexionen zwischen Geräten oder Browsern;
- ein Chrome-/Google-Konto synchronisiert den lokalen AUREN-Pocket-Speicher nicht automatisch;
- unterschiedliche Browser und Browserprofile besitzen getrennte lokale Datenbestände;
- ein privates bzw. Inkognito-Fenster verwendet einen separaten, temporären Speicher;
- das Löschen von Browser- oder Website-Daten kann lokale Reflexionen entfernen;
- persönliche Reflexionen werden nicht automatisch an AUREN oder ein KI-Modell übertragen.

AUREN Pocket kann ausdrücklich **öffentliche Inhalte** laden, beispielsweise LeetTime- oder Thought-Engineering-Impulse. Öffentliche Inhaltsquellen sind von Deinen persönlichen Reflexionsdaten getrennt.

### 2.2 Was verlässt den Browser?

Persönliche Inhalte verlassen Deinen lokalen Browser nur durch eine von Dir bewusst ausgelöste Handlung, insbesondere wenn Du:

- Daten exportierst;
- eine AUREN-Übergabe erzeugst und weitergibst;
- ein optional hinterlegtes AAC ausdrücklich in eine Übergabe aufnimmst.

### 2.3 Sprache: DE / EN

AUREN Pocket unterstützt Deutsch und Englisch.

Beim ersten Start kannst Du bereits im lokalen Speicherhinweis zwischen **DE** und **EN** wechseln. Deutsch ist bei einem frischen Speicherzustand der Standard.

Der Sprachwechsel:

- benötigt keinen Reload;
- lässt das aktuell geöffnete Modul bestehen;
- verändert keine gespeicherten Reflexionen;
- setzt keine Entwürfe zurück;
- verändert keinen Thought-Engineering-Timer;
- übersetzt Deine selbst geschriebenen Inhalte nicht automatisch.

Die Sprache der Bedienoberfläche und die Sprache Deiner persönlichen Reflexionen sind voneinander unabhängig.

### 2.4 Darstellung: Heller & Dunkler Modus

AUREN Pocket unterstützt zwei explizite Darstellungsmodi: **Dunkler Modus** (Standard bei frischem Speicherzustand) und **Heller Modus**.

Du kannst die Darstellung jederzeit über den kompakten Sonnen-/Mond-Umschalter wechseln — im Footer der Seitenleiste, im mobilen Header sowie bereits beim ersten Start direkt im lokalen Speicherhinweis (ohne den Hinweis dadurch zu schließen).

Der Darstellungswechsel:

- erfolgt sofort und ohne Seiten-Reload;
- richtet sich ausschließlich nach Deiner bewussten Auswahl (keine automatische Übernahme von Betriebssystem- oder Browsereinstellungen);
- wird lokal unter `auren_theme_v1` gespeichert;
- bleibt vollständig unabhängig von Sprache (`auren_language_v1`), geöffnetem Modul, Entwürfen, Thought-Engineering-Timern und Deinen gespeicherten Reflexionen.

### 2.5 Speicherung, Entwürfe und Reflexionsabschluss

AUREN Pocket unterscheidet klar zwischen dauerhaft lokal gespeicherten Daten und sitzungsbezogenen Eingaben:

- **Gespeicherte Reflexionen (dauerhaft browser-lokal):** Sobald Du eine Reflexion ausdrücklich speicherst, wird sie dauerhaft lokal im Speicher Deines Browsers (`localStorage`) abgelegt und steht im Reflexionsarchiv sowie für bewusste Exporte und AUREN-Übergaben bereit.
- **Vorhandene dauerhafte Entwurfs- bzw. Zwischenstandsspeicherung:**
  - **WORT-Prinzip:** Ein begonnener Entwurf wird lokal im Browser gespeichert (`auren_wort_draft_v1`), bis Du ihn speicherst oder zurücksetzt.
  - **Thought Engineering:** Der aktive 30-Tage-Journey-Zustand einschließlich laufender Eingaben und 24-Stunden-Timer wird lokal über Autosave sowie manuelles **Zwischenstand speichern** dauerhaft im Browser gehalten (`auren_thought_engineering_journey_v1`).
- **Sitzungsbezogene Entwürfe und ihre Grenzen:** In den übrigen Reflexionsmodulen (wie Tägliches Einchecken, Gedanken-Journal, ACR-Reflexion, Reflektieren mit System, Konsequenzen-Kompass und Einfluss-Formel) bleiben ungespeicherte Eingaben innerhalb der laufenden Sitzung erhalten, wenn Du zwischen Modulen wechselst, Browser-Zurück/Vorwärts nutzt, über das Logo zum Dashboard zurückkehrst oder Sprache bzw. Darstellung wechselst. Es gibt jedoch **kein allgemeines dauerhaftes Autosave** über alle Module hinweg: Beim Neuladen der Seite oder Schließen des Browsers bzw. Tabs gehen nicht gespeicherte sitzungsbezogene Entwürfe verloren.
- **Einheitlicher Reflexionsabschluss und neue unabhängige Reflexionen:** Die eigenständigen Reflexionsmodule (**ACR-Reflexion**, **Reflektieren mit System**, **WORT-Prinzip**, **Konsequenzen-Kompass** und **Einfluss-Formel**) zeigen nach dem Speichern eine klare Abschlussbestätigung und bieten eine ausdrückliche Aktion, eine **neue, unabhängige Reflexion** zu beginnen — ohne den zuvor gespeicherten Eintrag zu überschreiben oder zu löschen und ohne versehentliche Duplikate zu erzeugen. **Tägliches Einchecken** und **Gedanken-Journal** behalten ihre tagesbezogene Logik; **Thought Engineering** behält seine 30-Tage-Reise- und 24-Stunden-Regeln.

---

## 3. Orientierung: Welches Modul passt zu meiner Situation?

| Wenn Du gerade … | Geeigneter Einstieg |
|---|---|
| kurz bei Dir selbst einchecken möchtest | **Tägliches Einchecken** |
| einen Gedanken frei festhalten oder vertiefen möchtest | **Gedanken-Journal** |
| einen kurzen externen Denkimpuls suchst | **LeetTime-Reflexion** |
| aus einer reaktiven oder triggernden Situation heraustreten möchtest | **ACR-Reflexion** |
| eine komplexe Situation umfassend durchdenken möchtest | **Reflektieren mit System** |
| Verbindung, Kommunikation oder Beziehung reflektieren möchtest | **WORT-Prinzip** |
| die Folgen einer Entscheidung aus mehreren Zeithorizonten betrachten möchtest | **Konsequenzen-Kompass** |
| Deinen tatsächlichen Einfluss und Handlungsspielraum betrachten möchtest | **Einfluss-Formel** |
| über 30 Tage bewusst mit einem Gedanken arbeiten möchtest | **Thought Engineering** |
| frühere Reflexionen suchen oder sichern möchtest | **Reflexionsarchiv** |
| ausgewählte Inhalte für ein Gespräch mit AUREN vorbereiten möchtest | **AUREN-Übergabe** |

Diese Tabelle ist eine Orientierungshilfe, keine feste Reihenfolge. Du kannst die Module unabhängig voneinander nutzen.

---

# 4. Navigation und Grundstruktur

AUREN Pocket gliedert die Funktionen in drei Bereiche.

## ALLTAG & IMPULSE

1. Dashboard
2. Tägliches Einchecken
3. Gedanken-Journal
4. LeetTime-Reflexion

## REFLEXION & ENTWICKLUNG

5. ACR-Reflexion
6. Reflektieren mit System
7. WORT-Prinzip
8. Konsequenzen-Kompass
9. Einfluss-Formel
10. Thought Engineering

## HISTORIE & ÜBERGABE

11. Reflexionsarchiv
12. AUREN-Übergabe

Die gleiche grundlegende Informationsarchitektur steht auf Desktop und Mobilgeräten zur Verfügung.

Zusätzlich unterstützt AUREN Pocket:

- **Browser-Zurück und -Vorwärts:** Du kannst zwischen zuletzt besuchten Modulen (einschließlich Dashboard) mit den gewohnten Browser-Schaltflächen wechseln. Aktive Reflexionsentwürfe bleiben innerhalb der laufenden Sitzung erhalten (für nicht dauerhaft gespeicherte Entwürfe jedoch nicht über ein Neuladen oder Schließen des Browsers hinaus); Sprachwechsel, Darstellungswechsel, aufklappbare Hinweise und einzelne Reflexionsschritte erzeugen keine unnötigen Verlaufseinträge.
- **AUREN-Pocket-Logo als Dashboard-Einstieg:** Ein Klick oder Tippen auf das **AUREN-Pocket-Logo** in der Desktop-Seitenleiste, im mobilen Header oder im mobilen Navigationsmenü führt direkt zurück zum Dashboard — ohne Reload und ohne Verlust Deiner laufenden Sitzungseingaben.

---

# 5. Dashboard

Das Dashboard ist die zentrale Übersicht von AUREN Pocket.

Es verbindet:

- Deinen Einstieg in die einzelnen Reflexionsmodule;
- den aktuellen Tages- bzw. Fokusimpuls;
- vorhandene Eintrags- und Abschlussinformationen;
- die **MASTER-REFLEXION „Reflektieren mit System“**;
- die Local-First- und Privatsphäre-Hinweise.

Die Grundhaltung des Dashboards lautet:

> Tritt einen Schritt zurück. AUREN interpretiert nicht, entscheidet nicht und belehrt nicht. Hier findest Du Werkzeuge, um Deinen eigenen Geist strukturiert zu klären.

Wenn Du noch nicht weißt, welches Werkzeug Du benötigst, ist das Dashboard der beste Ausgangspunkt.

---

# 6. Tägliches Einchecken / Daily Check-In

## Zweck

Das tägliche Einchecken ist eine kurze Standortbestimmung im gegenwärtigen Moment.

Du betrachtest unter anderem:

- körperliche Energie;
- geistigen Fokus;
- emotionale Stimmung;
- ein bewusst gewähltes Fokusthema;
- Deine aktuelle Zustandswahrnehmung;
- Deine bewusste Absicht für den Tag.

Die drei Zustandsdimensionen werden auf einer Skala von 1 bis 10 erfasst und durch beschreibende Orientierungstexte ergänzt.

## Geeignet für

- einen bewussten Tagesstart;
- eine kurze Zwischenbilanz;
- das Wahrnehmen von Energie und Aufmerksamkeit;
- das Festhalten eines aktuellen Fokus;
- einen späteren Vergleich im Reflexionsarchiv.

## Speicherung

Ein Check-in wird lokal gespeichert und kann später im Reflexionsarchiv auftauchen oder bewusst in eine AUREN-Übergabe einbezogen werden.

Während einer aktiven Thought-Engineering-Reise kann der Check-in zusätzlich auf den aktiven Denkraum verweisen.

---

# 7. Gedanken-Journal / Thought Journal

## Zweck

Das Gedanken-Journal verbindet einen kuratierten Impuls mit freiem Schreiben.

Du kannst:

- einen philosophischen bzw. reflektierenden Impuls aufnehmen;
- eine dazugehörige Frage beantworten;
- Deine Gedanken frei notieren;
- einen anderen verfügbaren Impuls wählen;
- den Eintrag lokal speichern.

## Geeignet für

- unfertige Gedanken;
- spontane Beobachtungen;
- längeres freies Schreiben;
- die Vertiefung eines einzelnen Impulses;
- regelmäßige persönliche Reflexionspraxis.

AUREN Pocket bewertet Deinen Text nicht.

---

# 8. LeetTime-Reflexion / LeetTime Reflection

## Zweck

LeetTime bietet kurze, kuratierte Reflexionsimpulse zu Leadership, Psychologischer Sicherheit, Systemdenken und verwandten Themen.

Öffentliche LeetTime-Inhalte stammen aus einer ausdrücklich öffentlichen redaktionellen Quelle.

Je nach Eintrag können enthalten sein:

- ein Fokusgedanke;
- mehrere Kern-Reflexionsfragen;
- ein Verweis auf den Originalartikel;
- Navigation zu einer anderen oder zur neuesten verfügbaren LeetTime.

## Deutsch / Englisch

Der **deutsche redaktionelle Originaltext bleibt die kanonische Quelle**.

In der englischen Benutzeroberfläche kann AUREN Pocket für öffentliche redaktionelle Inhalte eine englische Übersetzung bereitstellen. Die Oberfläche macht transparent, ob gerade:

- die Übersetzung;
- das deutsche Original;
- oder bei nicht verfügbarer Übersetzung das deutsche Original

angezeigt wird.

**Wichtig:** Deine persönliche Antwort wird nicht an die redaktionelle Übersetzung übergeben und nicht automatisch übersetzt.

---

# 9. ACR-Reflexion / ACR Reflection

## Zweck

ACR unterstützt Dich dabei, aus unmittelbarer Reaktivität herauszutreten und eine Situation bewusster zu betrachten.

ACR steht für:

1. **Awaken** — wahrnehmen;
2. **Clarify** — klären und trennen;
3. **Realign** — bewusst neu ausrichten.

Vor den drei ACR-Phasen erhält die Reflexion einen Arbeitstitel bzw. Ausgangspunkt.

## Typische Reflexionsbewegung

### Awaken

- Was ist der konkrete Auslöser?
- Was nimmst Du körperlich wahr?
- Welche Reaktivität ist gerade präsent?

### Clarify

- Was ist beobachtbarer Fakt?
- Was ist Interpretation?
- Welche Geschichte oder Annahme ergänzt Dein Denken?

### Realign

- Was ist der kleinste nächste Schritt?
- Was entspricht Deinen Werten?
- Wie möchtest Du bewusst wirken?

## Geeignet für

- Trigger;
- Konfliktmomente;
- emotionale Reaktivität;
- Situationen, in denen Fakt und Interpretation vermischt sind;
- eine bewusste Neuausrichtung nach einem belastenden Moment.

Nach dem Speichern bestätigt die Abschlussansicht die lokale Speicherung; Du kannst von dort aus gezielt eine neue, unabhängige ACR-Reflexion beginnen, ohne den gespeicherten Eintrag zu überschreiben.

---

# 10. Reflektieren mit System / Reflecting with System

## Zweck

„Reflektieren mit System“ ist die **Master-Reflexion** von AUREN Pocket. Sie ist für komplexere Situationen gedacht, die sich nicht sinnvoll auf eine einzelne Frage reduzieren lassen.

Der Prozess umfasst sieben Stufen.

## Die sieben Stufen

### 1. WAHRNEHMEN / NOTICE

Körper- und Situationswahrnehmung.

Du arbeitest unter anderem mit:

- Arbeitstitel;
- äußerer Situation;
- Gedanken;
- Emotionen;
- Körpersignalen.

### 2. VERSTEHEN / UNDERSTAND

Trennung von Fakten und Interpretationen.

Du unterscheidest unter anderem:

- reine Fakten;
- Annahmen und Storys;
- tiefere Sorgen oder Ängste;
- alternative Perspektiven.

### 3. WERTE & BEZIEHUNG / VALUES & RELATIONSHIP

**WORT-Prinzip / WORD Principle**

Leitfrage:

> Wie zeigen sich Wertschätzung, Offenheit, Reliabilität / Resonanz und Transparenz in dieser Situation?

### 4. KONSEQUENZEN / CONSEQUENCES

**Konsequenzen-Kompass / Consequences Compass**

Leitfrage:

> Welche kurz- und langfristigen Wirkungen hat Deine Entscheidung – für Dich und andere?

### 5. EINFLUSS / INFLUENCE

**Einfluss-Formel / Influence Formula**

Leitfrage:

> Wo liegt Dein wirksamster Hebel zwischen Klarheit, Handlungsspielraum, Konsistenz und Beziehung?

### 6. AUSRICHTEN / ALIGN

Übertragung der gewonnenen Klarheit in Handlung.

Du formulierst unter anderem:

- bewusste Wahl oder Entscheidung;
- kleinsten nächsten Handlungsschritt;
- Zeithorizont;
- Gelingenskriterien.

### 7. ABSCHLUSS / COMPLETE

Zusammenfassung und Integration.

Die Reflexion kann lokal gespeichert, als Reflexionsprotokoll weiterverwendet und anschließend über die Abschlussansicht für eine neue, unabhängige Reflexion zurückgesetzt werden, ohne den gespeicherten Datensatz zu überschreiben.

## Geeignet für

- komplexe Führungs- oder Beziehungssituationen;
- Entscheidungen mit mehreren Beteiligten;
- Situationen mit widersprüchlichen Perspektiven;
- wiederkehrende Muster;
- Themen, bei denen Wahrnehmung, Beziehung, Konsequenzen und Handlungsspielraum gemeinsam betrachtet werden sollen.

---

# 11. WORT-Prinzip / WORD Principle

## Zweck

Das WORT-Prinzip ist ein Reflexionskompass für Verbindung, Vertrauen und Wirkung.

Es ist **kein Score, kein Test, kein Diagnoseinstrument und keine automatische Bewertung**.

Die vier Dimensionen sind:

- **W — Wertschätzung**
- **O — Offenheit**
- **R — Reliabilität / Resonanz**
- **T — Transparenz**

## Wertschätzung

Mögliche Perspektiven:

- Wird das Gegenüber als Mensch wahrgenommen?
- Wo wird Achtung sichtbar?
- Wie gehst Du mit Deiner eigenen Position um?

## Offenheit

Mögliche Perspektiven:

- Wofür bist Du tatsächlich offen?
- Was bleibt unausgesprochen?
- Wo kann ein unfertiger Gedanke stehen bleiben, ohne sofort bewertet zu werden?

## Reliabilität / Resonanz

Reliabilität richtet den Blick auf Verlässlichkeit und Konsistenz.

Resonanz richtet den Blick auf Präsenz, Zuhören, Anschlussfähigkeit und die Beziehungsebene.

## Transparenz

Mögliche Perspektiven:

- Sind Absichten und Erwartungen nachvollziehbar?
- Werden Beweggründe sichtbar?
- Wo entsteht unnötige Unklarheit?

## Bewegungslogik

**WORT-Prinzip → ehrlich verbinden → Bewegung I**

Kanonische Akzentfarbe: **#0762d2**

Ein begonnener WORT-Entwurf wird lokal im Browser gespeichert (`auren_wort_draft_v1`), bis Du ihn abschließt oder zurücksetzt. Nach dem Speichern ermöglicht die Abschlussansicht den Start einer neuen, unabhängigen WORT-Reflexion ohne Überschreiben früherer Einträge.

---

# 12. Konsequenzen-Kompass / Consequences Compass

## Zweck

Der Konsequenzen-Kompass erweitert den Blick auf eine Entscheidung über mehrere Wirkungsebenen.

Er verbindet zwei Achsen:

- kurzfristig / langfristig;
- ich / andere bzw. Umfeld und System.

## Vier Perspektiven

1. **Ich · kurzfristig**  
   Unmittelbarer Nutzen, Schwung oder Effekt für Dich.

2. **Ich · langfristig**  
   Langfristige Entwicklung, Belastung, Gewöhnung oder versteckte Kosten.

3. **Andere · kurzfristig**  
   Unmittelbare Reibung, Belastung, Reaktion oder Kosten für Dein Umfeld.

4. **Andere · langfristig**  
   Wirkung auf Vertrauen, Kultur, Beziehungen und Zukunftsfähigkeit des Systems.

Der Kompass erzeugt keine automatische Entscheidung. Er hilft, Konsequenzen sichtbar zu machen.

## Bewegungslogik

**Konsequenzen-Kompass → klar entscheiden → Bewegung II**

Kanonische Akzentfarbe: **#b1b3b4**

Nach dem Speichern bestätigt das Modul die Ablage im lokalen Archiv und bietet den Start einer neuen, unabhängigen Reflexion ohne Überschreiben bestehender Einträge.

---

# 13. Einfluss-Formel / Influence Formula

## Zweck

Die Einfluss-Formel unterstützt Dich dabei, Deinen tatsächlichen Einfluss auf eine Situation differenzierter zu betrachten.

Die vier Hebel sind:

1. **Klarheit**
2. **Handlungsspielraum**
3. **Konsistenz**
4. **Beziehung**

Die Formel wird in AUREN Pocket als Orientierungsmodell dargestellt:

> **Einfluss = Klarheit × Handlungsspielraum (Konsistenz × Beziehung)**

## Fragen hinter den vier Hebeln

### Klarheit

Wie klar sind Ziele, Erwartungen, Rollen und Kriterien?

### Handlungsspielraum

Wie groß ist Dein tatsächlicher Entscheidungs- und Gestaltungsraum?

### Konsistenz

Wie stimmig sind Worte, Werte und Handlungen?

### Beziehung

Wie tragfähig sind Verbindung und Vertrauen zu den Beteiligten?

AUREN Pocket visualisiert daraus ein Einflussprofil. Die Werte sind eine Reflexionshilfe und keine objektive Messung Deiner Wirksamkeit.

## Bewegungslogik

**Einfluss-Formel → bewusst wirken → Bewegung III**

Kanonische Akzentfarbe: **#f89d2d**

Nach dem Speichern bestätigt das Modul die Ablage im lokalen Archiv und ermöglicht eine neue, unabhängige Reflexion ohne Überschreiben bestehender Einträge.

---

# 14. Thought Engineering

## Zweck

Thought Engineering ist eine **30-Tage-Reise für bewusstes Denken**.

Es ist kein Verfahren zur „Korrektur“ angeblich falscher Gedanken und kein therapeutisches Instrument.

## Grundprinzip

Jeder Tag ist ein eigener Denkraum.

Die Reise folgt diesen Regeln:

- ein aktiver Tag zur selben Zeit;
- mindestens 24 Stunden Denkraum pro Tag;
- einzelne Tage können nicht übersprungen werden;
- nach 24 Stunden erfolgt **kein automatischer Fortschritt**;
- der aktuelle Tag bleibt offen, bis Du ihn bewusst abschließt;
- erst die ausdrückliche Fertigstellung öffnet den nächsten Tag;
- auch Tag 30 benötigt den vollständigen Denkraum und einen bewussten Abschluss.

## Pro Tag

Ein Tag kann enthalten:

- öffentlichen redaktionellen Gedanken;
- Reflexionsfrage;
- Feld „Was löst dieser Gedanke bei Dir aus?“;
- Deine Antwort auf die Reflexionsfrage;
- optionalen persönlichen Takeaway.

## Speicherung

Thought Engineering unterstützt:

- lokales Autosave;
- manuelles **Zwischenstand speichern / Save Progress**;
- sichtbaren lokalen Speicherstatus;
- aktiven Journey-Zustand;
- Fortschrittsanzeige;
- bewusste Beendigung der Reise.

Ein Zwischenstand:

- schließt den Tag nicht ab;
- verändert den Timer nicht;
- erhöht den Fortschritt nicht;
- erzeugt keinen abgeschlossenen Archivdatensatz.

Nur bewusst abgeschlossene Denkräume werden als abgeschlossene Thought-Engineering-Einträge archiviert.

## Redaktionelle Übersetzung

Wie bei LeetTime bleibt der deutsche öffentliche redaktionelle Inhalt kanonisch. Eine englische Darstellung kann über die Public Editorial Translation Layer erzeugt werden.

Persönliche Antworten bleiben unverändert und werden nicht automatisch übersetzt.

## Visuelle Identität

LeetTime und Thought Engineering teilen die Emerald-Akzentfamilie.

Kanonisches Hauptgrün: **#10b981**

---

# 15. Reflexionsarchiv / Reflection Archive

## Zweck

Das Reflexionsarchiv ist die lokale Historie Deiner abgeschlossenen Reflexionen.

Du kannst:

- Einträge durchsuchen;
- nach Reflexionstyp filtern;
- Einträge öffnen und betrachten;
- lokale Daten exportieren;
- Daten importieren;
- Einträge bzw. den lokalen Bestand bereinigen.

Das Archiv umfasst je nach vorhandenen Daten unter anderem:

- Check-ins;
- Journal;
- ACR;
- Reflektieren mit System;
- WORT-Prinzip;
- Konsequenzen-Kompass;
- Einfluss-Formel;
- abgeschlossene Thought-Engineering-Denkräume.

## Export und Import

Export und Import helfen Dir, lokale Reflexionsdaten bewusst zu sichern oder zwischen Browser-/Gerätekontexten zu übertragen.

Achte darauf:

- Browserdaten werden nicht automatisch zwischen Geräten synchronisiert;
- ein Export ist daher besonders sinnvoll, bevor Du Browserdaten löschst oder den Browser wechselst;
- ein privates/Inkognito-Fenster ist kein dauerhafter Speicherort.

## Löschen und Bereinigen

### Einzelne Einträge löschen

Vor dem Löschen eines einzelnen Eintrags im Reflexionsarchiv öffnet sich stets ein barrierefreier, zweisprachiger Bestätigungsdialog mit dem Titel des betroffenen Eintrags sowie der ausdrücklichen Wahl zwischen **Abbrechen** (initial fokussiert, auch per `Escape` erreichbar) und **Eintrag löschen**.

Der Dialog enthält dabei immer einen **visuell hervorgehobenen Hinweis** (ruhiger Bernstein-/Ocker-Rahmen mit Warnsymbol):

> Auch eventuell vorhandene ungespeicherte Änderungen an diesem Eintrag werden verworfen.

Für das Löschen einzelner Einträge gilt:

- **Bei Bestätigung:** Der Eintrag wird aus dem lokalen Archiv auf diesem Gerät entfernt, und geöffnete Modulzustände, die direkt an genau diesen gelöschten Eintrag gebunden sind (z. B. dessen Abschlussansicht oder geöffnete Bearbeitung), werden bereinigt.
- **Unabhängige Entwürfe bleiben erhalten:** Nicht mit dem gelöschten Eintrag verbundene, eigenständige ungespeicherte Entwürfe (im selben oder in anderen Modulen) werden nicht verworfen.
- **Bei Abbruch:** Der Archiveintrag sowie alle geöffneten Modulzustände und Eingaben bleiben vollständig erhalten.
- **Bereits zuvor exportierte Kopien bleiben unberührt:** Das Löschen entfernt den Eintrag aus dem aktiven lokalen App-Speicher dieses Browsers. Bereits zuvor erstellte Exporte (JSON-Backups, heruntergeladene Markdown-/JSON-Übergaben oder Kopien in der Zwischenablage) werden dadurch nicht gelöscht; eine forensische Datenlöschung wird nicht garantiert.

### Gesamten lokalen Bestand bereinigen

Das vollständige Löschen aller lokalen Daten im Archiv ist in der Anwendung nicht rückgängig zu machen. Prüfe vor einer umfassenden Bereinigung, ob Du alle benötigten Inhalte zuvor exportiert hast.

---

# 16. AUREN-Übergabe / AUREN Handover

## Zweck

Die AUREN-Übergabe bereitet **bewusst ausgewählte lokale Inhalte** für einen späteren Dialog mit AUREN vor.

Eine Übergabe ist **kein vollständiges Backup**.

Grundprinzip:

> **Pocket transportiert.**  
> **AUREN reflektiert.**  
> **Der Mensch bleibt verantwortlich.**

Nichts wird automatisch an AUREN gesendet. Du erzeugst zunächst lokal ein Übergabedokument und entscheidest selbst, ob und wohin Du es weitergibst.

---

## 16.1 Kurzübergabe / Brief Handover

Die Kurzübergabe eignet sich für einen kompakten Einstieg in einen Dialog.

Du kannst unter anderem festlegen:

- aktuellen Fokus;
- optional das aktuelle emotionale und mentale Befinden aus einem Check-in;
- optional die letzte Journal-Impulsreflexion;
- offene Frage bzw. Kernrätsel;
- gewünschten Dialogfokus.

Mögliche Dialogfoki sind beispielsweise:

- Klarheit;
- Entscheidungsfindung;
- Werte-Abgleich;
- Perspektivwechsel;
- Aktionen planen;
- innere Blockade.

Die Kurzübergabe ist bewusst schlank und ersetzt keine ausführliche Reflexionsübergabe.

---

## 16.2 Reflexionsübergabe / Reflection Handover

Hier kannst Du gezielt abgeschlossene Reflexionen zusammenstellen.

Auswählbare Reflexionstypen umfassen:

- Check-ins;
- ACR;
- Journal;
- Thought Engineering;
- WORT-Prinzip;
- Konsequenzen-Kompass;
- Einfluss-Formel;
- Reflektieren mit System.

Zusätzlich kannst Du den Zeitraum bestimmen:

- letzte 7 Tage;
- letzte 30 Tage;
- gesamter Bestand;
- manuelle Auswahl konkreter Einträge.

Damit lässt sich ein Gespräch mit AUREN auf genau die Inhalte begrenzen, die Du bewusst teilen möchtest.

**Auswahlkonsistenz:**

- Einträge, die Du im Reflexionsarchiv löschst, werden automatisch aus AUREN-Übergabe-Auswahlen, Vorschauen und neu erzeugten Exporten entfernt.
- Eine bewusst geleerte manuelle Auswahl bleibt erhalten: AUREN Pocket wählt weder nach dem Abwählen aller Einträge noch nach dem Löschen des letzten manuell gewählten Eintrags automatisch alle übrigen Reflexionen aus.

---

## 16.3 AUREN-Kontextpaket / AUREN Context Package

Das Kontextpaket ist die umfassendste Übergabeform.

Es kann enthalten:

### AUPF

Arbeitspräferenzen, Führungsstil und User-Profile-Kontext.

AUPF kann:

- als Text eingefügt;
- als `.txt`- oder `.md`-Datei geladen;
- optional lokal gespeichert

werden.

### ALIF

Leadership Intent bzw. Führungs-Intention und Entwicklungsrichtung.

ALIF kann ebenfalls:

- als Text eingefügt;
- als `.txt`- oder `.md`-Datei geladen;
- optional lokal gespeichert

werden.

### Pocket-Reflexionen

Optional können Reflexionsinhalte aus dem lokalen Bestand einbezogen werden.

Dafür steht ein Zeitfenster von:

- 7 Tagen;
- 30 Tagen;
- gesamtem Bestand

zur Verfügung.

---

## 16.4 AAC — optionales Access Credential

AUREN Pocket kann ein AAC lokal hinterlegen und es **nur auf ausdrückliche Auswahl** in eine Übergabe aufnehmen.

Wichtig:

- Pocket führt keine autoritative Gültigkeitsentscheidung über das AAC durch;
- Gültigkeit und Autorisierungsstatus werden erst durch AUREN geprüft;
- ein AAC ist ein Zugriffs-Credential und sollte vertraulich behandelt werden;
- nimm es nur in eine Übergabe auf, wenn es für den Zielkontext tatsächlich benötigt wird.

---

## 16.5 Vorschau und Ausgabe

Die AUREN-Übergabe wird vor der Weitergabe lokal als Dokumentenvorschau dargestellt.

Du kannst das erzeugte Paket:

- in die Zwischenablage kopieren;
- als Markdown-Datei (`.md`) herunterladen;
- als JSON-Datei (`.json`) herunterladen.

Damit eignet sich die Übergabe sowohl für einen menschlich lesbaren Dialogkontext als auch für strukturierte Weiterverarbeitung.

---

# 17. Öffentliche Inhalte und KI-Übersetzung

AUREN Pocket trennt konsequent zwischen:

1. **öffentlichen redaktionellen Inhalten** und
2. **persönlichen Reflexionsdaten**.

Für LeetTime und Thought Engineering kann die englische Benutzeroberfläche eine serverseitige Übersetzung des öffentlichen deutschen Originalinhalts anfordern.

Dabei gilt:

- der Client übermittelt nur die Kennung des öffentlichen Inhalts und den Feed-Typ;
- der Server löst den dazugehörigen öffentlichen deutschen Quelltext selbst auf;
- nur dieser öffentliche redaktionelle Inhalt darf für die Übersetzung verarbeitet werden;
- keine persönlichen Reflexionen;
- keine Entwürfe;
- keine Archivdaten;
- keine AAC-, AUPF- oder ALIF-Inhalte;
- keine AUREN-Übergaben

werden an die redaktionelle Übersetzung übergeben.

---

# 18. Sprache und eigene Inhalte

AUREN Pocket übersetzt die Bedienoberfläche, nicht Deine persönliche Geschichte.

Wenn Du eine Reflexion auf Deutsch schreibst und danach auf Englisch wechselst:

- bleibt Dein Text Deutsch;
- bleibt Dein aktueller Schritt erhalten;
- bleiben Entwürfe erhalten;
- bleiben Journey- und Timer-Zustände erhalten;
- ändern sich nur die produktkontrollierten Texte der Benutzeroberfläche.

Dasselbe gilt umgekehrt für auf Englisch geschriebene Reflexionen.

---

# 19. Daten zwischen Geräten mitnehmen

Da der lokale Speicher browser- und gerätebezogen ist, solltest Du bei einem Geräte- oder Browserwechsel bewusst exportieren.

Ein sinnvoller Ablauf ist:

1. Im bisherigen Browser benötigte Reflexionen exportieren.
2. Exportdatei sicher auf das Zielgerät übertragen.
3. AUREN Pocket im Zielbrowser öffnen.
4. Export im Reflexionsarchiv importieren.
5. Stichprobenartig prüfen, ob die benötigten Einträge vorhanden sind.
6. Erst danach alte Browserdaten löschen, falls gewünscht.

Eine AUREN-Übergabe ersetzt diesen Sicherungs-/Übertragungszweck nicht.

---

# 20. Privater / Inkognito-Modus

Der private Browsermodus eignet sich für Tests oder bewusst temporäre Nutzung.

Beachte:

- er verwendet einen getrennten lokalen Speicher;
- Daten aus Deinem normalen Browserprofil sind dort nicht automatisch vorhanden;
- beim Schließen des privaten Browserkontexts können lokale Daten verloren gehen.

Wenn Du eine Reflexion aus einem privaten Fenster behalten möchtest, exportiere sie vor dem Schließen.

---

# 21. Was AUREN Pocket nicht tut

AUREN Pocket:

- entscheidet nicht für Dich;
- interpretiert Deine Person nicht autoritativ;
- diagnostiziert nicht;
- ersetzt keine Therapie;
- ersetzt keine professionelle Beratung;
- übernimmt keine Verantwortung für Deine Entscheidungen;
- synchronisiert persönliche Reflexionen nicht automatisch in eine Cloud;
- sendet persönliche Reflexionen nicht automatisch an AUREN;
- übersetzt Deine persönlichen Texte nicht automatisch;
- schließt Thought-Engineering-Tage nicht automatisch ab;
- bietet kein allgemeines dauerhaftes Autosave über alle Reflexionsmodule hinweg (dauerhafte Entwurfs-/Zwischenstandsspeicherung besteht im WORT-Prinzip und in Thought Engineering; andere ungespeicherte Entwürfe gelten nur innerhalb der laufenden Sitzung);
- garantiert keine forensische Löschung und entfernt keine bereits zuvor exportierten Kopien.

---

# 22. Ein möglicher erster Nutzungspfad

Wenn Du AUREN Pocket einem neuen Menschen zeigst, kann dieser Ablauf hilfreich sein:

1. **Speicherhinweis lesen und DE oder EN wählen.**
2. **Dashboard ansehen**, ohne sofort etwas ausfüllen zu müssen.
3. Mit einem **Täglichen Einchecken** beginnen.
4. Anschließend entweder:
   - einen Gedanken im **Gedanken-Journal** festhalten;
   - eine **LeetTime-Reflexion** ausprobieren;
   - bei einem konkreten Thema ein passendes Reflexionsmodul wählen.
5. Im **Reflexionsarchiv** nachvollziehen, was lokal gespeichert wurde.
6. Erst wenn ein Dialog mit AUREN sinnvoll erscheint, bewusst eine **AUREN-Übergabe** erstellen.

AUREN Pocket kann auch vollständig ohne AUREN-Übergabe genutzt werden.

---

# 23. Die Triarchie des Systemic Leadership in AUREN Pocket

AUREN Pocket verwendet drei miteinander verbundene Reflexionsmodelle:

## Bewegung I

**WORT-Prinzip**  
**ehrlich verbinden**  
Farbe: **#0762d2**

## Bewegung II

**Konsequenzen-Kompass**  
**klar entscheiden**  
Farbe: **#b1b3b4**

## Bewegung III

**Einfluss-Formel**  
**bewusst wirken**  
Farbe: **#f89d2d**

Gemeinsame Leitbewegung:

> **ehrlich verbinden – klar entscheiden – bewusst wirken**

Englisch:

> **connect honestly – decide clearly – act consciously**

---

# 24. Weitere visuelle Orientierung

Zusätzlich zur Triarchie verwenden:

- **LeetTime**
- **Thought Engineering**

dieselbe grüne Identitätsfamilie.

Kanonisches Hauptgrün:

**#10b981**

Diese Farben dienen der Wiedererkennung von Modulen. Sie sind keine Bewertung, Ampel oder Aussage über die Qualität einer Reflexion.

---

# 25. Version und About-Bereich

Die sichtbare Versionsinformation führt zum Bereich **Über AUREN Pocket / About AUREN Pocket**.

Dort findest Du unter anderem:

- Produktbeschreibung;
- Local-First- und Privatsphäre-Hinweise;
- aktuelle Version und Release;
- Changelog;
- Release-Historie;
- Nutzungs-, Lizenz- und Copyrightinformationen;
- In-App-Dokumentation (Handbuch und Cheatsheet direkt im Viewer mit DE-/EN-Wechsel);
- weiterführende Links;
- Möglichkeit, den lokalen Speicherhinweis erneut zu öffnen.

Seit dem *Clarity & Accessibility Update* ist AUREN Pocket zudem gezielt für schmale Mobilbildschirme, Tastaturnavigation (inklusive Sprunglink zum Hauptinhalt, Escape-Steuerung und Fokusführung) sowie optionale, aufklappbare Orientierungshilfen in Reflexionsmodulen optimiert.

Aktueller Produktstand dieses Handbuchs:

**AUREN Pocket v1.5.0 — Clarity & Accessibility Update**  
**Stand: 2026-12-13 (Veröffentlicht)**

---

# 26. Nutzung und Rechte

AUREN Pocket ist öffentlich und ohne Registrierung nutzbar.

Für das Produkt gilt nach aktuellem Produktstand:

> AUREN Pocket ist kostenlos nutzbar, aber nicht automatisch frei lizenziert.

Sofern nicht für einzelne Bestandteile ausdrücklich etwas anderes ausgewiesen ist, verbleiben die Rechte an Produkt, Code, Inhalten, Systemen und Gestaltung beim Rechteinhaber.

**© 2026 Stephan A. Davis. Alle Rechte vorbehalten.**

---

# 27. Kurzform zum Weitergeben

Wenn Du AUREN Pocket in wenigen Sätzen erklären möchtest:

> **AUREN Pocket ist ein Local-First-Reflexionsbegleiter.**  
> Es bietet unterschiedliche Werkzeuge für tägliche Selbstwahrnehmung, Gedankenarbeit, systemische Reflexion, Beziehung, Konsequenzen, Einfluss und eine 30-tägige Thought-Engineering-Reise. Persönliche Reflexionen bleiben grundsätzlich im lokalen Browser. Eine Weitergabe an AUREN geschieht ausschließlich bewusst über die AUREN-Übergabe. Pocket strukturiert Reflexion – die Interpretation, Entscheidung und Verantwortung bleiben beim Menschen.

---

## Schlussgedanke

> **Bewusstsein begleitet die Mutigen.**

AUREN Pocket möchte nicht mehr über Dich wissen als Du selbst.  
Es schafft einen strukturierten Raum, in dem Du genauer hinschauen kannst.
