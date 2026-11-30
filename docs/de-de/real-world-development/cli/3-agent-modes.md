---
title: "Lektion 3 - Agent-Modi: Plan und Autopilot"
description: "Nutze den Plan-Modus, um dich auf einen Ansatz zu einigen, Autopilot, um die Filterfunktion aus einem Issue zu erstellen, und den interaktiven Modus, um das Ergebnis zu prüfen."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Wir haben damit begonnen, ein kleines Feature in unser Projekt einzubauen. Größere Änderungen erfordern aber einen robusteren Prozess. Zum Glück ist GitHub Copilot CLI darauf ausgelegt, mit dem bestehenden Ablauf einer Organisation zu arbeiten, sodass wir die richtigen Dinge auf die richtige Weise bauen. Dies ist die erste von mehreren Lektionen, in denen du einem typischen agentengesteuerten Entwicklungsprozess folgst: Du beginnst damit, aus einem Issue ein neues Feature zu erzeugen, stellst sicher, dass der Code gültig ist und das Feature sich wie erwartet verhält, und mergst es schließlich erfolgreich in das Projekt.

> [!NOTE]
> Während du den Feature-Workflow durchläufst, verwendest du dieselbe Unterhaltung und denselben Branch. Normalerweise hättest du für die verschiedenen Dateitypen, mit denen du arbeitest, unterschiedliche Branches oder PRs, aber wir nehmen eine Abkürzung, damit wir uns auf die Kernkonzepte konzentrieren können.

Zu Beginn wirst du in dieser Lektion:

- eine neue Copilot-Unterhaltung aus einem GitHub-Issue starten.
- Anforderungen im Plan-Modus definieren.
- das neue Feature im Autopilot-Modus umsetzen.
- den Code prüfen.
- das Feature manuell in einem weitergeleiteten Browser validieren.

Während du an diesem Feature weiterarbeitest, aktualisierst du die Repository-Anweisungen, passt den vorhandenen Skill `quality-checks` an, fügst MCP-Validierung hinzu, erstellst einen QA-Agenten und öffnest den Feature-PR.

## Szenario

Der Katalog von Tailspin Toys wächst, und Besucherinnen und Besucher müssen die Spiele nach Kategorie und Herausgeber eingrenzen können. Das Backlog-Issue beschreibt das Feature, aber Details wie das Kombinieren von Kategorien müssen vor dem Programmieren abgestimmt werden. Du nutzt den Plan-Modus, um diese Entscheidungen zu klären, und erteilst dann mit Autopilot die Freigabe für eine klar begrenzte Umsetzung.

## Hintergrund

Die Einführung von KI-Coding-Agenten in deinen Entwicklungsablauf ändert nichts an den Grundlagen. Im Gegenteil, sie werden sogar noch wichtiger! Die meisten Entwicklerinnen und Entwickler folgen einem Ablauf, der ungefähr so aussieht:

1. Mit einem erfassten Issue beginnen, das beschreibt, was getan werden muss.
2. Einen Plan erstellen, was gebaut werden soll.
3. Den Code erstellen und prüfen.
4. Die Tests ausführen, um den Code zu validieren.
5. Die neue Funktionalität manuell validieren.
6. Einen Pull Request (PR) erstellen.
7. Den Code mergen, sobald er geprüft wurde und der Continuous-Integration-Prozess erfolgreich ist.

> [!NOTE]
> Je nach Team und Organisation unterscheiden sich die genauen Details. Die meisten sind jedoch eine Variation des oben aufgeführten Themas.

Wenn du dich an diesen Standardansatz hältst, stellst du sicher, dass der von der KI generierte Code die festgelegten Anforderungen erfüllt und denselben Prüfprozess durchläuft wie von Hand geschriebener Code.

## Unterhaltungsmodi

Der **Unterhaltungsmodus** steuert, wie viel Autonomie der Agent hat. Drücke <kbd>Shift</kbd>+<kbd>Tab</kbd>, um zwischen den Modi zu wechseln:

- **Interactive**: Du und der Agent arbeitet zusammen. Der Agent schlägt Änderungen vor und wartet auf deine Eingabe, bevor er fortfährt.
- **Plan**: Der Agent erstellt zuerst einen Plan und darf keine Projektdateien bearbeiten.
- **Autopilot**: Der Agent arbeitet eigenständig – er schreibt Code, führt Tests aus und iteriert, bis die Aufgabe abgeschlossen ist.

Beginne im Plan-Modus, prüfe den Plan und nutze dann Autopilot, um ihn umzusetzen.

## Mit dem Issue beginnen

Bevor du mit der Filterarbeit beginnst, kehre zu deinem Codespace zurück und stelle sicher, dass Repository und Terminal bereit sind.

1. Kehre zu deinem Codespace zurück. Wenn er angehalten wurde, starte ihn neu, bevor du fortfährst.
2. Bestätige, dass der Sternebewertungs-PR gemergt ist.
3. Wenn das Terminal nicht geöffnet ist, drücke <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) oder <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Aktualisiere `main` und erstelle dann einen Branch für die Filterarbeit:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Starte Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Drücke zweimal <kbd>Tab</kbd>, um den Reiter **Issues** zu öffnen.
7. Drücke <kbd>A</kbd>, um alle Issues anzuzeigen.
8. Markiere mit den Pfeiltasten das Issue mit dem Titel **Allow users to filter games by category and publisher**.
9. Drücke <kbd>C</kbd>, um das Issue zum Prompt hinzuzufügen und zum Reiter **Session** zurückzukehren.

