# Modelle und Kosten

[← Index](../README.md)

Quelle: [`model-profiles.yaml`](../../.workspace/config/model-profiles.yaml). Nur Profile mit Status `active` werden verwendet.

## Aktive Zuordnung

| Aufgabe | Modell | Ausweichstufe |
|---|---|---|
| Chat | haiku | – |
| Orchestrator | sonnet | opus, Entscheidung des Nutzers |
| Suche (Explorer) | haiku | sonnet |
| Planung | opus | sonnet bei kleinen Aufträgen |
| Architekturanalyse | opus | sonnet |
| Umsetzung | sonnet | opus nach Entscheidung des Orchestrators |
| Code-Review | sonnet | opus bei riskanten Diffs |
| Security-Review | opus | – |
| QA, GitHub | haiku | sonnet |
| Dokumentation | haiku | sonnet bei Architektur oder Schnittstellen |

## Hinweise

- Kosten hängen vom eigenen Anbieter ab und sind hier nicht angegeben.
- Implementer und Reviewer stammen aus derselben Modellfamilie. Das Review ist in der Rolle unabhängig, nicht im Modell.
