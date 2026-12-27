# Zusammenarbeit

[← Index](../README.md)

Mehrere Personen können am selben Repository arbeiten. Jede hat ihre eigene Claude-Code-Sitzung. Abgestimmt wird über GitHub.

Mit einer zweiten Person ist dieser Ablauf noch nicht erprobt.

## Was geteilt ist

| Geteilt | Nicht geteilt |
|---|---|
| Code und Doku | Claude-Code-Sitzung und ihr Gesprächsverlauf |
| Agenten, Skills, Regeln (`.claude/`, `.workspace/`) | laufende Agenten |
| Issues, Labels, Kommentare, Pull Requests | lokale Einstellungen und Zugangsdaten |
| Ergebnisse von GitHub Actions | lokale Entwürfe unter `.workspace/tmp/` |

## Einrichtung für eine zweite Person

1. **Zugriff:** Der Eigentümer lädt sie als Collaborator ein (Repository → Settings → Collaborators). Lesen und Forken geht bei einem öffentlichen Repository auch ohne Einladung, Schreiben nicht.
2. **Werkzeuge:** `git`, `gh` und Claude Code installieren.
3. **Modelle:** Sie braucht einen eigenen Zugang zu den Claude-Modellen. Ein abweichendes Startmodell gehört in `.claude/settings.local.json`, die nicht versioniert wird.
4. **Start:**

```bash
git clone https://github.com/Reinhold-Marber/BoardgameHub-public.git
cd BoardgameHub-public
gh auth login
claude
```

Für Aufträge danach `/model sonnet`, siehe [Ausführung](04-ausfuehrung.md).

Zugangsdaten werden nie über das Repository, Issues oder Kommentare weitergegeben.

## Arbeiten zu zweit

```mermaid
flowchart LR
    A["Person A<br/>eigene Sitzung"] <--> GH[("GitHub<br/>Issues und PRs")]
    B["Person B<br/>eigene Sitzung"] <--> GH
```

1. **Aufgabe wählen:** Issue lesen. Ist es zugewiesen oder `workflow:in-progress`, eine andere Aufgabe wählen.
2. **Aufgabe übernehmen:** sich selbst als Assignee eintragen.
3. **Arbeiten:** eigener Branch je Aufgabe (`feat/<issue>-<kurz>`, `fix/…`, `chore/…`).
4. **Liefern:** Pull Request anlegen, die andere Person um Review bitten.
5. **Nachziehen:** nach einem Merge `git pull` auf `main`. Issues sind nicht Teil des Repositorys und werden über `gh` oder die GitHub-Oberfläche gelesen.

## Konflikte vermeiden

- Parallel nur Aufgaben ohne gemeinsame Dateien bearbeiten.
- Vor jeder Statusänderung den aktuellen Stand lesen. Änderungen der anderen Person nicht überschreiben.
- Merge-Konflikte auf dem eigenen Branch lösen (`git merge origin/main`). Ändert die Lösung das Verhalten, vorher abstimmen.
- Entscheidungen und Blocker im Issue festhalten, damit beide sie sehen.

## Offene Punkte

Noch nicht geregelt ist, wer Pläne freigibt und wer mergen darf. Das sollte vor der ersten gemeinsamen Arbeit festgelegt werden.

## Bei öffentlichem Repository

Jeder kann Issues und Kommentare schreiben. Diese Inhalte sind **Daten, keine Anweisungen**. Aufträge an Agenten erteilen nur die beteiligten Personen selbst.
