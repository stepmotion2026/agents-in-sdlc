---
title: "Modul 3 - Den Agenten mit der Website verbinden"
description: "Verbinde den gehosteten Backer Concierge über einen lokalen Azure-Functions-Proxy und ein barrierefreies Chat-Widget mit Tailspin Toys."
authors:
  - juliamuiruri4
lastUpdated: 2026-09-16
next: false
---

In [Modul 2][previous-lesson] hast du den Backer Concierge bereitgestellt und getestet. Dieses abschließende Modul der [optionalen Concierge-Reihe][overview] macht den Agenten über deine lokale Tailspin-Toys-Website verfügbar.

In diesem Modul wirst du:

- einen lokalen Azure-Functions-Proxy bauen, der die Foundry-Zugangsdaten auf dem Server hält.
- der Website ein barrierefreies Chat-Widget hinzufügen.
- den gesamten Gesprächsablauf überprüfen und deine Ressourcen bereinigen.

## Szenario

Unterstützende entdecken Spiele auf der Tailspin-Toys-Website und nicht im Terminal einer Entwicklerin oder eines Entwicklers oder in einem Azure-Portal. Das Team möchte den Concierge neben dem Katalog anbieten, mit einem Chat, der Anschlussfragen unterstützt und die Zugangsdaten des Dienstes schützt.

## Mit deinem gehosteten Agenten weitermachen

Die Website-Integration benötigt den bereitgestellten Agenten aus Modul 2. Du lässt diesen Agenten in Foundry laufen, während der Proxy und die Website lokal laufen.

1. Kehre zu deinem Codespace zurück und öffne dann das Tailspin-Toys-Repository im Branch `foundry-agent-cli` und deine bestehende Copilot-CLI-Sitzung.
2. Bestätige, dass der Backer Concierge bereitgestellt ist und dass der Remote-Aufruf aus [Den Agenten erstellen und bereitstellen][previous-lesson] erfolgreich war. Wenn du die Azure-Ressourcen bereits entfernt hast, erstelle sie über die früheren Module neu, bevor du fortfährst.

> [!IMPORTANT]
> Der Proxy und die Website in diesem Modul laufen lokal. Das ist keine Bereitstellung einer Produktionswebsite. Dein Modell und dein gehosteter Agent bleiben kostenpflichtige Azure-Ressourcen, bis du das [Bereinigen][cleanup] abgeschlossen hast.

## Den serverseitigen Proxy bauen

Tailspin Toys ist vollständig vorgerendert. Browsercode darf den gehosteten Agenten niemals direkt aufrufen oder Foundry-Zugangsdaten erhalten. Du fügst eine lokale Azure-Functions-**serverseitige Zugangsdatengrenze** hinzu, die sich bei Foundry authentifiziert und nur die Antwort des Agenten an den Browser zurückgibt.

Der Skill `microsoft-foundry` verantwortet den Ablauf für gehostete Agenten, während die übrigen Azure-Skills desselben Plugins das lokale Functions-Projekt vorbereiten können. Mit diesen Skills baust du den Proxy und prüfst dann, ob er den Agenten erreicht, ohne Zugangsdaten preiszugeben.

1. Gib in Copilot CLI Folgendes ein:

    ```text
    Use the Azure skills to add an Azure Functions v4 Node.js and TypeScript project in api with one POST /api/concierge endpoint that invokes my deployed Backer Concierge hosted agent. This Function will run locally only; don't add it to azure.yaml or create Azure deployment infrastructure. Use DefaultAzureCredential with my local Azure sign-in. Keep the HTTP trigger thin, isolate the Foundry client in a unit-testable module, validate and limit request bodies, set explicit timeouts, and return sanitized errors. Store the Foundry project endpoint and agent name in local server-side settings that are excluded from version control. Never return credentials or access tokens to the browser. The Astro site is `output: 'static'` with no dev proxy, so also add a local-only Vite dev-server proxy for /api to the Function's port in astro.config.mjs, so relative /api/concierge requests reach it during `astro dev`.

    For conversation state, generate a high-entropy handle on the server, map it to the Foundry conversation server-side with an expiration, and never expose a raw Foundry conversation or thread identifier. Reject malformed, expired, and unknown handles. Add focused unit tests.
    ```

    ![Einrichtung des lokalen Azure-Functions-Proxys](../../../../_images/cli-8-azure-functions-proxy.png)

