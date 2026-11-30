---
title: "Lektion 3 - Die Sitzung prüfen und das Quiz testen"
description: "Prüfe die Projekt- und Nutzungsdetails der Sitzung und führe einen Smoke-Test im Browser aus, bevor Git etwas schreibt."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Jetzt, da deine Sitzung echte Arbeit geleistet hat, gibt es etwas zu prüfen. Vergewissere dich, worauf der Agent ausgerichtet ist, und lass ihn dann das Quiz im integrierten Browser bedienen und berichten, was tatsächlich passiert ist, statt was er vorhatte.

In dieser Lektion wirst du:

- die Projekt- und Sitzungssteuerung im Titelmenü prüfen.
- Plan, Sitzungsnutzung, Tokens und Kontext im Nutzungsmenü kontrollieren.
- einen Smoke-Test im Browser ausführen und Fehler beheben.

## Die Projektdetails prüfen

Wähle in der Titelleiste **Build a space quiz**, um das Projekt- und Sitzungsmenü zu öffnen.

![Illustration des Titelmenüs Build a space quiz. Es zeigt die Ordnersitzung space-quiz und bietet Steuerelemente für Pfad, Fernsteuerung, Name, verschachtelte Sitzungen, Sitzungs-ID, Freigabe, Archivierung und Löschung.](../../../_images/first-steps-app-project-details.svg)

Dieses Menü zeigt, in welchem Projekt die Sitzung arbeitet, und bietet Steuerelemente zur Verwaltung der Sitzung.

1. Stelle sicher, dass die Ordnersitzung zum Projekt `space-quiz` gehört.
2. Wähle **Path**, um zu bestätigen, dass die Sitzung im erwarteten Ordner arbeitet.
3. Beachte die Steuerelemente für Fernsteuerung, Umbenennen, verschachtelte Sitzungen, Freigabe, Archivierung und Löschung.

## Die Nutzungsdetails prüfen

Wähle das Nutzungssteuerelement links neben dem Mikrofon, um das Menü für Plan- und Sitzungsnutzung zu öffnen. Das Mikrofon befindet sich zwischen dem Nutzungssteuerelement und **Send**.

![Illustration des Nutzungsmenüs mit dem Mikrofon zwischen dem Nutzungssteuerelement und der Schaltfläche Send. Es zeigt den Plan GitHub Copilot Pro+, die KI-Credits der Sitzung, die Anzahl der Eingabe- und Ausgabe-Tokens sowie die Kontextnutzung bei 16 Prozent von 400 Tausend Tokens.](../../../_images/first-steps-app-usage-details.svg)

Dieses Menü trennt die Konto- und Sitzungsnutzung von der Projektsteuerung:

- **Plan** zeigt die Nutzung auf Planebene, sofern diese Informationen verfügbar sind.
- **Session** zeigt die von der aktuellen Sitzung verbrauchten KI-Credits.
- **Tokens** zeigt die Anzahl der Eingabe-, zwischengespeicherten, Ausgabe- und Reasoning-Tokens.
- **Context** zeigt, wie viel vom Kontextfenster die Sitzung bereits belegt hat.

Kontrolliere **Context**, während die Sitzung wächst. Wenn sich der Kontext füllt, hat der Agent weniger Platz für deine Aufgabe, und das ist dein Zeichen, eine neue Sitzung zu starten.

> [!TIP]
> **Die meisten schlechten Ergebnisse sind Kontextprobleme**
>
> Ein falscher Ordner oder ein fast volles Kontextfenster erklärt deutlich mehr Überraschungen als ein schlechter Prompt.

## Testen, bevor Git etwas schreibt

Der integrierte Browser ist ein echter Browser, daher kann der Agent das Quiz bedienen und sein Verhalten prüfen. Sende den folgenden Prompt:

```plaintext
Run a browser-level smoke test for the quiz in the integrated browser. Check keyboard navigation, score updates, correct and incorrect feedback, and the results screen. Fix any failures, then report what passed.
```

1. Beobachte den integrierten Browser, während der Agent die Fragen durchgeht.
2. Wenn etwas fehlschlägt, lass den Agenten es beheben und den Test wiederholen, bis alles besteht.
3. Fahre erst fort, wenn Build und Test grün sind.

In Git wurde noch nichts geschrieben. In der nächsten Lektion führst du `/init create simple rules for the project` aus, was das Projekt in seinem aktuellen Zustand liest. Deshalb lohnt es sich, zuerst sicherzustellen, dass das Projekt funktioniert.

## Zusammenfassung und nächste Schritte

Du hast die Projekt- und Nutzungsdetails der Sitzung bestätigt und das Quiz anschließend mit einem Smoke-Test im Browser verifiziert. Weiter geht es mit [Lektion 4: Projektanweisungen festhalten][next-lesson].

[next-lesson]: ../4-project-instructions/
[publish-lesson]: ../5-publish/
