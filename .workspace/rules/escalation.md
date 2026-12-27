# Fehlversuchsbudget und Eskalation

## Budget

- Max. **2** gescheiterte Lösungsversuche pro Aufgabe (taskweit).
- Agentenwechsel, Modellwechsel, Umformulierung oder Umbenennung setzen das Budget **nicht** zurück.
- Ein Lösungsversuch = ein abgegrenzter Umsetzungs- oder Reparaturansatz, nicht jeder einzelne rote Test.
- Ein CI-Retry setzt nichts zurück; Code-Reparaturen zählen zum Budget.
- Stand des Budgets steht im Aufgaben-Issue (Abschnitt „Fehlversuche“).

## Ablauf

1. **Nach Fehlschlag 1:** Ursache kurz analysieren → Orchestrator informieren →
   höchstens **eine** begründete Korrektur ohne neue Nutzerfreigabe.
2. **Nach Fehlschlag 2:** sofort stoppen → `workflow:blocked` → Blocker-Meldung an Orchestrator →
   keine weitere automatische Reparatur. Diagnose bleibt erlaubt; neue Umsetzung erst nach
   Nutzerzustimmung zu einem ausdrücklich begrenzten Versuch.
3. **Sofort eskalieren (ohne Versuche zu verbrauchen)** bei: fehlenden Berechtigungen, unklaren Anforderungen,
   Sicherheitsrisiko, fehlender Infrastruktur/Tools.

Diagnoseagenten dürfen das ausgeschöpfte Implementierungsbudget nicht umgehen.

## Blocker-Meldung

```
Issue:
Ziel:
Erwartet / Tatsächlich:
Fehler und Belege:
Versuchte Ansätze:
Verbleibendes Budget:
Vermutete Ursache (+ Unsicherheit):
Empfohlene nächste Handlung:
Benötigte Entscheidung:
```

## Orchestrator-Reaktion

1. Bericht und Belege prüfen. 2. Blocker klassifizieren (Code · Test · Konfiguration · Berechtigung ·
Infrastruktur · Anforderung). 3. Abhängigkeiten, Umfang, Tool-/Modelleignung prüfen.
4. Umplanen oder gezielte Nutzerfrage **mit Empfehlung und Alternativen** (keine pauschale „Wie weiter?“-Frage).
5. Konkreten nächsten Schritt vorgeben. Unabhängige Aufgaben laufen weiter.

Keine identischen Befehle ohne begründete Änderung wiederholen.
