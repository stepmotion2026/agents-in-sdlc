---
title: "Lektion 0 - Voraussetzungen"
description: "Erstelle deine eigene Kopie von Tailspin Toys und bereite einen GitHub Codespace für den Copilot-CLI-Workshop vor."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Bevor du mit den Copilot-CLI-Lektionen beginnst, musst du alles vorbereiten. Du erstellst deine eigene Kopie des Tailspin-Toys-Repositorys und startest einen [Codespace][codespaces]. In dessen integriertem Terminal installierst du Copilot CLI in der nächsten Lektion und führst es aus.

In dieser Lektion wirst du:

- deine eigene Kopie des Tailspin-Toys-Projekts aus der Vorlage erstellen.
- einen Codespace erstellen und bestätigen, dass das Projekt bereit ist.

## Das Lab-Repository einrichten

Du arbeitest mit deiner eigenen Kopie des Tailspin-Toys-Projekts. Erstelle sie jetzt aus dem [Vorlagen-Repository][tailspin-template]. Das neue Repository enthält alle Dateien, die das Lab benötigt.

1. Navigiere in einem neuen Browserfenster zur [Tailspin-Toys-Vorlage][tailspin-template].
2. Erstelle deine eigene Kopie des Repositorys, indem du **Use this template** und dann **Create a new repository** auswählst.
3. Wenn du den Workshop im Rahmen einer von GitHub oder Microsoft geleiteten Veranstaltung absolvierst, folge den Anweisungen der Mentorinnen und Mentoren. Erstelle das neue Repository andernfalls in einer Organisation, in der du Zugriff auf GitHub Copilot hast.
4. Notiere dir den Pfad des erstellten Repositorys (`organization-or-user-name/repository-name`), denn du wirst später im Workshop darauf verweisen.

> [!NOTE]
> Wenn du dein Repository aus der Vorlage erstellst, wird automatisch ein Backlog aus GitHub-Issues für dich angelegt. Du arbeitest im gesamten Workshop mit diesen Issues – du musst selbst keine erstellen.

Verwende eine frische Kopie der Workshop-Vorlage. Sie enthält Repository-Anweisungen, Anwendungscode, Tests, einen Skill `quality-checks` und das Backlog, das du verwenden wirst. Wenn du eine ältere Kopie verwendest, kläre mit deiner Workshop-Leitung, ob sie die benötigten Dateien enthält.

## Einen Codespace erstellen

Als Nächstes verwendest du einen Codespace, um den Workshop zu absolvieren.

[GitHub Codespaces][codespaces] ist eine cloudbasierte Entwicklungsumgebung, mit der du Code direkt in deinem Browser schreiben, ausführen und debuggen kannst. Sie bietet einen voll ausgestatteten Editor mit Unterstützung für mehrere Programmiersprachen, Erweiterungen und Tools.

1. Navigiere zu deinem neu erstellten Repository.
2. Wähle **Code** aus.
3. Wähle den Reiter **Codespaces** aus und dann **Create codespace on main**.
4. Warte, bis die Einrichtung des Codespace abgeschlossen ist. Die Vorlage installiert die Projektabhängigkeiten, Playwright Chromium und die lokale Datenbank für dich.
5. Wenn die Frage **Do you trust the authors of the files in this folder?** erscheint, wähle **Trust Folder & Continue** aus.
6. Öffne ein Terminal im Stammverzeichnis des Repositorys und starte die Anwendung:

   ```bash
   npm run dev
   ```

7. Wenn Codespaces meldet, dass Port `4321` verfügbar ist, wähle **Open in Browser** aus und bestätige, dass die Tailspin-Toys-Website geladen wird.
8. Kehre zum Terminal zurück und beende den Entwicklungsserver mit <kbd>Ctrl</kbd>+<kbd>C</kbd>.

## Zusammenfassung und nächste Schritte

Du bist startklar! In dieser Lektion hast du:

- deine eigene Kopie des Tailspin-Toys-Projekts aus der Vorlage erstellt.
- einen Codespace erstellt und bestätigt, dass das Projekt bereit war.

Als Nächstes [installierst du GitHub Copilot CLI][next-lesson] in deinem Codespace und authentifizierst es mit deinem GitHub-Konto.

## Ressourcen

- [Übersicht über GitHub Codespaces][codespaces]
- [Ein Repository aus einer Vorlage erstellen][template-repository]
- [Erste Schritte mit Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-install-copilot-cli/
[codespaces]: https://github.com/features/codespaces
