---
name: github-delivery
description: Freigegebene Änderungen kontrolliert committen, auf einen benannten Feature-Branch pushen und mit Pull Request und Issues verknüpfen - nie mergen.
---

# GitHub-Delivery

**Zweck/Auslöser:** Aufgabe `workflow:ready-for-delivery` und konkrete Freigabe(n) liegen vor.

**Eingaben:** Freigabeumfang (Commit / Push auf Branch X / PR), Issue-Nummern, geprüfter Stand.

**Vor Commit (ohne Vorabfreigabe: dem Nutzer zeigen und fragen):**
1. `git status --short`, `git diff --stat` – nur auftragsbezogene Dateien stagen (`git add <pfade>`, nie `-A` blind).
2. Geheimnis-Check des Staging-Diffs (Muster: key, token, secret, password, `-----BEGIN`). Treffer → stoppen.
3. Commit-Nachricht: `<typ>(#<issue>): <was>` + Attributionszeile laut Sitzungsvorgabe. Kein `--no-verify`.

**Vor Push (ohne Vorabfreigabe: Remote, Branch, CI-Auswirkung nennen und fragen):**
4. Nur Feature-Branch, nie Default-Branch, nie `--force`. `git push -u origin <branch>`.
5. Commit-SHA melden → Skill `actions-monitoring`.

**Pull Request (nur mit Freigabe):**
6. `gh pr create --draft` bei unfertigem Stand; Body nach `.github/PULL_REQUEST_TEMPLATE.md`; Plan- und Aufgaben-Issues verlinken; Auto-Close-Schlüsselwörter nur gemäß DONE-Regel.
7. Vor Anlegen prüfen, ob für den Branch schon ein PR existiert (`gh pr list --head <branch>`).

**Nach Abschluss:** Lieferzustand im Auftrags-Issue dokumentieren: Commit · Push · PR · Merge · Deployment – jeweils getrennt.

**Verboten:** merge, force-push, Schutzregeln/Hooks umgehen, Deployment.

**Abbruch/Eskalation:** Auth/Rechte fehlen, Push abgelehnt, Hook schlägt fehl → stoppen und melden; keine Erfolgsbehauptung.
