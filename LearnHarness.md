# De LearnHarness-app gebruiken

## Eerste les

1. Installeer [LearnHarness](https://learnharness.ai/download/) op je Mac of, als je werkgever het toestaat, op je werk-pc. Meld je aan bij je AI-aanbieder via **Settings → Providers**. Kies in de modelinstellingen **Strong**, **Cheap** en **Vision**. LearnHarness gebruikt het Vision-model voor de pdf-lezer, ook bij pdf’s met selecteerbare tekst. [Officiële starthulp](https://github.com/amosblomqvist/learnharness/blob/main/docs/getting-started.md)
2. Kies **Teach** en voeg je pdf toe via **paperclip → Files**. Plak de tekst uit [Leercoach.txt](Leercoach.txt) erbij en typ **Ik wil deze pdf stap voor stap leren. Help me starten.** Voor een andere les kun je je vraag typen, tekst plakken of een bron toevoegen. Open dezelfde sessie als je verdergaat met hetzelfde onderwerp. Gebruik bij een onleesbare scan een doorzoekbare kopie of voeg de relevante bladzijde als PNG-bestand toe. [LearnHarness-releases](https://github.com/amosblomqvist/learnharness/releases)
3. Via **Settings → Core plugins → Flashcards** kun je de ingebouwde kaartjes inschakelen. Maak ze handmatig of kies **Generate from file** voor lesmateriaal met selecteerbare tekst. Teach maakt zelf geen kaartjes aan. [Uitleg over Flashcards](https://github.com/amosblomqvist/learnharness/blob/v0.7.0/core-plugins/flashcards/README.md)

## Beide computers gebruiken

LearnHarness bewaart zijn sessies, kennisgrafiek en kaartjes lokaal. Automatische synchronisatie zit nog niet in de officiële desktopapp. Het voorstel daarvoor staat nog open. Laat LearnHarness zijn eigen gegevensmap beheren. Gebruik geen gewone gesynchroniseerde map voor de actieve appgegevens, want de app schrijft tijdens het studeren en twee apparaten kunnen dan verschillende versies maken. [LearnHarness-documentatie over synchronisatie](https://github.com/amosblomqvist/learnharness/issues/108)

### Status van de sync-plug-in

In v0.1.0 kan **Sync now** na een controle op de achtergrond ten onrechte **Up to date** tonen. Een herstart met hetzelfde profiel hielp in de test niet. De reparatie staat nog open. De ZIP van die release gebruikt ook Windows-paden, waardoor uitpakken op Mac platte bestandsnamen kan opleveren. Gebruik deze release alleen voor gecontroleerde tests. [Openstaande reparatie](https://github.com/SmitMachhi/learnharness-github-sync/pull/1)

### Versleutelde synchronisatie zodra de reparatie beschikbaar is

1. Maak op je eigen GitHub-account een lege **privé**repository met een eigen naam, bijvoorbeeld `learnharness-study-sync`. Laat GitHub beginnen met een lege repo zonder README, licentie of gitignore. De plug-in kan bij de standaardnaam `learnharness-data` automatisch verbinden en gegevens uploaden voordat je versleuteling kiest. [Nieuwe privérepository](https://github.com/new)
2. Maak een **fine-grained personal access token** voor alleen die repo. Kies bij **Repository permissions → Contents** voor **Read and write**. Bewaar het token in je wachtwoordmanager. [GitHub-token aanmaken](https://github.com/settings/personal-access-tokens/new)
3. Installeer een gerepareerde release van de GitHub Sync-plug-in op beide toestellen. Open **Settings → GitHub Sync → Connect with token**. Vul `jouwnaam/learnharness-study-sync` handmatig in. Vul eerst het wachtwoord tweemaal in onder **Encrypt before first upload**. Klik dan op **Link & sync**. Die klik start de synchronisatie. [Instellingen van de plug-in](https://github.com/SmitMachhi/learnharness-github-sync)
4. Koppel op het tweede toestel dezelfde repo. Laat de velden voor nieuwe versleuteling leeg. Klik op **Link & sync** en voer hetzelfde wachtwoord in via **Unlock & sync**. Controleer bij de eerste wissel of de laatste les en de opgeslagen bladzijde zichtbaar zijn. Klik op **Reload window** als dat verschijnt. Herstart LearnHarness als bijgewerkte kaartjes pas daarna verschijnen.

Bewaar je pdf apart op beide computers, bijvoorbeeld via toegestane opslag zoals OneDrive. Download het bestand lokaal als het alleen online staat. Voeg het op je tweede toestel opnieuw toe via **paperclip → Files** in het bericht waarmee je verdergaat. Zo heeft LearnHarness het juiste lokale bestandspad. [Hoe LearnHarness pdf’s opent](https://github.com/amosblomqvist/learnharness/blob/main/docs/getting-started.md#use-local-files-in-a-session)
