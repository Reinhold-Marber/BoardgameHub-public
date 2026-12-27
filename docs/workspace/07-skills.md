# Skills

[← Index](../README.md)

Skills sind wiederverwendbare Arbeitsanleitungen unter `.claude/skills/<name>/SKILL.md`. Sie sind keine Agenten. `github-delivery` gibt es als Agent **und** als Skill.

| Skill | Zweck | Genutzt von |
|---|---|---|
| `repository-exploration` | gezielt lesend untersuchen | `explorer`, `docs-explorer`, `architecture-analyst`, `context-synthesizer`, `test-build-explorer` |
| `github-planning` | Auftrag in Issues und Parallelstufen zerlegen | `orchestrator`, `planner`, `requirements-analyst` (A) |
| `implementation` | minimaler Diff für eine Aufgabe | `implementer` |
| `quality-gates` | Prüfungen wählen und bewerten | `orchestrator`, `implementer`, `integrator`, `qa`, `reviewer`, `security-reviewer`, `requirements-analyst` (B), `test-build-explorer` |
| `blocker-triage` | Fehler einordnen und eskalieren | `orchestrator`, `implementer`, `integrator`, `qa`, `github-delivery` |
| `github-status-management` | Status-Labels pflegen | `github-delivery` |
| `actions-monitoring` | CI-Läufe zu einem Commit verfolgen | `github-delivery`, lesend `github-context` und `test-build-explorer` |
| `github-delivery` | Commit, Push, PR, nie Merge | `github-delivery` |
| `documentation` | geprüfte Ergebnisse dokumentieren | `documenter` |
