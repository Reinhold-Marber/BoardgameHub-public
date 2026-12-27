---
name: github-planning
description: Einen Auftrag aus Kontextbericht in einen GitHub-Plan (Auftrags-Issue) und sinnvoll abgegrenzte Aufgaben-Issues mit Abhängigkeiten und Parallelstufen zerlegen.
---

# GitHub-Planung

**Zweck/Auslöser:** Kontextbericht liegt vor; Plan soll entstehen bzw. geändert werden.

**Eingaben:** Auftrag, Kontextbericht, `.workspace/config/github-mapping.yaml`, `model-profiles.yaml`, Vorlagen in `.github/ISSUE_TEMPLATE/`.

**Schritte:**
1. Ergebnis und Akzeptanzkriterien des Auftrags schärfen; Nicht-Ziele festhalten.
2. Arbeit in Aufgaben schneiden: je Aufgabe ein prüfbares Ergebnis, ein Implementer, klare Dateizuständigkeit. Kein Issue pro Datei/Test.
3. Abhängigkeitsgraph bilden; Schnittstellen identifizieren, die vor Parallelstart fixiert werden müssen.
4. Parallelstufen ableiten (Stufe 0 = sofort startbar nach Freigabe).
5. Rolle + Modellprofil je Aufgabe aus `model-profiles.yaml` (nur `active`).
6. Prüf- und Integrationspunkte, Risiken, offene Entscheidungen, nötige Freigaben.
7. Orchestrator entscheidet → `github-delivery` schreibt:
   - Auftrags-Issue (`type:order`, Vorlage „Auftrag“): Plan im Body, Kontextbericht als Kommentar.
   - Aufgaben-Issues (`type:feature` oder `type:task`, `workflow:backlog`, Vorlage „Aufgabe“), Aufgabenliste mit `#n` im Auftrags-Issue.
8. Planänderungen: Body aktualisieren + Kommentar „Planänderung: was/warum“.

**Ergebnisformat:** Plan gemäß Abschnitte der Vorlage „Auftrag“.

**Qualitätscheck:** Keine Datei mit zwei parallelen Schreibern? Jede Aufgabe mit Akzeptanzkriterien und Prüfungen? Nur eine Planversion?

**Abbruch/Eskalation:** Fehlende fachliche Entscheidung → gezielte Frage mit Empfehlung. Vor Nutzerfreigabe kein Status über `workflow:backlog`.
