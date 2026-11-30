---
title: "Modul 1 - Das Projekt und das Modell vorbereiten"
description: "Richte die Azure-Tools ein, exportiere den Tailspin-Katalog und wähle mit GitHub Copilot CLI ein Foundry-Modell aus und teste es."
authors:
  - juliamuiruri4
lastUpdated: 2026-09-16
---

Dies ist das erste Modul von [Optional: Foundry einbinden][overview]. Du bereitest die Tools und den Katalog vor und lässt Copilot dann ein Foundry-Projekt erstellen und ein bereitgestelltes Modell testen, bevor du den Agenten baust.

In diesem Modul wirst du:

- die Azure-Befehlszeilentools und das Azure Skills Plugin installieren.
- den Katalog exportieren und die Foundry-Arbeit planen.
- ein Modell auswählen, bereitstellen und anhand der Grenzen des Katalogs testen.

## Szenario

Tailspin Toys braucht einen Concierge, der zwischen Fakten aus dem Katalog und Informationen unterscheiden kann, die das Unternehmen nicht bereitstellt. Eine brauchbare Empfehlung nennt vielleicht ein hoch bewertetes Rätselspiel, darf aber nicht die Finanzierungssumme dieses Spiels erfinden. Bevor das Team in einen vollständigen Assistenten investiert, möchte es sicher sein, dass das gewählte Modell diese Grenze einhält.

## Voraussetzungen und Einrichtung

Du nutzt Azure, um den Backer Concierge zu hosten, und Copilot CLI, um die Arbeit anzuleiten. Bereite zuerst die Befehlszeilentools und das Plugin vor, mit denen Copilot mit deinen Azure-Ressourcen arbeiten kann.

> [!IMPORTANT]
> Die [Anweisungen zum Aufräumen][cleanup] behandeln sowohl den Abbruch nach diesem Modul als auch den Abschluss der Reihe.

1. Vergewissere dich, dass du ein Azure-Abonnement hast. Falls du eines brauchst, kannst du unter anderem ein [kostenloses Azure-Abonnement mit 200 US-Dollar Guthaben][azure-free] oder [Azure for Students mit 100 US-Dollar Guthaben][azure-students] nutzen.
2. Kehre zu deinem Tailspin-Toys-Codespace zurück und öffne ein Terminal.
3. Installiere die Azure CLI im Dev-Container:

    ```bash
    curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
    az version
    ```

4. Melde dich mit `az login` bei der Azure CLI an und stelle mit `az account show` sicher, dass du das richtige Abonnement verwendest.
5. Installiere die [Azure Developer CLI][install-azd] in Version 1.27.1 oder höher. Microsoft Foundry nutzt `azd`, um gehostete Agenten zu testen und bereitzustellen.

    ```bash
    curl -sL https://aka.ms/install-azd.sh | bash
    azd version
    ```

6. Melde dich mit `azd auth login` bei der Azure Developer CLI an und stelle mit `azd config show` sicher, dass du das richtige Abonnement verwendest.
7. Installiere die Foundry-Erweiterung der Azure Developer CLI (azd):

    ```bash
    azd ext install microsoft.foundry
    ```

8. Öffne über die Befehlspalette eine neue Copilot-CLI-Sitzung an der Seite. Drücke <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> (Mac) oder <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> (Windows/Linux) und wähle dann **Chat: New Copilot CLI session to the side**.
9. Füge den Azure-Skills-Marketplace hinzu. Das musst du nur bei der ersten Installation des Plugins tun:

    ```text
    /plugin marketplace add microsoft/azure-skills
    ```

10. Installiere das [Azure Skills Plugin][azure-skills], das GitHub Copilot CLI um Azure-Skills, den Azure-MCP-Server und den Foundry-MCP-Server erweitert:

    ```text
    /plugin install azure@azure-skills
    ```

11. Bestätige, dass das Plugin den Azure-MCP-Server konfiguriert hat:

    ```text
    /mcp list
    ```

12. Wenn die Skills oder MCP-Server nicht erscheinen, versuche `/skills reload` oder `/restart` und prüfe dann erneut.

Die Skills bringen Copilot den Ablauf bei, während die MCP-Server es ihm ermöglichen, deine Azure-Ressourcen zu untersuchen und mit ihnen zu arbeiten.

## Den Arbeits-Branch vorbereiten

Die vorherigen Übungen haben möglicherweise weitere Feature-Branches erstellt und gepusht. Du startest diese optionale Reihe von einem aktuellen `main`-Branch aus, damit die Arbeit am Agenten getrennt bleibt.

1. Wechsle in deinem Shell-Terminal zu `main`, hole die neuesten Änderungen und erstelle einen Branch für den Backer Concierge:

    ```bash
    git checkout main
    git pull
    git checkout -b foundry-agent-cli
    ```

## Den Katalogexport erzeugen

