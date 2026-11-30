---
title: "Lektion 5 - Das Projekt veröffentlichen"
description: "Mach aus dem lokalen Weltraum-Quiz-Experiment ein öffentliches GitHub-Repository."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

Veröffentliche das Weltraum-Quiz, damit du Issues verwalten, isolierte Worktrees verwenden und einen Pull-Request-Workflow durchlaufen kannst.

In dieser Lektion wirst du:

- den Ordner als Git-Repository initialisieren.
- ein öffentliches GitHub-Repository erstellen und per Push hochladen.
- das Projekt in der Copilot App mit GitHub verknüpfen.

## Das Repository veröffentlichen

> [!WARNING]
> Je nach deinen Genehmigungseinstellungen fragt der Agent möglicherweise vor dem Erstellen eines Repositorys oder dem Pushen von Code nach einer Bestätigung, oder diese Aktionen werden automatisch genehmigt. Mit **Approve all** darfst du keine separate Bestätigungsabfrage erwarten. Prüfe deine Einstellungen, die angeforderte Aktion und das Ziel, bevor du den Veröffentlichungs-Prompt sendest.

Sende den folgenden Prompt:

```plaintext
Initialize this folder as a Git repository, create an initial commit, and create a new public GitHub repository named space-quiz in my account. Push the current branch and set it as the default branch. Refresh the project within this app so the GitHub project is linked.
```

Nachdem der Agent fertig ist:

1. Öffne das neue Repository auf GitHub.
2. Stelle sicher, dass `index.html` vorhanden ist.
3. Kehre zur Copilot App zurück und bestätige, dass das Projekt mit dem Repository verknüpft ist.

## Zusammenfassung und nächste Schritte

Dein Projekt ist jetzt ein GitHub-Repository. Weiter geht es mit [Lektion 6: Mit Issues und Sitzungen arbeiten][next-lesson].

[next-lesson]: ../6-issues-and-sessions/
