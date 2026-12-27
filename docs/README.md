# Dokumentation BoardgameHub

Das fachliche Projektziel ist noch nicht beschrieben. Dokumentiert ist deshalb der **Workspace**: wer arbeitet, in welchem Ablauf und wie man ihn bedient.

## Einstieg

| Ich will … | Seite |
|---|---|
| verstehen, wie alles zusammenhängt | [Überblick](workspace/01-ueberblick.md) |
| einen Auftrag erteilen | [Ausführung](workspace/04-ausfuehrung.md) |
| wissen, welcher Agent was tut | [Agenten](workspace/02-agenten.md) |
| den Ablauf im Detail sehen | [Prozess](workspace/03-prozess.md) |
| Freigaben und Verbote kennen | [Freigaben und Regeln](workspace/05-freigaben-und-regeln.md) |
| Issues, Labels und PRs verstehen | [GitHub](workspace/06-github.md) |
| die Arbeitsanleitungen kennen | [Skills](workspace/07-skills.md) |
| Modelle und Kosten einschätzen | [Modelle und Kosten](workspace/08-modelle-und-kosten.md) |
| mit mehreren Personen zusammenarbeiten | [Zusammenarbeit](workspace/09-zusammenarbeit.md) |

## Struktur

```
docs/
├── README.md          Dieser Index
├── workspace/         Arbeitsweise: Agenten, Prozess, Bedienung
├── produkt/           Fachliche und technische Produktdoku (noch leer)
└── entscheidungen/    Dauerhafte Architekturentscheidungen (noch leer)
```

## Pflegeregeln

- **Maßgeblich sind die Quelldateien** (`.claude/`, `.workspace/`, `.github/`). Diese Doku erklärt sie. Bei Widerspruch gilt die Quelle, und der Widerspruch wird gemeldet.
- **Keine Pläne und kein Aufgabenstatus** in `docs/`. Beides gehört in GitHub Issues.
- Keine Geheimnisse und keine personenbezogenen Daten.
- Änderungen an der Doku brauchen eine Dokumentationsfreigabe.

Stand: 2026-12-27.
