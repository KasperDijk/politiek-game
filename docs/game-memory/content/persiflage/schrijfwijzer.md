# Schrijfwijzer voor humor en dialoog

**Status:** Voorgesteld  
**Doel:** korte, gevarieerde politieke humor schrijven die helder blijft als game-UI.

## Kernregel

Een grap moet op zichzelf werken, precies op de plek waar de speler hem leest. De speler hoeft geen vorige popup, partijlore, voetnoot of toelichting te kennen. Als de tekst na het lezen nog uitgelegd moet worden, herschrijf of schrap hem. Leg grappen nooit uit in de game.

De mechaniek blijft altijd duidelijk zonder de grap. Toon keuze, kosten, direct effect en eventuele vertraging letterlijk. Humor is de extra laag, niet de gebruiksaanwijzing.

## Specifieke humorreferenties

### Democracy 4

- Gebruik een concreet herkenbaar politiek-of-mediadetail als komische kern.
- Houd beleidsuitleg en comedy gescheiden: eerst wat er gebeurt, daarna één korte satirische draai.
- Draag een grap niet met een lang onderdeelnaam of onbekend acroniem.

### Tropico 6

- Laat satire voortkomen uit een bestaand, duidelijk karakterperspectief of bestuurspersoon.
- Gebruik niet in iedere melding dezelfde dictatuur-, beloften- of wereldleiderstem.
- Gebruik geen echte persoon, partij of gebeurtenis als de enige reden waarom een tekst grappig is.

## Komische gereedschappen

Dit zijn beproefde schrijftechnieken, geen formule die elke tekst grappig maakt. De theorie van incongruentie beschrijft hoe een verwachting kan omslaan; stand-uphandboeken als John Vorhaus' *The Comic Toolbox* en Greg Dean's *Step by Step to Stand-Up Comedy* behandelen onder meer premisse, setup en punch. Gebruik ze als schrijfambacht, niet als garantie of wet.

- **Komische premisse:** formuleer eerst de herkenbare politieke tegenstrijdigheid in één zin. Bijvoorbeeld: "De overheid belooft minder formulieren en lanceert een formulier om dat te meten." Als de premisse geen helder onderwerp heeft, is de grap waarschijnlijk alleen willekeur.
- **Setup en punch:** zet één verwachting neer en draai die op het laatste betekenisvolle woord of zinsdeel om. Stop zodra de draai duidelijk is.
- **Misdirection:** stuur kort naar een aannemelijke lezing en geef dan een andere, nog steeds logische lezing. Verstop geen noodzakelijke spelinformatie in de misleiding.
- **Compressie en economie:** verwijder aanloop, herhaling en uitleg. Lees hardop; schrap alles wat de punch niet scherper maakt.
- **Specificiteit:** vervang "de politiek doet iets raars" door één concreet loket, formulier, belofte, memo, overleg of zichtbaar detail.
- **Variatie:** wissel understatement, precieze observatie, bureaucratische formulering, omkering, statusgedrag en absurditeit af. Gebruik niet telkens dezelfde grapstructuur.
- **Volwassen toon:** kies droge precisie boven flauwe rijm, geforceerde woordgrappen, grove grappen of slapstick; absurditeit werkt alleen als een politieke premisse haar draagt.
- **Stem:** laat een instelling, partij of spreker spreken vanuit een herkenbaar belang. Geen personage hoeft de grap achteraf aan de speler te duiden.

### Nederlands en Engels

Schrijf eerst idiomatisch in de taal van de game; vertaal geen woordgrap letterlijk. Bewaar de functie en maak een nieuwe formulering die in de doeltaal zelfstandig werkt.

| Nederlands | Engels |
|---|---|
| Kies concrete werkwoorden en gewone Nederlandse zinsbouw. Vermijd ambtelijke zelfstandige naamwoorden, stapels samenstellingen en Engels klinkende woordgrappen als een eenvoudig Nederlands detail sterker is. | Lees hardop op natuurlijk ritme. Gebruik korte woorden en actieve formuleringen; contractions passen alleen als ze bij de spreker en interface-stem passen. |
| Gebruik jargon alleen wanneer het de politieke inzet verduidelijkt. Laat een onbekend acroniem nooit de punch dragen. | Gebruik idiomatische formuleringen in plaats van letterlijke vertalingen; laat jargon nooit de enige route naar de grap zijn. |

