# Persiflages

**Status:** Inhoudsrepertoire voor humor en satirische uitwerking.

**Huidige catalogus:** alle records moeten als geloofwaardige fictieve gamecontent worden gepresenteerd. Ze mogen subtiele bureaucratische, ironische of absurde humor bevatten, maar blijven verklarbare politieke dilemma's. De echte bronrecord wordt nooit direct getoond.

Deze map bevat geloofwaardige fictieve dilemma's die direct in de game als werkelijkheid kunnen worden gepresenteerd. Alle Persiflage-records moeten herleidbaar zijn naar een of meer bronrecords in `../real-dilemmas/dilemmas.csv`.

## Gebruik

Volg de [schrijfwijzer](schrijfwijzer.md): elke grap moet op zichzelf werken en mag nooit een toelichting nodig hebben.

Bewaar persiflages in `persiflages.csv`:

- `id`  -  unieke ID;
- `real_dilemma_id`  -  bron-ID uit het echte dilemma-catalogus;
- `satirical_title`  -  grappige fictieve naam;
- `choice_text`  -  mogelijke keuze in game;
- `mechanic_effect`  -  direct of vertraagd systeemeffect;
- `affected_groups`  -  partijen, groepen of actoren;
- `used`  -  `0` = nog niet gebruikt, `1` = in game gebruikt;
- `tone`  -  `absurd`, `ironisch`, `karakter-driven`, `bureaucratisch`, `maatschappelijk`;
- `fact_check_status`  -  `analysis`, `reviewed`, `canonical`;
- `source_note`  -  uitleg van de echte bron en satirische overspanning.

## Twee stappen

1. Eerst het neutrale dilemma vastleggen.
2. Daarna pas de satirische keuze uitwerken met een duidelijk systeemgevolg.

Geen keuzemogelijkheid zonder expliciete of latere aanpasbare mechanic.

