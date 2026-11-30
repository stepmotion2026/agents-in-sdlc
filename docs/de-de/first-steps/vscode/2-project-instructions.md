---
title: "Lektion 2 - Projektanweisungen festhalten"
description: "Führe /init in Copilot Chat aus, um .github/copilot-instructions.md für das Weltraum-Quiz zu erzeugen, und passe die Datei anschließend an."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

Erzeuge für das funktionierende Quiz im Workspace benutzerdefinierte Repository-Anweisungen, die das tatsächliche Projekt beschreiben. Copilot liest diese Anweisungen bei jeder Chat-Anfrage.

In dieser Lektion wirst du:

- benutzerdefinierte Repository-Anweisungen mit `/init` erzeugen.
- `.github/copilot-instructions.md` prüfen, bevor du die Datei speicherst.
- die Anweisungen kürzen und persönlich anpassen.

## Die Regeln mit `/init` festhalten

1. Führe in Copilot Chat `/init create simple rules for the project` aus.
2. Prüfe die generierte Datei `.github/copilot-instructions.md`, bevor du sie speicherst.
3. Behalte nur Hinweise, die zu diesem Projekt passen: eine einzelne Datei, keine Abhängigkeiten, barrierefrei und im Browser getestet.

![Illustration von VS Code mit geöffneter Datei .github/copilot-instructions.md im Editor, die im Explorer neben index.html ausgewählt ist. Die Datei trägt den Titel Space Quiz und listet Regeln auf: eine einzelne index.html ohne Abhängigkeiten und ohne Build-Schritt, jede Antwort per Tastatur erreichbar und die Beachtung von prefers-color-scheme in beiden Designs. Ein Abschnitt mit dem Titel How I like code written verlangt kleine Funktionen, frühe Rückgaben, keine cleveren Einzeiler und Kommentare nur für wirklich Überraschendes.](../../../_images/first-steps-vscode-instructions.svg)

Benutzerdefinierte Repository-Anweisungen liegen in `.github/copilot-instructions.md` und gelten für jede Chat-Anfrage.

> [!IMPORTANT]
> **Die Reihenfolge ist wichtig**
>
> `/init` liest den Workspace so, wie er gerade ist. Wenn du den Befehl ausführst, nachdem das Quiz erstellt wurde, entstehen Anweisungen, die auf echtem Code beruhen.

## Passe sie an dich an

Die Anweisungsdatei ist nicht nur für Fakten über das Projekt gedacht. Ergänze die Besonderheiten, die du sonst in jedem Prompt wiederholen würdest, etwa wie du Code gern geschrieben haben möchtest, Namenskonventionen, welche Bibliotheken du vermeiden willst und wie viele Kommentare du möchtest. Jede künftige Sitzung liest diese Datei, bevor sie deinen Prompt liest.

## Zusammenfassung und nächste Schritte

Dein Workspace enthält jetzt benutzerdefinierte Anweisungen, die auf echtem Code beruhen. Weiter geht es mit [Lektion 3: Kontext untersuchen und testen][next-lesson].

[next-lesson]: ../3-inspect-and-test/
