# Standpuntpunten

**Status:** V0.1-regel; waarden zijn voorlopig.

## Doel

Standpunten geven positieve en negatieve punten die latere beleids- en coalitiekeuzes beïnvloeden.

Het puntensysteem maakt een eerdere identiteit later gevolgelijk:

- pluspunten maken passende keuzes gemakkelijker, geloofwaardiger of goedkoper;
- minpunten maken tegengestelde keuzes duurder, minder geloofwaardig of moeilijker uitvoerbaar;
- een neutrale partij heeft geen bonus of straf voor het onderwerp.

## Voorbeeldvectoren

V0.1 gebruikt vier categorieën:

- `public`  -  publieke uitvoering;
- `wonen`  -  woningbeleid;
- `tax`  -  geen belastingstijging;
- `migration`  -  migratiebeheer.

Voorbeeldstandpunten:

| Standpunt | Publiek | Wonen | Belastingsruimte | Migratie |
|---|---:|---:|---:|---:|
| Sterke publieke basis | +2 | +1 | -1 | -1 |
| Bouwtempo | 0 | +3 | -1 | 0 |
| Beheers migratie aantoonbaar | -1 | -1 | 0 | +3 |
| Geen extra belastingen | -2 | 0 | +3 | 0 |

## Later keuzeeffect

Een latere keuze krijgt expliciete relaties naar één of meer categorieën:

- compacte bouwclusters versterken `wonen` en `tax`;
- snelle publieke netinvestering versterkt `public`, maar verzwakt `tax`;
- migratieregels versterken of verzwakken `migration`;
- coalitieconcessies tellen op tot het partijgewicht.

De uiteindelijke score bestaat uit:

```text
standpuntpunten + coalitieconcessiepunten + actuele geloofwaardigheid
```

V0.1 toont alleen standpuntpunten. De formule voor geloofwaardigheid, stemmen en coalitiegewichten blijft open.

## Gelijke uitwerking

Een positieve score betekent niet dat een keuze automatisch goed is. Een negatieve score betekent niet dat een keuze onmogelijk is.

Het systeem moet verklaren:

- welk standpunt de bonus geeft;
- welk standpunt de straf geeft;
- hoeveel de keuze kost;
- welk latere kernbeleid wordt eenvoudiger of moeilijker.

## Balansregels

- Een standpunt heeft maximaal twee positieve categorieën.
- Een standpunt kan in een tegengestelde richting maximaal één zware negatieve categorie geven.
- Geen categorie krijgt een universele bonus.
- Een belangrijke latere keuze heeft een direct zichtbaar standpunt-effect.
- Punten moeten altijd terug te volgen zijn naar de gekozen kaart.


