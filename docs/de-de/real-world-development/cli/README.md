---
slug: de-de/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Erstelle, prüfe und liefere zwei Tailspin-Toys-Änderungen aus und lerne dabei die Modi, Anpassungen, MCP-Tools und die Pull-Request-Automatisierung von Copilot CLI kennen."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** bringt GitHub Copilot als agentischen Coding-Assistenten in dein Terminal. Er erkundet Codebasen, generiert Code, führt Befehle aus und verbindet sich mit externen Tools – alles über die Befehlszeile, sodass du im Flow bleibst, ohne zu einem grafischen Editor zu wechseln.

Der Workshop folgt einem durchgängigen Tailspin-Toys-Workflow:

1. Bereite das Projekt in GitHub Codespaces vor, installiere Copilot CLI und verschaffe dir einen Überblick.
2. Nimm eine gezielte Änderung für Sternebewertungen vor, prüfe sie im Browser und merge deinen ersten Pull Request (PR) manuell.
3. Starte mit dem Filter-Issue, lege den Ansatz im Plan-Modus fest, setze ihn im Autopilot-Modus um und prüfe ihn dann im interaktiven Modus.
4. Aktualisiere die Repository-Anweisungen und wende sie auf die Filterarbeit an.
5. Passe den vorhandenen Skill `quality-checks` an und nutze ihn, um die Projektprüfungen auszuführen.
6. Füge den Playwright-Server für das Model Context Protocol (MCP) hinzu und erkunde damit die Filterfunktion in einem Browser.
7. Erstelle einen benutzerdefinierten Agenten für die Qualitätssicherung (QA) und nutze ihn, um Anforderungen, Abdeckung und Verifizierungsnachweise zu prüfen.
8. Prüfe die vollständige Filteränderung und verwende Agent Merge für den Filter-PR.
9. Erkunde nützliche Slash-Befehle für Kontext, Modelle, Teilen und die optionale Delegation an die Cloud.

Damit der Workshop fokussiert bleibt, erstellst du zwei PRs: Sternebewertungen und anschließend die Filterfunktion mit den Anweisungsänderungen, der Skill-Aktualisierung, dem QA-Profil und den Tests. Die Filter- und Qualitätsarbeit nutzt eine gemeinsame Unterhaltung und einen gemeinsamen Branch, sodass du beim Erkunden jedes Tools auf deiner bisherigen Arbeit aufbauen kannst.

## Lektionen

| Lektion | Thema | Beschreibung |
| ------ | ----- | ----------- |
| [0. Voraussetzungen][ex0] | Einrichtung | Repository und Codespace erstellen |
| [1. Copilot CLI installieren][ex1] | Installation | Copilot CLI installieren und authentifizieren, dann einen Überblick verschaffen |
| [2. Sternebewertungen hinzufügen: ein schneller Erfolg][ex2] | Erste Änderung | Vorhandene Bewertungen und den Null-Fallback anzeigen, dann den ersten PR mergen |
| [3. Agent-Modi: Plan und Autopilot][ex3] | Agent-Modi | Das Feature anhand seines Issues planen, mit Autopilot umsetzen und dann im interaktiven Modus prüfen |
| [4. Copilot mit benutzerdefinierten Anweisungen steuern][ex4] | Kontext | Anweisungen erkunden und aktualisieren, dann auf die Filterfunktion anwenden |
| [5. Einen quality-checks-Skill anpassen und verwenden][ex5] | Wiederholbare Prüfungen | Den vorhandenen Skill erkunden, sein Berichtsformat ändern und ihn ausführen |
| [6. Funktionalität mit Playwright MCP validieren][ex6] | Browserbeobachtung | MCP in der CLI konfigurieren und das Filterverhalten untersuchen |
| [7. Einen QA-Agenten erstellen und verwenden][ex7] | Anforderungen und Abdeckung | Ein Spezialistenprofil erstellen und auswählen, dann abschließende Verifizierungsnachweise sammeln |
| [8. Den Feature-PR erstellen und mergen][ex8] | Prüfen und mergen | Die vollständige Änderung prüfen, den PR erstellen und Agent Merge verwenden |
| [9. Slash-Befehle in GitHub Copilot CLI][ex9] | CLI-Funktionen | Kontext, Modelle, Teilen und die optionale Delegation an den Cloud-Agenten erkunden |
| [10. Zusammenfassung und nächste Schritte][ex10] | Zusammenfassung | Den Workflow, wiederverwendbare Anpassungen und weitere Ressourcen durchgehen |
| [Optional: Foundry einbinden][foundry] | Gehostete Agenten | Ein Modell vorbereiten, einen katalogbasierten Agenten bereitstellen und ihn mit der Website verbinden |

## Voraussetzungen

Stelle vor der Teilnahme an diesem Workshop sicher, dass du Folgendes hast:

- [ ] Ein GitHub-Konto mit einem aktiven Plan **Copilot Student, Pro, Pro+, Business oder Enterprise**
- [ ] Die Berechtigung, ein Repository und einen Codespace zu erstellen
- [ ] Grundlegende Erfahrung mit dem Terminal oder der Befehlszeile

> [!TIP]
> Kein kostenpflichtiger Plan? Verifizierte Studierende können GitHub Copilot über [GitHub Education][student-plan] kostenlos erhalten. Der Plan **Copilot Student** enthält die Agent-, MCP-, Code-Review- und Copilot-CLI-Funktionen, die dieser Workshop verwendet.

> [!NOTE]
> Wenn du Copilot Business oder Copilot Enterprise verwendest, stelle sicher, dass dein Administrator Copilot CLI für die Nutzung aktiviert hat.

## Loslegen

**[Beginne mit den Voraussetzungen →][ex0]**

[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[student-plan]: https://github.com/education/students
[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
