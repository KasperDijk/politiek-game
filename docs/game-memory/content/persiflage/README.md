# Persiflages

**Status:** Inhoudsrepertoire voor humor en satirische uitwerking.

**Huidige catalogus:** op 27 december 2026 herschreven vanuit de echte dilemma-catalogus volgens `schrijfwijzer.md`. Willekeurige, kinderachtige of uitlegafhankelijke teksten zijn vervangen.

Deze map bevat satire en fictieve vertalingen van echte dilemma's. Alle Persiflage-records moeten herleidbaar zijn naar een of meer bronrecords in `../real-dilemmas/dilemmas.csv`.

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

