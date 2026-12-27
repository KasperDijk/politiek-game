# Vergelijkbare games en mechanische referenties

**Status:** Onderzoeksdocument; geen interne balansdata van externe ontwikkelaars gekopieerd.

## Kernreferenties

| Game | Sterke mechaniek | Les voor dit project | Let op |
|---|---|---|---|
| Democracy 3/4 | Beleidsrelaties, kiezersgroepen, verkiezingen, ministers, crises, dilemma's en vertraagde effectwerking. | Maak causale relaties inspecteerbaar en geef beleid zowel electorale als maatschappelijke gevolgen. | Te veel indicatoren kunnen onbegrijpelijk worden. |
| Suzerain | Besluiten keren terug via kabinet, partij, personages en geopolitieke relaties. | Gebruik een beperkt aantal terugkerende actoren en gebeurtenissen; laat eerdere keuzes betekenis krijgen. | Veel vertakkingen vereisen veel tekst, QA en balanswerk. |
| The Political Process | Simuleert ketens van beleid naar maatschappelijke, electorale en financiële gevolgen. | Presenteer belangrijke oorzaak-gevolgketens als korte, navigeerbare ketens. | Niet elke keten is noodzakelijk voor de kernlus. |
| Tropico 6 | Bestuur op een kaart, verkiezingen, beloften, facties en satirische presentatie. | Maak politiek zichtbaar in wereld, regio en prestatie van de overheid. | Geografie en bouw kunnen de centrale politieke afruil overschaduwen. |
| Frostpunk 2 | Facties, wetten, ideologieën en onderhandeling rond bestaande behoeften. | Facties kunnen ideologie, geluid en machtsvorming samenbrengen. | Teveel facties kunnen cognitieve belasting domineren. |
| Reigns | Compacte twee-kiezedilemma”s met vier maatschappelijke machtsmeters en terugkerende gevolgen. | Gebruik korte dilemma's, directe feedback en eventterugkeer. | Willekeurige gevolgen voelen snel als roulette. |
| Papers, Please | Veranderende regels, deadlines en persoonlijke gevolgen. | Laat druk ontstaan uit beperkte tijd, tegenstrijdige regels en uitvoering. | Het uitvoerende ambtenaarperspectief is niet hetzelfde als regeringsmacht. |
| Frostpunk | Wetten, hoop, onvrede en onomkeerbare maatschappelijke kantelpunten. | Crisiskeuzes kunnen blijvende politieke sporen nalaten. | Continue noodsituatie kan langetermijnbeleid overschaduwen. |
| Crusader Kings III | Karakterrelaties, facties, loyaliteit en machtsverhouding. | Gebruik actoren met belangen en geheugen; maak partners niet alleen meetbare scores. | Middeleeuwse machtsstructuren hoeven niet direct te worden vertaald naar moderne partijen. |
| Orwell | Informatie, interpretatie, selectie en publieke veiligheid. | Maak informatie-asymmetrie en framing zichtbaar. | Media/macht kan een aparte zware mechaniek worden. |

## Bronnen

- Democracy 4: https://www.positech.co.uk/democracy4/
- Democracy 4 modding/documentatie: https://www.positech.co.uk/democracy4/modding.html
- Steam Democracy 3/4: https://store.steampowered.com/app/245470/Democracy_3/, https://store.steampowered.com/app/1410710/Democracy_4/
- Suzerain: https://www.suzeraingame.com/ ; https://store.steampowered.com/app/1207650/Suzerain/
- The Political Process: https://store.steampowered.com/app/1184770/The_Political_Process/
- Tropico 6: https://store.steampowered.com/app/492720/Tropico_6/
- Frostpunk: https://store.steampowered.com/app/323190/Frostpunk/
- Frostpunk 2: https://store.steampowered.com/app/1601580/Frostpunk_2/
- Reigns: https://store.steampowered.com/app/474750/Reigns/
- Papers, Please: https://store.steampowered.com/app/239030/Papers_Please/
- Orwell: https://store.steampowered.com/app/491950/Orwell_Keeping_an_Eye_On_You/
- Crusader Kings III: https://store.steampowered.com/app/1158310/Crusader_Kings_III/

Geraadpleegd op 27 december 2026. Externe bronnen bewijzen featurebestaan, niet interne balanskwaliteit of numerieke optimalisatie.

## Mechanische synthese

### Sterkste richting voor V1

Combineer:

1. zichtbaar beleid en kiezersgroepen uit *Democracy*;
2. terugkerende belangen en politieke actoren uit *Suzerain*;
3. compacte, snelle dilemma-uitwerking uit *Reigns*;
4. satirische performance en zichtbare wereldreactie uit *Tropico*.

Niet overnemen:

