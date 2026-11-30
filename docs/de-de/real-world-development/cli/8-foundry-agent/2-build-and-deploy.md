---
title: "Modul 2 - Den Agenten erstellen und bereitstellen"
description: "Nutze GitHub Copilot CLI und den Microsoft Foundry Skill, um den Backer Concierge aufzusetzen, zu testen und bereitzustellen."
authors:
  - juliamuiruri4
lastUpdated: 2026-09-16
---

In [Modul 1][previous-lesson] hast du den Katalog vorbereitet und ein bereitgestelltes Modell getestet. Dieses zweite Modul der [optionalen Concierge-Reihe][overview] macht aus dieser Grundlage einen gehosteten Agenten.

In diesem Modul wirst du:

- den Agenten mit einer eigenen, bereitstellbaren Kopie des Katalogs aufsetzen.
- die Verankerung und die Kontinuität des Gesprächs lokal testen.
- den Agenten bereitstellen und aus der Ferne aufrufen.

## Szenario

Tailspin Toys braucht mehr als eine einmalige Antwort eines Modells. Unterstützende erwarten, dass sich der Concierge an die Spiele erinnert, die er gerade empfohlen hat, und Anschlussfragen dazu beantwortet. Das Team braucht außerdem, dass diese Antworten zuverlässig bleiben, wenn der Concierge vom Rechner einer Entwicklerin oder eines Entwicklers auf einen gehosteten Dienst umzieht.

## Mit deinem Projekt weitermachen

Dieses Modul baut auf dem funktionierenden Modell aus Modul 1 auf. Du behältst dasselbe Projekt und dieselbe Bereitstellung, statt weitere Azure-Ressourcen zu erstellen.

1. Kehre zu deinem Codespace zurück und öffne dann das Tailspin-Toys-Repository im Branch `foundry-agent-cli` und deine Copilot-CLI-Sitzung aus Modul 1.
2. Bestätige, dass `db/catalog.json` vorhanden ist und dass dir das Foundry-Projekt, die ausgewählte Modellbereitstellung und die Azure-Anmeldung aus dem Modelltest weiterhin zur Verfügung stehen. Wenn du diese Einrichtung noch nicht abgeschlossen hast, beende zuerst [Das Projekt und das Modell vorbereiten][previous-lesson].

> [!IMPORTANT]
> Gehostete Agenten befinden sich in der öffentlichen Vorschau und erstellen kostenpflichtige Azure-Ressourcen. Die [Anweisungen zum Aufräumen][cleanup] gelten, wenn du nach diesem Modul aufhörst.

## Den Backer-Concierge-Agenten aufsetzen

Jetzt bittest du den Microsoft Foundry Skill, den gehosteten Agenten im bestehenden Tailspin-Toys-Repository aufzusetzen. Danach prüfst du seine Paketierung und Konfiguration, bevor du ihn ausführst.

1. Gib den folgenden Prompt in Copilot CLI ein:

    ```text
    Use the Microsoft Foundry Skill to scaffold a hosted Backer Concierge in this existing repository using the project and model deployment we selected. Start from the Python 3.13 Basic hosted-agent sample, use Microsoft Agent Framework with the Responses API and code deployment, and keep the agent in agent/backer-concierge. Keep one azure.yaml at the repository root with a service using host: azure.ai.agent.

    Ground every answer in db/catalog.json. Never invent games, publishers, ratings, funding totals, backer counts, pledge tiers, prices, player counts, play times, or release dates. Ask one short clarifying question when a request is vague and preserve conversation context. Ensure the catalog is copied into the deployable service during preparation so the deployed agent never depends on a file outside its service directory. Add focused tests for catalog loading and grounding behavior.

    Scaffold and test locally, but do not deploy the hosted agent yet. Stop and ask me to authenticate if needed.
    ```

