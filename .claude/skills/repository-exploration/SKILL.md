---
name: repository-exploration
description: Gezielte read-only Untersuchung eines Repository-Bereichs - vorhandene Lösungen, relevante Dateien, Tests und Grenzen finden, bevor geplant oder implementiert wird.
---

# Repository-Exploration

**Zweck/Auslöser:** Ein Auftrag berührt Code; vor Planung oder vor einer Aufgabe ist unklar, was existiert.

**Eingaben:** Untersuchungsbereich, konkrete Frage, Code-Stand (Branch + SHA).

**Schritte:**
1. Stand festhalten: `git rev-parse --short HEAD`, `git status --short`.
2. Struktur grob: `git ls-files | head`, Manifestdateien (Build-/Paketdateien), Einstiegspunkte.
3. Gezielt suchen (Grep/Glob nach Begriffen der Frage) statt ganze Verzeichnisse zu lesen.
4. Treffer nur in relevanten Ausschnitten lesen; Tests zum Bereich finden.
5. Lokale Regeln prüfen (`CLAUDE.md`, Linter-/Formatter-Konfig).
6. Ergebnis verdichten.

**Ergebnisformat:** Übergabe aus `.workspace/rules/collaboration.md`; Kern: existiert (Pfad:Zeile) · fehlt · empfohlene Änderungspunkte · offene Fragen.

**Qualitätscheck:** Jede Aussage mit Fundstelle? Stand genannt? Frage beantwortet statt Inventar geliefert?

**Abbruch/Eskalation:** Bereich zu groß → Eingrenzungsvorschlag an Orchestrator. Leeres Repo → genau das melden.
