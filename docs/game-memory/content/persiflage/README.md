# Persiflages

**Status:** Inhoudsrepertoire voor humor en satirische uitwerking.

**Huidige catalogus:** alle records moeten als geloofwaardige fictieve problemen worden gepresenteerd die de speler moet oplossen. Ze mogen subtiele bureaucratische, ironische of absurde humor bevatten, maar blijven verklarbare politieke dilemma's. De echte bronrecord wordt nooit direct getoond.

Deze map bevat geloofwaardige fictieve dilemma's die direct in de game als werkelijkheid kunnen worden gepresenteerd. Alle Persiflage-records moeten herleidbaar zijn naar een of meer bronrecords in `../real-dilemmas/dilemmas.csv`.

## Gebruik

Volg de [schrijfwijzer](schrijfwijzer.md): elke grap moet op zichzelf werken en mag nooit een toelichting nodig hebben.

Bewaar persiflage-dilemma's in `persiflages.csv`:

- `id` - unieke ID;
- `real_dilemma_id` - bron-ID uit het echte dilemma-catalogus;
- `satirical_title` - fictieve titel van het probleem;
- `choice_text` - mogelijke keuze in game;
- `mechanic_effect` - onderliggende systeemwerking die nog kan plaatsvinden;
- `affected_groups` - partijen, groepen of actoren die het probleem raken;
- `used` - `0` = nog niet in een spel gebruikt, `1` = in game gebruikt;
- `tone` - `absurd`, `ironisch`, `karakter-driven`, `bureaucratisch`, `maatschappelijk`;
- `fact_check_status` - `analysis`, `reviewed`, `canonical`;
- `source_note` - interne herkomstnoot; niet aan spelers tonen.

Het probleem en de mogelijke keuzen komen uit dit record. Latere krantenberichten, gevolgenberichten en uiteindelijke uitslagen horen in een apart nieuwssysteem, niet in dit bestand.

## Vastlegging

1. Eerst het neutrale echte onderwerp vastleggen.
2. Daarna een geloofwaardig fictief politiek probleem schrijven.
3. Alleen daarna keuzes, betrokken partijen en mogelijke onderliggende effecten koppelen.

Een record beschrijft geen nieuwsbericht over wat de keuze al heeft veroorzaakt.

## Later gevolgssysteem

Voeg later een apart dataformat toe voor:

- krantenkoppen;
- maatschappelijke reacties;
- partijreacties;
- directe en vertraagde gevolgen;
- verkiezings- of coalitieveranderingen;
- nieuwe problemen die uit de oplossing ontstaan.

Dit systeem gebruikt de keuze-ID, het dilemma-ID en de speltoestand als bron. Het mag het oorspronkelijke probleemdossier niet vervangen.