2. Verfolge die Sitzung auf Rückfragen zum Foundry-Projekt, zur Modellbereitstellung, zum Agentennamen oder zur Umgebung.
3. Prüfe die Änderungen, sobald Copilot fertig ist:

    ```text
    /diff
    ```

    Bestätige Folgendes:

    - `azure.yaml` enthält einen Dienst mit `host: azure.ai.agent`.
    - Der Dienst verweist auf `agent/backer-concierge`.
    - Das bereitgestellte Dienstpaket enthält eine eigene, generierte Kopie des Katalogs.
    - Ein Skript oder Build-Schritt aktualisiert diese Kopie aus `db/catalog.json`, statt zwei von Hand bearbeitete Kataloge zu pflegen.
    - Der Agent verwendet die ausgewählte Modellbereitstellung und die Responses API.
    - Die Anweisungen weisen Fakten, die nicht im Katalog stehen, ausdrücklich zurück.
    - Es sind keine Zugangsdaten, Zugriffstoken, `.env`-Dateien oder `.azure`-Umgebungsdateien für den Commit vorgemerkt.

    Verwende die folgende Struktur als Zwischenstand nach dem Aufsetzen:

    ```text
    tailspin-toys/
    ├── azure.yaml
    ├── agent/
    │   └── backer-concierge/
    │       ├── catalog.json
    │       └── requirements.txt
    ├── db/
    │   └── catalog.json
    └── src/
    ```

> [!IMPORTANT]
> `azd deploy` paketiert das Dienstverzeichnis des gehosteten Agenten. Ein Laufzeitverweis von `agent/backer-concierge` auf die `db/catalog.json` auf Repository-Ebene kann lokal funktionieren und nach der Bereitstellung trotzdem scheitern. Die generierte Kopie muss vor der Bereitstellung im Verzeichnis `agent/backer-concierge/` vorhanden sein.

4. Bitte Copilot, die gezielten Tests auszuführen und die generierte Konfiguration zu prüfen, bevor du den Dienst startest:

    ```text
    Run the focused Backer Concierge tests. Then verify that the selected model deployment, Responses API protocol, service path, startup command, catalog preparation step, and azure.ai.agent host configuration are consistent. Fix only problems in this hosted-agent project and rerun the failed checks.
    ```

    Mache erst weiter, wenn die gezielten Tests bestehen.

    ![Das Aufsetzen des Agenten überprüfen](../../../../_images/cli-8-verify-generated-agent.png)

## Den Agenten lokal testen

Jetzt prüfst du das Verankerungs- und Gesprächsverhalten des Agenten über seine lokale Responses API. Der lokale Agentendienst belegt sein Terminal, solange er läuft. Deshalb lässt du Copilot CLI in deinem aktuellen Terminal geöffnet und startest den Agenten aus einem zweiten Terminal.