Der Agent benötigt den Katalog als Datei, die er lesen kann. Das Tailspin-Toys-Beispiel enthält dafür ein getestetes Exportskript.

1. Kehre zu Copilot CLI zurück und gib Folgendes ein:

    ```text
    Install the project dependencies, seed the database, then run the existing db:export script. Show me the command output and summarize the shape and grounding limits of db/catalog.json.
    ```

    Copilot sollte das Äquivalent von Folgendem ausführen:

    ```bash
    npm install
    npm run db:setup
    npm run db:export
    ```

    ![Zusammenfassung des Katalogexports](../../../../_images/cli-8-export-db-catalog.png)

2. Öffne `db/catalog.json`. Bestätige, dass die Datei 21 Spiele mit Titel, Beschreibung, Kategorie, Verlag und Sternebewertung enthält. Das Feld `note` hält fest, dass der Katalog keine Finanzierungssummen, Unterstützerzahlen, Unterstützungsstufen oder Erscheinungsdaten enthält. Außerdem gibt es keine Felder für Preis, Spielerzahl oder Spieldauer. Diese Lücken legen die Grenze fest, die dein Agent einhalten muss.

## Die Foundry-Arbeit planen

Bevor Copilot Azure-Ressourcen erstellt oder Agentencode hinzufügt, machst du den geplanten Ablauf im Plan-Modus sichtbar.

1. Gib den folgenden Prompt ein:

    ```text
    /plan Use the Microsoft Foundry Skill to plan a Backer Concierge hosted agent for this existing Tailspin Toys repository. Use a public Foundry project, Python 3.13, Microsoft Agent Framework, the Responses API, the Basic sample, and code deployment. Keep the agent in agent/backer-concierge and keep one azure.yaml at the repository root. Ground every answer in db/catalog.json, preserve conversation context, and add focused tests. Include project setup, model selection, local testing, deployment, remote invocation, estimated cost-bearing resources and cleanup.
    ```

2. Prüfe den vorgeschlagenen Plan. Bestätige, dass Copilot den Skill `microsoft-foundry` verwenden will und den gehosteten Agenten von der bestehenden Astro-Anwendung trennt. Wenn dir etwas Bedenkliches oder Unerwartetes auffällt, bitte um Überarbeitungen, bevor du fortfährst.
3. Verlasse den Plan-Modus, sobald du mit dem Ansatz zufrieden bist.

## Ein Foundry-Projekt und ein Modell einrichten

Der Agent benötigt ein Foundry-Projekt und ein bereitgestelltes Modell. Mit dem Microsoft Foundry Skill wählst du sie anhand der aktuellen Verfügbarkeit und des Kontingents in deinem Abonnement aus.

1. Bitte Copilot, das Projekt zu erstellen. Prüfe vor der Genehmigung der Ressourcenerstellung das ausgewählte Abonnement, die Region, das Kontingent und die geschätzten Kosten:

    ```text
    Use the Microsoft Foundry Skill to create a public Foundry project for this project. Use the resource group rg-tailspin-toys and project name tailspin-toys.
    ```

    ![Ein öffentliches Foundry-Projekt erstellen](../../../../_images/cli-8-create-foundry-project.png)

2. Bitte Copilot nach der Bereitstellung des Projekts, ein Modell zu empfehlen:

    ```text
    Use the Microsoft Foundry Skill to recommend two or three current chat models available in the tailspin-toys project for the Backer Concierge acceptance criteria in the issue titled "Add a Backer Concierge assistant for catalog questions". Prioritize low latency, instruction following, grounding fidelity, available quota, and models that aren't approaching retirement. There is no complex math or multi-step planning. Explain the tradeoffs and wait for me to choose a model from the recommended options.
    ```

    Copilot fordert dich möglicherweise auf, ein Modell aus den empfohlenen Optionen auszuwählen.

    ![Ein Modell aus den empfohlenen Optionen auswählen](../../../../_images/cli-8-select-foundry-model.png)

    In den weiteren Schritten verwenden wir `gpt-5.4-mini`, doch Verfügbarkeit und Kontingent unterscheiden sich je nach Region.

3. Wähle ein Modell aus den empfohlenen Optionen aus und bitte Copilot dann, deine Auswahl bereitzustellen. Prüfe Kapazität und Kosten, bevor du die Bereitstellung genehmigst:

    ```text
    Deploy the model we selected to the tailspin-toys Foundry project and use the model name as the deployment name. Choose an SKU with available quota, ask me to confirm the capacity before deployment. After deployment, show me the deployment status.
    ```

    ![Das ausgewählte Modell bereitstellen](../../../../_images/cli-8-deploy-foundry-model.png)

> [!TIP]
> Die Modellverfügbarkeit ändert sich im Lauf der Zeit. Die richtige Wahl ist ein Modell, dessen Verfügbarkeit in deinem Projekt Copilot bestätigt, und nicht ein fest vorgegebenes Modell aus einem Beispiel.