De Nederlandse keuze voor begrijpelijke overheidstaal sluit aan bij de aanpak van **Direct Duidelijk**; de Engelstalige redactieprincipes sluiten aan bij Microsoft's Style Guide: "bigger ideas, fewer words", "get to the point fast" en overtollige woorden schrappen. Dit zijn taal- en redactierichtlijnen, geen humoronderzoek.

## Teksthiërarchie

1. **Feit:** wat is er gebeurd of wat staat er op het spel?
2. **Keuze:** wat kan de speler doen?
3. **Gevolg:** wat verandert direct, wat later, en wat kost het?
4. **Humor:** één optionele, zelfstandige draai.

Als ruimte krap is, schrap humor vóór je een feit, risico of effect schrapt. Tooltips, numerieke modifiers, waarschuwingen en bevestigingen blijven functioneel en letterlijk.

## Formaten en huislimieten

Dit zijn redactionele startlimieten, geen onderzoeksnormen. Tel variabele waarden als één woord; pas aan na leesbaarheidstests.

| Teksttype | Formaat | Richtlimiet |
|---|---|---:|
| Alert | Gebeurtenis of actie eerst; eventueel één droge bijzin. | 3-7 woorden |
| Crisistitel | Concreet onderwerp; geen inside joke nodig. | 2-6 woorden |
| Crisisbericht | Eén zin met situatie en inzet; geen tweede zin die de grap uitlegt. | 12-24 woorden |
| Keuzeknop | Werkwoord + concrete actie. | 2-6 woorden |
| Keuzeomschrijving | Wat wordt gedaan en voor wie/waarom. | 6-14 woorden |
| Gevolg | Mechanisch effect eerst; vertraging of onzekerheid letterlijk benoemen. | 4-10 woorden |
| Coalitiebericht | Spreker/partij + standpunt of voorwaarde. | 8-16 woorden |
| Tooltip/modifier | Feit, waarde, duur of voorwaarde. Geen grap. | 8-20 woorden |
| Nieuwsheadline | Eén gebeurtenis, één concreet beeld. | 4-9 woorden |

### Bouwstenen

- **Alert:** `[wat veranderde] -> [wat vraagt aandacht]`.
- **Crisis:** `titel` + `situatie en inzet` + keuzes met afzonderlijke, letterlijke gevolgen.
- **Keuze:** `werkwoord + actie`; vermeld kosten en begunstigde in omschrijving of direct ernaast.
- **Gevolg:** `[effect] [nu/na N maanden]`; toon onzekerheid als onzekerheid, niet als punchline.
- **Coalitiebericht:** `[spreker]: [concrete voorwaarde of eis]`.
- **Tooltip:** `[waarde/effect] + [oorzaak of voorwaarde] + [duur]`.

## Toon en escalatie

| Niveau | Gebruik | Richting |
|---|---|---|
| 0 - Neutraal | Cijfers, spelregels, risico's, verlies, urgente waarschuwingen. | Letterlijk, zonder punchline. |
| 1 - Droog | Routine-update of lichte politieke frictie. | Korte observatie, spaarzaam. |
| 2 - Satirisch | Belofte, communicatie, ceremonie, partij- of bestuursgedrag. | Duidelijke premisse en één draai. |
| 3 - Absurd | Zeldzame, lage-inzet-persiflage. | Eén onverwacht maar begrijpelijk detail. |

Laat escalatie niet automatisch de ernst van de crisis volgen: hoe groter de mogelijke schade voor burgers, hoe neutraler en duidelijker de informatie. Richt satire op instituties, prikkels, procedures, macht en publieke presentatie; maak kwetsbare groepen niet zelf de grap.

## Zelfstandige-punch-test

Lees alleen de regel, zonder titel, vorige popup, partijprofiel of uitleg. De tekst slaagt als:

- de situatie en de bedoeling onmiddellijk herkenbaar zijn;
- de punch zonder voorkennis of tweede zin te begrijpen is;
- één regel één hoofdgrap bevat;
- de speler de mechaniek en consequentie ook zonder grap helder heeft;
- de formulering hardop natuurlijk klinkt in het Nederlands of Engels waarin hij staat.