- grote onbevattende indicatorgraaf;
- honderden menus zonder zichtbare prioriteit;
- een â€œgotchaâ€ waarbij de speler de echte regel niet kon kennen;
- geografische bouw of militair management als hoofdspel;
- willekeurige meters die een keuze alleen via een verborgen straf laten verdwijnen.

## Balansprincipes voor de kernsimulatie

### Voorkeur voor begrijpelijke trade-offs

Elke hoofdkeuze heeft ten minste:

- één begunstigde groep;
- één getroffen of beperkende groep;
- één budget-, geloofwaardigheid-, partijidentiteits- of coalitiekost;
- een direct effect;
- een vertraagd effect;
- een zichtbare reden waarom het effect volgt.

Geen optie mag op alle dimensies dominant zijn binnen een normaal scenario.

### Kosten- en effectcurves

- Gebruik vaste, kleine vertragingen in V1: direct, 1 maand, 2 maanden of 4 maanden.
- Laat stijgende beleidsinzet afnemende rendementen hebben.
- Toon het marginale effect bij een wijziging, niet alleen de eindwaarde.
- Houd een eerste stap meestal goedkoop en voorzichtig; extreem beleid duurder en politiek onstabieler.
- Gebruik uitbraken en uitzonderingen zelden en alleen na duidelijke waarschuwing.

### Onzekerheid

- Gebruik onzekerheid voor externe crisisinformatie of onvolledige voorspellingen.
- Gebruik geen willekeur bij iedere beleidswijziging.
- Toon onzekerheid als bandbreedte, waarschijnlijkheid, waarschuwing of gebrek aan informatie.
- Vaste seeds en reproduceerbare scenario's zijn nodig voor balansonderzoek.

### Crisisdruk

- Eén centrale crisis heeft een duidelijke deadline of escalatiefase.
- Gewoon beleid blijft planbaar; alleen urgente keuzes krijgen echte tijdelijke druk.
- Crisisherstel moet mogelijk zijn; een fout veroorzaakt niet automatisch een onomkeerbare eindloop.
- Geparkeerde dilemma's kunnen terugkomen, maar moeten herkenbaar blijven.

### Coalities en partijgewicht

- Een concessie levert concrete partij-/coalitiesteun op.
- De concessie kost partijidentiteit, geloofwaardigheid, geld of steun bij een andere partner.
- Partijidentiteit geeft voordelen bij trouw aan standpunten, maar kan ook beleidsvrijheid beperken.
- Een coalitiepartner heeft een concreet herkenbaar belang, niet alleen een willekeurige drempelwaarde.

### Moeilijkheid

- V1 heeft een stabiele Normal Mode.
- Hogere moeilijkheid past eerst externe druk, begrotingsruimte, partnertegenstand en informatiekwaliteit aan.
- Basiseffecten van beleid veranderen niet stil van betekenis tussen moeilijkheidsgraden.
- Toegankelijkheid wordt apart geregeld: pauzeerbaarheid, tekstgrootte, toetsenbord, kleurvrije status en geen verplichte timers.

## Balansmeetplan

Meet voor geautomatiseerde en menselijke tests:

- keuzediversiteit per situatie;
- percentage dominante strategieën;
- eindbegroting;
- steun per maatschappelijke groep;
- partijgewicht en geloofwaardigheid;
- doorstaan van crises;
- tijd tot herstel;
- aantal geparkeerde dilemma's;
- gewenste versus ongewenste onomkeerbare gevolgen;
- percentage spelers dat de oorzaak voor een gevolg kan uitleggen;
- percentage spelers dat na één maand dezelfde lus wil voortzetten.

Laat verschillende spelstrategieën tegen elkaar rijden:

- begrotingsdiscipline;
- electorale populariteit;
- ideologische zuiverheid;
- coalitiecompromis;
- crisisprioritering;
- langetermijn investeringsstrategie.

## V1-hypothese

Eerst wordt een eenvoudige papieren politieke cyclus gespeeld: standpunten, verkiezing, zetels, coalitie, regeerakkoord en beleidsdilemma. Alleen na positieve begrip- en voortspelsignalen wordt een korte, herhaalbare run van twaalf maanden ontworpen met een verkiezing aan het einde.

V1 bevat:

- één centrale crisis per maand;
- maximaal één of twee geparkeerde dilemma's;
- enkele beleidsinstrumenten;
- enkele maatschappelijke groepen;
- meerdere fictieve partijen, met ten minste drie relevante coalitieopties of partnerprofielen;
- eenvoudige politieke indicatoren;
- vaste vertragingen;
- één coalitieconcessiemechaniek;
- verkiezingseindpunt;
- korte, uitlegbare feedback.

V1 dient geen totale maatschappelijke of economische realiteit te modelleren. Het doel is een reproduceerbare, satirische afruil waar de speler oorzaak en gevolg begrijpt.


