# Ausführung

[← Index](../README.md)

## Voraussetzungen

- Claude Code, gestartet im Projektverzeichnis
- Zugriff auf die konfigurierten Claude-Modelle
- `git` und eine angemeldete `gh` CLI (`gh auth status`)

## Die zwei Betriebsmodi

| Modus | Modell | Verhalten |
|---|---|---|
| Chat (Start) | `haiku` | antwortet und liest, ändert nichts, startet keine Agenten |
| Orchestrator | `sonnet` oder `opus` | führt Aufträge aus |

```mermaid
flowchart LR
    ST(["Start"]) --> CH["Chat-Modus"]
    CH -- "/model sonnet" --> OR["Orchestrator-Modus"]
    OR -- "/model haiku" --> CH
```

Der Wechsel passiert **nie automatisch**.

`/model` speichert die Wahl als persönlichen Standard. `.claude/settings.json` legt für dieses Projekt jedoch `haiku` fest, das gilt nach jedem Neustart wieder.

## Auftrag erteilen

1. `/model sonnet`
2. Auftrag senden, oder ein Issue mit der Vorlage „Auftrag“ anlegen und die Nummer nennen:

```
Auftrag: <Ziel>
Zielgruppe: <wer>
Ergebnis: <was soll am Ende da sein>
Akzeptanzkriterien: <woran prüfbar>
Nicht-Ziele: <was nicht>
```

3. Rückfragen beantworten.
4. Plan im Auftrags-Issue prüfen und freigeben oder Änderungen nennen.
5. Freigaben für Dokumentation und Auslieferung einzeln erteilen.
6. Zurück mit `/model haiku`.

## Beispiele für Freigaben

| Du schreibst | Erlaubt ist damit |
|---|---|
| „Plan freigegeben“ | Umsetzung laut Plan, **kein** Commit |
| „Erstelle die Doku“ | Doku-Dateien ändern |
| „Commit auf `chore/12-doku`“ | Commit auf diesen Branch, **kein** Push |
| „Push und PR“ | Push und Pull Request, **kein** Merge |

## Sitzung fortsetzen

Nach Sitzungsende läuft keine Überwachung weiter. Bei Fortsetzung die Issue-Nummer nennen. Der Orchestrator liest GitHub und Repository neu.

## Fehlerbehebung

| Problem | Ursache und Lösung |
|---|---|
| „Das ist ein Auftrag. Bitte wechsle …“ | Chat-Modus aktiv, `/model sonnet` |
| Modell nach Neustart wieder `haiku` | `.claude/settings.json` legt es fest |
| `gh` meldet fehlende Anmeldung | `gh auth login`, keine Tokens in den Chat kopieren |
| Aufgabe steht auf `workflow:blocked` | Blocker-Meldung im Issue lesen und entscheiden |