Beachte, dass der Prompt jetzt mit `#7` (oder einer ähnlichen Nummer) beginnt. Mit dem `#` kannst du ein Issue oder einen Pull Request (PR) auf GitHub in den Kontext holen.

## Die Filterfunktion planen

Die Planung gibt dir die Möglichkeit, den Ansatz für die Umsetzung eines Features oder die Ausführung von Aufgaben festzulegen, bevor du sie an Copilot übergibst. Bei allem Komplexen ist es immer sinnvoll, etwas Zeit in die Planung zu investieren. Wechseln wir in den Plan-Modus und bitten Copilot, den Plan zu erstellen.

1. Drücke <kbd>Shift</kbd>+<kbd>Tab</kbd>, um in den Plan-Modus zu wechseln. Bestätige, dass die Modusanzeige unter dem Prompt **Plan** anzeigt.
2. Gib nach der im vorherigen Schritt hinzugefügten Issue-Referenz den folgenden Prompt ein:

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot macht sich an die Arbeit und erstellt den Plan! Es beginnt damit, das Projekt zu erkunden, und bestimmt dann den besten Ansatz.

3. Unterwegs stellt Copilot möglicherweise Fragen dazu, wie die Filterfunktionen arbeiten sollen. Beantworte sie nach deinen Vorlieben. Hier gibt es keine falschen Antworten!
4. Drücke nach Abschluss des Plans <kbd>Control</kbd>+<kbd>E</kbd> (Mac) oder <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux), um den Plan zu erweitern.
5. Scrolle nach oben und unten, um den Plan zu prüfen.
6. Bitte Copilot, jeden Teil des Plans zu überarbeiten, der nicht zu deinen Entscheidungen passt.

## Autopilot freigeben

Nachdem der Plan geschrieben und geprüft ist, wird es Zeit, ihn umzusetzen! Lassen wir Copilot mit Autopilot sein Ding machen.

Autopilot erlaubt es Copilot, am Problem zu iterieren, bis es glaubt, fertig zu sein.

1. Wähle **Accept plan and build on autopilot (recommended)** oder die ähnlich benannte Option in deiner installierten Version aus.
2. Bestätige, dass die Modusanzeige unter dem Prompt **Autopilot** anzeigt.
3. Sieh zu, wie Copilot den erstellten Plan durchläuft, Code generiert und Tests ausführt.

> [!NOTE]
> Die Freigabe kann die Umsetzung sofort starten, prüfe den Plan also zuerst. Wenn Copilot fehlende Abhängigkeiten oder einen Portkonflikt meldet, behebe das Einrichtungsproblem, bevor du die Checks als abgeschlossen betrachtest.

## Die Umsetzung prüfen und verifizieren

Sobald der Code generiert ist, muss er wie jeder andere Code geprüft werden, bevor er gemergt wird. Prüfen wir den Code und führen wir die Website aus, um sicherzustellen, dass alles gut aussieht.

1. Drücke <kbd>Shift</kbd>+<kbd>Tab</kbd>, um in den interaktiven Modus zu wechseln. Bestätige, dass die Modusanzeige weder **Plan** noch **Autopilot** anzeigt.
2. Gib `/diff` ein und untersuche die Filterumsetzung und die Tests.
3. Vergleiche das Ergebnis mit dem Issue und den Entscheidungen, die du bei der Planung getroffen hast.
4. Drücke nach der Prüfung des Codes <kbd>Esc</kbd>, um die Diff-Ansicht zu verlassen.
5. Prüfe die Ausgabe der Projekt-Checks und bitte Copilot, alle Fehler zu beheben.

## Die neue Funktionalität erkunden

Gut, der Code sieht gut aus – aber läuft er auch? Starten wir die App wie zuvor und öffnen die Website über den von Codespaces weitergeleiteten Port.

1. Bitte Copilot, die App zu starten:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Wenn Codespaces meldet, dass Port `4321` verfügbar ist, wähle **Open in Browser** aus.
3. Probiere die Kategoriefilterung, die Herausgeberfilterung und die Kombinationen aus, auf die ihr euch im Plan geeinigt habt.
4. Bestätige, dass das Zurücksetzen und das Verhalten bei leeren Ergebnissen zum Issue und zu deinen Entscheidungen passen.
5. Kehre zu deinem Codespace zurück und bitte Copilot, den von ihm gestarteten Entwicklungsserver zu beenden.

## Zusammenfassung und nächste Schritte

Du hast verschiedene Unterhaltungsmodi verwendet, um ein Feature zu erstellen und zu prüfen. In dieser Lektion hast du:

- eine neue Copilot-Unterhaltung aus einem GitHub-Issue gestartet.
- Anforderungen im Plan-Modus definiert.
- das neue Feature im Autopilot-Modus umgesetzt.
- den Code geprüft.
- das Feature manuell in einem weitergeleiteten Browser validiert.

Als Nächstes gehen wir etwas tiefer darauf ein, wie Code generiert wird und wie sichergestellt wird, dass er dokumentierten Vorgehensweisen folgt, indem du [benutzerdefinierte Anweisungen verwendest][next-lesson].

## Ressourcen

- [Autopilot in GitHub Copilot CLI][autopilot]
- [Befehlsreferenz für Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
