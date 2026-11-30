---
title: "Lektion 7 - Erst planen, dann bearbeiten"
description: "Verwende den Plan-Modus für ein zweites Issue, damit der Agent das Projekt untersucht und einen Ansatz vorschlägt, bevor er Dateien ändert."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

Nicht jedes Issue sollte mit Änderungen beginnen. Der Plan-Modus untersucht das Projekt, schlägt einen Ansatz vor und wartet auf deine Genehmigung, bevor Code geändert wird.

In dieser Lektion wirst du:

- eine Sitzung für ein zweites Issue im Plan-Modus starten.
- den vom Agenten vorgeschlagenen Plan prüfen und verfeinern.
- den Plan genehmigen und festlegen, wie die Sitzung weiterläuft.

## Den Ansatz vereinbaren, bevor sich Code ändert

1. Öffne unter **Issues** ein **zweites Issue** und wähle **New session**.
2. Wähle in der Sitzungskonfiguration **Plan** statt **Interactive** oder **Autopilot**.
3. Sende den folgenden Prompt und lass den Agenten untersuchen, ohne Dateien zu ändern:

   ```plaintext
   Plan how to implement this issue. Investigate the existing quiz, list the files you would change, call out risks to accessibility and the single-file constraint, and stop before making any edits.
   ```

4. Lies den vorgeschlagenen Plan und fordere Änderungen an, falls etwas fehlt.
5. Genehmige den Plan.
6. Wähle auf Nachfrage, ob die Sitzung im Modus **Interactive** oder **Autopilot** weiterläuft.

> [!TIP]
> **Wann sich der Plan-Modus auszahlt**
>
> Verwende den Plan-Modus für alles, was mehrdeutig ist, mehrere Bereiche betrifft oder sich nur schwer rückgängig machen lässt. Den günstigsten Zeitpunkt, einen schlechten Ansatz zu korrigieren, gibt es vor der ersten Änderung.

## Zusammenfassung und nächste Schritte

Du hast dich mit dem Agenten auf einen Ansatz geeinigt, bevor er Code geschrieben hat. Weiter geht es mit [Lektion 8: Den Copilot-Review-Zyklus abschließen][next-lesson].

[next-lesson]: ../8-review-loop/
