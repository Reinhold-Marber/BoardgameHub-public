---
name: quality-gates
description: Passende Prüfungen (Test, Build, Lint, Typcheck, Smoke, Review) für einen Code-Stand auswählen, ausführen und korrekt bewerten.
---

# Quality Gates

**Zweck/Auslöser:** Nach jeder Umsetzungseinheit, nach Integration, vor READY_FOR_DELIVERY.

**Eingaben:** Commit/Worktree, Änderungsumfang, Akzeptanzkriterien, Baseline des Test-/Build-Explorers.

**Auswahl:**
| Änderung | Mindestprüfung |
|---|---|
| klein, risikoarm | betroffene Tests + Orchestrator-Sichtprüfung |
| mittel | Tests + Lint/Typcheck + Build + `reviewer` |
| riskant / sicherheitsrelevant | zusätzlich `security-reviewer`; komplex: `requirements-analyst` Modus B |
| mehrere Komponenten | QA am Integrationsstand |

Unterschiedliche Prüfungen am **selben** stabilen Stand dürfen parallel laufen.

**Schritte:** Stand fixieren → Prüfungen ausführen → je Prüfung Befehl, Exit-Code, Ergebnis → mit Baseline vergleichen (neu/vorbestehend) → Gesamturteil.

**Bewertung:** übersprungen ≠ bestanden · nicht ausgeführt ≠ erfolgreich · lokal ≠ GitHub Actions · ältere grüne Läufe beweisen nichts über neueren Code · `continue-on-error` sichtbar machen.

**Ergebnisformat:** Tabelle Prüfung | Befehl | Exit | Ergebnis | neu? + geprüfter SHA.

**Abbruch/Eskalation:** Prüfung nicht ausführbar → melden, nicht umgehen. Rote Prüfung → zurück an Orchestrator (kein Selbstreparieren).
