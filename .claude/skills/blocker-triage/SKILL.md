---
name: blocker-triage
description: Fehler und Blockaden klassifizieren, Fehlversuchsbudget anwenden und mit Belegen sowie Empfehlung an den Orchestrator bzw. Nutzer eskalieren.
---

# Blocker-Triage

**Zweck/Auslöser:** Aufgabe scheitert, Prüfung rot ohne klare Ursache, fehlende Rechte/Tools/Anforderungen.

**Eingaben:** Fehlerausgabe, Brief, Budgetstand aus dem Issue.

**Schritte:**
1. Klassifizieren: Code · Test · Konfiguration · Berechtigung · Infrastruktur (transient?) · Anforderung · Sicherheit.
2. Sofort-Eskalation prüfen: Berechtigung, unklare Anforderung, Sicherheit, fehlende Infrastruktur → kein Versuch verbrauchen.
3. Zählt es als Fehlversuch? (abgegrenzter Ansatz gescheitert – nicht jeder einzelne rote Test). Budget aktualisieren.
4. Ursache mit Belegen eingrenzen (gezielte Logs, Minimal-Repro).
5. Blocker-Meldung nach `.workspace/rules/escalation.md` erstellen, inkl. Empfehlung und Alternativen.
6. Betroffene Abhängige benennen; unabhängige Aufgaben laufen weiter.
7. `github-delivery`: Status `workflow:blocked` + kompakter Kommentar (nach Orchestrator-Entscheidung).

**Ergebnisformat:** Blocker-Meldung.

**Qualitätscheck:** Belege statt Vermutungen? Unsicherheit benannt? Konkrete Entscheidung formuliert?

**Abbruch:** Budget 2/2 → keine weitere Implementierung; nur Diagnose bis Nutzerzustimmung.
