---
title: "Lektion 0 - Voraussetzungen und Einrichtung"
description: "Prüfe die Voraussetzungen für den Workshop, installiere die GitHub Copilot App und lerne ihren Arbeitsbereich kennen."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

Bevor du das Weltraum-Quiz erstellst, stelle sicher, dass du alles Nötige hast, installiere die GitHub Copilot App und lerne ihren Arbeitsbereich kennen.

In dieser Lektion wirst du:

- die Voraussetzungen für den Workshop prüfen.
- die GitHub Copilot App installieren und dich anmelden.
- ein Modell für deine Sitzungen auswählen.
- die wichtigsten Arbeitsbereiche der App erkennen.
- einen kurzen Chat ausprobieren.

## Voraussetzungen

Du benötigst:

- ein GitHub-Konto. [Erstelle ein GitHub-Konto][github-signup] oder verwende dein bestehendes Konto.
- einen aktiven Copilot-Plan. [Aktiviere Copilot Free oder einen kostenpflichtigen Copilot-Plan][copilot-plans]. Wenn deine Organisation bereits Copilot-Zugriff bereitstellt, verwende dieses Konto.
- einen Computer mit macOS, Windows oder Linux.

> [!IMPORTANT]
> Copilot Free enthält kein Copilot-Code-Review für Pull Requests. Die Review-Anfrage in [Lektion 8][review-lesson] setzt [Zugriff auf das Copilot-Code-Review][code-review] voraus. Wenn du keinen Zugriff hast, folge der manuellen Review-Alternative in dieser Lektion.

Die App wird mit Git ausgeliefert, du musst also nichts weiter installieren.

> [!NOTE]
> Wenn du Copilot Business oder Copilot Enterprise verwendest, muss dein Administrator die Richtlinie **Copilot CLI** aktivieren, damit Agent-Sitzungen funktionieren.

## Die App installieren und konfigurieren

1. Lade die [GitHub Copilot App][download-app] für dein Betriebssystem herunter und installiere sie.
2. Öffne die App.
3. Wähle **Sign in to GitHub** und authentifiziere dich.
4. Wähle ein Design und anschließend **Finish**.

## Ein Modell auswählen

Gehe bei der Modellauswahl in der folgenden Reihenfolge vor und wähle die erste Option, die dir zur Verfügung steht:

1. **GPT-6-Luna** (empfohlen).
2. **Auto** als ausgewogene Ausweichoption.
3. Ein beliebiges Modell aus der [Liste der aktiven Modelle][active-models].

Welche Modelle verfügbar sind, hängt von deinem Plan, den Richtlinien deiner Organisation und der Produktversion ab.

## Dich zurechtfinden

Die App bündelt den Entwicklungsablauf an einem Ort:

- **New**: Starte eine Sitzung für ein Projekt oder wähle **Chat** für eine schnelle Frage.
- **Pull requests**: Prüfe und verfolge deine Pull Requests über alle Repositories hinweg.
- **Issues**: Finde Issues, die dir zugewiesen sind, die du erstellt hast oder in denen du erwähnt wirst.
- **Automations**: Plane wiederkehrende Agent-Aufgaben für ein Repository.
- **Customize**: Ändere Designs und Modelle und verwalte Canvas-Erweiterungen.
- **Projects**: Öffne deine Repositories, wobei die Sitzungen jedes Repositorys darunter aufgelistet sind.

## Einen kurzen Chat ausprobieren

Nicht jede Frage braucht einen Arbeitsbereich. Wähle unter **New** statt eines Projekts **Chat**. An einen Chat ist kein Repository angehängt, und er kann keine Dateien bearbeiten. Damit ist er der schnellste Weg, eine Frage zu stellen, eine Erklärung zu erhalten oder einen Ansatz zu durchdenken, bevor du eine richtige Sitzung startest.

Sende in einem Chat den folgenden Prompt:

```plaintext
How does the GitHub Copilot app use worktrees?
```

## Zusammenfassung und nächste Schritte

Du hast die Voraussetzungen geprüft, die App installiert, ein Modell ausgewählt und ihre wichtigsten Arbeitsbereiche kennengelernt. Weiter geht es mit [Lektion 1: Den Weltraum-Quiz-Arbeitsbereich erstellen][next-lesson].

[github-signup]: https://github.com/signup
[copilot-plans]: https://github.com/features/copilot/plans
[download-app]: https://gh.io/app
[active-models]: https://docs.github.com/copilot/reference/copilot-billing/models-and-pricing
[review-lesson]: ../8-review-loop/
[code-review]: https://docs.github.com/copilot/concepts/agents/code-review
[next-lesson]: ../1-create-workspace/
