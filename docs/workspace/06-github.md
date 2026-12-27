# GitHub

[← Index](../README.md)

Repository: `Reinhold-Marber/BoardgameHub-public`. Quelle: [`github-mapping.yaml`](../../.workspace/config/github-mapping.yaml).

## Issue-Struktur

```mermaid
flowchart TD
    A["Auftrags-Issue<br/>type:order, Plan im Body"] --> T1["Aufgabe<br/>type:feature"]
    A --> T2["Aufgabe<br/>type:task"]
    T1 -. blockiert .-> T2
    T1 --> PR["Pull Request"]
    T2 --> PR
    PR --> CI["Actions und Checks"]
```

- Aufgaben sind native Sub-Issues und beginnen mit `Teil von #<n>`.
- Abhängigkeiten: native GitHub-Verknüpfung plus Zeile `Blockiert durch #<n>`.
- Planänderungen: Body aktualisieren und Kommentar „Planänderung: was/warum“.

## Status

Genau **ein** `workflow:*`-Label je Issue.

```mermaid
stateDiagram-v2
    state "backlog" as TODO
    state "ready" as READY
    state "in-progress" as RUN
    state "review oder testing" as VER
    state "ready-for-delivery" as RFD
    state "done" as DONE
    state "blocked" as BLK
    state "archived" as ARC

    [*] --> TODO
    TODO --> READY : Freigabe und Abhängigkeiten erfüllt
    READY --> RUN : Agent gestartet
    RUN --> VER : Diff vorhanden
    VER --> RFD : Prüfung bestanden
    VER --> RUN : Korrektur
    RFD --> DONE : Abschlussregel erfüllt
    RFD --> RUN : Nacharbeit
    TODO --> BLK
    READY --> BLK
    RUN --> BLK
    VER --> BLK
    RFD --> BLK
    BLK --> READY : Entscheidung
    BLK --> TODO : Entscheidung
    TODO --> ARC : Abbruch
    READY --> ARC
    RUN --> ARC
    BLK --> ARC
    DONE --> [*]
    ARC --> [*]
```

`done` schließt das Issue als *completed*, `archived` als *not planned*.

## Vorlagen

| Vorlage | Zweck |
|---|---|
| [`auftrag.md`](../../.github/ISSUE_TEMPLATE/auftrag.md) | Auftrag mit Plan, Freigabe, Ergebnisnachweis |
| [`aufgabe.md`](../../.github/ISSUE_TEMPLATE/aufgabe.md) | abgegrenzte Aufgabe mit Kriterien und Budget |
| [`PULL_REQUEST_TEMPLATE.md`](../../.github/PULL_REQUEST_TEMPLATE.md) | Bezug, Änderungen, Prüfnachweise |

## Überwachung von Checks

Ereignisbasiert (`gh event listen`, `gh run watch`), höchstens 30 Minuten je Run. Nur Runs zum aktuellen Commit zählen. Ein Retry ist nur einmal erlaubt, bei belegt transientem Fehler und mit Freigabe.