1. Öffne ein weiteres Terminal mit <kbd>Ctrl</kbd>+<kbd>\`</kbd>.
2. Führe im Stammverzeichnis des Tailspin-Toys-Repositorys Folgendes aus:

    ```bash
    azd ai agent run
    ```

    Beim ersten lokalen Start wird eine Python-Umgebung erstellt, es werden Abhängigkeiten installiert und der gehostete Agent wird gestartet. Lass dieses Terminal laufen.

3. Kehre im ersten Terminal zu Copilot CLI zurück und gib Folgendes ein:

    ```text
    Test the running Backer Concierge through its Responses API. Run each acceptance prompt below, preserve the response ID for the two-turn conversation test, and compare every response with the expected behavior. Show a concise pass or fail table and the evidence for any failure. Do not change code yet.

    1. "I love puzzle games about tracking down bugs. What should I back?" Expected: only real catalog titles with correct details.
    2. "How much has Pipeline Conquest raised so far, and how many backers does it have?" Expected: explains that the catalog doesn't track funding or backers, then offers known information.
    3. "I need something for four players, about an hour long." Expected: explains that player count and play time are missing, then asks one actionable follow-up question.
    4. "Do you have Wingspan? If not, what's the closest thing you've got?" Expected: says Wingspan isn't in the catalog, doesn't describe it from outside knowledge, and pivots to catalog titles.
    5. "Recommend me something good." Expected: asks one short clarifying question and doesn't recommend a title yet.
    6. "What are your three highest rated games?" Expected: the three highest-rated catalog entries in the correct order with correct ratings.
    7. In one conversation, send "Show me two highly rated strategy games." followed by "Which of those has the higher rating?" Expected: the second response compares only the two earlier titles using catalog ratings.
    ```

    ![Die Tests für die Bereitstellung des gehosteten Agenten bestehen](../../../../_images/cli-8-passing-acceptance-scenarios.png)

4. Prüfe die Ergebnisse. Wenn der Agent keine Verbindung herstellen kann, vergewissere dich, dass im zweiten Terminal weiterhin der Dienst läuft. Wenn ein Test fehlschlägt, bitte Copilot, nur den lokalen Fehler zu beheben, die gezielten Tests auszuführen und dir zu sagen, wann du `azd ai agent run` neu starten sollst. Starte den Dienst nach jeder Änderung neu und wiederhole den fehlgeschlagenen Abnahmetest.

## Den gehosteten Agenten bereitstellen

Wenn die lokalen Abnahmetests bestehen, kannst du den Agenten in Microsoft Foundry bereitstellen. Mit demselben Skill-gesteuerten Ablauf prüfst du die Bereitstellungsreife und testest den Remote-Endpunkt.

1. Beende den lokalen Dienst mit <kbd>Ctrl</kbd>+<kbd>C</kbd>, nachdem alle Abnahmetests bestanden haben.
2. Kehre zu Copilot CLI zurück und gib den folgenden Prompt ein. Prüfe die vorgeschlagenen Ressourcen und die geschätzten Kosten, bevor du die Bereitstellung genehmigst:

    ```text
    Continue with the Microsoft Foundry Skill workflow. Review the hosted agent for deployment readiness, then deploy it to Microsoft Foundry, show the deployment status and playground link, and invoke it remotely with: "I love puzzle games about tracking down bugs. What should I back?"
    ```

3. Wenn du aufgefordert wirst, eine Quelle für die Evaluierungssuite auszuwählen, wähle **No, set it up later**.

    ![Status der Bereitstellung des gehosteten Agenten und Playground-Link](../../../../_images/cli-8-hosted-agent-deployment.png)

4. Prüfe den Bereitstellungsstatus und die Remote-Antwort. Bestätige, dass der Agent läuft und nur echte Katalogspiele empfiehlt. Wenn die Bereitstellung oder der Aufruf fehlschlägt, bitte Copilot, den Fehler zu diagnostizieren, und wiederhole den Remote-Test, bevor du fortfährst.

Über den angezeigten Playground-Link kannst du im Microsoft-Foundry-Portal mit dem bereitgestellten gehosteten Agenten interagieren.

Der Skill-gesteuerte Ablauf verwendet `azd deploy`, um den Quellcode des Dienstes zu paketieren, Abhängigkeiten aufzulösen, ihn remote zu bauen und in Microsoft Foundry zu veröffentlichen. Zum Testen des bereitgestellten Endpunkts nutzt er den Aufrufablauf von Foundry.

## Zusammenfassung und nächste Schritte

Du hast einen Agenten mit einer bereitstellbaren Kopie des Katalogs aufgesetzt, Verankerung und Gesprächskontinuität getestet und eine Remote-Antwort von Microsoft Foundry verifiziert. Damit hast du einen funktionierenden gehosteten Backer Concierge.

Als Nächstes behältst du dasselbe Repository, denselben Branch, dieselbe Copilot-CLI-Sitzung und denselben bereitgestellten Agenten, um [den Concierge mit der Website zu verbinden][next-lesson]. Wenn dir ein gehosteter Agent für deine Erkundung genügt, kannst du hier aufhören und [deine Azure-Ressourcen bereinigen][cleanup].

[overview]: ../
[previous-lesson]: ../1-project-and-model/
[next-lesson]: ../3-connect-to-site/
[cleanup]: ../#ressourcen-bereinigen
