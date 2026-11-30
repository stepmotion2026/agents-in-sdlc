---
title: "Lektion 2 - Das Quiz erstellen und verfeinern"
description: "Erstelle ein Weltraum-Quiz in einer einzelnen Datei und verfeinere es mit dem integrierten Browser und dem Elementwähler."
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

Erstelle das Weltraum-Quiz mit einem einzigen ausführlichen Prompt, prüfe sein Verhalten im integrierten Browser und nimm mit dem Elementwähler eine visuelle Verfeinerung vor.

In dieser Lektion wirst du:

- ein Quiz ohne Abhängigkeiten in `index.html` erstellen.
- das Quiz im integrierten Browser testen.
- den generierten Code prüfen.
- ein ausgewähltes Element verfeinern und dabei die Barrierefreiheit erhalten.

## Das Quiz erstellen

Sende in deiner Sitzung `space-quiz` den folgenden Prompt:

```plaintext
Create a space exploration quiz with 10 questions, a progress bar, score counter, and colorful animated feedback (green for correct, red shake for wrong). Show a results screen with emoji reaction at the end. Center in a narrow column. Single index.html, no server/dependencies. Polished, sans-serif, 14–16px body, prefers-color-scheme. Open in the integrated browser.
```

Spiele nach Abschluss des Agenten mehrere Fragen durch und prüfe Folgendes:

- Die Fortschrittsanzeige rückt vor.
- Der Punktestand wird aktualisiert.
- Richtige Antworten zeigen einen grünen Zustand.
- Falsche Antworten verwenden eine rote Wackelanimation.
- Der Ergebnisbildschirm erscheint nach der letzten Frage.

## Den generierten Code prüfen

Klappe die linke Seitenleiste und den Browserbereich auf der rechten Seite ein und prüfe dann `index.html` im erweiterten Codebereich. Beachte, wie HTML, CSS und JavaScript in einer Datei zusammenspielen. Stelle am Ende beide Bereiche wieder her.

## Mit dem Elementwähler verfeinern

1. Wähle den Elementwähler in der Browser-Symbolleiste.
2. Wähle die Quiz-Überschrift oder den Antwortbereich.
3. Sende den folgenden Prompt:

   ```plaintext
   Make the selected element feel more like a mission-control display. Keep it accessible and preserve the existing light and dark themes.
   ```

4. Beobachte, wie sich der integrierte Browser aktualisiert, und prüfe die Änderung.

## Optionale Verfeinerungen

Wenn du weiter experimentieren möchtest, bitte den Agenten:

- einen dezenten Sternenhimmel als Hintergrund hinzuzufügen, der `prefers-reduced-motion` berücksichtigt.
- den Ergebnisbildschirm festlicher zu gestalten, wenn der Punktestand 8 oder höher ist.
- die Tastaturfokus-Zustände zu verbessern und das Quiz anschließend ohne Maus zu prüfen.

## Zusammenfassung und nächste Schritte

Du hast das Weltraum-Quiz erstellt, geprüft und verfeinert. Weiter geht es mit [Lektion 3: Die Sitzung prüfen und das Quiz testen][next-lesson].

[next-lesson]: ../3-inspect-and-test/
