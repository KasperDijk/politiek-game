# Ontwikkeling, toegankelijkheid en roadmap

**Status:** Voorgesteld.

## Productrichting

- platform: webbrowser;
- inspiraties: Hearts of Iron en Cards Against Humanity;
- eerste stable target: één Normal Mode;
- onderliggende simulatielogica mag complex zijn;
- zichtbare interface moet geleidelijk leren.

## Ontwikkelprincipes

- scheid werelddata, simulatieregels, UI en tekstinhoud;
- maak pure berekeningen testbaar wanneer mogelijk;
- modelleer tijd en causaliteit expliciet;
- gebruik configuratie voor balanswaarden;
- geef elke indicator of actie een uitlegbaar bron-of-effectmodel;
- voorkom grote engine-refactors voordat het kernspel loopbaar is.

## Normal Mode

Normal Mode moet:

- snel spelbare acties bieden;
- nieuwe mechanismen geleidelijk introduceren;
- met weinig voorkennis begrijpelijke visuele feedback geven;
- geen lange verplichte tutorial gebruiken;
- de speler laten leren door directe consequenties.

## Progressieve onthulling

Moeten tot later worden onthuld:

- geavanceerde formule- of trenddetails;
- internationale subtiele relaties;
- coalitiesimulatie;
- lange-termijn kettingeffecten;
- extra moeilijkheidsmodifiers.

## Moeilijkheidsgraden

Open voorstel: technische en inhoudelijke moeilijkheid kunnen apart worden ingesteld:

- Easy  -  minder complexe mechanismen, eenvoudige dilemma's;
- Normal  -  gebalanceerd, begrijpelijke politieke diepgang;
- Hard  -  meer afhankelijkheden en complexere dossiers.

## Validatie

Voor gameplayfeatures zijn minimaal relevant:

- unit-tests voor berekeningen en beperkingen;
- simulatie-scenarios voor bekende kettingeffecten;
- UI-tests voor belangrijke actiefeedback;
- balansrapporten voor indicatortrends;
- deterministische of opgeslagen seed-tests voor reproduceerbaarheid.

## Roadmaprichting

1. **Verticale slice**  -  maandronde, centrale crisis, geparkeerde dilemma's, enkele beleidsinstrumenten met directe en vertraagde gevolgen en een open visuele representatie, partijidentiteitsfeedback en één coalitieconcessie.
2. **Beleidsensimulatie**  -  indicatoren, vertragingen, kettingeffecten en feedback.
3. **Politiek systeem**  -  partijen, stemmen, geloofwaardigheid en coalities.
4. **Verhaal en satire**  -  dilemma's, schandalen, beloftes en groepreacties.
5. **Geopolitiek**  -  geloof, handel, vriendschap en kettingreacties.
6. **Campagnekaartspel**  -  alleen na stabiele basis.
7. **Contentuitbreiding**  -  meer gebieden, groepen, partijen en gebeurtenissen.

## Open technische keuzes

- framework en taal;
- state-architectuur;
- persistente opslag;
- kaarttechnologie;
- teststack;
- dataopslag voor wereld- en inhoudconfiguratie;
- locale/tekststructuur.