Bij twijfel: haal contextafhankelijke verwijzingen weg, maak het detail concreter, verkort de setup of schrap de grap. Voeg geen uitleg toe om de grap te redden.

## Afkeurchecklist

Schrap of herschrijf als de tekst:

- een voetnoot, lore, voorgeschiedenis of uitleg nodig heeft;
- alleen grappig is omdat de speler een echte persoon, partij of nieuwsfeit herkent;
- een woordspeling letterlijk uit een andere taal is vertaald;
- meerdere grappen in één korte UI-regel stapelt;
- kosten, waarschuwing, keuze of numeriek effect verhult;
- willekeurige absurditeit gebruikt zonder relatie met de politieke situatie;
- dezelfde doelwit- en punchstructuur herhaalt die net al gebruikt is;
- burgers die schade ondervinden belachelijk maakt in plaats van beleid of bestuur;
- eindigt met een zin die vertelt hoe de speler de grap moet begrijpen.

## Voorbeelden

**Fictief, niet-canoniek.** Illustratieve tekst en effecten; geen bestaande gamecontent of vastgestelde balanswaarden.

| UI-plek | Voorbeeld |
|---|---|
| Alert | **Werkgroep zoekt voorzitter** |
| Crisistitel | **Een vergunning voor de brug** |
| Crisisbericht | De brug is af, maar mag pas open zodra de vergunning voor de brug zelf is goedgekeurd. |
| Keuzeknop | **Open de brug** |
| Keuzeomschrijving | Laat verkeer door voordat de volgende spits begint. |
| Gevolg | **Mobiliteit +1; juridisch risico stijgt.** |
| Keuzeknop | **Wacht op toestemming** |
| Gevolg | **Geen juridisch risico; mobiliteit daalt deze maand.** |
| Coalitiebericht | **Groene Alliantie:** "We steunen de begroting zodra de windmolens officieel cultureel erfgoed zijn." |
| Tooltip | **Uitvoeringskracht -1.** Het ministerie heeft één team beschikbaar voor nieuwe projecten. |

## Bronnen

### Humor en schrijven

- Stanford Encyclopedia of Philosophy, ["Humor"](https://plato.stanford.edu/entries/humor/), met name §4, "The Incongruity Theory". Conceptueel overzicht; geen handleiding voor gegarandeerde grappen.
- John Vorhaus, *The Comic Toolbox: How to Be Funny Even If You're Not*, Silman-James Press, 1994. Praktijkboek over onder meer komische premisse en constructie.
- Greg Dean, *Step by Step to Stand-Up Comedy*, 2e editie, Heinemann, 2000. Praktijkboek over stand-upgrapstructuur en ontwikkeling.
- Gebruiker Centraal, [Direct Duidelijk](https://www.gebruikercentraal.nl/themas/direct-duidelijk/). landelijke beweging voor begrijpelijke overheidscommunicatie.
- Microsoft, [Top 10 tips for Microsoft style and voice](https://learn.microsoft.com/en-us/style-guide/top-10-tips-style-voice). Engelse stijlgids over beknoptheid, snel tot de kern komen en revisie.

### Games en recensies

- Positech Games, [*Democracy 4*](https://www.positech.co.uk/democracy4/), officiële productbeschrijving.
- Steam, [*Democracy 4*](https://store.steampowered.com/app/1410710/Democracy_4/), officiële winkelpagina en screenshots: [Corporation Tax](https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1410710/ss_af543b338f85e863b23a2f2b6e6687edf21e0c4c.600x338.jpg) en [Potential Media Stunts](https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1410710/ss_b78a26fad507bc2a538b4b2084d76db7747cbe16.600x338.jpg).
- Steam, [*Tropico 6*](https://store.steampowered.com/app/492720/Tropico_6/), officiële winkelpagina en [screenshot](https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/492720/ss_c16410e4fd74ef21eeb2b689240d0ab879b9144a.600x338.jpg).
- Alec Meer, [*Tropico 6 review*](https://www.rockpapershotgun.com/tropico-6-review), *Rock Paper Shotgun*, maart 2019. Reviewoordeel, geen representatieve meting.

**Geraadpleegd 27 december 2026.** De analyse gebruikt publiek zichtbare winkelpagina's, screenshots, recensies en schrijfbronnen; conclusies over dit project zijn ontwerpaanbevelingen, geen claims over interne gamecode.
