---
title: "Lektion 8 - Den Feature-PR erstellen und mergen"
description: "Prüfe Filterfunktion, Anweisungen, Skill-Aktualisierung, QA-Profil und Tests gemeinsam, erstelle dann einen PR und nutze Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Deine Filterumsetzung, die Anweisungsaktualisierungen, die Skill-Aktualisierung, das Qualitätssicherungsprofil (QA) und die Tests sind auf einem Branch gespeichert. Es ist Zeit, sie gemeinsam zu prüfen und einen Pull Request zu öffnen. Den Sternebewertungs-Pull-Request (PR) hast du selbst gemergt; diesmal lässt du **Agent Merge** den Prozess verwalten.

> [!NOTE]
> Normalerweise würden wir das Feature, die Anweisungsaktualisierungen, die Skill-Aktualisierung und den QA-Agenten auf mehrere separate PRs aufteilen. Um den Workshop zu straffen, hast du den gesamten Filter- und Qualitäts-Workflow in einer Unterhaltung und auf einem Branch gehalten, sodass all diese Arbeit in diesen PR einfließt.

In dieser Lektion wirst du:

- lernen, was Agent Merge ist und wie es den Merge-Lebenszyklus automatisiert.
- die vollständige Feature-Änderung und die Verifizierungsnachweise prüfen.
- den Filter-PR erstellen.
- Agent Merge erst nach der Prüfung aktivieren und bestätigen, dass der PR gemergt ist.

## Szenario

Im gesamten Filter-Workflow hast du Copilot verwendet, um ein Feature zu planen, umzusetzen und zu verifizieren. Tailspin Toys möchte nun die verbleibende PR-Arbeit automatisieren, die Freigabe des Merges aber unter der Kontrolle der Entwicklerin oder des Entwicklers behalten.

## Einführung in Agent Merge

**Agent Merge** automatisiert die verbleibende Arbeit, die nötig ist, um einen Pull Request abzuschließen. Wenn du es aktivierst, arbeitet Copilot ab, was den PR blockiert – es behebt fehlschlagende Continuous-Integration-Checks (CI), reagiert auf Review-Kommentare und führt bei Bedarf ein Rebase durch – und aktiviert dann das automatische Mergen von GitHub, sofern das Repository es zulässt.

Bisher hast du selbst **Merge pull request** ausgewählt. Agent Merge kann diese Aufgabe übernehmen. Prüfe die Arbeit und entscheide, dass sie bereit ist, bevor du Agent Merge aktivierst.

## Agent Merge zur Verwaltung des PR verwenden

Nachdem dein gesamter Code erstellt ist, prüfen wir ihn gemeinsam, erstellen den PR und lassen Agent Merge den Rest des Prozesses verwalten.

1. Kehre zu deinem Codespace zurück.
2. Öffne den Agenten-Dialog, indem du `/agent` eingibst.
3. Wähle **Default** aus der Liste der Optionen aus und drücke <kbd>Enter</kbd>.
4. Erstelle einen neuen PR mit dem Befehl `/pr create`.
5. Aktiviere Agent Merge mit `/pr agentmerge`
6. Copilot beobachtet den Continuous-Integration-Prozess des PR. Sobald alles erfolgreich ist, führt es den Merge durch.
7. Stelle sicher, dass du eine Nachricht von Copilot siehst, die so ähnlich lautet wie „PR #14 was squash-merged successfully.“

> [!IMPORTANT]
> Agent Merge umgeht weder erforderliche Genehmigungen noch Branch-Schutz, Merge-Warteschlangen, Repository-Einstellungen oder fehlende Berechtigungen. Wenn es blockiert ist, lies den gemeldeten Grund und führe den geprüften Merge manuell durch, sofern dein Repository das zulässt.

## Zusammenfassung und nächste Schritte

Du hast mehrere Teile des Entwicklungsprozesses automatisiert, darunter das Generieren, Testen und Validieren von Code und jetzt den Pull-Request-Prozess. Du hast:

- gelernt, was Agent Merge ist und wie es den Merge-Lebenszyklus automatisiert.
- die vollständige Feature-Änderung und die Verifizierungsnachweise geprüft.
- den Filter-PR erstellt.
- Agent Merge erst nach der Prüfung aktiviert und bestätigt, dass der PR gemergt wurde.

Als Nächstes [erkundest du weitere nützliche Slash-Befehle von Copilot CLI][next-lesson] für Kontext, Modelle, Freigabe und optionale Cloud-Delegierung.

## Ressourcen

- [Pull Requests mit Copilot CLI verwalten][manage-prs]
- [Befehlsreferenz für Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
