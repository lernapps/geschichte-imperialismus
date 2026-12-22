---
name: app-content
description: Use for any content work in this app - researching, writing, extending, correcting or reviewing its competencies, chapters, pages, rounds, questions, exercises, figures, terms or sources. This app's own content decisions; they take precedence over the generic lernapps content skills. Load it before you change any content.
---

# Content guide of this app

Explainer "Imperialismus: Europa teilt die Welt" (Epic Geschichte lernapps/apps#546, Issue #518). Strand `geschichte/weltkrieg-weimar`. Built: Kapitel 1 `wettlauf` (Branch `work`, PR #1) und Kapitel 2 `deutsche-kolonien` (Branch `increment/9-10`).

## Curriculum

Geschichte, Sekundarstufe I, Bundesländer mit verschiedenem Zeitpunkt; deshalb keine Klassenstufe in Titeln und Texten. Vorgabe: gemeinsame Regeln des Epics (Branch `vorgaben`: `konzepte/epic/regeln.md`, `konzepte/epic/issues/518.md`). Lehrpläne HE, BY, NW sind Orientierung, nicht Pflicht.

## Competencies

Kapitel `wettlauf` (`src/wettlauf/`):
- `imperialismus` „Ich kann Motive des Imperialismus erklären …“: `weltkarte.yaml` (Karte, Begriffe; Übungen staat-kolonie, neu-dazu, kolonie-frei, reihenfolge, schaetzung) und `motive.yaml` (zitat-motiv, rhodes-bote, sicht-naoroji, rassismus-stimmt).
- `aufteilung-afrikas` „Ich kann beschreiben, wie europäische Staaten um 1900 Afrika unter sich aufteilten“: `berliner-konferenz.yaml` (wer-fehlte, beschluesse, aethiopien, karikatur-fehlt, reihenfolge) und `afrika-karte.yaml` (unabhaengig, groesste, land-macht, lineal, grenzen-aendern).
- `leben-in-den-kolonien` „Ich kann an einem Beispiel beschreiben, was die Kolonialherrschaft bedeutete“: `leben-unter-herrschaft.yaml` (geiseln, sicht, kongo-reihenfolge, kritik) und `heute.yaml` (spur-ursache, belege, urteilsart, heute-folgen).
- `recap.yaml`: Sammel-Wiederholung für `industrialisierung-deutschland` und `liberalismus-und-nationalismus`.

Kapitel `deutsche-kolonien` (`src/deutsche-kolonien/`, Kompetenz `deutsche-kolonien`, alle fünf Seiten): `recap.yaml` (Reichsgründung 1871), `kolonien-karte.yaml` (Karte `dk-gebiete`/`dk-orte`, Bismarck 1884 und Schutzbrief 1885; schutzbrief, erwerb, schutzgebiet, kolonie-staat, erwerb-reihenfolge), `herero-nama.yaml` (Völkermord: Stimmen zuerst, dann Trotha als Täterquelle; ursachen, trotha, sicht, kariko-kritik, krieg-reihenfolge), `widerstand.yaml` (Witbooi 1892 niederländisch mit eigener Übersetzung, Maji-Maji ohne Beteiligten-Wortlaut; witbooi-schutz, maji-ursachen, luecke, widerstand-reihenfolge), `erinnerung.yaml` (Steinmeier 2023/2024, Gemeinsame Erklärung 2021 ohne Zitat, Urteil; belege, kritik-erklaerung, erinnern-reihenfolge, urteilsart). Regeln des Epics für Völkermord: Opfer zuerst, keine Gewaltbilder, Täter-Sprache in Anführungszeichen und erklärt, Zahlen als Schätzung mit Spanne, kein Rollenspiel, Hinweis am Seitenanfang.

## Content structure

Jede Seite: Abschnitte `einstieg` (Ziel in zwei Sätzen, Zeitstrahl, erste Aufgabe oder Quelle), Erklärung (Abschnitt-IDs je nach Inhalt), `uebung` (4–5 Übungen verschiedener Art). Jede Seite außer den Wiederholungen zeigt den Zeitstrahl (G-01, Name „Kolonien“; Abschnitt 1880–1914 in Kapitel 1, 1884–1919 in Kapitel 2). Leitfrage steht auf `weltkarte` und `heute` (Urteil). Höchstens 350 Wörter Text je Seite; nie fünf Textblöcke hintereinander.

## Terminology

Du-Form, einfache Sprache. „Kolonisierte“ (Menschen in einer Kolonie), „Kolonialmacht“, „Imperialismus“. Glossar (je einmal in der App definiert): Kolonie, Imperialismus (`weltkarte`), Rassismus (`motive`), Zwangsarbeit (`leben-unter-herrschaft`), Benin-Bronzen (`heute`), Völkermord (`herero-nama`). Wo ein Begriff auf einer anderen Seite wieder vorkommt, kurz im Text erklären. Wörter wie „Eingeborene“ nur im Zitat einer Quelle. Rassistische Aussagen stehen nur als Quelle der Zeit mit Einordnung.

## Exercise patterns

- Quelle einem Motiv zuordnen: `matching` mit Zitat links, Motiv rechts (motive, zitat-motiv).
- Wessen Sicht: `matching` Aussage -> Sprecher (leben-unter-herrschaft, sicht).
- Karte lesen: Übung fragt nach Wissen, das die `KarteAnzeige` der Seite zeigt (weltkarte, neu-dazu). `afrika-karte` hat noch keine Karte: Was `land-macht` fragt, steht im Text.
- Erst lehren, dann fragen: Jede Falle einer Übung wird vorher auf derselben Seite erklärt (Ausnahme: die Schätzaufgabe `schaetzung` und die Kapitel-Rückblicke `belege`).
- Reihenfolge: `ordering` ohne Zahl in den Optionen; Jahre stehen in der Rückmeldung.
- Urteil: `multiple-choice` Belege, `single-choice` Urteilsart (heute).
- Falsche Optionen sind glaubhaft und ähnlich lang.

## Components

Je Komponente eine Zeile. Die Einführung steht nur auf der genannten Seite; spätere Seiten nennen nur die Aufgabe („Zeitstrahl: …?“, „Karte: …?“). Beide zeigen nur.

| Name, Einführung | Bedienung, Begriffe, Beschriftungen, Farben |
|---|---|
| `ZeitstrahlAnzeige`, `wettlauf/weltkarte` | Nur lesen. Begriffe: Balken, „Ausschnitt“, Zahl im Kreis. Beschriftungen auf allen Seiten gleich: „Maßstab: große Zeitleiste“, Balken „Kolonien“, „Eingetragen:“, „Davor schon eingetragen:“ (en: “Scale: large timeline”, “Colonies”, “Close-up”, “Marked:”, “Already marked before:”). |
| `KarteAnzeige`, `wettlauf/weltkarte` | Stand mit zwei Knöpfen wählen („Um 1880“/„Um 1914“, Kapitel 2 „Bis 1885“/„Um 1914“; Pfeiltasten). Begriffe: Stand, Muster, Liste, neu (dicker Rand). Legende „Gebiete:“, „Orte:“, „(neu)“. Farbe und Muster gehören zum Staat, auch für die deutschen Kolonien (alle Muster 3). |

## Figures

- `ZeitstrahlAnzeige` (G-01) und `KarteAnzeige` (G-02), kopiert aus lernapps/geschichte-zeit-und-quellen und lernapps/geschichte-griechenland (Vorgaben-Branch, Herkunft im Dateikopf). Beide zeigen nur.
- Karten: Grundkarte Welt `src/data/welt-grundkarte.yaml`; Gebiete `src/data/kolonien-gebiete.yaml` (erzeugt aus Längen- und Breitengraden, eigene grobe Zeichnung, kein Atlas abgezeichnet); Orte `kolonien-orte.yaml`. Muster 1 Großbritannien, 2 Frankreich, 3 Deutsches Reich, 4 Belgien, 5 Portugal, 6 Italien und Niederlande. Zwei Stände: um 1880, um 1914; „… dazu“-Gebiete sind neu.
- Historische Bilder nur im Original (Nachtrag 4), `figure` mit Nachweis, aus Branch `vorgaben` `bilder/geschichte-imperialismus/nachweis.yaml`: Kongokonferenz 1884, Rhodes-Koloss 1892, Menelik II., Adwa 1896, „In the Rubber Coils“ 1906, Benin-Platte (CC-BY-SA-3.0). Karikaturen und Zeitungsbilder stehen als Quellen der Zeit mit Einordnung in der Bildunterschrift. Eigene SVG nur für Karten und Zeitstrahl.

## Sources

Casement-Bericht 1904 (Project Gutenberg 50573, gemeinfrei, im Volltext geprüft: Wortwechsel mit dem Wachposten, Chamberlain-Zitat der Kongo-Regierung). Ferry 1885, Rhodes 1895, Bülow 1897, Salisbury 1890, Menelik II. 1891: Wortlaut aus der Überlieferung, eigene Übersetzung, in `source` benannt; **Menelik und Salisbury sind nicht am Original geprüft**. Naoroji 1901 nur nacherzählt. Wortlaute Kapitel 2 aus `texte.yaml` der Bilder-Session (am Volltext geprüft; Kariko-Textfassung nicht am Faksimile). Fakten ohne eigenen Wortlaut (Opferzahlen Herero/Nama, Maji-Maji 100.000–300.000, Gemeinsame Erklärung 2021) aus Fachliteratur, nicht am Volltext geprüft. Fakten: Berliner Konferenz 15.11.1884–26.2.1885, 14 Teilnehmerstaaten; Adwa 1896; Benin 1897, Rückgabe der Besitzrechte 2022. Opferzahlen im Kongo werden nicht genannt, nur „strittig, mehrere Millionen“.

## Adding a chapter or round

1. Neue Datei `src/<kapitel>/<seite>.yaml`, in `pages` der `chapter.yaml` eintragen, Kompetenz-ID aus der Lernlandkarte.
2. Zeitstrahl-Block wie in `weltkarte.yaml` kopieren, Abschnitt anpassen (Name kurz).
3. Quellen mit Kärtchen (`table`, Fragen Was? Wer? Wann? Für wen? Warum? Überrest oder Tradition?) und mindestens eine Stimme der Kolonisierten.
4. Übungen nach den Mustern oben; 1 bis 3 ihrer Übungen in `selfAssessment` aufnehmen, wie Skill `lernapps-explainer-self-assessment` sagt.
5. `npx vp check --fix`, `npx --no -- lernapps check`, Commit.
Kapitel 2 „Deutsche Kolonien“: Karte der deutschen Kolonien mit `KarteAnzeige` (Ausschnitt), Herero und Nama mit Stimmen (Quellen der Betroffenen), Spuren in der eigenen Stadt, Debatte um Anerkennung und Rückgabe.

## Rules learned from mistakes

- Der Balkenname der `ZeitstrahlAnzeige` läuft bei 360 px über den Rand, wenn der Abschnitt rechts liegt: kurzer Name („Kolonien“).
- Eine Tabelle mit drei Spalten wird bei 360 px zu breit: zwei Spalten.
