---
title: "Lektion 4 - Copilot mit benutzerdefinierten Anweisungen steuern"
description: "Erkunde Repository-Anweisungen, füge einen Dokumentationsstandard hinzu und wende ihn auf den Filtercode an."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Kontext ist der Schlüssel, wenn du mit generativer KI arbeitest. Wenn eine Aufgabe auf eine bestimmte Weise erledigt werden muss, soll Copilot diese Vorgaben kennen. [Anweisungsdateien][instruction-files] beschreiben nicht nur, *welchen* Code du möchtest, sondern auch, *wie* er aufgebaut sein soll. Nachdem du die Filterfunktion gebaut hast, erkundest du die Anweisungen, die Copilot verwendet hat, fügst einen Dokumentationsstandard hinzu und wendest ihn auf deinen Code an.

In dieser Lektion wirst du:

- erkunden, wie Repository-Anweisungen und pfadbezogene Anweisungsdateien den Agenten erreichen.
- die Anweisungsdatei aktualisieren, damit Coding-Standards eingehalten werden.
- die Auswirkungen von Anweisungsdateien auf den Code sehen.

## Szenario

Wie jedes gute Entwicklungsteam hat Tailspin Toys eine Reihe von Richtlinien und Anforderungen für die Entwicklungspraxis. Dazu gehören:

- Kommentare sollen die Absicht und nicht offensichtliche Entscheidungen erklären, anstatt den Code zu wiederholen.
- Exportierte Funktionen in `db/` und `src/lib/` sollen ihren Zweck, ihre Parameter und ihre Rückgabewerte mit TSDoc/JSDoc dokumentieren, einschließlich eines injizierbaren `db`-Arguments, sofern vorhanden.
- Wiederverwendbare Astro-Komponenten sollen ihre `Props`-Verträge dokumentieren, und Kommentare sollen aktuell bleiben, wenn sich zugehöriger Code ändert.
- Vorhandene Formatierungs- und Lint-Vorgaben sollen erhalten bleiben.

Mithilfe von Anweisungsdateien stellst du sicher, dass Copilot über die richtigen Informationen verfügt, um die Aufgaben im Einklang mit diesen Vorgehensweisen auszuführen.

## Anweisungsdateien

Mit benutzerdefinierten Anweisungen kannst du Copilot Kontext und Präferenzen mitgeben, damit es deinen Programmierstil und deine Anforderungen besser versteht. Das ist eine leistungsstarke Funktion, mit der du Copilot steuern kannst, um relevantere Vorschläge und Codeausschnitte zu erhalten. Du kannst deine bevorzugten Coding-Konventionen, Bibliotheken und sogar die Art der Kommentare festlegen, die du in deinem Code haben möchtest. Du kannst Anweisungen für das gesamte Repository oder für bestimmte Dateitypen erstellen, um Kontext auf Aufgabenebene zu liefern.

Es gibt zwei Arten von Anweisungsdateien:

- `.github/copilot-instructions.md`, eine einzelne Anweisungsdatei, die bei **jeder** Anfrage für das Repository an Copilot gesendet wird. Diese Datei sollte Informationen auf Projektebene enthalten, die für die meisten Anfragen relevant sind.
- `.github/instructions/*.instructions.md`-Dateien, die Richtlinien für bestimmte Sprachen, Dateitypen oder Aufgaben bereitstellen.

> [!NOTE]
> Andere Anweisungsformate und deren Unterstützung variieren je nach Umgebung. Lies die [Referenz zur Unterstützung benutzerdefinierter Anweisungen][custom-instructions-support], bevor du dich auf ein bestimmtes Format verlässt.

## Die Dateien mit benutzerdefinierten Anweisungen in diesem Projekt erkunden

Für den Einstieg enthält das Starterprojekt bereits eine Reihe von Anweisungsdateien. Erkunden wir, was schon vorhanden ist, bevor wir etwas ändern, um die Auswirkung zu sehen.

