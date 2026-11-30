---
title: "Lektion 4 - Das Projekt veröffentlichen"
description: "Initialisiere, committe und veröffentliche das Weltraum-Quiz vollständig über die integrierte Quellcodeverwaltung in VS Code."
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

Veröffentliche das getestete Quiz vollständig über die integrierte Git-Unterstützung auf GitHub und lass Copilot die Commit-Nachricht anhand dessen entwerfen, was sich tatsächlich geändert hat.

In dieser Lektion wirst du:

- ein Repository über die **Quellcodeverwaltung** initialisieren.
- aus dem bereitgestellten Diff eine Commit-Nachricht generieren.
- den Branch in einem neuen öffentlichen GitHub-Repository veröffentlichen.

## Initialisieren, committen und veröffentlichen

1. Öffne die **Quellcodeverwaltung** und wähle **Initialize Repository**.
2. Stelle die Dateien bereit (Stage).
3. Wähle im Feld für die Commit-Nachricht das Symbol **sparkle pencil**, damit Copilot die Nachricht anhand des bereitgestellten Diffs schreibt. Lies die Nachricht, korrigiere alles, was nicht stimmt, und committe dann.
4. Wähle **Publish Branch** und erstelle auf GitHub ein öffentliches Repository `space-quiz`.
5. Bestätige, dass die getestete Datei auf GitHub vorhanden ist.

![Illustration der Ansicht Source Control in VS Code. Die Liste Changes zeigt index.html und .github/copilot-instructions.md. Eine Beschriftung an der Sparkle-Schaltfläche im Feld für die Commit-Nachricht lautet Copilot wrote your message, und die Nachricht lautet Add per-question timer to the quiz. Unter der Schaltfläche Commit ist die Schaltfläche Create Pull Request hervorgehoben, mit dem Hinweis Commit first, then this button appears right inside Source Control.](../../../_images/first-steps-vscode-commit.svg)

Die Sparkle-Schaltfläche entwirft eine Commit-Nachricht anhand des bereitgestellten Diffs. Nach dem Commit bietet dir die **Quellcodeverwaltung** an, auch gleich den Pull Request zu erstellen.

## Zusammenfassung und nächste Schritte

Dein getestetes Quiz ist jetzt auf GitHub veröffentlicht. Weiter geht es mit [Lektion 5: Erst planen, dann bearbeiten][next-lesson].

[next-lesson]: ../5-plan-mode/
