# contigs -- Marcus Rommedahl

**2017-05-18** **2017-05-24**
-Started up GitHub repository
-Invited group-members and Lars
-Set up a basic folder structure

**Data efter körning av dataDanalysis på orginaldata**  
64056772 rader  
64042449 unika rader  
63500106 unika rader kolumn 1 och 2  
63500106 unika overlaps kolumnt 1 och 2 (så det behöver inte göras någon kolumnvis sortering!) men samtidigt så påstår output att det finns 474462 dubletter bland de sorterade raderna? Bör undersökas.  
11393435 unika contig ID  
41652839 Subset kanter  
29682269 Felmatchande längder

Top fem kontiger i antal överlappningar
```
fp.3.Luci_19F02.ctg.ctg7180000494456 4361  
fp.3.Luci_15D10.ctg.ctg7180000256270 4073  
fp.3.Luci_22H12.ctg.ctg7180000135592 3820  
fp.3.Luci_11E01.ctg.ctg7180000125847 3543  
fp.3.Luci_62K05.ctg.ctg7180000228575 3247  

```

1381879 kontiger överlappar bara en gång

**Illustration av overlap data**
```
id1 :  [~~{S1~~~E1}    |L1|%.f
id2 :     {S2~~~E2}~~] |L2|/Rx
```
I den första raden är id1 identiteten för den första sekvensen. S1 är den första positionen och E2 den sista positionen i den första sekvensen som är gemensam med den andra sekvensen. Positioner räknas från 0. L1 är längden för den första sekvensen.
%.f anger antalet andelen positioner i snittet som överensstämmer mellan sekvenserna.
I den andra raden så är S2, E2 och L2 motsvarande mot den första raden. Rx har värdet R0 om den andra sekvensen har matchats så som den är läst. Om den har lätst baklänges har den värdet R1.

**Tankar kring egenskaper hos data**

I en graf kan ett snitt betraktas som en kant mellan två sekvenser som då utgör hörn, där kanten innebär att de har en relation.

De relativa start och slutpositionerna är intressanta. Dessa kan ses som ett argument till kanten.
Om t.ex. den ena sekvensen har sin början och slut inom den andra sekvensen så är den en delmängd.

```
id1 :  [~~{4~~~~10}~~] |10|%.f
id2 :     {0~~~~~6}    | 6|/Rx
```
I exemplet

Andelen matchande positioner i snittet skulle kunna ses som ett avstånd, eller för att välja snitt när två stycken är i konflikt.