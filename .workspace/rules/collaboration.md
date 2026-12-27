# Zusammenarbeit, Rollen und Parallelisierung

## Ablauf eines Auftrags

Auftrag → Eingrenzung (Orchestrator) → parallele Kontextbeschaffung → Kontextbericht (`context-synthesizer`)
→ Planentwurf (`planner`) → Entscheidung Orchestrator → Plan im Auftrags-Issue (`github-delivery`)
→ **Nutzerfreigabe** → parallele Implementierung → Integration + Prüfung → Doku/Auslieferung nach Freigabe.

## Rollen

Alle Rollen berichten an den Orchestrator (Hauptsitzung). Kein Agent startet weitere Agenten.

| Rolle | Datei | Schreibrechte | Einsatz |
|---|---|---|---|
| Orchestrator | `orchestrator.md` (Hauptsitzung über `.claude/settings.json` → `"agent": "orchestrator"`) | entscheidet, startet als einziger Agenten | immer |
| Context Synthesizer | `context-synthesizer.md` | keine | jeder nicht-triviale Auftrag, bei Kontextänderung erneut |
| Planner | `planner.md` | keine | nach Kontextbericht |
| Repository-Explorer | `explorer.md` | keine | bei Code-Bezug |
| GitHub-Kontext | `github-context.md` | keine (gh read-only) | bei vorhandener Historie |
| Doku-Explorer | `docs-explorer.md` | keine | wenn Doku existiert |
| Anforderungs-Analyst | `requirements-analyst.md` | keine | unklare Anforderungen; Abnahmeprüfung bei komplexen Aufgaben |
| Architektur-Analyst | `architecture-analyst.md` | keine | Architektur-/Schnittstellenfragen |
| Test-/Build-Explorer | `test-build-explorer.md` | keine | vor erster Umsetzung, bei CI-Fragen |
| Implementer | `implementer.md` | nur zugewiesene Dateien | je Aufgabe genau einer |
| Integrator | `integrator.md` | lokale Integration | mehrere parallele Ergebnisse |
| Code-Reviewer | `reviewer.md` | keine | größere/riskante Diffs |
| Security-Reviewer | `security-reviewer.md` | keine | bei Sicherheitsrelevanz |
| QA | `qa.md` | keine (nur Tests ausführen) | nach jeder Umsetzungseinheit |
| GitHub-/Delivery | `github-delivery.md` | GitHub-Koordination; Commit/Push nur nach Freigabe | Status, Issues, PRs, Actions |
| Documenter | `documenter.md` | Doku-Dateien | erst nach Dokumentationsfreigabe |

Externe Recherche: kein eigener Agent. Bei konkretem Bedarf beauftragt der Orchestrator einen
`general-purpose`-Agenten mit WebSearch/WebFetch; Quellen und Datum sind anzugeben.

Rollen dürfen zusammengelegt werden, wenn eine eigene Instanz keinen Mehrwert bringt
(z. B. kleiner Auftrag: Orchestrator erkundet selbst).

## Einheitlicher Agentenauftrag (Brief)

```
Auftrags-ID:            <#Issue>-<Kürzel>, z. B. 12-explore-api
GitHub-Issue:           #<n> <Link>
Rolle:
Ziel:
Erwartetes Ergebnis:
Relevanter Code-Stand:  Branch + Commit-SHA (oder "leeres Repo")
Eingaben und Quellen:
Erlaubte Tools:
Erlaubte Änderungen:
Nicht-Ziele:
Dateizuständigkeit:
Abhängigkeiten:
Akzeptanzkriterien:
Erforderliche Prüfungen:
Modellprofil:
Fehlversuchsbudget:     verbraucht x / 2
Eskalationsbedingungen:
Übergabeformat:         siehe unten
```

Vage Aufträge („schau mal“, „mach das Backend“, „prüfe alles“) sind unzulässig.

## Einheitliche Übergabe

```
Auftrags-ID:
Status:                 erledigt | teilweise | blockiert
Untersuchter/geänderter Stand: Branch + SHA bzw. Diff-Basis
Ergebnis:
Belege:                 Datei:Zeile, Issue/PR, Run-ID, Befehl + Exit-Code
Geänderte Dateien:
Ausgeführte Prüfungen:
Offene Punkte:
Blocker:
Verbrauchte Fehlversuche:
Empfohlener nächster Schritt:
```

Eine Fertigmeldung setzt keinen Status. Status setzt `github-delivery` nach Orchestrator-Bewertung.

## Abhängigkeits- und Parallelisierungsregeln

Eine Aufgabe darf starten, wenn: Voraussetzungen erfüllt · Eingaben stabil · Freigaben vorhanden ·
Schreibzuständigkeit geklärt · Ressourcen verfügbar.

- Alle so startbaren, unabhängigen Aufgaben werden **gleichzeitig** gestartet (mehrere Agent-Aufrufe in einer Nachricht).
  Keine feste Obergrenze; Grenzen sind Runtime, Kosten und Konfliktrisiko.
- **Nie parallel:** zwei Schreiber derselben Datei · Umsetzung auf ungeklärter Schnittstelle ·
  Prüfung an sich änderndem Stand · abhängige Aufgaben vor ihren Voraussetzungen.
- Gemeinsam genutzte Dateien haben genau einen Schreiber; andere liefern Änderungswünsche.
- Parallele Implementer arbeiten bei Dateiüberschneidungsrisiko in eigenen Worktrees (`isolation: worktree`, benötigt Git-Repo).
- Schnittstellen werden vor parallelem Start im Plan-Issue festgelegt.
- Prüfungen beziehen sich immer auf einen benannten Commit/Diff.
- Bei Blockade nur betroffene Aufgabe + Abhängige pausieren.
- Keine künstlichen Kleinstaufgaben.

## Vom Kontext zum Plan zu GitHub-Aufgaben

1. Orchestrator grenzt ein und startet die nötigen Explorer parallel.
2. `context-synthesizer` konsolidiert → Kontextbericht (Fakten mit Quellen, Annahmen, offene Fragen).
3. `planner` erstellt Plan mit Aufgabenliste, Abhängigkeitsgraph, Dateizuständigkeiten, Parallelstufen.
4. Orchestrator entscheidet; `github-delivery` schreibt Kontextbericht (Kommentar) und Plan (Issue-Body)
   ins Auftrags-Issue und legt Aufgaben-Issues an (Status `workflow:backlog`).
5. Nach Nutzerfreigabe: Aufgaben mit erfüllten Voraussetzungen → `workflow:ready`.

## Zwischenstand-Format an den Nutzer

```
Status: / Erledigt: / Parallel aktiv: / Wartend: / Blocker: / Nächster Schritt: /
Entscheidung von mir erforderlich: / GitHub-Links:
```
