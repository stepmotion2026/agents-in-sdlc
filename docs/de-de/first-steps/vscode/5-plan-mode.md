---
title: "Lektion 5 - Erst planen, dann bearbeiten"
description: "Wechsle Copilot Chat in den Plan-Modus, damit er den Workspace untersucht und einen Ansatz vorschlägt, bevor er Dateien bearbeitet."
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

Der Plan-Modus untersucht den Workspace und schreibt einen Umsetzungsplan, ohne deine Dateien anzufassen.

In dieser Lektion wirst du:

- Copilot Chat von Agent auf Plan umschalten.
- einen vorgeschlagenen Plan prüfen und verfeinern.
- zurück zu Agent wechseln, um den Plan umzusetzen.

## Den Ansatz vor jeder Bearbeitung vereinbaren

1. Öffne Copilot Chat und verwende das **Dropdown für den Modus** über dem Eingabefeld.
2. Wechsle von **Agent** zu **Plan**.
3. Beschreibe das nächste Feature mit dem folgenden Prompt und lass Copilot den Workspace untersuchen:

   ```plaintext
   Plan how to add a review screen that shows every question with the answer I chose. Investigate the existing quiz, list the changes you would make, call out accessibility and single-file risks, and stop before editing.
   ```

4. Lies den Plan und fordere Änderungen an. Wechsle dann zurück zu **Agent**, um ihn umzusetzen.

> [!TIP]
> **Wann sich der Plan-Modus lohnt**
>
> Nutze den Plan-Modus für alles, was mehrdeutig, bereichsübergreifend oder aufwendig rückgängig zu machen ist. Ein schlechter Ansatz lässt sich am günstigsten vor der ersten Bearbeitung korrigieren.

## Zusammenfassung und nächste Schritte

Du hast mit Copilot einen Ansatz vereinbart, bevor er Code geschrieben hat. Weiter geht es mit [Lektion 6: Copilot GitHub-fähige Tools geben][next-lesson].

[next-lesson]: ../6-github-mcp/
