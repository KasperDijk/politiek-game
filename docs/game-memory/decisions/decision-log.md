# Beslislog

Dit log bevat afspraken die latere ontwerp- of implementatiekeuzes sturen. Sessieverloop, losse voorbeelden en tijdelijke prototypewaarden horen in de meetingnotities, contentbestanden of het prototype zelf. Bij twijfel zijn de actuele documenten waarnaar hieronder wordt verwezen leidend.

## Actuele afspraken

| Datum | Onderwerp | Besluit | Status | Reikwijdte en actuele bron |
|---|---|---|---|---|
| 2026-12-28 | Volgende ontwikkelstap | Bouw na de huidige v0.1-aanpassing geen nieuwe features vóór de gerichte playtest. Verzamel eerst waarnemingen en kies daarna alleen werk dat een concrete, geteste onzekerheid oplost. | Vastgesteld voor de volgende stap | Gebruikersinstructie tijdens geheugenreview; [playtestprotocol](../development/playtest-protocol.md) en [roadmap](../development/startup-roadmap.md). |
| 2026-12-28 | Coalitiebouwer v0.1 | De mockup laat meerdere coalitiepartners selecteren, telt hun zetels op en laat de speler pas doorgaan bij 76 of meer zetels. Daarna wordt de flow getest. | Vastgesteld voor v0.1 | Gebruikerskeuze tijdens geheugenreview; [prototypebeschrijving](../../prototypes/v0.1/README.md) en [kernlus](../systems/core-loop.md). |
| 2026-12-28 | Voorbeeldzetels v0.1 | De Burgerlijke Alliantie krijgt in de demo 61 zetels, zodat elke huidige coalitiepartner afzonderlijk een meerderheid oplevert. Dit is een tijdelijke voorbeeldwaarde, geen definitieve zetelverdeling. | Vastgesteld voor v0.1 | Gebruikerskeuze; de [prototypebeschrijving](../../prototypes/v0.1/README.md) en [open vragen](open-questions.md) maken de beperkte reikwijdte duidelijk. |
| 2026-12-27 | Gevolgbericht | Na een beleidsdilemma kan een latere nieuws-/krantenfase de gevolgen tonen. De waardeberekening in v0.1 is uitsluitend een tijdelijke demonstratie; de definitieve formule is open. | Vastgesteld voor v0.1 | [Gevolgartikelen](../content/consequentie-artikelen/README.md); formule staat ook bij de [open vragen](open-questions.md). |
| 2026-12-27 | Spelnaam en taal | De game heet Koalysje. Spelersteksten moeten natuurlijk, duidelijk Nederlands gebruiken. | Vastgesteld | [Visie](../vision.md) en [v0.1-mockups](../../prototypes/v0.1/README.md). |
| 2026-12-27 | Dilemma- en gevolgcontent | Echte dilemma's zijn alleen bronmateriaal. De speler krijgt een geloofwaardig fictief dilemma; een later nieuwsbericht is een afzonderlijke gevolgweergave. | Vastgesteld | [Echte dilemma's](../content/real-dilemmas/README.md), [persiflage](../content/persiflage/README.md) en [kernlus](../systems/core-loop.md). |
| 2026-12-27 | Humorschrijfregels | De schrijfwijzer regelt hoe grappen en satirische tekst worden geschreven, niet hoe humor visueel of in de interface wordt weergegeven. | Vastgesteld | [Persiflage-schrijfwijzer](../content/persiflage/schrijfwijzer.md). |
| 2026-12-27 | Coalitie | De speler moet uit meerdere mogelijke partners kunnen kiezen; samenwerking moet ruimte bieden aan zowel passende als kostbaardere compromissen. Een meerderheid van 76 zetels is het beoogde Tweede Kamer-uitgangspunt voor het ontwerp. | Vastgesteld voor ontwerp | [Kernlus](../systems/core-loop.md) en [bestuur en politiek](../systems/governance.md). De v0.1-mockup ondersteunt nu meerdere partners; de vaste verkiezingsuitslag is geen gebalanceerde simulatie. |
| 2026-12-27 | Partijprogramma en verkiezingen | De speler kiest partijstandpunten vóór de verkiezingen. Die vormen het programma; de verkiezingsuitslag bepaalt vervolgens de zetels vóór coalitievorming. | Vastgesteld voor de eerste ontwerprichting | [Kernlus](../systems/core-loop.md). De precieze stem- en zetelberekening is niet vastgesteld. |
| 2026-12-27 | Kernlus en tijd | De eerste politieke cyclus loopt van partijpositionering en verkiezingen via zetels, coalitie en regeerakkoord naar beleidsdilemma's. Een maandensysteem is geen vereiste voor die eerste cyclus. | Vastgesteld voor de eerste ontwerprichting | [Kernlus](../systems/core-loop.md). De precieze maandronde blijft open. |
| 2026-12-27 | Beleidsrepresentatie | “Draaiknop” is alleen een metafoor voor een beleidsrichting. De spelerinterface mag iedere begrijpelijke vorm gebruiken. | Vastgesteld | [Kernmechanieken](../systems/mechanics.md). |
| 2026-12-27 | Satire | Satire mag voortkomen uit tegenstrijdige belangen en de gevolgen van systeemkeuzes; een losse grap is niet de enige drager van humor. | Vastgesteld | [Visie](../vision.md) en [schrijfwijzer](../content/persiflage/schrijfwijzer.md). |
| 2026-12-27 | Moeilijkheid | Normal Mode krijgt voorrang bij het ontwerp; extra moeilijkheidsgraden zijn later te onderzoeken. | Vastgesteld | [Visie](../vision.md). |
| 2026-12-27 | Fictieve wereld | De spelwereld is geen documentaire kopie van Nederland. Fictieve provincies hoeven niet overeen te komen met de twaalf echte provincies. | Vastgesteld | [Wereld en verhaal](../world/story-and-world.md); details van de setting blijven verder in onderzoek. |
| 2026-12-27 | Doelgroep | Strategie- en simulatiespelers zijn de primaire doelgroep; spelers zonder politieke voorkennis vormen een belangrijke secundaire doelgroep om toegankelijkheid te toetsen. | Vastgesteld voor validatie | [Visie](../vision.md) en [aannames en risico's](../development/assumption-risk-log.md). |
| 2026-12-27 | Prototypevorm | Er is een losse HTML-demo gemaakt om de politieke cyclus begrijpelijk te demonstreren, niet als definitieve game-UI of volledige simulatie. | Vastgesteld voor v0.1 | [Prototypebeschrijving en bekende beperkingen](../../prototypes/v0.1/README.md). |

## Historische planning

| Datum | Eerdere afspraak | Huidige betekenis |
|---|---|---|
| 2026-12-27 | Eerst een papieren cyclus testen, daarna een regels-only browserprototype bouwen. | Dit was de oorspronkelijke fasering, geen bewijs dat de papieren test is uitgevoerd. Op verzoek is daarna eerst een HTML-mockup gemaakt; de gebruiker koos vervolgens voor meerdere coalitiepartners en een playtest van die flow. Zie de [roadmap](../development/startup-roadmap.md). |

## Bijwerken

- Voeg alleen afspraken toe die toekomstige keuzes beïnvloeden; zet uitvoeringsdetails in het document dat ze beheert.
- Gebruik de statussen `Vastgesteld`, `Voorgesteld`, `In onderzoek` of `Open` en beperk ze waar nodig tot een versie of test.
- Als een afspraak wordt vervangen, behoud dan de eerdere afspraak als historische context en benoem duidelijk wat nu geldt.
- Leg alternatieven, redenering en gesprekscontext vast in de bijbehorende meetingnotitie.
