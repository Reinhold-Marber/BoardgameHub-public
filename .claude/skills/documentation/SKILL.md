---
name: documentation
description: Verifizierte Ergebnisse nach ausdrücklicher Dokumentationsfreigabe in versionierter Repository-Doku festhalten und mit Code und Prüfergebnissen abgleichen.
---

# Dokumentation

**Zweck/Auslöser:** Gesamtprüfung bestanden und Nutzer hat Dokumentation freigegeben.

**Eingaben:** Commit, Prüfergebnisse, freigegebene Architekturentscheidungen, Ziel-Dateien.

**Schritte:**
1. Bestehende Doku lesen; vorhandene Struktur fortführen, keine Parallel-Dokumente.
2. Nur Tatsächliches beschreiben: Einrichtung, Bedienung, Schnittstellen, Architektur, Betrieb, bekannte Einschränkungen, Änderungsübersicht – nach Bedarf.
3. Jede Aussage gegen Code/Test abgleichen.
4. Keine Pläne/Status (gehören nach GitHub), keine Geheimnisse, keine personenbezogenen Rohdaten.
5. Übergabe: geänderte Dateien + Abgleich; `github-delivery` verlinkt im Auftrags-Issue.

**Ergebnisformat:** Übergabe aus `collaboration.md` + Tabelle Aussage | Beleg.

**Qualitätscheck:** Nichts Hypothetisches als vorhanden? Keine Duplikate? Wiki nur wenn etabliert/gewünscht?

**Abbruch/Eskalation:** Doku widerspricht Code → melden statt glätten.