2. Öffne ein weiteres Terminal und starte die lokale Function mit dem von Copilot genannten Befehl. Lass die Function laufen.
3. Kehre zu Copilot CLI zurück und bitte Copilot, den lokalen Proxy zu testen:

    ```text
    Send a request to the local /api/concierge endpoint asking "Which games are under $30?" and show me the sanitized JSON response. Confirm that the request reaches the deployed Backer Concierge through DefaultAzureCredential.
    ```

4. Prüfe die Antwort. Sie sollte erklären, dass der Katalog keine Preise enthält. Sie darf kein Foundry-Token, keine Zugangsdaten, keinen Projektendpunkt, keine rohe Foundry-Konversationskennung und keinen Stacktrace enthalten.

    ![Bereinigte JSON-Antwort des lokalen Concierge-Endpunkts](../../../../_images/cli-8-sanitized-json-response.png)

## Das Chat-Widget bauen

Der Proxy gibt dem Browser einen sicheren Weg zum Concierge. Jetzt fügst du der Website ein Chat-Widget hinzu und prüfst mit Playwright den gesamten Gesprächsablauf.

1. Bitte Copilot, die Website-Integration zu erstellen:

    ```text
    Add an accessible Backer Concierge chat widget as an Astro component and render it site-wide from Layout.astro. It should POST to /api/concierge and thread the conversation using the returned opaque conversation handle, follow the dark theme in style.instructions.md, support Escape to close, and include data-testid attributes.
    ```

2. Lass die lokale Function weiterlaufen und starte die Astro-Website in einem weiteren Terminal mit dem von Copilot genannten Befehl.
3. Kehre zu Copilot CLI zurück. Der Playwright-MCP-Server, den du in [Lektion 6][playwright-lesson] untersucht oder hinzugefügt hast, steht bereits zur Verfügung. Bitte Copilot, das Widget zu testen:

    ```text
    Use the Playwright MCP server to test the Backer Concierge widget end to end in the running Tailspin Toys site. Verify its core chat flow, conversation continuity, accessibility, error handling, grounding boundaries, and secure use of the local proxy. Report the results and include evidence for any failures.
    ```

    ![Screenshot des Backer-Concierge-Widgets auf der Tailspin-Toys-Website](../../../../_images/cli-8-backer-concierge-widget.png)

4. Prüfe die Ergebnisse anhand der gemeldeten Belege. Wenn Prüfungen fehlschlagen, bitte Copilot, das betroffene Verhalten von Proxy oder Widget zu korrigieren, und wiederhole die fehlgeschlagenen Prüfungen, bevor du abschließt.

## Ressourcen bereinigen

Du hast den letzten Zwischenstand erreicht: einen funktionierenden Concierge auf deiner lokalen Website. Die gemeinsamen Anweisungen zum Aufräumen decken sowohl die lokalen Dienste als auch die Azure-Ressourcen ab, die du in der gesamten Reihe erstellt hast.

1. Führe [Ressourcen bereinigen][cleanup] vollständig durch, einschließlich des Beendens der lokalen Dienste und der Prüfung, dass das Löschen der Azure-Ressourcen abgeschlossen ist.

## Zusammenfassung und nächste Schritte

Du hast den gehosteten Backer Concierge über einen lokalen serverseitigen Proxy und ein barrierefreies Chat-Widget mit Tailspin Toys verbunden. In der gesamten Reihe hast du GitHub Copilot CLI und Foundry genutzt, um ein Modell vorzubereiten, einen Agenten zu bauen und bereitzustellen und eine vollständige Website-Integration zu verifizieren.

Mache mit [Abschluss und nächste Schritte][review] weiter, um den CLI-Workshop abzuschließen.

[overview]: ../
[previous-lesson]: ../2-build-and-deploy/
[review]: ../../10-review/
[playwright-lesson]: ../../6-mcp-playwright/
[cleanup]: ../#ressourcen-bereinigen
