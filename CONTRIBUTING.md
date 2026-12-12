# Mitarbeit

## Änderungen

- Jede Änderung geht über einen Branch und einen Pull Request; kein direkter
  Push auf `main`.
- Einmal nach dem Klonen: `script/setup` (aktiviert die Git-Hooks in `.hooks/`).
- Jeder PR baut alle Decks (Check `build`); erst wenn er grün ist, wird gemergt.
  Nach dem Merge deployt derselbe Workflow nach GitHub Pages.

## Issues

Jedes Issue hat einen **Type** (Bug, Feature oder Task), offene Issues haben
genau einen **Progress**-Wert, optional eine **Priority** (Urgent, High,
Medium, Low) und beliebig viele Tags (Labels).

- Bug: verhält sich anders als vorgesehen, auch Regressionen.
  Feature: ändert, was das Produkt kann. Task: alles andere.
- Progress: Needs triage (von außen, noch nicht gesichtet), Accepted,
  Needs info (wartet auf die meldende Person), In progress,
  Needs maintainer (wartet auf Entscheidung oder Freigabe), Blocked (extern).
- Wer Needs info, Needs maintainer oder Blocked setzt, schreibt in einem
  Kommentar, was fehlt.
- Blockiert durch ein anderes Issue: Abhängigkeit „blocked by“ setzen.
- Abgelehnt wird durch Schließen als „Not planned“ oder „Duplicate“, mit
  Kommentar.
- Feldwerte per API nur mit `POST …/issue-field-values` setzen, nie mit `PUT`.
- Neue Issues bekommen ihren ersten Progress-Wert automatisch
  (`.github/workflows/issue-progress.yml`).
