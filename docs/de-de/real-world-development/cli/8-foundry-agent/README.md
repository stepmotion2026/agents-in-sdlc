---
slug: de-de/real-world-development/cli/8-foundry-agent
title: "Optional: Foundry einbinden"
description: "Eine Reihe aus drei Modulen, in der du ein Modell vorbereitest, einen am Katalog verankerten Agenten erstellst und bereitstellst und ihn mit Tailspin Toys verbindest."
authors:
  - juliamuiruri4
lastUpdated: 2026-09-16
---

Diese optionale Reihe nutzt GitHub Copilot CLI und den Microsoft Foundry Skill, um den Tailspin-Toys-Katalog in einen Gesprächsassistenten zu verwandeln. Die drei Module führen dich von der Einrichtung des Projekts und des Modells über einen gehosteten Agenten bis zu einer funktionierenden Website-Integration.

In dieser Reihe wirst du:

- eine Azure-Umgebung vorbereiten und ein Modell anhand des Katalogs testen.
- einen gehosteten Backer-Concierge-Agenten aufsetzen, testen und bereitstellen.
- den Agenten über einen lokalen serverseitigen Proxy und ein Chat-Widget mit der Website verbinden.

## Szenario

Unterstützende von Tailspin Toys können Spiele nach Kategorie und Verlag durchsuchen, aber diese Filter helfen nicht jedem dabei, sein nächstes Spiel zu finden. Manche haben Fragen wie *Welche Spiele passen zu jemandem, der Git-Wortspiele liebt?* Auf solche Fragen gibt es keine Antwort im Dropdown-Menü.

Tailspin Toys wünscht sich einen **Backer Concierge**, der Unterstützenden hilft, Spiele im Gespräch zu entdecken. Er soll Spiele aus dem Tailspin-Katalog empfehlen, eine kurze Rückfrage stellen, wenn die Vorlieben vage sind, und sich bei einer Anschlussfrage an frühere Empfehlungen erinnern.

Unterstützende brauchen Antworten, denen sie vertrauen können. Der Concierge soll ausschließlich Informationen aus dem Katalog verwenden und klar sagen, wenn eine Angabe nicht verfügbar ist, statt Spiele, Verlage, Bewertungen, Finanzierungssummen, Unterstützerzahlen, Preise, Spielerzahlen, Spieldauern oder Erscheinungsdaten zu erfinden.

## Wähle deinen nächsten Schritt

Die Module bauen im selben Tailspin-Toys-Repository, im selben Branch und im selben Foundry-Projekt aufeinander auf. Jedes endet mit einem funktionierenden Zwischenstand.

| Modul | Was du tun wirst | Abschlusspunkt |
| --- | --- | --- |
| [1. Das Projekt und das Modell vorbereiten][project-model] | Die Tools einrichten, den Katalog exportieren und ein Modell auswählen und testen | Ein bereitgestelltes Modell, das Katalogfragen korrekt beantwortet |
| [2. Den Agenten erstellen und bereitstellen][build-deploy] | Den Agenten aufsetzen, sein Verhalten testen und in Foundry bereitstellen | Ein funktionierender gehosteter Backer Concierge |
| [3. Den Agenten mit der Website verbinden][connect-site] | Einen lokalen Proxy und ein Chat-Widget bauen und dann den gesamten Ablauf testen | Ein Concierge, der über deine lokale Website verfügbar ist |

> [!IMPORTANT]
> Gehostete Agenten in Microsoft Foundry befinden sich in der öffentlichen Vorschau.
>
> Diese Reihe erstellt kostenpflichtige Azure-Ressourcen, darunter eine Modellbereitstellung und einen gehosteten Agenten. Vor dem Erstellen der Ressourcen musst du das ausgewählte Abonnement, die Region, das Kontingent und die geschätzten Kosten prüfen. Die [Anweisungen zum Aufräumen][cleanup] gelten auch dann, wenn du nach dem ersten oder zweiten Modul aufhörst.

1. Um die optionale Reihe zu beginnen, mache mit [Das Projekt und das Modell vorbereiten][project-model] weiter. Die Einrichtungsanweisungen findest du dort.
2. Wenn du lieber den Kernworkshop abschließen möchtest, mache mit [Abschluss und nächste Schritte][review] weiter.

## Ressourcen bereinigen

Wenn du an einem beliebigen Zwischenstand mit dem Experimentieren fertig bist, entferne die Azure-Ressourcen, um unerwünschte Kosten zu vermeiden. Beim Bereinigen werden auch Ressourcen entfernt, die spätere Module benötigen. Wenn du danach weitermachen möchtest, musst du sie neu erstellen.

> [!CAUTION]
> Lösche `rg-tailspin-toys` nur, wenn die Ressourcengruppe ausschließlich für diese Übung gedacht ist und keine Ressourcen enthält, die du behalten möchtest. Das Löschen einer gemeinsam genutzten Ressourcengruppe würde auch unbeteiligte Ressourcen entfernen.

1. Beende alle lokal gestarteten Agenten, Functions oder Astro-Entwicklungsserver, indem du im jeweiligen Terminal <kbd>Ctrl</kbd>+<kbd>C</kbd> drückst.
2. Beende Copilot CLI. Wenn du den Agenten in Modul 2 aufgesetzt hast, führe im Stammverzeichnis des Tailspin-Toys-Repositorys mit derselben `azd`-Umgebung Folgendes aus:

    ```bash
    azd down --purge
    ```

3. Prüfe das ausgewählte Abonnement mit `az account show`. Sieh dir `rg-tailspin-toys` in diesem Abonnement an und vergewissere dich, dass alle verbliebenen Ressourcen zu dieser Übung gehören. Wenn du nach Modul 1 aufgehört hast, müssen das Foundry-Projekt und das Modell trotzdem bereinigt werden, auch wenn du noch keinen `azd`-Dienst aufgesetzt hast.
4. Wenn die eigens für den Workshop angelegte Ressourcengruppe noch existiert und nur Ressourcen enthält, die du entfernen möchtest, führe Folgendes aus:

    ```bash
    az group delete --name rg-tailspin-toys --yes --no-wait
    ```

5. Bestätige im Azure-Portal, dass das Löschen der Ressourcengruppe abgeschlossen ist. Der Befehl mit `--no-wait` kehrt zurück, bevor das Löschen beendet ist.

## Ressourcen

- [Azure Skills Plugin][azure-skills]
- [Den Microsoft Foundry Skill in Coding-Agenten verwenden][foundry-skill]
- [Deinen ersten gehosteten Agenten mit dem Microsoft Foundry Skill bereitstellen][hosted-agent-quickstart]
- [Berechtigungen für gehostete Agenten][hosted-agent-permissions]

[project-model]: 1-project-and-model/
[build-deploy]: 2-build-and-deploy/
[connect-site]: 3-connect-to-site/
[review]: ../10-review/
[cleanup]: #ressourcen-bereinigen
[azure-skills]: https://github.com/microsoft/azure-skills#github-copilot-cli
[foundry-skill]: https://learn.microsoft.com/azure/foundry/how-to/develop/use-microsoft-foundry-skill?tabs=copilot-cli
[hosted-agent-quickstart]: https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=foundry-skills
[hosted-agent-permissions]: https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agent-permissions
