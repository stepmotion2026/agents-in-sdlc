---
title: "Lektion 3 - Kontext untersuchen und testen"
description: "Untersuche den Kontext, der an eine Copilot-Chat-Anfrage angehängt ist, und führe dann einen Smoke-Test im Browser aus, bevor Git etwas schreibt."
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

Prüfe, bevor du etwas veröffentlichst, was Copilot sehen kann, und stelle sicher, dass das Quiz funktioniert.

In dieser Lektion wirst du:

- den Kontext untersuchen, der in einer Chat-Anfrage enthalten ist.
- einen Smoke-Test im Browser ausführen.
- Fehler beheben, bevor du mit Git weitermachst.

## Den Kontext unten rechts untersuchen

VS Code zeigt den aktiven Kontext unten rechts im Eingabefeld von Copilot Chat an.

1. Öffne die Kontextanzeige **unten rechts** im Chat-Eingabefeld.
2. Untersuche die Dateien, benutzerdefinierten Anweisungen und Symbole, die in der Anfrage enthalten sind.
3. Entferne irrelevanten Kontext oder hänge die Quiz-Datei an, bevor du fortfährst.

## Erstellen und testen, bevor Git schreibt

Verwende den integrierten Browser und einen Smoke-Test-Prompt, bevor du ein Repository initialisierst oder etwas committest:

```plaintext
Run a browser-level smoke test for the quiz. Check keyboard navigation, score updates, correct and incorrect feedback, and the results screen. Fix any failures, then report what passed.
```

1. Führe den Smoke-Test aus und prüfe den integrierten Browser.
2. Behebe Fehler und führe den Test erneut aus, bis alles besteht.
3. Erst wenn Build und Test bestehen, geht es mit Git weiter.

## Zusammenfassung und nächste Schritte

Du hast bestätigt, was Copilot sehen kann, und das Quiz vor der Veröffentlichung getestet. Weiter geht es mit [Lektion 4: Das Projekt veröffentlichen][next-lesson].

[next-lesson]: ../4-publish/
