---
title: "Lektion 5 - Einen quality-checks-Skill anpassen und verwenden"
description: "Erkunde den vorhandenen quality-checks-Skill, passe sein Berichtsformat an und nutze ihn, um die Filterfunktion zu validieren."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Zum Schreiben von Code gehört mehr als nur das Schreiben von Code. Wir konnten manuell validieren, dass der Code funktioniert, und haben Anweisungsdateien genutzt, damit er unsere Standards einhält. Aber wie sieht es mit Tests aus? Mit Linting? Mit all den anderen Teilen der Continuous Integration (CI)?

Für solche Aufgaben sind **Agent Skills** die beste Wahl! Skills helfen Copilot zu verstehen, wie solche Vorgänge richtig auszuführen sind.

In dieser Lektion wirst du:

- den vorhandenen Skill `quality-checks` erkunden.
- das Format seiner Ergebnisse anpassen.
- den Skill neu laden und ausführen.

## Szenario

Tailspin Toys verwendet den Skill `quality-checks` für Unit-Tests, Lint und Typprüfungen. Das Team möchte den Bericht verbessern, damit die Ergebnisse leichter lesbar sind.

## Anweisungen, Skripte und Ressourcen

Agent Skills bündeln wiederverwendbare Aufgabenanweisungen, ausführbare Skripte und unterstützende Ressourcen, die ein Agent bei Bedarf lädt. Im Kern sind sie ein Ordner mit dem Namen des Skills, der eine Markdown-Datei namens `SKILL.md` enthält. Das Markdown enthält Frontmatter mit einem Namen und einer Beschreibung, die den Skill definieren, einen Überblick darüber, was er tut, und Hinweise, wann er aufgerufen werden sollte. Der Ordner kann außerdem Unterordner mit Skripten und anderen Ressourcen enthalten, die der Skill beim Aufruf verwenden kann.

> [!NOTE]
> Zusätzliche Ordner und Dateien sind für einen Skill nicht erforderlich. Der Skill `quality-checks` von Tailspin Toys enthält nur `SKILL.md`, weil er die vorhandenen Befehle des Projekts verwendet.

Skills können im Ordner `.github/skills` eines Projekts liegen und so zu einem Repository-Asset werden, das vom Team gemeinsam genutzt und wiederverwendet wird, oder im Benutzer-Skills-Ordner unter `~/.copilot/skills`.

## Den Skill erkunden

Erkunden wir den Skill `quality-checks`, den das Tailspin-Toys-Team zum Ausführen von Unit-Tests, Lint und Typprüfungen erstellt hat.

1. Kehre zu deinem Codespace zurück. Öffne im Codespaces-Editor die Datei `.github/skills/quality-checks/SKILL.md`.
2. Lies `name` und `description` am Anfang. Die Beschreibung hilft Copilot zu verstehen, wann der Skill aufgerufen werden soll.
3. Lies die Anweisungen und beachte, wie sie Copilot durch den Test- und Linting-Prozess führen.
4. Beachte, dass der Skill noch keinen Abschnitt **Results output formatting** enthält.

## Den Skill vor einer Änderung ausführen

Skills können direkt über Copilot CLI oder in natürlicher Sprache aufgerufen werden. Bitten wir Copilot, die drei Prüfungen des Skills auszuführen.

1. Kehre zur Filter-Unterhaltung im interaktiven Modus zurück.
2. Verwende den folgenden Prompt:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Beachte den Bericht am Ende.

## Den Bericht anpassen

Gut, wir hätten gern einen besseren Bericht, der uns sagt, was ausgeführt wurde, ob es erfolgreich war und was die Tools tatsächlich gemeldet haben. Aktualisieren wir unseren Skill, um diesen Bericht zu erzeugen!

1. Kehre zu `.github/skills/quality-checks/SKILL.md` zurück.
2. Füge am Ende der Datei den folgenden Abschnitt hinzu:

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. Die Datei wird automatisch gespeichert.

## Den aktualisierten Skill ausführen

Nachdem wir die Änderung vorgenommen haben, sehen wir sie in Aktion! Copilot CLI kann bearbeitete Skills neu laden, ohne die Unterhaltung neu zu starten.

1. Gib Folgendes ein:

   ```plaintext
   /skills reload
   ```

2. Verwende exakt denselben Prompt wie zuvor:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Beachte den Bericht am Ende und vergleiche ihn mit dem ersten Bericht.

## Zusammenfassung und nächste Schritte

Du hast einen vorhandenen Agent Skill angepasst und verwendet. In dieser Lektion hast du:

- den Skill `quality-checks` für Unit-Tests, Lint und Typprüfungen erkundet.
- das Format seiner Ergebnisse angepasst.
- den Skill neu geladen und ausgeführt.

Diese Änderung begleitet die Filterfunktion im Feature-PR. Als Nächstes erlaubst du Copilot, [über den Playwright-MCP-Server][next-lesson] direkt mit der Website zu interagieren.

## Weitere Skill-Beispiele

Diese Community-Beispiele dienen als Referenz und sind keine zusätzlichen Aufgaben:

- [Agent-Skills-Spezifikation][skill-spec]
- [Beitrags-Workflow: `make-repo-contribution`][contribution-example]
- [Anforderungsdokumente: `prd`][prd-example]
- [Diagramme und ein mitgeliefertes Exportskript: `drawio`][drawio-example]
- [Browsertests: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
