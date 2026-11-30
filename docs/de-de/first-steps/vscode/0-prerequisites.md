---
title: "Lektion 0 - Voraussetzungen und Einrichtung"
description: "Prüfe die Voraussetzungen für den Workshop, bestätige Copilot Chat in VS Code, füge die Erweiterung GitHub Pull Requests and Issues hinzu und wähle ein Modell aus."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

Hol Copilot in den Editor. Copilot wird mit VS Code ausgeliefert, daher musst du für den Chat nichts installieren. Füge die GitHub-Erweiterung hinzu und öffne dann einen leeren Ordner.

In dieser Lektion wirst du:

- die Voraussetzungen für den Workshop prüfen.
- bestätigen, dass Copilot Chat in VS Code antwortet.
- die Erweiterung GitHub Pull Requests and Issues installieren.
- einen leeren Projektordner öffnen und ein Modell auswählen.

## Voraussetzungen

Du benötigst:

- ein GitHub-Konto. [Erstelle ein GitHub-Konto][github-signup] oder verwende dein bestehendes Konto.
- einen aktiven Copilot-Plan. [Aktiviere Copilot Free oder einen kostenpflichtigen Copilot-Plan][copilot-plans]. Wenn deine Organisation bereits Copilot-Zugriff bereitstellt, verwende dieses Konto.
- [Visual Studio Code][vscode].
- eine Installation von [Git][git]. Führe `git --version` in einem Terminal aus, um das zu prüfen.

> [!IMPORTANT]
> Copilot Free enthält kein Copilot Code Review für Pull Requests. Die Review-Anfrage in [Lektion 8][review-lesson] erfordert [Zugriff auf Copilot Code Review][code-review]. Wenn du keinen Zugriff hast, folge der Alternative mit manuellem Review in dieser Lektion.

## VS Code einrichten

1. Installiere [VS Code][vscode] und melde dich bei GitHub an. Copilot und Copilot Chat sind integriert. Öffne also die Ansicht **Chat** in der Titelleiste und bestätige, dass sie antwortet.
2. Öffne die Ansicht **Extensions** und installiere die offizielle Erweiterung [GitHub Pull Requests and Issues][pr-extension], damit Issues und Pull Requests in der Seitenleiste erscheinen.
3. Erstelle einen leeren Ordner mit dem Namen `space-quiz`, wähle dann **File** > **Open Folder** und öffne ihn.
4. Wähle mit der Modellauswahl in der Ansicht **Chat** ein Modell aus und beachte dabei die Reihenfolge im nächsten Abschnitt.

## Ein Modell auswählen

Wähle die erste Option, die dir zur Verfügung steht:

1. **GPT-6-Luna** (empfohlen).
2. **Auto** als ausgewogene Ausweichoption.
3. Ein beliebiges Modell aus der [Liste der aktiven Modelle][active-models].

Welche Modelle verfügbar sind, hängt von deinem Plan, den Richtlinien deiner Organisation und der Produktversion ab.

## Zusammenfassung und nächste Schritte

VS Code ist mit Copilot Chat, der GitHub-Erweiterung und einem leeren Ordner `space-quiz` startklar. Weiter geht es mit [Lektion 1: Im Workspace erstellen][next-lesson].

[github-signup]: https://github.com/signup
[copilot-plans]: https://github.com/features/copilot/plans
[vscode]: https://code.visualstudio.com/
[git]: https://git-scm.com/downloads
[pr-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github
[active-models]: https://docs.github.com/copilot/reference/copilot-billing/models-and-pricing
[review-lesson]: ../8-review-and-merge/
[code-review]: https://docs.github.com/copilot/concepts/agents/code-review
[next-lesson]: ../1-build-and-polish/
