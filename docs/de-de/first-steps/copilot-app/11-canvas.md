---
title: "Lektion 11 - Ein Canvas erkunden"
description: "Installiere ein Repository-Issues-Kanban-Canvas und starte eine Sitzung über eine Issue-Karte."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Ein **Canvas** ist eine gemeinsame, bidirektionale Oberfläche, auf der du und ein Agent denselben Plan, dasselbe Board, dieselbe Checkliste oder dasselbe Dashboard aktualisieren können. Erkunde ein Kanban-Canvas, das Repository-Issues in einen visuellen Workflow verwandelt.

In dieser Lektion wirst du:

- eine Canvas-Erweiterung installieren.
- das Canvas mit dem Space-Quiz-Repository verbinden.
- ein Issue in die aktive Bearbeitung verschieben.
- die aus dem Issue erstellte Sitzung untersuchen.

## Das Repository-Issues-Kanban-Canvas installieren

1. Durchsuche die [Galerie der Canvas-Erweiterungen][canvas-gallery].
2. Öffne die [Erweiterung Repository Issues Kanban][kanban-extension].
3. Wähle **Install in GitHub Copilot app** und bestätige die Installation.
4. Öffne in der App **Customize** und dann **Canvas**.
5. Vergewissere dich, dass die Erweiterung installiert ist.

## Die Arbeit vom Canvas aus beginnen

1. Wähle **New session** für das Canvas.
2. Wähle das Projekt `space-quiz`.
3. Erkunde das Issue-Board.
4. Verschiebe eine Issue-Karte in die Spalte für aktive Arbeit.
5. Öffne die automatisch erstellte Sitzung.
6. Vergewissere dich, dass das ausgewählte Issue als Kontext der Sitzung verfügbar ist.

![Illustration des Repository-Issues-Kanban-Canvas mit den Spalten Backlog, Plan, Ready und Implement. Issue 13, Review screen, wird aus Backlog in die Spalte Plan gezogen, während Issue 12, Per-question timer, in Backlog bleibt.](../../../_images/first-steps-app-canvas-kanban.svg)

Wenn du eine Karte in einer Spalte ablegst, übergibt das Canvas dieses Issue an eine neue Sitzung, in der das Issue bereits geladen ist.

> [!NOTE]
> Die aktuelle Erweiterung Repository Issues Kanban verschiebt Karten per Drag-and-drop mit dem Zeigegerät. Wenn du diese Interaktion nicht nutzen kannst, notiere dir die Issue-Nummer auf dem Board, öffne das Issue über **Issues** und wähle dann **New session**. Dadurch entsteht dieselbe auf das Issue bezogene Sitzung, ohne die Karte zu verschieben.

Das Canvas bietet eine visuelle Möglichkeit, Arbeit auszuwählen und zu beginnen, während der Agent am Issue ausgerichtet bleibt.

## Zusammenfassung und nächste Schritte

Du hast eine gemeinsame visuelle Oberfläche genutzt, um eine Agent-Sitzung zu starten. Weiter geht es mit [Lektion 12: Die Website mit GitHub Pages bereitstellen][next-lesson].

[canvas-gallery]: https://awesome-copilot.github.com/extensions/
[kanban-extension]: https://awesome-copilot.github.com/extension/accessibility-kanban/
[next-lesson]: ../12-deploy-pages/
