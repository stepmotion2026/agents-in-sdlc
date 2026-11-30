---
title: "Lektion 8 - Den Copilot-Review-Zyklus abschließen"
description: "Erstelle einen Pull Request, fordere ein Copilot-Review an, setze umsetzbares Feedback um und lass Agent Merge den Pull Request in gutem Zustand halten."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

Mache aus dem umgesetzten Issue einen Pull Request, fordere ein Review von Copilot an und setze das Feedback um, bevor du mergst.

In dieser Lektion wirst du:

- die Änderungen der Sitzung ein letztes Mal prüfen.
- aus der Agent-Sitzung heraus einen Pull Request erstellen.
- ein Copilot-Code-Review anfordern.
- umsetzbares Feedback prüfen und anwenden.
- Agent Merge aktivieren, damit der Pull Request bis zum Merge in gutem Zustand bleibt.

## Den Pull Request erstellen und prüfen

> [!IMPORTANT]
> Copilot Free enthält kein Copilot-Code-Review für Pull Requests. Verwende Copilot Student oder einen kostenpflichtigen Copilot-Plan, der das Code-Review enthält. Eine Organisation kann außerdem das kostenpflichtige Code-Review auf GitHub.com für Mitglieder ohne Copilot-Lizenz aktivieren. Weitere Informationen findest du unter [Verfügbarkeit des Copilot-Code-Reviews][code-review].
>
> Wenn du keinen Zugriff hast, führe die Schritte 1-4 aus, prüfe den Diff selbst oder bitte ein Teammitglied um ein Review und überspringe die Schritte 5-9, die vom Feedback des Copilot-Reviews abhängen. Setze menschliches Review-Feedback um und teste das Feature erneut, bevor du mit dem Abschnitt zum Mergen fortfährst.

1. Öffne das Flyout auf der rechten Seite und wähle den Reiter **Changes**, um die in der Sitzung geänderten Dateien zu prüfen.
2. Wähle **Create PR** in der Symbolleiste der Sitzung.
3. Prüfe den generierten Titel und die Beschreibung und erstelle dann den Pull Request.
4. Öffne den Pull Request auf GitHub.
5. Fordere im Menü **Reviewers** ein Review von **Copilot** an.
6. Öffne den Reiter **Files changed** und lies jeden Review-Kommentar.
7. Verwende für jeden umsetzbaren Kommentar die Copilot-Aktion **Fix** in der App oder nimm die Änderung selbst vor.
8. Prüfe jede Änderung und teste das Feature erneut.
9. Antworte mit einer knappen Beschreibung der Änderung und löse dann die Konversation auf.

> [!NOTE]
> Wenn ein Vorschlag nicht zutrifft oder außerhalb des Umfangs des Pull Requests liegt, antworte mit der Begründung, statt eine unnötige Änderung vorzunehmen. Löse vor dem Mergen jede Review-Konversation auf.

## Mit Agent Merge mergen

Aktiviere **Agent Merge** für den Pull Request, damit der Agent ihn in gutem Zustand hält. Der Agent geht auf Review-Kommentare ein, behebt fehlgeschlagene Prüfungen und löst Konflikte, sobald sie auftreten, und mergt, sobald alles grün ist.

Wenn du lieber selbst mergst, prüfe den endgültigen Diff, verifiziere das Feature und merge den Pull Request, nachdem alle Prüfungen bestanden sind.

## Zusammenfassung und nächste Schritte

Du hast den Entwicklungszyklus vom Issue bis zum geprüften und gemergten Pull Request abgeschlossen. Weiter geht es mit [Lektion 9: Issue-Triage automatisieren][next-lesson].

[code-review]: https://docs.github.com/copilot/concepts/agents/code-review
[next-lesson]: ../9-automations/
