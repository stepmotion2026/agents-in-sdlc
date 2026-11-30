---
title: "Lektion 6 - Funktionalität mit Playwright MCP validieren"
description: "Prüfe oder konfiguriere Playwright MCP in Copilot CLI und nutze es, um die Filterfunktion in einem Browser zu erkunden."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Wie bereits erwähnt, gehört zum Schreiben von Code mehr als nur das Schreiben von Code. Wir müssen mit Daten und externen Diensten arbeiten und Copilot sogar zusätzliche Automatisierungen zur Verfügung stellen. Hier kommen MCP-Server ins Spiel. MCP-Server ermöglichen es Copilot, über das hinauszugehen, was in die CLI integriert ist, und stellen noch mehr Tools und Dienste bereit.

In dieser Lektion wirst du:

- verstehen, was das Model Context Protocol (MCP) ist und wie Copilot CLI es verwendet.
- den Playwright-MCP-Server hinzufügen, falls er noch nicht verfügbar ist.
- den Agenten bitten, einen Browser zu steuern und deine Filterfunktion zu erkunden.

## Szenario

Unit- und End-to-End-Tests sind wichtig, aber um Aktualisierungen der Benutzeroberfläche zu validieren, muss man tatsächlich mit ihr interagieren. Du möchtest Copilot erlauben, die Website, an der du arbeitest, wie ein Benutzer zu verwenden, um die Durchführung von Änderungen weiter zu automatisieren und mehr Vertrauen zu schaffen, dass die Aktualisierungen wie erwartet funktionieren.

## Was ist das Model Context Protocol (MCP)?

Das [Model Context Protocol (MCP)][mcp-blog-post] bietet KI-Agenten eine Möglichkeit, mit externen Tools und Diensten zu kommunizieren. Mit MCP können KI-Agenten in Echtzeit mit externen Tools und Diensten kommunizieren. Dadurch können sie auf aktuelle Informationen zugreifen und in deinem Auftrag Aktionen ausführen.

Auf diese Tools und Ressourcen wird über einen MCP-Server zugegriffen, der als Brücke zwischen dem KI-Agenten und den externen Tools und Diensten fungiert. Jeder MCP-Server stellt einen anderen Satz an Tools und Ressourcen bereit, auf die der KI-Agent zugreifen kann.

Einige beliebte bestehende MCP-Server sind:

- **[GitHub-MCP-Server][github-mcp]**: Bietet Zugriff auf APIs zur Verwaltung von GitHub-Repositorys, Issues und Pull Requests.
- **[Playwright-MCP-Server][playwright-mcp-server]**: Bietet Funktionen zur Browserautomatisierung mit Playwright.

Es gibt viele weitere MCP-Server. GitHub hostet eine [MCP-Registry][mcp-registry], um die Auffindbarkeit und Beiträge im Ökosystem zu fördern.

> [!CAUTION]
> Behandle MCP-Server wie jede andere Abhängigkeit in deinem Projekt. Prüfe vor der Verwendung den Quellcode, überprüfe den Herausgeber und bedenke die Auswirkungen auf die Sicherheit.

## Den Playwright-MCP-Server hinzufügen

Falls der Playwright-MCP-Server noch nicht verfügbar ist, füge ihn hinzu, damit Copilot wie ein Benutzer mit der Website interagieren kann.

> [!NOTE]
> Wenn Playwright MCP in Copilot CLI bereits konfiguriert ist, überspringe diese Einrichtungsschritte und fahre mit dem nächsten Abschnitt fort.

1. Kehre zu deinem Codespace zurück.
2. Öffne den Dialog zum Hinzufügen eines MCP-Servers, indem du in Copilot CLI den folgenden Befehl eingibst:

   ```plaintext
   /mcp add
   ```

3. Gib als Namen `playwright` ein und drücke dann <kbd>Tab</kbd>.
4. Bestätige den Servertyp **STDIO**, indem du <kbd>Enter</kbd> drückst, und drücke dann <kbd>Tab</kbd>.
5. Füge Folgendes in das Feld **Command** ein:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Drücke <kbd>Control</kbd>+<kbd>S</kbd> (Mac) oder <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux), um den neuen MCP-Server zu speichern.
7. Drücke <kbd>Esc</kbd>, um den MCP-Dialog zu verlassen.

## Copilot bitten, die Funktion über Playwright zu erkunden

Zuvor hast du manuell bestätigt, dass die Funktionalität wie erwartet arbeitet. Nutzen wir jetzt den in Copilot verfügbaren Playwright-MCP-Server, um dasselbe zu tun!

1. Verwende den folgenden Prompt, um Copilot anzuweisen, die Funktionalität mit dem Playwright-MCP-Server zu validieren:

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Du musst Copilot eigentlich nicht sagen, dass es den MCP-Server verwenden soll, da es das in der Regel selbst herausfindet. Aber da du weißt, was es verwenden sollte, schadet es nie, es in die richtige Richtung zu lenken! Das sorgt für konsistentere Ergebnisse und spart nebenbei einige Tokens.

2. Sieh zu, wie Copilot die verschiedenen Schritte auflistet, die es im Browser ausführt, um zu bestätigen, dass die Funktionalität arbeitet.
3. Lies den Bericht und stelle sicher, dass sich alles wie erwartet verhält.

Copilot startet den Server, nutzt Playwright, um mit der Website zu interagieren, beendet den Server und liefert dir einen Bericht.

## Zusammenfassung und nächste Schritte

Glückwunsch, du hast den Playwright-MCP-Server verwendet, um dein Feature aus Copilot CLI heraus in einem echten Browser zu erkunden! Zur Wiederholung, du hast:

- gelernt, was das Model Context Protocol (MCP) ist und wie Copilot CLI es verwendet.
- den Playwright-MCP-Server hinzugefügt, falls er noch nicht verfügbar war.
- den Agenten gebeten, einen Browser zu steuern und deine Filterfunktion zu erkunden.

Als Nächstes [erstellst du einen benutzerdefinierten QA-Agenten][next-lesson], der den Skill und die Browser-Tools in einer Spezialistenrolle zusammenbringt.

## Ressourcen

- [Was zum Kuckuck ist MCP und warum sprechen alle darüber?][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [MCP-Server zu Copilot CLI hinzufügen][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
