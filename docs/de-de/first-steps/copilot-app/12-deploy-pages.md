---
title: "Lektion 12 - Die Website mit GitHub Pages bereitstellen"
description: "Konfiguriere mit der GitHub Copilot App einen Pages-Workflow, prüfe den zugehörigen Pull Request und verifiziere das live veröffentlichte Space Quiz."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Gib dem Space Quiz ein öffentliches Zuhause, indem du es mit GitHub Pages bereitstellst. Copilot kann den Workflow vorbereiten und die Bereitstellung begleiten, aber du bleibst dafür verantwortlich, die Änderungen zu prüfen und zu bestätigen, dass die Website live ist.

In dieser Lektion wirst du:

- Copilot bitten, eine GitHub-Pages-Bereitstellung zu konfigurieren.
- den Workflow und den Pull Request vor dem Mergen prüfen.
- die Bereitstellung verfolgen und die veröffentlichte Website verifizieren.

## Szenario

Das Space Quiz liegt bereits in einem GitHub-Repository, aber andere brauchen noch eine einfache Möglichkeit, es auszuprobieren. Wenn du die Website aus einer einzelnen Datei mit GitHub Pages veröffentlichst, ist sie über eine öffentliche URL erreichbar, ohne dass ein Server oder eine Laufzeitabhängigkeit hinzukommt.

## Copilot die Bereitstellung vorbereiten lassen

> [!WARNING]
> Beim Erstellen eines Pull Requests kann Code per Commit und Push übertragen werden. Prüfe deine Genehmigungseinstellungen und das Ziel-Repository, bevor du diesen Prompt sendest. Mit **Approve all** darfst du keine separate Bestätigungsaufforderung erwarten.

Sende in der Copilot-App-Sitzung für `space-quiz` diesen Prompt:

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## Den Workflow und den Pull Request prüfen

1. Vergewissere dich, dass die README nur hinzugefügt wird, wenn das Repository noch keine hat.
2. Prüfe die Änderungen des Pull Requests, einschließlich der Build- und Bereitstellungsschritte, der Trigger und der Berechtigungen des Workflows.
3. Vergewissere dich, dass der Workflow vom Standardbranch aus bereitstellt und nicht aus einem noch nicht gemergten Pull Request.
4. Fordere gegebenenfalls Korrekturen an und prüfe den aktualisierten Diff. Warte, bis die erforderlichen Prüfungen des Pull Requests bestanden sind, bevor du das Mergen freigibst.

## Das Mergen und die Bereitstellung freigeben

> [!WARNING]
> Der folgende Prompt ermächtigt den Agent, den geprüften Pull Request zu mergen, die Pages-Einstellungen des Repositorys zu ändern und die Website zu veröffentlichen. Sende ihn erst, nachdem du deine Prüfung abgeschlossen und das Repository sowie den Pull Request bestätigt hast. Die Genehmigungseinstellungen können diese Aktionen ohne weitere Bestätigungsaufforderung erlauben.

Ersetze `<PR_NUMBER>` durch die Nummer des Pull Requests, den du geprüft hast, und sende dann diesen separaten Prompt:

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![Diagramm in drei Stufen: ein gemergter Pull Request für space-quiz; ein erfolgreicher GitHub-Actions-Lauf Deploy website mit den Schritten Build website, Upload artifact und Deploy to Pages; und das live veröffentlichte Space Quiz unter yourname.github.io/space-quiz/.](../../../_images/first-steps-app-pages-deploy.svg)

## Die Bereitstellung verifizieren

1. Verfolge den Bereitstellungslauf in GitHub Actions, bis er erfolgreich ist.
2. Öffne die gemeldete URL und vergewissere dich, dass das Space Quiz lädt.

Wenn der Agent Pages nicht aktivieren oder den Pull Request nicht mergen kann, befolge die konkreten Anweisungen, die er dir gibt. Betrachte die Aufgabe erst als abgeschlossen, wenn die Bereitstellung erfolgreich ist und die Live-Website lädt.

## Zusammenfassung und nächste Schritte

Dein Space Quiz ist jetzt als Live-Website verfügbar, und du hast die Bereitstellung selbst verifiziert, statt dich auf die Meldung des Agents zu verlassen. Weiter geht es mit [Lektion 13: Rückblick und nächste Schritte][next-lesson].

[next-lesson]: ../13-review/
