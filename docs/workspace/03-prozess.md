# Prozess

[← Index](../README.md)

## Gesamtablauf

```mermaid
flowchart TD
    A(["Auftrag"]) --> B["1. Verstehen"]
    B --> B1{"Angaben ausreichend?"}
    B1 -- nein --> BQ["Rückfrage an Nutzer"] --> B
    B1 -- ja --> C["2. Kontext parallel beschaffen"]
    C --> S["context-synthesizer"]
    S --> P["3. planner: Planentwurf"]
    P --> E["Orchestrator entscheidet"]
    E --> GP["github-delivery: Plan ins Issue,<br/>Aufgaben als backlog"]
    GP --> F{"4. Planfreigabe?"}
    F -- Änderungen --> P
    F -- ja --> I["5. implementer, parallel"]
    I --> M{"Mehrere Ergebnisse?"}
    M -- ja --> IN["integrator"] --> Q
    M -- nein --> Q["6. qa und Reviews am selben Stand"]
    Q --> R{"Bestanden?"}
    R -- "nein, Budget übrig" --> I
    R -- "nein, 2 Fehlversuche" --> BL["blocked: Nutzerentscheidung"]
    BL -- "begrenzter neuer Versuch" --> I
    R -- ja --> G["7. Gesamtprüfung"]
    G --> DF{"Doku freigegeben?"}
    DF -- ja --> DOC["documenter"] --> L
    DF -- nein --> L["8. Auslieferung je Freigabe:<br/>Commit, Push, PR, Merge"]
    L --> Z(["DONE gemäß Abschlussregel"])
```

GitHub-Schreibzugriffe (Plan, Issues, Status) setzen die Freigabe zur GitHub-Koordination voraus.

## Zusammenspiel zur Laufzeit

```mermaid
sequenceDiagram
    actor N as Nutzer
    participant O as Orchestrator
    participant K as Explorer
    participant P as planner
    participant I as implementer
    participant Q as qa und reviewer
    participant G as github-delivery

    N->>O: Auftrag
    par Kontext
        O->>K: Briefs
        K-->>O: Übergaben mit Belegen
    end
    Note over O: Synthese durch context-synthesizer
    O->>P: Kontextbericht
    P-->>O: Planentwurf
    O->>G: Plan und Aufgaben anlegen
    O->>N: Plan zur Freigabe
    N-->>O: Freigabe
    O->>I: eine Aufgabe je Instanz
    I-->>O: Diff und Prüfungen
    O->>Q: Prüfung am festen Stand
    Q-->>O: Befunde und Exit-Codes
    O->>G: Status aktualisieren
    O->>N: Dokumentation und Auslieferung freigeben?
```

## Parallelisierung

Eine Aufgabe startet, wenn Voraussetzungen erfüllt, Eingaben stabil, Freigaben vorhanden, Schreibzuständigkeit geklärt und Ressourcen verfügbar sind.

**Nie parallel:**
- zwei Schreiber an derselben Datei
- Umsetzung auf einer ungeklärten Schnittstelle
- Prüfung an einem Stand, der sich noch ändert
- abhängige Aufgaben vor ihren Voraussetzungen

Bei Überschneidungsrisiko arbeiten Implementer in eigenen Git-Worktrees.

## Prüftiefe nach Risiko

| Änderung | Mindestprüfung |
|---|---|
| klein, risikoarm | betroffene Tests und Sichtprüfung durch den Orchestrator |
| mittel | Tests, Lint/Typcheck, Build, `reviewer` |
| riskant oder sicherheitsrelevant | zusätzlich `security-reviewer`, bei Komplexität `requirements-analyst` Modus B |
| mehrere Komponenten | QA am Integrationsstand |

Übersprungen ist nicht bestanden. Lokal grün ist nicht GitHub Actions grün.

## Fehlversuche und Eskalation

```mermaid
flowchart LR
    S["Aufgabe läuft"] --> F1{"Fehlschlag 1"}
    F1 --> A["Ursache analysieren,<br/>eine begründete Korrektur"]
    A --> F2{"Fehlschlag 2"}
    F2 --> B["Stopp: workflow:blocked,<br/>Blocker-Meldung"]
    B --> N["Nutzer entscheidet"]
    S --> X["fehlende Rechte, unklare Anforderung,<br/>Sicherheit, fehlende Infrastruktur"]
    X --> N
```

Agenten- oder Modellwechsel setzt das Budget nicht zurück. Details: [`escalation.md`](../../.workspace/rules/escalation.md).
