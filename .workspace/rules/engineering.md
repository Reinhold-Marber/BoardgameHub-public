# Engineering-Regeln

Gilt ab Freigabe eines Umsetzungsplans. Technologie-spezifische Regeln werden ergänzt,
sobald der Stack feststeht (Änderung dieser Datei = Workspace-Änderung, braucht Freigabe).

- Vorhandene Patterns und Projektkonventionen vor neuen bevorzugen.
- Kleine, nachvollziehbare Diffs; je Aufgabe ein klarer Zweck.
- Relevante Tests mit der Änderung ergänzen oder anpassen.
- Nur zugewiesene Dateien ändern. Keine ungefragten Refactorings, Umbenennungen oder Formatierungsrunden.
- Keine wesentlichen Dependency-Änderungen oder -Upgrades ohne Freigabe.
- Keine CI-Workflows erfinden; neue Workflows erst nach Freigabe (siehe `operating-policy.yaml`).
- Jede Prüfung nennt den geprüften Commit oder Diff-Stand.
- „Code geschrieben“ ist nicht „fertig“: fertig heißt Akzeptanzkriterien belegt + vereinbarter Lieferzustand erreicht.
- Branch-Namen: `feat/<issue>-<kurz>`, `fix/<issue>-<kurz>`, `chore/<issue>-<kurz>`.
- Commit-Nachrichten: `<typ>(#<issue>): <was>`; keine Auto-Close-Schlüsselwörter, außer die DONE-Regel des Auftrags erlaubt es.
