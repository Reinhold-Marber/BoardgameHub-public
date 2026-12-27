---
name: actions-monitoring
description: Relevante GitHub-Actions-Runs, Jobs und PR-Checks für einen konkreten Commit begrenzt überwachen, Fehler klassifizieren und dem richtigen Code-Stand zuordnen.
---

# Actions-Monitoring

**Zweck/Auslöser:** Nach freigegebenem Push oder PR; bei Sitzungsfortsetzung.

**Eingaben:** Branch/PR, erwarteter Commit-SHA.

**Schritte:**
1. Runs zum SHA finden: `gh run list --commit <sha> --json databaseId,name,status,conclusion,event,headSha,url`.
   PR-Checks: `gh pr checks <n>` – unterscheiden: Branch-Commit vs. Merge-Teststand.
2. Warten begrenzt, **ereignisbasiert bevorzugt** (Limit 30 min, `operating-policy.yaml`):
   - **PR-Ereignisse** (verifiziert mit gh 2.108): als Hintergrund-Befehl (Bash `run_in_background`)
     `gh event listen --resource <PR-URL> --event <typen> --timeout 30m`
     Typen: `com.github.pull_request.check_suite.status.changed.v1` (Check-Suite fertig),
     `…state.changed.v1` (merged/closed/draft), `…review.submitted.v1`, `…comment.created.v1`,
     `…head.changed.v1` (neuer Push), `…merge_conflict.v1`.
     Beendet sich nach dem ersten Ereignis; Exit 8 = Timeout.
     Regeln: Nach dem Start (Statusmeldung auf stderr) den aktuellen Stand **einmal neu lesen**, weil frühere Ereignisse nicht nachgeliefert werden. Nach jedem Ereignis den Zustand lesen (`gh pr checks <n>`, `gh pr view <n>`), denn Ereignisse sind schlank und können doppelt kommen. Pro Check-Suite kommt ein eigenes Ereignis, daher erneut warten, bis alle Checks fertig sind. Abonnements verfallen nach 24 h, und ihre Anzahl ist begrenzt. Kein `--follow` ohne Timeout.
   - **Einzelner Run ohne PR:** `gh run watch <id> --exit-status` als Hintergrund-Befehl.
   - **Fallback Polling:** höchstens alle 60 s, mit fester Abbruchbedingung.
3. Ergebnis festhalten: Workflow, Run-ID + Link, Auslöser, SHA, Status/Conclusion, Jobs, Artefakte.
4. Fehler: `gh run view <id> --log-failed` gezielt lesen → klassifizieren (Code · Test · Konfiguration · Berechtigung · Infrastruktur).
5. Kompakt im Aufgaben-Issue dokumentieren; Status VERIFYING oder BLOCKED; Orchestrator informieren.

**Bewertung:** Nur Runs zum aktuellen SHA zählen · skipped/cancelled/waiting ≠ success · continue-on-error sichtbar bewerten.

**Retry:** Höchstens 1× `gh run rerun <id> --failed`, nur bei belegt transientem Infrastrukturfehler **und** vorliegender Freigabe. Wiederholt → stoppen, melden. Retry setzt Budget nicht zurück.

**Grenzen:** Keine Endlosschleifen. Nach Sitzungsende findet **keine** Überwachung statt; bei Fortsetzung neu lesen. Keine Codereparaturen.
