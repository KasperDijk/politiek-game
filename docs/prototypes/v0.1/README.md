# Koalysje prototype v0.1

**Status:** Experimentele demo-mockups, niet als finale game-UI beschouwen.

## Doel van het volledige spel

Het volledige spel laat de speler ervaren dat politiek niet alleen gaat over een technisch juiste oplossing, maar over het kiezen van standpunten, het verwerven van verkiezingsmacht en het maken van uitvoerbare coalities.

De speler vormt een partij en probeert:

- standpunten en dogma's in een partijprogramma te brengen;
- bij verkiezingen voldoende stemmen en zetels te behalen;
- met andere partijen een meerderheid van 76 zetels te bereiken;
- concessies te maken in een regeerakkoord;
- het afgesproken beleid daarna uit te voeren in maatschappelijke dilemma's.

De speler hoeft het land niet automatisch perfect te maken. Het doel is een persoonlijke koers mogelijk maken ondanks tegenstemmers, partnerverplichtingen, beperkte uitvoeringskracht en maatschappelijke gevolgen.

## Doel van v0.1

v0.1 test de eerste vier politieke fasen voordat maanden of een complete economie worden toegevoegd:

1. standpunten kiezen;
2. een partijprogramma samenstellen;
3. verkiezingen simuleren en zetels verdelen;
4. een coalitie met 76 zetels en een regeerakkoord bouwen;
5. Daarna een eerste beleidsdilemma tonen en dat in fase 5 omzetten naar een nieuwsbericht.

Het prototype gebruikt tijdelijke waarden en geen volledige Tweede Kamer-simulatie. Het moet eerst antwoord geven op:

- Begrijpt de speler hoe standpunten een programma vormen?
- Voelt een selectie van standpunten als een politieke identiteit?
- Is het resultaat van stemmen en zetels zelfstandig leesbaar?
- Kan de speler realistisch tussen coalitiepartners kiezen?
- Zijn concessies begrijpelijke afruilen?
- Zijn gekozen standpunten herkenbaar terug te zien in het regeerakkoord en het eerste dilemma?

## v0.1 inhoud

- Vijf fictieve partijtypes op basis van SP, VVD, PvdA-GroenLinks, CDA en JA21;
- Een korte selectie standpunten en drie hoofddogma's;
- Een enkel verkiezingsmoment;
- 150 zetels en een vereiste meerderheid van 76;
- Een eenvoudige coalitiebouwer;
- Een kort regeerakkoord met maximaal drie concessies;
- Een eerste beleidsdilemma na de coalitie;
- Geen essentiële maandcycli.

## Niet in v0.1

- Kaart, regio's of geopolitiek;
- Een complete politieke cyclus met maanden;
- Tweede Kamerprocedure, Senaat of Raad van State als gedetailleerde systemen;
- Multiplayer;
- Grote media- en dorpsystemen;
- Definitieve verkiezingsbalans;
- Definitieve visuele stijl.

## Interface-status in v0.1

Iedere kaart geeft direct aan of zij een keuze of een vastgesteld resultaat is:

- **KEUZE**: klikbaar programmaonderdeel, partner, concessie of beleidsreactie.
- **GEKOZEN**: geselecteerde optie met groen label en checkmark.
- **VAST RESULTAAT**: verkiezingsuitslag of andere niet-aanpasbare toestand.

Vaste uitslagen hebben geen sterke hoverstijl en zijn niet interactief. Geselecteerde opties blijven duidelijk zichtbaar na de selectie.

## Mockups

Open `index.html` in een browser.

- `mockups/01-overnzicht.html` - startfase, standpunten en partijprogramma;
- `mockups/02-beleidskaarten.html` - verkiezing en zetelresultaat;
- `mockups/03-coalitiekamer.html` - coalitie en regeerakkoord;
- `mockups/04-maandresultaat.html` - eerste beleidsdilemma na de coalitie;
- `mockups/05-nieuws.html` - fase 5, het consequentieartikel op basis van een arbitraire totalewaarde.



