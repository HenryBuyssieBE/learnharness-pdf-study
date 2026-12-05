# De LearnHarness-app gebruiken

## Eerste les

1. Installeer [LearnHarness](https://learnharness.ai/download/) op je Mac en, als je werkgever het toestaat, op je werk-pc. Meld je op elk toestel aan bij je AI-aanbieder via **Settings → Providers**. [Officiële starthulp](https://github.com/amosblomqvist/learnharness/blob/main/docs/getting-started.md)
2. Kies **Teach** en sleep je pdf in je eerste bericht of gebruik de paperclip. Plak de tekst uit [Leercoach.txt](Leercoach.txt) erbij en typ **Ik wil deze pdf stap voor stap leren. Help me starten.** Gebruik dezelfde sessie als je verdergaat met dezelfde pdf. Via **Settings → Core plugins → Flashcards** kun je de ingebouwde kaartjes inschakelen als je versie die optie biedt. [LearnHarness-releases](https://github.com/amosblomqvist/learnharness/releases)

## Beide computers gebruiken

LearnHarness bewaart zijn sessies, kennisgrafiek en kaartjes lokaal. Automatische synchronisatie zit nog niet in de officiële desktopapp. Het voorstel daarvoor staat nog open. Laat LearnHarness zijn eigen gegevensmap beheren. Gebruik geen gewone gesynchroniseerde map voor de actieve appgegevens, want de app schrijft tijdens het studeren en twee apparaten kunnen dan verschillende versies maken. [LearnHarness-documentatie over synchronisatie](https://github.com/amosblomqvist/learnharness/issues/108)

### Eenmalig instellen met hulp

De externe GitHub Sync-plug-in kan volgens de maker sessies, kennisgrafiek en kaartjes meenemen. Installeer op beide computers dezelfde versie van LearnHarness, minimaal versie 0.7.0. De stappen hieronder zijn voor wie de installatie doet.

1. Maak op je eigen GitHub-account een aparte privérepository `learnharness-data`. Kies **Private** en voeg een README toe om de standaardbranch aan te maken. [Nieuwe privérepository](https://github.com/new)
2. Maak op datzelfde account een **fine-grained personal access token** met toegang tot alleen `learnharness-data`. Kies bij **Repository permissions → Contents** voor **Read and write**. Bewaar het token in je wachtwoordmanager. [GitHub-token aanmaken](https://github.com/settings/personal-access-tokens/new)
3. Download op beide toestellen `learnharness-github-sync-v0.1.0.zip` onder **Assets**. Open **Settings → Community plugins**. Pak het ZIP-bestand uit in de getoonde map, zodat `github-sync/dist/manifest.json` rechtstreeks onder de plug-inmap te vinden is. Klik op **Refresh** en zet **GitHub Sync** aan. [Plug-in downloaden](https://github.com/SmitMachhi/learnharness-github-sync/releases/tag/v0.1.0)
4. Open **Settings → GitHub Sync** op het eerste toestel. Meld je aan met het token en selecteer `learnharness-data`. Kies **Encrypt before first upload** voordat je studiemateriaal synchroniseert. Bewaar het gekozen wachtwoord in je wachtwoordmanager. Meld je op het tweede toestel aan bij dezelfde repo en gebruik hetzelfde wachtwoord om de gegevens te openen. [Instellingen van de plug-in](https://github.com/SmitMachhi/learnharness-github-sync#first-time-setup-2-min)
5. Test met een korte pdf met selecteerbare tekst. Rond een deel af en laat de coach je plek bewaren. Wacht tot de app klaar is met antwoorden en klik op **Sync now**. Klik op het andere toestel op **Sync now** en daarna op **Reload window** als dat verschijnt. Herstart LearnHarness als bijgewerkte kaartjes pas daarna verschijnen. Controleer de sessie en herhaal de test in de omgekeerde richting.

### Tijdens het studeren

Klik bij het wisselen van toestel op **Sync now** na het studeren en vóór je op het andere toestel verdergaat. Er is geen terminal of zelfgeschreven script nodig. Bewaar de pdf zelf op beide computers, bijvoorbeeld via OneDrive als dat op de werk-pc is toegestaan. LearnHarness bewaart het lokale bestandspad in de sessie. Voeg de pdf op het tweede toestel opnieuw toe als de coach hem daar niet kan openen. De coach kan dan verdergaan vanaf de bladzijde in het gesynchroniseerde gesprek. [Hoe LearnHarness pdf’s opent](https://github.com/amosblomqvist/learnharness/blob/main/docs/getting-started.md#use-local-files-in-a-session)
