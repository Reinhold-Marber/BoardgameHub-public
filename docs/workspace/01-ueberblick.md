# Überblick

[← Index](../README.md)

Du sprichst nur mit der Hauptsitzung, dem **Orchestrator**. Er startet bei Bedarf spezialisierte Subagenten. GitHub ist die einzige Quelle für Pläne und Status.

## Bausteine

```mermaid
flowchart TB
    U(["Nutzer"]) <--> O["Orchestrator<br/>Hauptsitzung"]

    O --> K["Kontext<br/>6 Explorer und Analysten"]
    K --> S["context-synthesizer"]
    O --> P["planner"]
    O --> I["implementer, integrator"]
    O --> Q["qa, reviewer, security-reviewer"]
    O --> D["documenter"]
    O --> G["github-delivery"]

    G --> GH[("GitHub<br/>Issues, Labels, PRs, Actions")]
    I --> R[("Repository")]
    D --> R

    subgraph Grundlagen
        direction LR
        RU[".workspace/rules"]
        CF[".workspace/config"]
        SK[".claude/skills"]
    end
    Grundlagen -.-> O
```

## Die drei Ebenen

| Ebene | Ort | Inhalt |
|---|---|---|
| Rollen | `.claude/agents/` | Wer etwas tut, mit welchen Werkzeugen und welchem Modell |
| Anleitungen | `.claude/skills/` | Wie eine Tätigkeit ausgeführt wird |
| Regeln | `.workspace/rules/`, `.workspace/config/` | Was erlaubt ist, was Freigabe braucht |

## Grundsätze

1. Nur der Orchestrator startet Agenten. Subagenten berichten an ihn und starten keine weiteren.
2. Ein Ergebnis eines Agenten ist eine Behauptung, bis ein Beleg geprüft ist.
3. Vor der Planfreigabe entsteht kein Produktcode.
4. Jede Freigabe gilt nur für ihren konkreten Gegenstand.

## Wie verbindlich ist das technisch?

| Vorgabe | Durchsetzung |
|---|---|
| Orchestrator als Hauptsitzung | `.claude/settings.json` (`agent`) |
| Startmodell | `.claude/settings.json` (`model`) |
| Werkzeuge und Modell je Subagent | Frontmatter der Agentendatei (`tools`, `model`) |
| Chat-Modus ändert nichts | **nur Anweisung** im Orchestrator-Text |
| „Bash nur lesend“ bei Analyse-Agenten | **nur Anweisung** |
| Freigabestufen, Fehlversuchsbudget | **nur Anweisung** |
| `operating-policy.yaml`, `model-profiles.yaml` | werden von keiner Runtime ausgewertet |
| Genau ein `workflow:*`-Label | GitHub erzwingt das nicht |

Die Zeilen mit „nur Anweisung“ hängen davon ab, dass das Modell sie befolgt.
