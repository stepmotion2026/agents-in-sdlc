---
title: "Lektion 1 - GitHub Copilot CLI installieren"
description: "Installiere und authentifiziere Copilot CLI in deinem Codespace, verschaffe dir einen Überblick und finde das vorbereitete Filter-Issue."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

[GitHub Copilot CLI][about-copilot-cli] ist ein leistungsstarker agentischer Coding-Assistent, der in deinem Terminal läuft. Damit kannst du Codebasen erkunden, Code generieren, Befehle ausführen und mit externen Tools interagieren – alles über die Befehlszeile. Du kannst Aufgaben abgeben, Änderungen anfordern und im Flow bleiben. Der erste Schritt ist, wie du dir denken kannst, die Installation des Tools! Zum Glück gelingt das mit Tools, die du bereits kennst.

In dieser Lektion wirst du:

- GitHub Copilot CLI mit npm installieren.
- dich mit deinem GitHub-Konto authentifizieren.
- dem Workshop-Repository vertrauen und eine kurze Unterhaltung ausprobieren.
- das Filter-Issue über den integrierten GitHub-MCP-Server finden.

## Szenario

Dein Team beginnt, KI-Agenten einzusetzen, um ein wachsendes Backlog abzuarbeiten. Copilot CLI bringt diese Fähigkeit ins Terminal, wo viele Entwicklerinnen und Entwickler ohnehin zu Hause sind. In dieser Lektion installierst du das Tool, authentifizierst dich und machst es für den Rest des Workshops einsatzbereit.

## Copilot CLI installieren

Du kannst Copilot CLI über [npm][install-cli], WinGet und Homebrew installieren. Da GitHub Codespaces mit vorinstalliertem Node.js geliefert wird, verwendest du npm.

1. Kehre zu deinem Codespace zurück und öffne ein Terminal.
2. Prüfe, ob Node.js installiert ist und die Versionsanforderung erfüllt:

   ```bash
   node --version
   ```

   Du solltest Version 24 oder höher sehen.

3. Installiere Copilot CLI global:

   ```bash
   npm install -g @github/copilot
   ```

4. Prüfe die Installation:

   ```bash
   copilot --version
   ```

   Du solltest die Versionsnummer angezeigt bekommen.

## Mit GitHub authentifizieren

Beim ersten Start fordert Copilot CLI dich auf, dich mit deinem GitHub-Konto zu authentifizieren.

1. Starte Copilot CLI:

   ```bash
   copilot
   ```

2. Folge bei Aufforderung den Anweisungen zum Gerätecode, um Copilot CLI zu authentifizieren und zu autorisieren.
3. Copilot CLI zeigt die folgende Abfrage an:

   ```plaintext
   Copilot can read files in this folder and, with your permission, edit them or run code and shell commands. It will remember your permissions for the rest of this session.

   Do you trust the files in this folder?
   ```

4. Prüfe, ob der Pfad dein Tailspin-Toys-Repository ist, und antworte dann mit Ja, indem du **Yes, and remember this folder for future sessions** auswählst.

> [!NOTE]
> In einem Codespace bist du möglicherweise bereits über deine GitHub-Sitzung authentifiziert. Wenn Copilot CLI ohne Authentifizierungsabfrage startet, bist du startklar!

## Orientierung gewinnen

Befehle an der normalen Shell-Eingabeaufforderung werden direkt in deinem Codespace ausgeführt. Nachdem Copilot CLI gestartet ist, geht natürliche Sprache an den Agenten, und Slash-Befehle steuern die Unterhaltung.

1. Gib `/model` ein, wähle mit den Pfeiltasten **Auto** aus, drücke <kbd>Enter</kbd> und drücke zur Bestätigung erneut <kbd>Enter</kbd>.
2. Gib `/help` ein, um die Befehle zu sehen, die in deiner installierten Version verfügbar sind, und drücke dann <kbd>Esc</kbd>, um die Hilfe zu schließen.
3. Stelle Copilot eine einfache Frage, um zu prüfen, ob alles funktioniert:

   ```plaintext
   What are the key files in this project?
   ```

4. Lies die Antwort und beobachte, wie Copilot das Repository erkundet, bevor es antwortet.
5. Gib `/mcp list` ein und bestätige, dass der integrierte GitHub-MCP-Server verfügbar ist.
6. Bitte Copilot, das Filter-Issue zu finden:

   ```plaintext
   Using GitHub MCP, find the issue in this repository titled "Allow users to filter games by category and publisher." Give me its URL and a short summary. Don't change anything.
   ```

7. Öffne die URL und lies das Issue. Du wirst es nach einer kurzen ersten Änderung verwenden.

> [!TIP]
> Eine normale Copilot-CLI-Sitzung arbeitet in dem Branch, der gerade in deinem Terminal ausgecheckt ist. Sie erstellt nicht automatisch einen Worktree. Vor jeder Änderung erstellst du einen Feature-Branch.

## Die Workshop-Abkürzung verwenden

Copilot CLI fragt normalerweise nach, bevor es Tools außerhalb seiner festgelegten Berechtigungen verwendet. Für diesen Workshop startest du es mit `--yolo` neu, einer vom Benutzer freigegebenen Abkürzung, die diese Genehmigungsabfragen im Codespace entfernt, damit du dich auf die Übungen konzentrieren kannst.

> [!CAUTION]
> `--yolo` aktiviert vollständige automatische Berechtigungen (`--allow-all-tools`, `--allow-all-paths` und `--allow-all-urls`). Verwende es nur in einer isolierten Umgebung wie einem Codespace oder einer VM und lege dafür niemals einen Alias als Standard für die tägliche Entwicklung an. Details findest du unter [Tool-Nutzung erlauben und verweigern][allow-all-warning].

Für diesen Workshop aktiviert `--enable-all-github-mcp-tools` die lesenden und schreibenden GitHub-MCP-Tools, die spätere Lektionen für die Arbeit mit Issues und Pull Requests verwenden. Der Codespace beschränkt den Zugriff auf deinen lokalen Computer, aber authentifizierte GitHub-Ressourcen sind trotzdem real. Prüfe Änderungen, bevor du sie veröffentlichst oder mergst.

1. Beende Copilot CLI mit `/exit`.
2. Starte es im Stammverzeichnis des Repositorys erneut:

   ```bash
   copilot --yolo --enable-all-github-mcp-tools
   ```

3. Stelle eine weitere kurze Frage zum Projekt, um zu bestätigen, dass die Unterhaltung funktioniert, und beende dann mit `/exit`.

Copilot speichert Unterhaltungen automatisch. Wenn du später Anweisungen änderst oder einen Agenten hinzufügst, kehrst du mit `copilot --resume` zur selben Feature-Unterhaltung und zum selben Branch zurück.

## Zusammenfassung und nächste Schritte

Glückwunsch! In dieser Lektion hast du:

- GitHub Copilot CLI mit npm installiert.
- dich mit deinem GitHub-Konto authentifiziert.
- dem Workshop-Repository vertraut und eine kurze Unterhaltung ausprobiert.
- das Filter-Issue über den integrierten GitHub-MCP-Server gefunden.

Als Nächstes [startest du deine erste gezielte Änderung][next-lesson] und lässt mit Copilot CLI eine Sternebewertung auf den Spielkarten anzeigen.

## Ressourcen

- [GitHub Copilot CLI installieren][install-cli]
- [Informationen zu GitHub Copilot CLI][about-copilot-cli]
- [Befehlsreferenz für Copilot CLI][cli-reference]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-add-star-rating/
[install-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[allow-all-warning]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli#allowing-and-denying-tool-use
