---
title: "Lektion 4 - Projektanweisungen festhalten"
description: "Führe /init aus, um Agent-Anweisungen zu erzeugen, die das fertige Weltraum-Quiz beschreiben, und passe sie dann an deine Arbeitsweise an."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-05
---

Jetzt, da das Quiz erstellt, verfeinert und getestet ist, halte fest, wie künftige Sitzungen mit diesem Projekt umgehen sollen. Agent-Anweisungen werden von jeder Sitzung gelesen, bevor sie mit der Arbeit beginnt. So musst du dieselben Hinweise nicht in jedem Prompt wiederholen.

In dieser Lektion wirst du:

- Agent-Anweisungen mit `/init` erzeugen.
- die generierte Datei prüfen, bevor du sie übernimmst.
- die Anweisungen kürzen und persönlich anpassen.

## Die Regeln mit `/init` festhalten

Gib nach `/init` einen Prompt an. Wird der Befehl allein abgeschickt, kann `Command input required` erscheinen.

1. Führe `/init create simple rules for the project` in der App-Sitzung aus.
2. Prüfe die generierte Datei mit den Agent-Anweisungen, bevor du sie übernimmst.
3. Kürze sie auf Hinweise, die dieses Projekt widerspiegeln: eine einzelne Datei, keine Abhängigkeiten, barrierefrei und im Browser getestet.

> [!IMPORTANT]
> **Warum nach dem Verfeinern?**
>
> `/init` liest das Projekt so, wie es genau jetzt vorliegt. Wenn du den Befehl ausführst, nachdem das Quiz erstellt und getestet ist, beschreiben die Anweisungen echten Code statt eines leeren Ordners.

## Mach es zu deinen eigenen

Die Anweisungsdatei ist nicht nur für Fakten über das Projekt gedacht. Füge die Besonderheiten hinzu, die du sonst in jedem Prompt wiederholen würdest, etwa wie du Code gern geschrieben haben möchtest, Namenskonventionen, welche Bibliotheken zu vermeiden sind und wie viele Kommentare du möchtest. Jede künftige Sitzung liest diese Datei, bevor sie deinen Prompt liest.

## Zusammenfassung und nächste Schritte

Dein Projekt hat jetzt Agent-Anweisungen, die auf echtem Code beruhen. Weiter geht es mit [Lektion 5: Das Projekt veröffentlichen][next-lesson].

[next-lesson]: ../5-publish/
