---
name: github-status-management
description: Aufgabenstatus über genau ein workflow:*-Label je Issue anhand belegter Ereignisse konsistent und idempotent pflegen.
---

# GitHub-Statuspflege

**Zweck/Auslöser:** Belegtes Ereignis (Freigabe, Agentenstart, Diff vorhanden, Prüfung bestanden/gescheitert, Merge, Abbruch).

**Eingaben:** Issue-Nummer, Zielstatus, Beleg. Mapping: `.workspace/config/github-mapping.yaml` (inkl. erlaubter Übergänge).

**Schritte:**
1. Aktuellen Stand lesen: `gh issue view <n> --json state,labels,title`.
2. Übergang gegen `transitions` prüfen; unerlaubt → an Orchestrator.
3. Labels tauschen in einem Aufruf:
   `gh issue edit <n> --remove-label "workflow:<alt>" --add-label "workflow:<neu>"`
4. Nachprüfen: genau ein `workflow:*`-Label vorhanden (`gh issue view <n> --json labels`). Mehrere → bereinigen und melden.
5. Bei wesentlichem Übergang kurzer Kommentar: `Status → <NEU>: <Beleg>` (nicht wiederholen, wenn identisch schon vorhanden).
6. DONE → `gh issue close <n> --reason completed`; CANCELLED → `--reason "not planned"` – nur gemäß DONE-Regel.

**Qualitätscheck:** Beleg vorhanden? Fremde/manuelle Änderungen erhalten? Issue-Zustand, PR, Checks, Merge getrennt berichtet?

**Abbruch/Eskalation:** Manuelle Statusänderung durch Menschen seit letztem Lesen → nicht überschreiben, melden.
