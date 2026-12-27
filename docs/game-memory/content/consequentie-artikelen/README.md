# Consequentie-artikelen

**Status:** V0.1-content; getallen zijn arbitrair en worden later vervangen door een uitgewerkte berekening.

## Doel

Deze map bevat korte, satirische krantenberichten die een gekozen beleidsreactie en een coalitieuitkomst samenvatten.

## Selectielogica voor v0.1

Voorbeeldformule:

```text
consequentiewaarde = coalitiewaarde + keuzewaarde
```

Waarbij:

- de coalitiewaarde later komt uit partijen, zetels, standpunten en concessies;
- de keuzewaarde nu in het prototype een arbitrair positief of negatief getal is;
- het artikel wordt gekozen dat het dichtst bij de berekende waarde ligt.

De exacte formule wordt later nog uitgewerkt.

## Velden

`artikelen.csv` bevat:

- `id` — unieke ID;
- `target_value` — referentiewaarde;
- `headline` — krantenkop;
- `summary` — korte berichttekst;
- `tone` — `ironisch`, `bureaucratisch`, `maatschappelijk` of `absurd`;
- `used` — `0` of `1`;
- `source_choice` — welk fictief besluit het bericht kan veroorzaken.

## Gebruik

Gebruik niet exact hetzelfde artikel voor iedere combinatie. Bereken eerst een totaal en kies het artikel met de kleinste absolute afstand tot `target_value`.

Bij gelijke afstand kan willekeurig worden gekozen of de situatie een overwogen alternatieve kop krijgt.
