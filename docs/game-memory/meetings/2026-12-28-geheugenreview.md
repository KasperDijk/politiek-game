# Geheugenreview - 28 december 2026

## Doel

Controleren of de ontwerpafspraken nog bruikbaar zijn, of de decision-log onderscheid maakt tussen blijvende afspraken en tijdelijke prototypekeuzes, en of de documentatie aansluit op de huidige v0.1-demo.

## Bevindingen

- De hoofdvolgorde is logisch en consistent: partijprogramma, verkiezingen en zetels, coalitie en regeerakkoord, beleidsdilemma's en later zichtbare gevolgen.
- De maandcyclus en definitieve overwinningsvoorwaarde zijn nog open. Dat is passend voor de huidige ontwerpfase; behandel ze niet als vaststaand.
- De bestaande HTML-demo toont vijf schermen, maar de geheugen-README noemde vier fasen. De beschrijving is gelijkgetrokken en maakt duidelijk dat de schermen demonstraties zijn, geen volledige regelsimulatie.
- De maandcyclus is uitgesteld; daarom heet het vierde mockupbestand nu `04-beleidsdilemma.html` in plaats van `04-maandresultaat.html`. De introductie en schermlabels verwijzen nu consequent naar vijf stappen.
- De coalitiebouwer liet eerst één partner tegelijk kiezen. Met 28 eigen zetels en maximaal 26 zetels van één getoonde partner kwam de speler hoogstens op 54; de vereiste meerderheid van 76 was daardoor niet testbaar. De gebruiker koos ervoor meerdere partners te kunnen selecteren. De mockup telt ze nu op en blokkeert doorgaan tot 76 zetels; de browsercheck vormde met 28 + 24 + 26 = 78 zetels een meerderheid.
- De gebruiker verhoogde daarna het v0.1-zeteltotaal van de Burgerlijke Alliantie naar 61, zodat elk van de huidige coalitiepartners op zichzelf een meerderheid oplevert. De waarden zijn alleen voor de demo; een volledige verdeling over de 150 zetels blijft open.
- De oorspronkelijke planning stelde een papieren lus vóór code voor. De mockup is daarna op verzoek gebouwd; de papieren test is niet als uitgevoerd gedocumenteerd. De roadmap vermeldt beide feiten. De gebruiker koos als volgende stap voor een gerichte test van de uitgebreide coalitiebouwer.
- De gebruiker heeft verduidelijkt dat er nu niets meer gebouwd hoeft te worden: eerst de bestaande demo playtesten, bevindingen noteren en pas daarna bepalen of vervolgwerk nodig is.
- De decision-log bevatte ook tijdelijke details en herhaalde informatie die beter in het v0.1-prototype, de subsystemdocumenten of de meetingnotities thuishoort. De log is teruggebracht tot afspraken met toekomstige ontwerpimpact; de oorspronkelijke fasering is als historische planning behouden.
- Bij de echte dilemma's was `used=0` omschreven alsof de casus in het spel gebruikt zou kunnen worden. De veldbetekenis is verduidelijkt: alleen het fictieve dilemma wordt aan spelers getoond; `used=1` betekent dat de bron eraan gekoppeld is.
- De gebruiker gaf aan de onduidelijke regel over “voorkomend geweld of determinisme” te verwijderen; deze is uit `systems/mechanics.md` gehaald.

## Afspraken die goed richting geven

- De beleids-“draaiknop” legt geen visuele bediening op.
- Echte dilemma's, spelergerichte fictieve dilemma's en latere gevolgberichten zijn drie verschillende inhoudsrollen.
- Normal Mode, duidelijke oorzaak-gevolgfeedback en een kleine testbare kernlus begrenzen de complexiteit.
- Vaste spelregels, voorstellen en open vragen moeten herkenbaar van elkaar gescheiden blijven.

## Nog te bespreken

De eerstvolgende stap is de bestaande demo gericht te playtesten, zonder vooraf nieuwe features te bouwen. De rol van de speler (partijleider of directe regeringsleider), de overwinningsvoorwaarde en de definitieve scoreformules blijven terecht open.

## Aannames die niet zijn bevestigd

- De mockup kan een meerderheid van 76 tonen en doorgaan blokkeren als die ontbreekt, maar bewijst niet dat de verkiezings- en coalitieregels in evenwicht zijn.
- De bestaande HTML-demo geldt niet als uitgevoerde papieren test of als bewijs voor balans.
- De waarden voor fase 5 zijn geen vastgestelde spelbalans.
