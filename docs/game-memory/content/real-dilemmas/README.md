# Echte politieke en geopolitieke dilemma's

**Status:** Inhoudsrepertoire; nog geen spelcontent.

Deze map bevat geen persiflage of directe gamecopy; hier worden alleen echte politieke, maatschappelijke of geopolitieke spanningen vastgelegd die later als bron voor een spelkeuze kunnen dienen.

## Gebruik

Ieder dilemma heeft een `used`-waarde:

- `0` = nog niet gebruikt als bron voor een gekoppeld fictief dilemma;
- `1` = uit dit onderwerp is ten minste één geloofwaardig fictief persiflage-dilemma geschreven.

Een bestaande casus mag alleen worden gemarkeerd op `1` als er een geloofwaardig fictief persiflage-dilemma uit is geschreven en gekoppeld. De echte casus wordt zelf nooit als spelcontent getoond; `used` betekent dus niet dat de casus letterlijk in het spel wordt gebruikt.

## Velden

Gebruik `dilemmas.csv`:

- `id`  -  stabiele unieke naam;
- `period`  -  historische periode, huidig onderwerp of algemene situatie;
- `domain`  -  binnenlands, buitenland, economie, etc.;
- `title`  -  neutrale titel;
- `dilemma`  -  tegenstrijdigheid in neutrale bewoording;
- `stakeholders`  -  betrokken groepen;
- `available_sources`  -  betrouwbare bronnen;
- `game_potential`  -  hoe een spelkeuze eruit zou kunnen ontstaan;
- `used`  -  `0` of `1`;
- `persiflage_ids`  -  gerelateerde parodiebestanden.

## Redactionele regels

- Geen feitelijke beschuldigingen als satire.
- Scheid neutrale bronfeiten van spelinterpretatie.
- Geen partijstandpunten als absolute waarheid voorstellen.
- Voeg bronnen toe aan iedere historische of actuele aanspraak.
- Een record bevat geen definitieve satirische tekst; dat komt in `../persiflage/`.