1. Kehre zu deinem Codespace zurück.
2. Öffne im Codespaces-Editor (nicht im Terminal) die Datei `.github/copilot-instructions.md`.
3. Sieh dir die Datei an und beachte die kurze Beschreibung des Projekts und die Coding-Vorgaben. Diese Anweisungen gelten für jede Interaktion mit Copilot in diesem Repository.
4. Öffne den Ordner `.github/instructions` und sieh dir die Dateien an. Beachte, dass es Anweisungen für Astro-Dateien, die Drizzle-Datenschicht, Tests und mehr gibt.
5. Öffne `.github/instructions/unit-tests.instructions.md`. Beachte das Feld `applyTo` am Anfang – es legt ein Glob-Muster fest, das bestimmt, für welche Dateien die Anweisungen gelten.
6. Öffne `.github/instructions/drizzle.instructions.md` und beachte die Links zu anderen Anweisungsdateien und vorhandenen Projektdateien. So kannst du größere Anweisungssätze in kleinere, wiederverwendbare Dateien aufteilen und Copilot auf Beispiele verweisen, an denen es sich orientieren soll.

## Anweisungsdateien an die Vorgaben des Teams anpassen

Die bereits vorhandenen Dateien sind ein guter Anfang, aber es gibt noch eine Lücke. Ändern wir die zentrale Datei `copilot-instructions.md`, damit neu generiertem TypeScript-Code TSDoc-Kommentare hinzugefügt werden.

1. Suche in `.github/copilot-instructions.md` den Abschnitt **Code formatting guidance**, der ungefähr in Zeile 35 stehen sollte.
2. Füge Folgendes als letzten Aufzählungspunkt hinzu:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

Die Datei wird automatisch gespeichert!

## Die aktualisierten Vorgaben verwenden

Copilot CLI lädt Repository-Anweisungen, wenn eine Unterhaltung beginnt. Beende nach dem Speichern der aktualisierten Anweisungen die Filter-Unterhaltung und setze sie fort, damit Copilot mit den neuen Vorgaben startet, ohne den Feature-Kontext zu verlieren.

1. Wenn die Filter-Unterhaltung noch geöffnet ist, gib `/exit` ein, um sie zu schließen. Copilot CLI speichert Unterhaltungen automatisch.
2. Setze die gespeicherte Unterhaltung vom Repository-Stammverzeichnis aus auf dem Branch `game-filters-cli` fort:

   ```bash
   copilot --resume
   ```

   Wähle bei Aufforderung die Filter-Unterhaltung aus und bestätige, dass der Branch `game-filters-cli` ausgecheckt ist.
3. Bitte Copilot, die aktualisierten Vorgaben anzuwenden:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Gib `/diff` ein und lies die geänderten TypeScript-Dateien durch. Beachte die neu generierten TSDoc-Kommentare und bestätige, dass sie den Code korrekt erklären.

## Zusammenfassung und nächste Schritte

Du hast erkundet, wie Copilot CLI Kontext aus Anweisungsdateien übernimmt, und einen neuen Standard auf dein Feature angewendet. Im Einzelnen hast du:

- erkundet, wie Repository-Anweisungen und pfadbezogene Anweisungsdateien den Agenten erreichen.
- die Anweisungsdatei aktualisiert, damit Coding-Standards eingehalten werden.
- die Auswirkungen von Anweisungsdateien auf den Code gesehen.

Als Nächstes [passt du den wiederverwendbaren Skill quality-checks an und führst ihn aus][next-lesson], damit Linting und Tests einheitlich ausgeführt werden.

## Ressourcen

- [Benutzerdefinierte Anweisungen für Copilot CLI hinzufügen][instruction-files]
- [Unterstützung für benutzerdefinierte Anweisungen][custom-instructions-support]
- [Bewährte Methoden zum Erstellen benutzerdefinierter Anweisungen][instructions-best-practices]
- [Awesome Copilot – eine Sammlung von Anweisungsdateien und weiteren Ressourcen][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
