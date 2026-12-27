# Copilot-instructies voor politiek-game

Dit repository bevat het geheugen en de implementatie van een satirische politieke browsergame.

## Verplichte leesvolgorde

Lees voor elke taak die het gameontwerp of de spelwereld raakt:

1. `docs/game-memory/README.md`
2. `docs/game-memory/vision.md`
3. `docs/game-memory/systems/core-loop.md` voor gameplaytaken
4. Alleen de relevante subsystemdocumenten uit `docs/game-memory/`
5. `docs/game-memory/decisions/decision-log.md`

## Werkregels

- Behandel alle informatie als **werkhypothese** tenzij een document het expliciet als vastgesteld markeert.
- Bewaar de oorspronkelijke brainstorm en gebruikersvoorkeuren; verander geen open punt heimelijk in een definitieve beslissing.
- Houd satirische, speelse tekst gescheiden van feitelijke claims over echte politieke gebeurtenissen.
- Lees de persiflageschrijfwijzer voordat humor voor een keuzemogelijkheid wordt geschreven: `docs/game-memory/content/persiflage/schrijfwijzer.md`.
- Leg alle echte dilemma's vast in `docs/game-memory/content/real-dilemmas/dilemmas.csv` en persiflages in `docs/game-memory/content/persiflage/persiflages.csv`.
- Gebruik nooit een grap die met een tweede zin, voetnoot of lore-uitleg begrijpelijk moet worden gemaakt.
- Zet een dossier pas op `used=1` nadat een echte casus of persiflage daadwerkelijk aan een keuzemogelijkheid is gekoppeld.
- Verzin geen nieuwe canonieke feiten over de fictieve wereld als dat het verhaal beïnvloedt.
- Maak nieuwe gameplay- of wereldbesluiten expliciet in de juiste geheugendocumenten.
- Houd onderliggende simulatiecomplexiteit afgeschermd achter begrijpelijke interfaces.
- Optimiseer bij twijfel voor Normal Mode: toegankelijk, geleidelijk en intuïtief.

## Geheugen onderhouden

Na een substantieel ontwerpgesprek:

1. Maak of werk een dated meeting-notitie bij onder `docs/game-memory/meetings/` met besluiten, alternatieven en eigen redenering.
2. Werk het relevante subsystemdocument bij.
3. Registreer definitieve keuzes in `decisions/decision-log.md`.
4. Verplaats losstaande open vragen naar `decisions/open-questions.md`.
5. Vermeld in dezelfde wijziging welke aannames zijn vervallen.
6. Gebruik statuslabels: `Vastgesteld`, `Voorgesteld`, `In onderzoek` of `Open`.

## Ontwerp-toetsing

Voor nieuwe spelmechanieken of grote gameplaywijzigingen:

- leg eerst beoogde ervaring, mechaniek, dynamiek en toets uit;
- beschrijf minstens één direct en één vertraagd effect;
- behandel beleidsinstrumenten als onderliggende concepten; de visuele vorm is een afzonderlijke ontwerpkeuze;
- laat afruil vooraf leesbaar zijn;
- vermijd dat alle systemen letterlijk aan elkaar koppelen;
- pas crisisprioriteit toe zonder achtergronddilemma's onbegrijpelijk te maken;
- controleer invloed op partijgewicht, coalitieconcessies en geloofwaardigheid;
- gebruik het playtestprotocol voordat een systeem als speelklaar wordt gemarkeerd;
- start bij concept, risico en papieren lus; voeg pas frameworkcode of uitgebreide content toe na een bewezen player-facing onzekerheid;
- toets browseruitvoerbaarheid aan WCAG 2.2 en game accessibility guidelines.

## Onderhoud van code

- Lees eerst bestaande projectstructuur en bouwscripts.
- Pas alleen aangevraagde of expliciet afgeleide wijzigingen toe.
- Voeg geen nieuwe dependencies toe zonder noodzaak en duidelijke onderbouwing.
- Voeg bij gameplayregels unit- of simulatietests toe als een testinfrastructuur bestaat.
- Houd de werelddata-schema's en de spelregels losgekoppeld wanneer mogelijk.

## Definitie van gereed

Een taak is gereed wanneer het design-document, beslislog, implementatie en relevante tests onderling overeenstemmen.

