# Agenten

[← Index](../README.md)

Quelle: `.claude/agents/*.md`. Das Modell steht im Frontmatter der jeweiligen Datei. Der Orchestrator kann es je Aufruf überschreiben.

## Übersicht

| Phase | Agent | Modell | Werkzeuge | Schreibt |
|---|---|---|---|---|
| Steuerung | `orchestrator` | Sitzungsmodell | alle | entscheidet und startet Agenten |
| Kontext | `explorer` | haiku | Read, Grep, Glob, Bash | nichts |
| Kontext | `github-context` | haiku | Read, Bash | nichts |
| Kontext | `docs-explorer` | haiku | Read, Grep, Glob | nichts |
| Kontext | `requirements-analyst` | sonnet | Read, Grep, Glob | nichts |
| Kontext | `architecture-analyst` | opus | Read, Grep, Glob, Bash | nichts |
| Kontext | `test-build-explorer` | haiku | Read, Grep, Glob, Bash | nichts |
| Synthese | `context-synthesizer` | sonnet | Read, Grep, Glob, Bash | nichts |
| Planung | `planner` | opus | Read, Grep, Glob | nichts |
| Umsetzung | `implementer` | sonnet | Read, Grep, Glob, Edit, Write, Bash | zugewiesene Dateien |
| Umsetzung | `integrator` | sonnet | Read, Grep, Glob, Edit, Bash | lokaler Integrationsbranch |
| Prüfung | `qa` | haiku | Read, Grep, Glob, Bash | nichts |
| Prüfung | `reviewer` | sonnet | Read, Grep, Glob, Bash | nichts |
| Prüfung | `security-reviewer` | opus | Read, Grep, Glob, Bash | nichts |
| Abschluss | `documenter` | haiku | Read, Grep, Glob, Edit, Write | Doku-Dateien |
| Koordination | `github-delivery` | haiku | Read, Grep, Glob, Bash | GitHub, nach Freigabe Commit und Push |

## Steckbriefe

### Kontextbeschaffung (parallel)

| Agent | Einsatz | Liefert |
|---|---|---|
| `explorer` | Auftrag berührt Code | Bestand mit Fundstellen, Lücken, Änderungspunkte |
| `github-context` | Issues, PRs oder Runs können existieren | Historie, Entscheidungen, Duplikate |
| `docs-explorer` | relevante Doku existiert | Aussagen mit Fundstelle, veraltete Angaben |
| `requirements-analyst` (Modus A) | Anforderungen unklar | Ziel, Kriterien, Nicht-Ziele, Rückfragen |
| `architecture-analyst` | Architektur- oder Schnittstellenfragen | 2–3 Optionen mit Empfehlung |
| `test-build-explorer` | vor der ersten Umsetzung, CI-Fragen | Build-, Test-, Lint-Befehle, Ausgangsfehler |

### Synthese und Planung

| Agent | Einsatz | Liefert |
|---|---|---|
| `context-synthesizer` | nach den Explorern, bei Kontextänderung erneut | Kontextbericht: Fakten mit Quellen, Annahmen, offene Fragen |
| `planner` | nach dem Kontextbericht | Aufgaben, Abhängigkeiten, Dateizuständigkeit, Parallelstufen |

### Umsetzung

| Agent | Einsatz | Grenzen |
|---|---|---|
| `implementer` | genau eine freigegebene Aufgabe | kein Commit, keine Scope-Erweiterung |
| `integrator` | mehrere parallele Ergebnisse | kein Push, keine inhaltlichen Änderungen |

### Prüfung

| Agent | Einsatz | Liefert |
|---|---|---|
| `qa` | nach jeder Umsetzungseinheit | Befehl, Exit-Code, Ergebnis je Prüfung |
| `reviewer` | größere oder riskante Diffs | BLOCKER, IMPORTANT, SUGGESTION |
| `security-reviewer` | Auth, Eingaben, Secrets, Dependencies, CI | Befunde mit Angriffsszenario |
| `requirements-analyst` (Modus B) | komplexe Aufgaben | Kriterien erfüllt oder nicht, mit Beleg |

Ein Agentenreview ist **keine** menschliche Freigabe.

### Abschluss und Koordination

| Agent | Einsatz | Grenzen |
|---|---|---|
| `documenter` | erst nach Dokumentationsfreigabe | nur Doku, keine Commits |
| `github-delivery` | auf Brief mit konkreter Handlung | nie Merge, Force-Push oder Deployment |

## Sonderfälle

- **Externe Recherche:** kein eigener Agent. Bei Bedarf ein `general-purpose`-Agent mit Websuche, Quellen und Datum sind Pflicht.
- **Rollen zusammenlegen:** Bei kleinen Aufträgen erledigt der Orchestrator Teile selbst.
- **Agenten außerhalb des Projekts:** Persönliche oder globale Agenten aus deiner Claude-Code-Installation gehören nicht zu diesem Workflow.

## Auftrag und Übergabe

Jeder Agent bekommt einen **Brief** (Auftrags-ID, Ziel, Code-Stand, erlaubte Änderungen, Akzeptanzkriterien, Budget) und antwortet mit einer **Übergabe** (Status, Ergebnis, Belege, geänderte Dateien, Prüfungen, Blocker, nächster Schritt).

Die vollständigen Vorlagen stehen in [`collaboration.md`](../../.workspace/rules/collaboration.md).
