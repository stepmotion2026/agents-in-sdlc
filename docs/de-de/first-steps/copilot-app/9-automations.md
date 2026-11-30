---
title: "Lektion 9 - Issue-Triage automatisieren"
description: "Erstelle und starte eine wöchentliche Automatisierung, die die zuletzt geöffneten Issues zusammenfasst."
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

Nutze eine Automatisierung, um eine wiederkehrende Aufgabe zur Issue-Triage in einen geplanten Agent-Workflow zu verwandeln.

In dieser Lektion wirst du:

- eine wöchentliche Automatisierung erstellen.
- die Automatisierung mit dem Projekt Space Quiz verbinden.
- die Automatisierung sofort ausführen und ihr Ergebnis prüfen.

## Die Automatisierung erstellen

![Illustration der Ansicht Automations in der Copilot App mit den Filtern All, Local und Cloud, einem Suchfeld, den Schaltflächen Templates und New automation sowie zwei wöchentlichen Automatisierungskarten für das Projekt space-quiz: Issue triage und Accessibility audit.](../../../_images/first-steps-app-automations.svg)

Automatisierungen führen denselben Prompt nach Zeitplan aus, jeweils in einer eigenen Sitzung, sodass eine Automatisierung deine Arbeit nie stört. Du kannst nach **All**, **Local** oder **Cloud** filtern und jede Automatisierung bei Bedarf ausführen.

1. Öffne **Automations**.
2. Wähle die Vorlage für eine neue wöchentliche Automatisierung.
3. Gib den folgenden Prompt ein:

   ```plaintext
   Review the latest GitHub issues created and still open in the last week, and provide a summary table ranked by severity and priority.
   ```

4. Stelle den Sitzungsmodus auf **Autopilot**.
5. Stelle das Modell auf **Auto**.
6. Wähle das Projekt `space-quiz`.
7. Öffne das Dropdown **Create** und wähle dann **Create and run**.

Prüfe die generierte Zusammenfassung und vergewissere dich, dass sie sich auf die zuletzt geöffneten Issues in deinem Repository bezieht.

## Zusammenfassung und nächste Schritte

Du hast einen wiederverwendbaren Agent-Workflow erstellt, der nach Zeitplan läuft. Weiter geht es mit [Lektion 10: Eine Sitzung aus der Ferne fortsetzen][next-lesson].

[next-lesson]: ../10-remote/