## Das bereitgestellte Modell testen

Bevor du den gehosteten Agenten baust, testest du, ob das Modell die Verankerungsregeln des Backer Concierge befolgt. Dazu dienen die vorgesehenen Anweisungen und der Katalogkontext, ganz ohne Agentencode oder Konfiguration.

Zuerst weist du deinem angemeldeten Konto die Rolle **Foundry Project Manager** für die Entwicklung gehosteter Agenten in Modul 2 und die Rolle **Cognitive Services OpenAI User** für die direkte Modellinferenz zu. Danach stellst du eine Katalogfrage, die auch Informationen verlangt, die der Katalog nicht enthält.

1. Öffne ein neues Terminal und setze die Werte für Konto, Projekt und Benutzer. Ersetze `<foundry-account-name>` durch den Namen des Foundry-Kontos, der bei der Erstellung des Projekts angezeigt wurde:

    ```bash
    SUBSCRIPTION_ID=$(az account show --query id --output tsv)
    USER_OBJECT_ID=$(az ad signed-in-user show --query id --output tsv)
    FOUNDRY_ACCOUNT="<foundry-account-name>"
    ACCOUNT_SCOPE=$(az cognitiveservices account show --name "$FOUNDRY_ACCOUNT" --resource-group rg-tailspin-toys --query id --output tsv)
    PROJECT_SCOPE="$ACCOUNT_SCOPE/projects/tailspin-toys"
    ```

2. Weise die Rolle **Foundry Project Manager** zu:

    ```bash
    az role assignment create \
       --assignee-object-id "$USER_OBJECT_ID" \
       --assignee-principal-type User \
       --role "Foundry Project Manager" \
       --scope "$PROJECT_SCOPE" \
       --subscription "$SUBSCRIPTION_ID"
    ```

3. Weise die Rolle **Cognitive Services OpenAI User** zu:

    ```bash
    az role assignment create \
       --assignee-object-id "$USER_OBJECT_ID" \
       --assignee-principal-type User \
       --role "Cognitive Services OpenAI User" \
       --scope "$ACCOUNT_SCOPE" \
       --subscription "$SUBSCRIPTION_ID"
    ```

4. Kehre zu Copilot CLI zurück und gib Folgendes ein:

    ```text
    Use the Microsoft Foundry Skill to test my deployed model directly in the tailspin-toys project without creating an agent. Ground it with content from @db/catalog.json and ask: "I love puzzle games about tracking down bugs. What should I back, and how much funding has it raised?" Show me the response and useful metadata like tokens used and response time (only if you can obtain it). Do not change files or create resources.
    ```

    ![Antwort des Foundry-Modells, das ein echtes Katalogspiel empfiehlt und darauf hinweist, dass keine Finanzierungsdaten verfügbar sind](../../../../_images/cli-8-foundry-agent-response.png)

5. Prüfe die Antwort. Sie sollte nur ein echtes Spiel aus dem Katalog empfehlen, die korrekten Katalogangaben verwenden und erklären, dass keine Informationen zur Finanzierung verfügbar sind. Wenn das Modell einen Titel, Spieldetails oder eine Finanzierungssumme erfindet, vergleiche ein anderes empfohlenes Modell, bevor du fortfährst.

> [!NOTE]
> Dieser Test prüft nur dein bereitgestelltes Modell mit vorläufigen Anweisungen und Katalogkontext. Er testet keinen Agenten. Modul 2 wiederholt den Test nach dem Aufsetzen, um Code, Paketierung und Gesprächsverhalten des gehosteten Agenten zu validieren.

## Zusammenfassung und nächste Schritte

Du hast die Azure-Tools vorbereitet, den Katalog exportiert und ein bereitgestelltes Modell anhand der Verankerungsregeln des Backer Concierge getestet. Der Abschlusspunkt dieses Moduls ist ein Modell, das echte Katalogspiele empfiehlt, ohne fehlende Informationen zu erfinden.

Als Nächstes nutzt du dasselbe Repository, den Branch `foundry-agent-cli`, dieselbe Copilot-CLI-Sitzung, dasselbe Foundry-Projekt und dieselbe Modellbereitstellung, um [den Agenten zu erstellen und bereitzustellen][next-lesson]. Wenn du hier aufhörst, [bereinige deine Azure-Ressourcen][cleanup], um laufende Kosten zu vermeiden.

[overview]: ../
[next-lesson]: ../2-build-and-deploy/
[cleanup]: ../#ressourcen-bereinigen
[azure-free]: https://azure.microsoft.com/pricing/purchase-options/azure-account
[azure-students]: https://azure.microsoft.com/free/students
[install-azd]: https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd
[azure-skills]: https://github.com/microsoft/azure-skills#github-copilot-cli
