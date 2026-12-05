# De LearnHarness-app gebruiken

## Eerste les

1. Installeer [LearnHarness](https://learnharness.ai/download/) op je Mac of, als je werkgever het toestaat, op je werk-pc. Meld je aan bij je AI-aanbieder via **Settings → Providers**. Kies in de modelinstellingen **Strong**, **Cheap** en **Vision**. LearnHarness gebruikt het Vision-model voor de pdf-lezer, ook bij pdf’s met selecteerbare tekst. [Officiële starthulp](https://github.com/amosblomqvist/learnharness/blob/main/docs/getting-started.md)
2. Kies **Teach** en voeg je pdf toe via **paperclip → Files**. Plak de tekst uit [Leercoach.txt](Leercoach.txt) erbij en typ **Ik wil deze pdf stap voor stap leren. Help me starten.** Voor een andere les kun je je vraag typen, tekst plakken of een bron toevoegen. Open dezelfde sessie als je verdergaat met hetzelfde onderwerp. Gebruik bij een onleesbare scan een doorzoekbare kopie of voeg de relevante bladzijde als PNG-bestand toe. [LearnHarness-releases](https://github.com/amosblomqvist/learnharness/releases)
3. Via **Settings → Core plugins → Flashcards** kun je de ingebouwde kaartjes inschakelen. Maak ze handmatig of kies **Generate from file** voor lesmateriaal met selecteerbare tekst. Teach maakt zelf geen kaartjes aan. [Uitleg over Flashcards](https://github.com/amosblomqvist/learnharness/blob/v0.7.0/core-plugins/flashcards/README.md)

## Beide computers gebruiken

Gebruik op beide toestellen LearnHarness 0.7.0 of nieuwer met **GitHub Sync 0.1.2** uit deze studierepo. De plug-in bewaart studiepunten op je toestel en synchroniseert ze samen met sessies, kennisgrafiek en kaartjes via je eigen versleutelde privérepository. Je bewaart de pdf apart. [Download de plug-in voor Mac en Windows](https://github.com/HenryBuyssieBE/learnharness-pdf-study/releases/tag/sync-0.1.2-1)

### Eenmalige installatie

1. Download `learnharness-github-sync.zip` en pak hem uit. Open in LearnHarness **Settings → Community plugins** en open de map die daar staat. Plaats de uitgepakte map `github-sync` daarin, zodat `github-sync/dist/manifest.json` bestaat. Heb je al een versie geïnstalleerd? Sluit LearnHarness volledig af en vervang alleen de map `github-sync/dist`. Zo blijft je gekoppelde repo behouden. Open LearnHarness opnieuw, klik op **Refresh** en schakel **GitHub Sync** in. Controleer of versie **0.1.2** wordt getoond. [Download](https://github.com/HenryBuyssieBE/learnharness-pdf-study/releases/download/sync-0.1.2-1/learnharness-github-sync.zip)
2. Maak op je eigen GitHub-account een lege **privé**repository, bijvoorbeeld `learnharness-study-sync`. Laat GitHub beginnen met een lege repo zonder README, licentie of gitignore. Als je de oude plug-in al aan een onversleutelde repo had gekoppeld, verbreek die koppeling in de instellingen en gebruik deze nieuwe lege repo. [Nieuwe privérepository](https://github.com/new)
3. Maak een **fine-grained personal access token** voor alleen die repo. Kies bij **Repository permissions → Contents** voor **Read and write**. Bewaar het token in je wachtwoordmanager. [GitHub-token aanmaken](https://github.com/settings/personal-access-tokens/new)
4. Open op je eerste toestel **Settings → GitHub Sync → Connect with token**. Vul `jouwnaam/learnharness-study-sync` in. Vul een wachtwoord tweemaal in onder **Encrypt before first upload**. Klik op **Link & sync**. Bewaar het wachtwoord in je wachtwoordmanager.
5. Installeer dezelfde plug-in op het tweede toestel. Meld je met het token aan en koppel dezelfde repo. Laat de velden voor nieuwe versleuteling leeg. Klik op **Link & sync**, voer hetzelfde wachtwoord in en kies **Unlock & sync**.

### Verder studeren op een ander toestel

Zeg **Ik stop voor vandaag** en wacht op de bevestiging dat je studiepunt bewaard is. Klik op **Sync now**. Open LearnHarness op het andere toestel, klik opnieuw op **Sync now** en daarna op **Reload window** als dat verschijnt. Open een bestaande of nieuwe Teach-sessie en zeg **Ik wil verder studeren**. Controleer bij de eerste wissel of de coach vanaf je laatste studiepunt verdergaat.

Studeerde je al met versie 0.1.1? Open na de upgrade de oude sessie en typ **Bewaar waar ik in deze les gebleven ben**. De coach gebruikt de bevestigde voortgang uit je gesprek. Daarna kun je in een nieuwe sessie verder.

Bewaar je pdf apart op beide computers, bijvoorbeeld via toegestane opslag zoals OneDrive. Download het bestand lokaal als het alleen online staat. Voeg het op je tweede toestel opnieuw toe via **paperclip → Files** in het bericht waarmee je verdergaat. Zo heeft LearnHarness het juiste lokale bestandspad. [Hoe LearnHarness pdf’s opent](https://github.com/amosblomqvist/learnharness/blob/main/docs/getting-started.md#use-local-files-in-a-session)
