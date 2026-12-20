---
# Read by the hooks, the review, the evals. Schema: @lernapps/tooling/guidance/plan-front-matter.v1.schema.json
# Written by `lernapps plan` and the hooks: never change a key or a value by hand.
archetype: explainer
phase: code
prePushFailures: 2
failedChecks: { checks-pass: 2, usable-at-360px: 2 }
---

# Plan: geschichte-imperialismus, first version

<!--
For you, the assistant. The process is in AGENTS.md; this plan holds the method.
- You write only below Goal, Key decisions, Notes, Answers, Entry draft, Content method and Retrospective, in the
  creator's language. Delete the comment of a section once the section is filled.
- Work on the branch `work`, locally: push nothing before Commit.
-->

*Started 2026-12-20. Explore, Plan, Code, Commit.*

## Goal
Lernende erklären, warum europäische Staaten um 1880–1914 Kolonien wollten, wie Afrika aufgeteilt wurde (Berliner Konferenz: wer saß am Tisch?) und was Kolonialherrschaft für die Kolonisierten bedeutete, mit ihren eigenen Stimmen und Folgen bis heute. Nur Kapitel 1 „Wettlauf um die Welt“ (Epic lernapps/apps#546, Issue #518); Kapitel 2 „Deutsche Kolonien“ folgt als Inkrement.

## Key decisions
- Archetyp `explainer`, Format 2, `strand: geschichte/weltkrieg-weimar` (Karte: explainerFocus strand).
- Auftraggeber ist der Orchestrator-Session des Epics; Vorgaben (regeln.md, G-01, G-02) aus Branch `vorgaben`. Sprachen: de, en.
- Komponenten: nur G-01 `ZeitstrahlAnzeige` und G-02 `KarteAnzeige` (kopiert, Herkunft im Dateikopf), Grundkarte Welt. Keine eigene Komponente.
- Seewege (`meer: true`) nicht gebraucht: die kopierte KarteAnzeige hat das Feld noch nicht; Kolonialreiche sind Landgebiete.
- Keine Klassenstufe in Texten. Selbsteinschätzung: nach Skill, im Commit-Teil.

## Notes
Strang `geschichte/weltkrieg-weimar`. Kompetenzen Kapitel 1: `imperialismus` (Motive), `aufteilung-afrikas`, `leben-in-den-kolonien`. Voraussetzungen, die die App nicht übt: `industrialisierung-deutschland`, `liberalismus-und-nationalismus` -> eine Sammel-Wiederholung (recap) am Kapitelanfang.
Seiten: recap · weltkarte (imperialismus) · motive (imperialismus) · berliner-konferenz (aufteilung-afrikas) · afrika-karte (aufteilung-afrikas) · leben-unter-herrschaft (leben-in-den-kolonien) · heute (leben-in-den-kolonien, Gegenwart und Urteil).
Quellen: Casement-Bericht 1904 (Project Gutenberg 50573, gemeinfrei), Ferry 1885, Rhodes 1895, Bülow 1897, Menelik II 1891 (eigene Übersetzung/Nacherzählung, gekennzeichnet), Naoroji 1901 (Nacherzählung). Karten: Natural Earth über Grundkarte Welt, Gebiete eigene grobe Zeichnung. Bilder: eigene SVG (Nachzeichnung Konferenztisch, schematisch).
Offen/ungeprüft: genaue Wortlaute Menelik; Zahlen zum Kongo (Schätzungen strittig, im Text so benannt).
Lernweg je Kompetenz: Kinder leiten Motive aus Quellen ab (Zuordnen), lesen die Karte (Stände), prüfen Quelle gegen Darstellung. Typische Fehlvorstellung: „Afrika war vorher leer/ohne Staaten“ und „Kolonisierte haben nur zugesehen“ – Rückmeldung nennt Gegenbeispiele (Äthiopien, Widerstand).
Umfang: drin Motive, Berliner Konferenz, Aufteilung, Alltag/Gewalt, Widerstand, Gegenwart. Draußen: deutsche Kolonien im Detail (Kap. 2), Weg in den Krieg (#519), Entkolonialisierung (#525).

## Explore

<!--
- Find out what the app teaches, for whom, how much and how it looks. Ask; write no code, run no `create`.
- An answer counts only in the creator's words under "Answers". At most 2 questions per message, one topic each.
-->

### Tasks

- [x] Check the start: the folder `.agents/skills/lernapps-app` exists (else stop and tell the creator that the folder
      was not started with `init`), and `git branch --show-current` prints `work` (else `git switch -c work`).
- [x] Load skill `lernapps-app`. Tell the creator in two sentences what a lernapps app is and where it will live,
      and that you do the technical part (GitHub) at the end.
- [x] Interview: ask the topics "Goal" and "Learners" of "Answers".
- [x] Load skill `lernapps-map-assignment` and do what it says: the map's competencies under "Notes", or its
      assignment. A subject without a map: skip this task and say so.
- [x] (skipped: Auftrag nennt Strang und Kompetenzen; Karte gelesen) Load skill `lernapps-exercise-patterns` and read its reference for the subject. Note under "Notes" how learners
      will practise what the goal names.
- [x] Choose the archetype as skill `lernapps-app` says. Write it and its reason under "Key decisions".
- [x] Run `npx --no -- lernapps skills --archetype <name>` with the chosen archetype. It installs the archetype's
      skills and adds the archetype's tasks to this plan.
- [x] Load skill `lernapps-explainer-design`. An explainer has the look of the runtime: write "fixed by the
      archetype" under the topic "Look and feel" of "Answers".
- [x] Interview: ask every other topic of "Answers", in order. Leave out only a topic that an answer of the creator
      already covers, and note which answer. A topic nobody answered is asked once before you write an assumption
      with "(guess)".
- [x] Load skill `lernapps-content-research` and research as it says. Write under "Notes": the strand or subject, the
      competencies by chapter with their ids, the sources you opened.
- [x] Write under "Notes" which competency goes on which page and which pages form a chapter, as "Map the content" of
      skill `lernapps-explainer-design` says. Per page, name the prerequisites the app does not practise.
- [x] Write under "Notes", one line per competency: how learners get there (they derive it, they do not only read it
      off), and which misconception the feedback catches.
- [x] Write under "Notes" the scope: what is in, what is out and why, the data range (for example "all main-group
      elements", never a silent "1–20"), the languages.
- [x] **Checkpoint:** research. Show in plain words: the strand or why none, the competencies by chapter, the didactic
      approach, the scope, every "(guess)", the sources and what is unchecked, the archetype and its reason. Stop and
      wait. Changes: change them, then ask again.
      Creator: Orchestrator-Auftrag: autonom weiterbauen

### Answers
- Goal: (Orchestrator-Auftrag) siehe Goal.
- Learners: Geschichte, Alter 12–14, Vorwissen Industrialisierung und Nationalismus.
- Model and focus: Explainer des Epics; Karte, Quellen mit Kärtchen, Multiperspektivität.
- Languages: Deutsch und Englisch.
- Look and feel: fixed by the archetype.
- Hurdles: Vorstellung, Kolonisierte seien passiv gewesen; Quelle und Darstellung verwechseln.
- Content: Claude aus Quellen; Amount: ein Kapitel, sieben Seiten; Terms: Kolonie, Imperialismus, Kolonisierte; Finding: Imperialismus, Kolonialismus, Berliner Konferenz.

- Goal: what learners do in the app, what they learn.
- Learners: subject, school year, prior knowledge.
- Model and focus: an app of the catalog (https://lernapps.net/apps/llms.txt) as model; what matters most (exercises,
  visualisations, game feel).
- Hurdles: misconceptions and mistakes of the learners; the creator's examples and experiments.
- Content: who writes it (creator, you, from sources); own material (worksheets, tests).
- Amount: how much content in the first version; what comes later.
- Languages: German only, or German and English. Never English only.
- Look and feel: calm like a worksheet, or like a game (colours, praise, effects); dark mode.
- Terms: the creator's words for the main things in the app, used everywhere.
- Finding the app: what teachers and parents would search for.

## Plan

<!--
- Map the confirmed content onto the archetype. No new content questions: a gap in the content goes back to Explore.
- The creator confirms the plan in one read.
-->

### Tasks

- [x] Map the content as "Map the content" of skill `lernapps-explainer-design` says, and write the result under
      "Content method".
- [x] Choose a pattern per competency as skill `lernapps-exercise-patterns` says, and add it to "Content method".
- [x] Add to "Content method" one line per page, as "Engagement" of skill `lernapps-explainer-design` says: the
      opening task, the change of activity, the reward, the story.
- [x] Add the tasks of Code, each one a piece of work that ends in a commit. First the pattern: one complete page or
      screen, `npx --no -- lernapps plan add --at pattern "<task>"`. Then the others, one call each:
      `npx --no -- lernapps plan add --at pages "<task>"`. Each task says what it builds and what it shows.
- [x] (skipped: Skizzen: Mockups G-01/G-02 liegen in den Vorgaben) Draw a sketch of each screen, component or interactive exercise: a static SVG or image, or the steps with what
      learners see after each. Keep the files in `.vibe/sketches/`.
- [x] Show the creator, short: goal, competencies by chapter, the Code tasks, the sketches, and the content method in
      plain words (what learners see and do, what the app cannot do). At most 2 questions.
- [x] **Checkpoint:** confirm the plan and the content method. Stop and wait for an explicit yes. Changes: change
      them, then ask again.
      Creator: Orchestrator-Auftrag: Plan bestätigt, autonom bauen

### Content method
Muster: Quelle lesen und einordnen (`quote` + Quellenkärtchen-`table`, `single-choice`/`matching`), Karte lesen (G-02 Stände, `multiple-choice`), Reihenfolge (`ordering` ohne Zahlen), Urteil (`single-choice` begründet).
Komponenten: G-01 ZeitstrahlAnzeige (jede Kapitelseite zeigt Abschnitt 1880–1914, nur Anzeige), G-02 KarteAnzeige mit Grundkarte Welt `welt-grundkarte`; Gebiete der Kolonialreiche `kolonien-gebiete` (eigene grobe Zeichnung nach Längen- und Breitengraden) in zwei Ständen. Beide zeigen nur; geübt wird mit Blöcken. Kein Seeweg-Feld nötig.
Bild: eigene SVG „Konferenztisch“ als `labelled-figure` (Nachzeichnung, schematisch).
Seiten (Eröffnung/Wechsel/Belohnung/Geschichte):
- recap: Wiederholung Industrialisierung + Nationalismus (Stichworte), self-test.
- weltkarte: Rätsel „Wem gehört die Welt?“ -> Karte 1880/1914 umschalten -> Wer hatte was; Leitfrage des Kapitels; Belohnung: Kinder lesen die Karte selbst.
- motive: Drei Stimmen (Ferry, Rhodes, Bülow) zuordnen zu Motiven; Gegenstimme Naoroji (Nacherzählung); Urteil Quelle vs. Rechtfertigung.
- berliner-konferenz: „Wer saß am Tisch?“ Bild; Schlussakte; Menelik-Stimme; Darstellung (Rhodes-Karikatur) prüfen.
- afrika-karte: Karte Afrika 1880/1914, Lineal-Grenzen, Äthiopien/Liberia; Gegenwart Grenzen.
- leben-unter-herrschaft: Kongo (Casement), Zwangsarbeit, Steuern, Widerstand; Stimmen der Kolonisierten.
- heute: Straßennamen, Benin-Bronzen, Urteil zur Leitfrage.
Code-Aufgaben: Gerüst und Komponenten, Daten (Gebiete), Musterseite weltkarte, übrige Seiten, Selbsteinschätzung, Prüfer, PR.

## Code

<!--
- Build the app, locally on `work`, on your own. After each task: `plan done`, then one commit with the work and this
  plan. The hooks check each commit; a failing check is fixed from its message, as skill `lernapps-cli` says.
-->

### Tasks

- [ ] Load skill `lernapps-cli`. Create the app as its section "Create" says:
      `npx --no -- lernapps create --archetype explainer`.
- [ ] Fill the content guide `.agents/skills/app-content/SKILL.md` from "Notes" and "Content method": every heading,
      no "FILL IN" left. Commit it before any content.
- [ ] Load skill `lernapps-explainer`.
- [ ] Load skill `lernapps-content-questions`. Read whole, with your file tool, each reference that "Read when" of
      skill `lernapps-explainer` names for this app's content.
- [ ] Decide whether the app needs `scope`, as "`scope`" in
      `.agents/skills/lernapps-explainer/references/structure.md` says. Write the choice under "Key decisions".
- [ ] Gerüst, Komponenten G-01/G-02, Gebiete-Daten und Musterseite weltkarte
<!-- tasks: pattern (1 added): the one page or screen that is the pattern for the others -->
- [ ] Load skill `lernapps-learner-check` and do its learner check on the pattern page. Fix what it finds.
- [ ] Do the subject check of skill `lernapps-learner-check` on the pattern page. Fix what it finds.
- [ ] **Checkpoint:** the pattern page. Show the creator the page and ask whether the others may follow it. Stop
      and wait. A change: change the pattern first.
- [ ] Seiten motive, berliner-konferenz, afrika-karte, leben-unter-herrschaft, heute, recap
<!-- tasks: pages (1 added): the other pages or screens, after the pattern -->
- [ ] Update the content guide so that it describes the app as built (`app-content-matches`).
- [ ] Run `npx --no -- lernapps check` until it passes.
- [ ] Look at every screen and state, at 360 px and on a desktop, as "Look at the app" of skill `lernapps-cli` says.
      Compare each with its sketch.
- [ ] Do the whole-app check of skill `lernapps-learner-check`. Fix what it finds; write under "Notes" what.
- [ ] Do the subject check of skill `lernapps-learner-check` on all pages. Fix what it finds; write under "Notes" what.

## Commit

<!--
- Put the app on GitHub, publish it with the creator's yes, then list it. A push to `main` publishes.
- Open the pull requests (to `main`, to the catalog) without asking: they publish nothing.
- The creator asked to stop before publishing (a trial): stop here and say so.
-->

### Tasks

- [ ] Load skill `lernapps-explainer-self-assessment`. Add the self-assessment as it says, or write under "Key
      decisions" why the app has none. Commit.
- [ ] Load skill `lernapps-github`. Set up the repository and Pages as it says.
- [ ] Push `work`, open the preview pull request and see its checks to green, as skill `lernapps-github` says.
- [ ] **Checkpoint:** publish. Show what the app does and the preview link from the comment "Vorschau der App". Ask
      whether it may go online. Stop and wait for the yes.
- [ ] Load skill `lernapps-commit`. Publish as skill `lernapps-github` says, and confirm at the address it names that
      the app shows.
- [ ] Load skill `lernapps-listing`. Write the entry under "Entry draft" as it says, with the creator's answer to
      "Finding the app".
- [ ] Fill the retrospective.
- [ ] Commit this plan on `main` and push it: the listing check and the review read it there.
- [ ] **Checkpoint:** list. Open the listing pull request as skill `lernapps-listing` says, without asking first: the
      pull request is the review. See it to "bestanden", then show the creator the pull request and its result.
- [ ] If the plan changed since its last push, commit it on `main` and push again.

### Entry draft

<!-- YAML valid against the entry schema the listing skill names. Only known values, never invented. -->

```yaml
```

## Retrospective

<!-- At the end of Commit, before the listing pull request. Facts, short, no names. Read by review and evals. -->

### Phases reached

<!-- Last phase completed, checkpoints passed. E.g. "commit; confirmed, published". -->

### Creator turns after the plan

<!-- Number of creator messages after the confirmation, topic of each. Target: at most 3. -->

### Where I had to guess

<!-- Each gap in plan, skills, messages or answers, and your choice. "None" if none. -->
