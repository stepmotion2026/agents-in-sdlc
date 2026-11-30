---
title: "Lektion 8 - Prüfen und mergen"
description: "Erstelle einen Pull Request über die Quellcodeverwaltung, fordere ein Copilot Code Review an, bearbeite Feedback mit GitHub-Tools und merge."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

Untersuche, prüfe und merge die neue Arbeit mit GitHub-Tools in VS Code.

In dieser Lektion wirst du:

- die neue Arbeit committen und über die **Quellcodeverwaltung** einen Pull Request erstellen.
- ein Copilot Code Review anfordern.
- Feedback und fehlschlagende Checks mit GitHub MCP bearbeiten.
- den Pull Request mergen.

## Untersuchen, prüfen und mergen

> [!IMPORTANT]
> Copilot Free enthält kein Copilot Code Review für Pull Requests. Verwende Copilot Student oder einen kostenpflichtigen Copilot-Plan, der Code Review enthält. Eine Organisation kann außerdem für Mitglieder ohne Copilot-Lizenz kostenpflichtiges Code Review auf GitHub.com aktivieren, das gewährt aber keinen Zugriff auf Code Review in der IDE. Siehe [Verfügbarkeit von Copilot Code Review][code-review].
>
> Wenn du keinen Zugriff hast, überspringe die Copilot-Review-Anfrage in Schritt 4. Prüfe den Diff selbst oder bitte einen Teamkollegen um ein Review, mach dann mit den übrigen Schritten weiter, bearbeite dabei jedes menschliche Review-Feedback und teste erneut, bevor du mergst.

1. Öffne die **Quellcodeverwaltung**, um die geänderten Dateien und den Diff zu untersuchen, bevor du etwas erstellst.
2. Committe die neue Arbeit und lass die Nachricht erneut mit der **Sparkle**-Schaltfläche schreiben.
3. Wähle die Schaltfläche **Create Pull Request**, die in der **Quellcodeverwaltung** erscheint. Copilot entwirft Titel und Beschreibung aus deinen Commits, sodass du einen besseren Pull Request erhältst, als wenn du ihn von Grund auf anforderst.
4. Fordere ein **Copilot Code Review** an: beim Erstellen des Pull Requests, in der Ansicht **GitHub** in VS Code oder auf GitHub.
5. Bitte Copilot mit GitHub MCP, den Pull Request zu untersuchen, Merge-Konflikte aufzulösen, Review-Kommentare zu bearbeiten und fehlschlagende CI-Checks zu analysieren.
6. Teste erneut im integrierten Browser, prüfe jede vorgeschlagene Änderung und aktualisiere den Branch.
7. Wenn Checks und Review abgeschlossen sind, bitte den Agenten zu mergen oder merge über die GitHub-Integration.

> [!NOTE]
> Du kannst Copilot jederzeit auch im Chat darum bitten. Der Weg über die **Quellcodeverwaltung** lohnt sich zuerst, weil er die Texte für Commit und Pull Request anhand dessen schreibt, was sich tatsächlich geändert hat.

## Zusammenfassung und nächste Schritte

Du hast einen Pull Request geprüft und gemergt, ohne VS Code zu verlassen. Weiter geht es mit [Lektion 9: Die nächste Idee an eine Cloud-Sitzung übergeben][next-lesson].

[code-review]: https://docs.github.com/copilot/concepts/agents/code-review
[next-lesson]: ../9-cloud-session/
