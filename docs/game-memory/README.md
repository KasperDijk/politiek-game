# Game Memory

Dit dossier is het langdurige geheugen van het spelontwerp. Het is de leidende bron naast code, maar geen vervanging voor een definitief GDD zolang documenten nog open punten bevatten.

## Navigatie

- [`brainstorm.md`](brainstorm.md)  -  oorspronkelijke 750-regelige brainstorm, behouden als bronmateriaal.
- [`vision.md`](vision.md)  -  kernconcept, rode draad, doelen en ontwerpgrenzen.
- [`world/story-and-world.md`](world/story-and-world.md)  -  setting, toon, fictieve wereld en maatschappelijke groepen.
- [`systems/core-loop.md`](systems/core-loop.md)  -  partijprogramma, verkiezingen, coalities, regeerakkoord en latere dilemmafase.
- [`systems/dutch-political-cycle.md`](systems/dutch-political-cycle.md)  -  Nederlandse verkiezings- en kabinetsformatiecyclus.
- [`systems/mechanics.md`](systems/mechanics.md)  -  beleidsinstrumenten, idealen, geloofwaardigheid, stemmen en verkiezingen.
- [`systems/choice-quality.md`](systems/choice-quality.md)  -  sterke, kostbare en slechte politieke keuzes.
- [`systems/standpoint-points.md`](systems/standpoint-points.md)  -  positieve en negatieve standpuntpunten voor latere keuzes.
- [`systems/policy-instruments-v1.md`](systems/policy-instruments-v1.md)  -  eerste zeven beleidsinstrumenten voor SP, VVD, PvdAâ€“GroenLinks, CDA en JA21.
- [`world/party-profiles-v1.md`](world/party-profiles-v1.md)  -  voorlopige thema-profielen voor de vijf fictieve/verkiezingsgeïnspireerde partijtypen.
- [`content/real-dilemmas/README.md`](content/real-dilemmas/README.md)  -  neutrale politieke en geopolitieke bron-dilemma's; `used=1` betekent dat een bron aan fictieve spelcontent is gekoppeld, niet dat de echte casus in het spel verschijnt.
- [`content/consequentie-artikelen/README.md`](content/consequentie-artikelen/README.md) - latere kranten-/gevolgsberichten met referentiewaarden.
- [`content/persiflage/README.md`](content/persiflage/README.md)  -  persiflages en satirische spelkeuzes. De eerste catalogus bevat 20 records, elk gekoppeld aan een bron-dilemma.
- [`meetings/README.md`](meetings/README.md)  -  vergader-notities, alternatieven en eigen redenering.
- [`meetings/2026-12-27-brainstorm-en-structuur.md`](meetings/2026-12-27-brainstorm-en-structuur.md)  -  eerste uitgebreide ontwerpoverleg.
- [`meetings/2026-12-27-recap-en-volgende-stap.md`](meetings/2026-12-27-recap-en-volgende-stap.md)
- [`meetings/2026-12-27-cardgame-v01-mockups.md`](meetings/2026-12-27-cardgame-v01-mockups.md)  -  huidige sessierecap en eerste vervolgstap.
- [`meetings/2026-12-27-partijprofielen-en-instrumenten.md`](meetings/2026-12-27-partijprofielen-en-instrumenten.md)  -  SP, VVD, PvdAâ€“GroenLinks, CDA en JA21.
- [`meetings/2026-12-27-dilemmacatalogus.md`](meetings/2026-12-27-dilemmacatalogus.md)  -  bron-dilemma's en persiflages.
- [`meetings/2026-12-27-persiflages-nieuweversie.md`](meetings/2026-12-27-persiflages-nieuweversie.md)  -  herschreven humorcatalogus.
- [`meetings/2026-12-27-humorschrijfregels.md`](meetings/2026-12-27-humorschrijfregels.md) - regels die uitsluitend over het schrijven van grappen gaan.
- [`systems/simulation.md`](systems/simulation.md)  -  indicatoren, relaties, tijd, geopolitiek en causaliteit.
- [`systems/governance.md`](systems/governance.md)  -  partijen, regering, coalities, macht en verkiezingen.
- [`development/startup-roadmap.md`](development/startup-roadmap.md)  -  gefaseerde productontwikkeling en besliscriteria.
- [`development/concept-brief-template.md`](development/concept-brief-template.md)  -  korte conceptbrief voor de kernbelofte.
- [`development/assumption-risk-log.md`](development/assumption-risk-log.md)  -  aannames, risico”s en kleine experimenten.
- [`development/comparable-games.md`](development/comparable-games.md)  -  vergelijkbare games, mechanische inspiratie, balansles en V1-hypothese.
- [`development/architecture-and-roadmap.md`](development/architecture-and-roadmap.md)  -  technische richtingen, toegankelijkheid, validatie en fasering.
- [`development/research-foundations.md`](development/research-foundations.md)  -  onderbouwde ontwerpconcepten en toegangscriteria.
- [`development/playtest-protocol.md`](development/playtest-protocol.md)  -  gebruikersonderzoek, iteratie en meetprotocol.
- [`decisions/decision-log.md`](decisions/decision-log.md)  -  blijvende ontwerpafspraken, met hun scope en verwijzing naar de actuele bron.
- [`decisions/open-questions.md`](decisions/open-questions.md)  -  onbeantwoorde ontwerpvragen en beslisexperimenten.

## Huidige ontwerpfase

Een eerste interactieve demo van **Koalysje** staat in [`docs/prototypes/v0.1/`](../../prototypes/v0.1/). De vijf mockups tonen achtereenvolgens partijprogramma, verkiezingsuitslag, coalitie en regeerakkoord, een beleidsdilemma en een gevolgbericht. De demo is experimenteel en valideert nog niet alle onderliggende regels; de verkiezingsuitslag en zetelaantallen zijn vaste voorbeeldwaarden.



De coalitiebouwer ondersteunt nu meerdere partners en blokkeert doorgaan tot de coalitie 76 zetels heeft. De volgende stap is de bestaande demo gericht playtesten; bouw geen extra features voordat de bevindingen een concrete behoefte laten zien. Tijdelijke demo-waarden gelden niet als gevalideerde spelbalans.

## Contentcatalogus

Nieuwe gamekeuzes gebruiken een tweestapsproces: eerst een neutraal bron-dilemma in `content/real-dilemmas/`, daarna een geloofwaardig fictief persiflage-dilemma in `content/persiflage/`. Alleen het tweede record wordt aan spelers getoond.

## Statuslabels

- **Vastgesteld**  -  goedgekeurd ontwerpprincipe of keuze.
- **Voorgesteld**  -  bruikbare richting, nog niet definitief.
- **In onderzoek**  -  wordt geëxploreerd; geen implementatie als harde canon.
- **Open**  -  nog geen richting gekozen.

## Memorieregels

Lees het visiondocument als context. Lees alleen aanvullende subsystemdocumenten die nodig zijn voor de taak. Na elke belangrijke ontwerpbeslissing of ontdekte afhankelijkheid: werk het relevante document en het beslislog bij.


