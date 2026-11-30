---
title: "Lektion 6 - Mit Issues und Sitzungen arbeiten"
description: "Erstelle ein fokussiertes Backlog, wähle ein Issue aus, setze es in einem isolierten Worktree um und prüfe den Diff selbst."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

Bitte den Agenten, fokussierte Produktverbesserungen vorzuschlagen, mache aus diesen Ideen GitHub-Issues und setze ein Issue in einer isolierten Sitzung um.

In dieser Lektion wirst du:

- drei fokussierte Issues für das Weltraum-Quiz erstellen.
- dein Backlog unter **Issues** durchsuchen.
- aus einem Issue heraus eine Sitzung in einem neuen Worktree starten.
- den Diff im Reiter **Changes** prüfen und das Feature verifizieren.

## Ein Backlog unter Issues aufbauen

Sende den folgenden Prompt:

```plaintext
Review the space quiz and suggest three focused feature ideas that could each be completed in a short session. Create a separate GitHub issue for each idea with a clear title, user-focused description, and acceptance criteria. Do not implement them yet.
```

Öffne **Issues**, sieh dir die drei Issues an und wähle eines mit klarem Nutzen und überschaubarem Umfang.

![Illustration der Ansicht Issues in der Copilot App. Die Seitenleiste listet New, Pull requests, Issues, Automations, Customize, More und das Projekt space-quiz auf. Der Hauptbereich enthält die Reiter Assigned to me, Created by me, Mentioning me und Done, ein Suchfeld, die Filter State und Assignee sowie eine Liste mit drei offenen Issues im Repository space-quiz.](../../../_images/first-steps-app-issues.svg)

**Issues** holt deine GitHub-Issues aus allen Repositories in die App und filtert sie nach **Assigned to me**, **Created by me**, **Mentioning me** und **Done**.

## Ein Issue umsetzen

1. Öffne das ausgewählte Issue unter **Issues**.
2. Wähle **New session**.
3. Wähle auf Nachfrage einen **new worktree**.
4. Verwende den Modus **Interactive** und dein bevorzugtes Modell.
5. Sende den folgenden Prompt:

   ```plaintext
   Implement this issue completely. Keep the single-file, dependency-free design, test the behavior in the integrated browser, and summarize the changes when finished.
   ```

Der neue Worktree hält dieses Feature von deinem Standard-Branch getrennt, bis du bereit bist, es zu prüfen und zu mergen.

## Den Diff selbst prüfen

Wenn der Agent Bericht erstattet, verlass dich nicht auf sein Wort.

1. Öffne das Flyout auf der rechten Seite und wähle den Reiter **Changes**.
2. Lies den Diff für jede Datei, die die Sitzung angefasst hat.
3. Teste das Feature im integrierten Browser und bestätige, dass es die Akzeptanzkriterien des Issues erfüllt.

![Illustration der Copilot-App-Sitzung mit geöffnetem Reiter Changes im Flyout auf der rechten Seite. Sie zeigt eine geänderte Datei, index.html, mit 142 hinzugefügten und 8 entfernten Zeilen sowie Inline-Diff-Zeilen neben dem Sitzungsverlauf.](../../../_images/first-steps-app-changes-tab.svg)

Der Reiter **Changes** listet jede Datei auf, die die Sitzung angefasst hat, mit dem Diff direkt darin.

## Zusammenfassung und nächste Schritte

Du hast ein Backlog erstellt, ein Issue in einer isolierten Sitzung umgesetzt und den Diff geprüft. Weiter geht es mit [Lektion 7: Erst planen, dann bearbeiten][next-lesson].

[next-lesson]: ../7-plan-mode/
