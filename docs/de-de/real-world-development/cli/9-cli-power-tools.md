---
title: "Lektion 9 - Slash-Befehle in GitHub Copilot CLI"
description: "Erkunde Slash-Befehle zum Verwalten des Kontexts, zur Modellauswahl, zum Teilen von Sitzungen und zur optionalen Delegation an die Cloud."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Wie jedes gute CLI-Tool bietet GitHub Copilot CLI viele Slash-Befehle für die Interaktion. Diese Befehle ermöglichen erweiterte Funktionen, Informationen im Hintergrund und zusätzliche Konfigurationsoptionen. Du hast bereits Befehle wie `/diff`, `/mcp`, `/skills`, `/agent` und `/pr` verwendet. Sehen wir uns ein paar weitere nützliche an.

In dieser Lektion wirst du:

- mit `/context` und `/compact` erkunden, wie Copilot den Unterhaltungskontext verwaltet.
- mit `/model` die dir zur Verfügung stehenden Modelle erkunden.
- erfahren, wie du mit `/share` eine Sitzung exportieren oder teilen kannst.
- optionale Befehle für parallele Arbeit, Worktrees und die Delegation an den Cloud-Agenten erkunden.

## Szenario

Du hast den Kern-Workflow der CLI abgeschlossen. Nun betrachten wir einige zusätzliche Möglichkeiten – den Kontext verwalten, Modelle wechseln, Sitzungen teilen und optional Arbeit an den [Copilot-Cloud-Agenten][about-cloud-agent] delegieren.

## Den Kontext von Copilot CLI erkunden

Bei größeren oder komplexeren Aufgaben kannst du an das maximale Kontextfenster des Modells stoßen. Copilot CLI komprimiert die Unterhaltung bei Bedarf automatisch, und du kannst sie mit Slash-Befehlen selbst einsehen oder komprimieren.

1. Kehre zu deinem Codespace zurück und starte Copilot CLI im Stammverzeichnis des Repositorys, falls es noch nicht geöffnet ist.
2. Gib Folgendes ein:

   ```plaintext
   /context
   ```

3. Beachte das Modell, die aktuelle Token-Nutzung und wie sich der Kontext auf Systemanweisungen, Tools, Nachrichten und freien Platz verteilt.
4. Komprimiere die Unterhaltung:

   ```plaintext
   /compact
   ```

5. Gib `/context` erneut ein und vergleiche das Ergebnis. Eine drastische Änderung ist möglicherweise nicht zu sehen, wenn die Unterhaltung bereits klein ist.

> [!NOTE]
> Copilot CLI komprimiert den Kontext automatisch, wenn sich das Fenster füllt. Verwende `/compact`, wenn du den Zeitpunkt selbst wählen möchtest. Verwende `/clear` oder `/new`, wenn du zu einer nicht zusammenhängenden Aufgabe wechselst und eine frische Unterhaltung möchtest.

## Dein Modell auswählen

Unterschiedliche Modelle haben unterschiedliche Stärken, und unterschiedliche Entwicklerinnen und Entwickler haben unterschiedliche Vorlieben. Mit Copilot CLI kannst du das gewünschte Modell auflisten und auswählen.

1. Gib Folgendes ein:

   ```plaintext
   /model
   ```

2. Erkunde die verfügbaren Modelle und die Nutzungsinformationen.
3. Behalte das aktuelle Modell, wähle ein anderes aus oder drücke <kbd>Esc</kbd>, um die Liste zu schließen.

## Eine Sitzung teilen

Die Zusammenarbeit im Team und der Austausch von Erkenntnissen helfen allen, KI-Tools besser zu nutzen. Der Befehl `/share` kann eine Sitzung in eine Markdown- oder HTML-Datei exportieren, einen teilbaren Link erstellen oder ein GitHub-Gist veröffentlichen.

1. Gib `/help` ein und sieh dir die `/share`-Optionen in deiner installierten Version an.
2. Wenn du diese Sitzung teilen möchtest, wähle das Ziel, das zu deinen Anforderungen passt, etwa `/share file` für einen lokalen Markdown-Export.
3. Prüfe den exportierten Inhalt, bevor du ihn an jemanden sendest oder veröffentlichst. Sitzungsexporte können Prompts, Antworten und Projektdetails enthalten.

Das Veröffentlichen eines Links oder Gists ist optional. Veröffentliche keine Inhalte des Repositorys oder der Unterhaltung, die dein Team nicht teilen möchte.

## Optional: Hochskalieren oder delegieren

Der Kern des Workshops ist abgeschlossen. Copilot CLI bietet außerdem Befehle für größere Aufgaben:

- `/fleet` kann unabhängige Teilaufgaben auf Subagenten aufteilen und parallel ausführen.
- `/worktree` kann einen isolierten Git-Worktree für eine separate Aufgabe erstellen.
- `/delegate` kann eine Aufgabe an den Copilot-Cloud-Agenten senden, der asynchron arbeitet und möglicherweise einen Pull Request öffnet.

Diese Befehle sind optional, weil sie zusätzliche Worktrees oder Remote-Arbeit erzeugen können. Starte eine neue, klar abgegrenzte Aufgabe, bevor du sie ausprobierst, und prüfe das Ergebnis in deinem normalen Ablauf. Wenn du dich tiefer mit asynchroner Agentenarbeit beschäftigen möchtest, fahre mit dem [Cloud-Agent-Workshop][cloud-workshop] fort.

## Zusammenfassung und nächste Schritte

Mit Slash-Befehlen in Copilot CLI kannst du es konfigurieren, Sitzungen teilen und sehen, was im Hintergrund passiert. In dieser Lektion hast du:

- mit `/context` und `/compact` erkundet, wie Copilot den Unterhaltungskontext verwaltet.
- mit `/model` die dir zur Verfügung stehenden Modelle erkundet.
- erfahren, wie du mit `/share` eine Sitzung exportieren oder teilen kannst.
- optionale Befehle für parallele Arbeit, Worktrees und die Delegation an den Cloud-Agenten erkundet.

Es gibt noch weitere Slash-Befehle und mit Copilot CLI noch viel mehr zu entdecken! Lass uns unsere Reise abschließen, indem wir [rückblickend betrachten, was wir gelernt haben][next-lesson], und einige nächste Schritte zum Weiterlernen aufzeigen.

## Ressourcen

- [Befehlsreferenz für Copilot CLI][cli-reference]
- [Kontextverwaltung in Copilot CLI][context-management]
- [Informationen zum Copilot-Cloud-Agenten][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
