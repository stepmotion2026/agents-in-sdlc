---
title: "Lektion 9 - Die nächste Idee an eine Cloud-Sitzung übergeben"
description: "Stelle das Harness von Copilot Chat von Local auf Cloud um und delegiere ein in sich abgeschlossenes Feature, das als Pull Request ankommt."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

Du hast den gesamten Ablauf lokal durchlaufen und weißt jetzt, wie ein gutes Ergebnis aussieht. Das ist der richtige Moment, etwas ohne dich laufen zu lassen. Copilot Chat kann das Harness, auf dem es läuft, von deinem Rechner auf GitHub umstellen.

In dieser Lektion wirst du:

- das Harness von Copilot Chat von **Local** auf **Cloud** umstellen.
- ein in sich abgeschlossenes Feature mit klaren Akzeptanzkriterien delegieren.
- den resultierenden Pull Request prüfen.

> [!NOTE]
> Cloud-Sitzungen erfordern einen geeigneten kostenpflichtigen Copilot-Plan. Der Zugriff für Business und Enterprise muss unter Umständen zusätzlich von einem Administrator aktiviert werden.

## An die Cloud delegieren

![Illustration von Copilot Chat in VS Code mit geöffneter Harness-Auswahl. Unter Copilot ist Cloud statt Local ausgewählt, und weitere Harnesses wie Claude und Codex sind aufgelistet. Darüber zeigt eine Anfrage, drei neue Farbdesigns hinzuzufügen, Working in the cloud mit einem Link, um die Sitzung auf GitHub zu verfolgen.](../../../_images/first-steps-vscode-cloud-harness.svg)

Die Auswahl **Harness** listet Copilot mit der Ausführung **Local** oder **Cloud** neben anderen Harnesses auf. Wechsle zu **Cloud**, und die nächste Anfrage läuft auf GitHub statt auf deinem Rechner.

1. Öffne in Copilot Chat die Auswahl **Harness** und stelle Copilot von **Local** auf **Cloud** um.
2. Starte eine neue Sitzung und gib ihr ein in sich abgeschlossenes Feature mit klaren Akzeptanzkriterien:

   ```plaintext
   Add a theme picker to the space quiz with three named themes: Deep Space, Launch Pad, and Lunar. Persist the choice in localStorage, keep everything in the single index.html with no dependencies, keep contrast accessible in every theme, and open a pull request when the tests pass.
   ```

3. Klappe deinen Laptop zu. Die Arbeit läuft auf GitHub weiter und kommt als Pull Request an.
4. Prüfe diesen Pull Request genauso sorgfältig wie den, den du selbst geschrieben hast.

> [!TIP]
> **Delegiere, was du beschreiben kannst**
>
> Cloud-Sitzungen belohnen eine präzise Aufgabenbeschreibung. Wenn du die Akzeptanzkriterien nicht formulieren kannst, ist die Aufgabe noch nicht bereit, deinen Rechner zu verlassen.

## Zusammenfassung und nächste Schritte

Du hast ein Feature an eine Cloud-Sitzung delegiert und das Ergebnis geprüft. Weiter geht es mit [Lektion 10: Rückblick und nächste Schritte][next-lesson].

[next-lesson]: ../10-review/
