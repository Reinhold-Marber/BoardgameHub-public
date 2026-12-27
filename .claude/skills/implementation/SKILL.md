---
name: implementation
description: Minimalen, auftragsbezogenen Diff mit passenden Tests für genau eine freigegebene Aufgabe erstellen, nur in zugewiesenen Dateien, ohne Commit.
---

# Implementierung

**Zweck/Auslöser:** Aufgabe ist `workflow:in-progress`, Brief vollständig.

**Eingaben:** Brief (Issue, Dateizuständigkeit, Schnittstellen, Akzeptanzkriterien, Prüfungen, Budgetstand).

**Schritte:**
1. Basis festhalten: `git rev-parse --short HEAD`; bei Worktree dessen Pfad.
2. Betroffene Stellen und bestehende Patterns lesen; Tests zum Bereich finden.
3. Kleinste Änderung entwerfen, die alle Akzeptanzkriterien erfüllt.
4. Code + Tests ändern – nur zugewiesene Dateien.
5. Relevante Prüfungen lokal ausführen (Test, ggf. Lint/Typcheck/Build); Exit-Codes notieren.
6. `git diff --stat` und Selbstcheck: nur erlaubte Dateien? keine Debug-Reste? keine Geheimnisse?
7. Übergabe schreiben.

**Ergebnisformat:** Übergabe aus `collaboration.md` inkl. Basis-SHA und Diff-Statistik.

**Qualitätscheck:** Jedes Akzeptanzkriterium einer Änderung oder einem Test zuordenbar.

**Abbruch/Eskalation:** Fehlschlag = Ansatz erreicht das Ziel nicht. Nach Fehlschlag 1 stoppen und berichten; nach Fehlschlag 2 Blocker-Meldung (`.workspace/rules/escalation.md`). Geteilte Datei nötig → Änderungswunsch statt Schreiben.
