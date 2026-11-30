---
title: "Lektion 10 - Zusammenfassung und nächste Schritte"
description: "Rekapituliere den Copilot-CLI-Workflow, zwei Pull Requests, wiederverwendbare Anpassungen und weiterführende Ressourcen."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Du hast GitHub Copilot CLI in einem durchgängigen Tailspin-Toys-Workflow verwendet. Du hast:

- einen Codespace vorbereitet, Copilot CLI installiert, das Projekt erkundet und das vorbereitete Filter-Issue gefunden.
- Sternebewertungen hinzugefügt, das Ergebnis in einem weitergeleiteten Browser geprüft und deinen ersten Pull Request (PR) manuell gemergt.
- mit dem Filter-Issue begonnen, den Ansatz im Plan-Modus festgelegt, ihn im Autopilot-Modus umgesetzt und im interaktiven Modus geprüft.
- den Agenten mit benutzerdefinierten Anweisungen gesteuert, dann den vorhandenen Skill `quality-checks` angepasst und damit Unit-Tests, Lint- und Typprüfungen ausgeführt.
- den Playwright-Server für das Model Context Protocol (MCP) hinzugefügt und damit die Filterfunktion in einem echten Browser erkundet.
- einen benutzerdefinierten Agenten für die Qualitätssicherung (QA) erstellt und ausgewählt, um Anforderungen, Abdeckung, Skill-Ergebnisse und Browser-Nachweise zu bewerten.
- die vollständige Filteränderung geprüft und Agent Merge für den Filter-PR freigegeben.
- Slash-Befehle für Kontext, Modelle, Teilen und die optionale Delegation an die Cloud erkundet.

## Was du ausgeliefert hast

Der Workshop hat zwei PR-Meilensteine, jeweils auf einem eigenen Branch vom aktualisierten `main`:

1. **Sternebewertungen:** die vorhandene `starRating` und einen expliziten Status „nicht bewertet“ auf Spielkarten anzeigen.
2. **Filterung und Qualitäts-Workflow:** die Filterung implementieren, die Anweisungen aktualisieren und auf das Feature anwenden, den Bericht von `quality-checks` anpassen, ein QA-Profil erstellen und die zugehörigen Tests einbeziehen.

Von der Planung der Filterung bis zum Öffnen ihres PRs hast du dieselbe Unterhaltung und denselben Branch verwendet. Wir haben diese Arbeit in einem PR zusammengefasst, um den Workshop zu straffen.

## Verschiedene Arten der Verifizierung

Du hast den Code auf mehrere Arten geprüft: automatisierte Tests, deine eigene Browser-Inspektion und die Browser-Erkundung durch Copilot über MCP. Der Skill `quality-checks` hat Unit-Tests, Lint- und Typprüfungen ausgeführt und sie in deinem neuen Format berichtet. QA hat diese Ergebnisse vor dem PR mit einer Prüfung der Anforderungen und der Testabdeckung zusammengeführt.

Hinzugefügte Tests sollten echte Lücken schließen; ein QA-Durchlauf, der keine neuen Tests erfordert, kann korrekt sein. Prüfe Code und Nachweise, bevor du den Merge freigibst, und aktualisiere betroffene Nachweise nach Änderungen.

## Bewährte Vorgehensweisen

Der Kontext und die Tools, die du Copilot gibst, prägen seine Arbeit. In diesem Workshop hast du Anweisungen aktualisiert, einen Skill angepasst, ein QA-Profil erstellt und einen MCP-Server konfiguriert. Verwende diese Anpassungen in mehreren Unterhaltungen wieder und passe sie an, wenn sich die Anforderungen deines Teams ändern. Anweisungen legen Standards fest, Skills beschreiben wiederholbare Aufgaben, benutzerdefinierte Agenten definieren Spezialistenrollen, und MCP-Server verbinden externe Tools. Prüfe die tatsächlichen Änderungen und Tool-Ergebnisse, nicht nur die Zusammenfassung des Agenten.

Stimme **Modus und Modell** auf die Aufgabe ab. Verwende **Plan**, um einen Ansatz vor dem Bauen zu durchdenken, **Interactive**, um bei fokussierten Änderungen eingebunden zu bleiben, und **Autopilot** für klar abgegrenzte Aufgaben. Wähle ein schnelleres Modell für Routinearbeiten und ein leistungsfähigeres Modell für komplexe Aufgaben.

Kontext ist weiterhin genauso wichtig wie die Infrastruktur. Wenn du klar beschreibst, *was* gebaut werden soll, *warum* und *wie*, verändert das die Ergebnisse spürbar.

## Weitere Möglichkeiten zum Erkunden

Du hast den Kern-Workflow durchgearbeitet. Ein paar weitere CLI-Funktionen, die einen Blick wert sind:

- `/review`, um den Code-Review-Agenten Änderungen analysieren zu lassen.
- `/rubber-duck`, um ein Problem durchzusprechen und eine weitere Perspektive zu erhalten.
- `/fleet`, um unabhängige Teilaufgaben parallel zu orchestrieren.
- `/worktree`, um eine separate Aufgabe zu isolieren.
- `/delegate`, um eine Aufgabe an den Copilot-Cloud-Agenten zu senden.

## Nächste Schritte

Der beste Weg, mit einem Tool besser zu werden, ist, es weiter zu nutzen! Setze es für Produktionscode ein, für Hobbyprojekte, für die kleine App, die du schon seit Jahren im Kopf hast, aber nie gebaut hast. Teile deine Erkenntnisse mit deinem Team und lerne von seinen. Und, wie immer, erkunde die Dokumentation.

Wenn du Tailspin Toys vom Terminal aus erweitern möchtest, fahre mit der optionalen [Foundry-Backer-Concierge-Reihe][foundry] fort. Um andere Umgebungen zu vergleichen, erkunde den [VS-Code-Workshop][vscode], den [GitHub-Copilot-App-Workshop][app] oder den [Copilot-Cloud-Agent-Workshop][cloud].

## Ressourcen

- [Informationen zu GitHub Copilot CLI][about-cli]
- [Befehlsreferenz für Copilot CLI][cli-reference]
- [Copilot CLI anpassen][customize-cli]
- [Pull Requests mit Copilot CLI verwalten][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
