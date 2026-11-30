---
title: "Lektion 7 - Einen QA-Agenten erstellen und verwenden"
description: "Erstelle einen benutzerdefinierten QA-Agenten, der Issue-Anforderungen, den Skill quality-checks und Playwright MCP kombiniert."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Du hast den Skill `quality-checks` genutzt, um automatisierte Prüfungen auszuführen, und Playwright MCP, um die Filterfunktion in einem Browser zu beobachten. Jetzt bringst du diese Fähigkeiten in einem benutzerdefinierten Agenten mit einem klar definierten QA-Prozess zusammen.

In dieser Lektion wirst du:

- erkunden, wie ein benutzerdefinierter Agent mit Anweisungen, Skills und MCP-Tools zusammenarbeitet.
- ein wiederverwendbares Qualitätssicherungsprofil erstellen und prüfen.
- den QA-Agenten auswählen und seine Ergebnisse anhand des Filter-Issues prüfen.

## Szenario

Tailspin Toys wünscht sich vor dem Öffnen eines Pull Requests (PR) eine einheitliche Prüfung von Anforderungen, Codequalität, automatisierten Prüfungen, Testabdeckung und Browserverhalten. Ein benutzerdefinierter Agent kann diesen QA-Prozess koordinieren und einen wiederverwendbaren Bericht liefern.

## Was ist ein benutzerdefinierter Agent?

Ein benutzerdefinierter Agent ist eine spezialisierte Version von Copilot, die in einem Markdown-Profil definiert wird. Das Profil beschreibt den Zweck, die Anweisungen und die verfügbaren Tools des Agenten. Für diesen Workshop definierst du eine QA-Rolle in `.github/agents/qa.agent.md` und wählst sie in Copilot CLI aus.

Die Anpassungen, die du bisher verwendet hast, haben unterschiedliche Aufgaben. Repository-Anweisungen beschreiben die Standards des Teams. Der Skill `quality-checks` bündelt wiederholbare Prüfungen. Playwright MCP stellt Browser-Tools bereit. Das QA-Profil teilt Copilot mit, wie es diese Fähigkeiten nutzt, um Anforderungen zu bewerten und Ergebnisse zu melden. Es ersetzt sie nicht und erfordert keine weitere Unterhaltung.

## Das QA-Profil erstellen

Bevor du den Feature-PR öffnest, bittest du Copilot, ein wiederverwendbares QA-Profil zu erstellen. Das Profil definiert sowohl die Prüfungen, die QA durchführt, als auch die Grenzen, die es einhalten muss.

1. Kehre zu deinem Codespace zurück und bestätige, dass sich die Filter-Unterhaltung im interaktiven Modus befindet.
2. Bitte den Standard-Agenten, den neuen benutzerdefinierten Agenten zu erstellen:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Das Profil prüfen

Bevor du den neuen Agenten verwendest, prüfe sein Profil, um zu bestätigen, dass Copilot den beabsichtigten QA-Ablauf und die Grenzen erfasst hat. Das verhindert, dass ein unvollständiger oder zu weit gefasster Agent das Feature verändert, obwohl du es nur verifizieren lassen möchtest.

1. Gib `/diff` ein und öffne `.github/agents/qa.agent.md`.
2. Lies das Frontmatter. Die `description` ist erforderlich; `name` ist optional, aber mit ihm erhält der Agent einen klaren Anzeigenamen.
3. Lies die Profilanweisungen und bestätige, dass QA von den Anforderungen ausgeht, die Repository-Anweisungen befolgt, den Skill `quality-checks` ausführt und Playwright MCP verwendet.
4. Bestätige, dass QA unterstützende Nachweise meldet, vor Änderungen am Implementierungscode nachfragt und keine Änderungen committet oder Pull Requests öffnet.
5. Wenn dem generierten Profil eine dieser Zuständigkeiten oder Grenzen fehlt, bitte den Standard-Agenten, es zu überarbeiten, bevor du fortfährst.

## QA gegen das Issue ausführen

Copilot CLI lädt Projekt-Agenten, wenn eine Unterhaltung beginnt. Setze nach dem Erstellen des Profils dieselbe Filter-Unterhaltung fort und wähle dann QA aus, damit es das Issue und die Planungsentscheidungen nutzen kann, die bereits im Kontext sind.

1. Aktiviere den Agenten mit dem folgenden Prompt:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Da du den Agenten gerade erst erstellt hast, wird er möglicherweise nicht in der Liste der verfügbaren Agenten angezeigt. Er ist vorhanden, und der obige Befehl aktiviert ihn.

2. Verwende den folgenden Prompt, um den QA-Agenten zu bitten, das Feature zu prüfen:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. Der QA-Agent macht sich an die Arbeit!
4. Lies den Bericht, den er liefert, sobald er mit seiner Arbeit fertig ist!

## Zusammenfassung und nächste Schritte

Du hast dem Workflow eine wiederverwendbare Spezialistenrolle hinzugefügt und ihre Arbeit geprüft. In dieser Lektion hast du:

- erkundet, wie ein benutzerdefinierter Agent mit Anweisungen, Skills und MCP-Tools zusammenarbeitet.
- ein wiederverwendbares Qualitätssicherungsprofil erstellt und geprüft.
- den QA-Agenten ausgewählt und seine Ergebnisse anhand des Filter-Issues geprüft.

Jetzt liegen die Umsetzung, die Skill-Aktualisierung, das QA-Profil, die Tests und der Verifizierungsbericht zur Prüfung bereit. Als Nächstes [führst du sie in einem Feature-PR zusammen und verwendest Agent Merge][next-lesson].

## Ressourcen

- [Benutzerdefinierte Agenten für Copilot CLI erstellen][create-agents]
- [Konfiguration benutzerdefinierter Agenten][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
