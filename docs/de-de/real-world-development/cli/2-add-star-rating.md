---
title: "Lektion 2 - Sternebewertungen hinzufügen: ein schneller Erfolg"
description: "Nimm mit Copilot CLI eine kleine Änderung an den Spielkarten vor, prüfe sie in einem weitergeleiteten Browser und merge sie als deinen ersten Pull Request."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Jetzt, da du Copilot CLI installiert und eine Unterhaltung ausprobiert hast, ist es Zeit für deine erste Änderung am Projekt. Du hältst sie klein: Die Spiele haben in ihren Daten bereits eine Sternebewertung, aber die Spielkarten auf der Startseite zeigen sie noch nicht an. Du bittest den Agenten, sie anzuzeigen, prüfst die Änderung und mergst sie als deinen ersten Pull Request.

In dieser Lektion wirst du:

- eine gezielte Copilot-Unterhaltung auf einem Feature-Branch starten.
- den Agenten bitten, eine kleine Änderung am Projekt vorzunehmen.
- die Änderung mit `/diff` prüfen.
- die App ausführen, um die Änderung in einem weitergeleiteten Browser zu bestätigen.
- deinen ersten Pull Request öffnen und mergen.

## Szenario

Jedes Spiel in Tailspin Toys kann eine Sternebewertung haben, die bereits auf der Detailseite des Spiels erscheint. Die Spielkarten auf der Startseite zeigen dagegen nur Titel, Kategorie, Herausgeber und Beschreibung. Zum Aufwärmen lässt du den Agenten die vorhandene Bewertung auf jeder Karte anzeigen – eine winzige, in sich geschlossene Änderung, die sich perfekt für deine erste Sitzung eignet.

## Aufbau einer Unterhaltung

Eine **Unterhaltung** ist der Ort, an dem du mit Copilot CLI an einer Aufgabe arbeitest. Anders als die Copilot-App verwendet eine normale CLI-Unterhaltung das Repository und den Git-Branch, die gerade in deinem Terminal ausgecheckt sind, statt einen eigenen Worktree zu erstellen. Gespeicherte Unterhaltungen ermöglichen es dir, später zu derselben Diskussion zurückzukehren, während die Dateien und der Branch ganz normaler Git-Zustand auf dem Datenträger bleiben.

In einer Unterhaltung siehst du drei Dinge: deine Prompts und die Antworten des Agenten, die Tool-Aktivität des Agenten beim Erkunden und Bearbeiten von Dateien sowie die Änderungen, die du mit `/diff` untersuchen kannst.

## Eine Unterhaltung starten und die Änderung anfordern

Starten wir eine neue Unterhaltung, um mit der Umsetzung unseres Features zu beginnen.

1. Kehre zu deinem Codespace zurück.
2. Wenn das Terminal nicht mehr von vorhin geöffnet ist, drücke <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) oder <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Falls Copilot noch nicht geöffnet ist, starte es mit dem folgenden Befehl:

   ```bash
   copilot --yolo
   ```

4. Stelle sicher, dass eine neue Sitzung gestartet wird, indem du den Slash-Befehl `/new` verwendest und <kbd>Enter</kbd> drückst.
5. Verwende den folgenden Prompt, um die Änderung anzufordern:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot erkundet das Projekt, findet die Dateien, die zur Anzeige der Spieldetails verwendet werden, und erstellt den nötigen Code. Du hast damit ein neues Feature mit Copilot CLI hinzugefügt!

## Den Diff prüfen

Alle KI-generierten Änderungen verdienen eine Prüfung, bevor sie gemergt werden, auch kleine. Sehen wir uns die Änderungen direkt hier in Copilot CLI an.

1. Gib `/diff` ein und untersuche jede geänderte Datei.
2. Bestätige, dass die Spielkarte die numerische Bewertung anzeigt, wenn sie vorhanden ist, und `No rating yet`, wenn `starRating` den Wert `null` hat.
3. Bestätige, dass die Tests beide Zustände abdecken.
4. Prüfe die Ergebnisse der Checks, die Copilot ausgeführt hat, und bitte darum, alle Fehler zu beheben.
5. Drücke nach Abschluss deiner Prüfung <kbd>Esc</kbd>, um die Diff-Ansicht zu verlassen.

> [!NOTE]
> Da Copilot wie alle generativen KI-Tools probabilistisch und nicht deterministisch arbeitet, kann dein Code von dem Beispiel abweichen. Prüfe das Verhalten, statt eine ganz bestimmte Implementierung zu erwarten.

## Die Änderungen überprüfen

Natürlich sollten wir den Code nicht nur lesen und annehmen, dass er funktioniert. Bitten wir Copilot, unsere Website zu starten, damit wir die aktualisierte Benutzeroberfläche (UI) in dem von Codespaces weitergeleiteten Browser untersuchen können.

1. Bitte Copilot, die App zu starten:

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Wenn Codespaces meldet, dass Port `4321` verfügbar ist, wähle **Open in Browser** aus.
3. Bestätige, dass die Spielkarten ihre Bewertungen von fünf Sternen anzeigen.
4. Kehre zu Copilot zurück und bitte darum, den gestarteten Server zu beenden:

   ```plaintext
   Stop the development server you started.
   ```

## Deinen ersten Pull Request öffnen und mergen

Du hast das Feature jetzt erstellt! Es ist Zeit, einen Pull Request (PR) zu erstellen, um den neuen Code in das Projekt zu mergen.

1. Bitte den Standard-Agenten, die Änderung zu committen:

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. Gib `/pr create` ein. Copilot CLI überträgt den vorhandenen Commit per Push, wenn es den PR erstellt, und zeigt die PR-URL an.
3. Öffne den PR, indem du <kbd>Command</kbd> (Mac) oder <kbd>Ctrl</kbd> (Windows/Linux) gedrückt hältst und die von Copilot CLI angezeigte URL auswählst.
4. Prüfe die geänderten Dateien und die Checks.
5. Wähle, sobald du bereit bist, **Merge pull request** aus und bestätige dann den Merge.
6. Kehre zu deinem Codespace zurück und beende Copilot CLI mit `/exit`.
7. Aktualisiere dein lokales `main`:

   ```bash
   git checkout main
   git pull
   ```

## Zusammenfassung und nächste Schritte

Glückwunsch! Du hast deine erste Änderung mit GitHub Copilot CLI ausgeliefert! Im Einzelnen hast du:

- eine gezielte Copilot-Unterhaltung auf einem Feature-Branch gestartet.
- den Agenten angewiesen, eine kleine Änderung an den Spielkarten vorzunehmen.
- die Änderung mit `/diff` geprüft.
- die App ausgeführt, um die Sternebewertung in einem weitergeleiteten Browser zu bestätigen.
- deinen ersten Pull Request geöffnet und gemergt.

Als Nächstes [startest du mit dem Filter-Issue und verwendest den Plan- und den Autopilot-Modus][next-lesson], um ein größeres Feature zu erstellen.

## Ressourcen

- [Informationen zu GitHub Copilot CLI][about-copilot-cli]
- [Befehlsreferenz für Copilot CLI][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
