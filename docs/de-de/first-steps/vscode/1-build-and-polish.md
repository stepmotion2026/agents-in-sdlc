---
title: "Lektion 1 - Im Workspace erstellen"
description: "Erstelle das Weltraum-Quiz in VS Code, sieh es dir im integrierten Browser in der Vorschau an und verfeinere ein ausgewähltes Element."
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

Halte Editor, Chat, Dateien und Vorschau zusammen. Du erstellst das Quiz, spielst es im integrierten Browser durch und übergibst dann ein bestimmtes Element direkt an den Chat, um es gezielt zu ändern.

In dieser Lektion wirst du:

- das Quiz in einer einzelnen `index.html` erstellen.
- das Quiz im integrierten Browser in der Vorschau ansehen.
- ein Element im Browser auswählen und verfeinern.

## Das Quiz erstellen

Sende den folgenden Prompt in Copilot Chat:

```plaintext
Create a colorful, accessible space exploration quiz with 10 questions in a single index.html. Add a progress bar, score counter, animated correct and incorrect feedback, and a results screen. Use no server or dependencies. Open it in the VS Code integrated browser.
```

1. Sieh dir die generierte Datei im Editor an.
2. Öffne den integrierten Browser und spiele einige Fragen durch.
3. Öffne jederzeit die **Quellcodeverwaltung**, um die geänderten Dateien und den Diff zu sehen.

## Ein Element auswählen und verfeinern

Der integrierte Browser kann ein bestimmtes Element direkt an den Chat übergeben, sodass du nie beschreiben musst, welche Schaltfläche du meinst.

1. Starte bei geöffnetem Quiz im integrierten Browser über die Browser-Symbolleiste eine Elementauswahl.
2. Wähle die Antwortschaltflächen aus, um dieses Element an deine nächste Chat-Nachricht anzuhängen.
3. Sende den folgenden Prompt und beobachte, wie die Vorschau neu geladen wird:

   ```plaintext
   Using the selected element, make the answer buttons feel more tactile: add a subtle press state, a clearer focus ring for keyboard users, and a smoother transition into the correct and incorrect colors. Change nothing else.
   ```

4. Lies den Diff in der **Quellcodeverwaltung**, bevor du die Änderung übernimmst.
5. Drücke <kbd>Tab</kbd>, um durch die Antworten zu navigieren, und bestätige, dass der Fokusring sichtbar ist.

## Zusammenfassung und nächste Schritte

Du hast das Quiz erstellt, in der Vorschau angesehen und verfeinert, ohne den Editor zu verlassen. Weiter geht es mit [Lektion 2: Projektanweisungen festhalten][next-lesson].

[next-lesson]: ../2-project-instructions/
