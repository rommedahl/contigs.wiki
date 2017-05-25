# contigs - Marcus Rommedahl

## Grundobservationen - kopplingen mellan två DNA-sekvenser
Vid en kartläggning av gener av norsk björk så kan inte en hel DNA-kedja läsas i ett stycke. När den extraheras så kan den enbart läsas i slumpmässigt sönderdelade remsor som kallas för contiger. Därför måste ett stort antal contiger från flera DNA-kedjor pusslas ihop till längre sekvenser för att sedan med olika tekniker matchas mot de gener som de kodar för.

För att pussla ihop data så har först enskilda contiger matchats mot varandra genom att deras mönster matchar. Men då det i granens DNA-kedja finns stora områden med låg komplexitet, dvs. områden där enformiga mönster upprepar sig, så kan det ske matchningar mellan contiger som inte representerar samma område i DNA-kedjan. Contiger kan också matchas fel på andra sätt. En viktig del av uppgiften är att finna dessa så att de inte tas med i den fortsatta kartläggningen.

> **En illustration av en dataobservation**  
> Den enskilda dataobservationen är information om två contiger och hur de överlappar varandra, vilket lagras som rader i en textfil. 
> ```
> id1 :  [~~{S1~~~E1}    |L1|%.f
> id2 :     {S2~~~E2}~~] |L2|/Rx
> ```
> I den första raden är id1 en kod för identiteten för den första contigen. S1 och E1 är den första positionen och sista positionen i den första contigen som är gemensam med den andra contigen, som markeras med { } parenteser. Positioner räknas från 0. L1 är längden för den första sekvensen. %.f anger andelen positioner i snittet som överensstämmer mellan två contiger.
I den andra raden så är S2, E2 och L2 mått för den andra contigen som motsvarar dem i den första contigen. Rx är ett värde på i vilken riktning som den andra contigen har matchats mot den första contigen. Om man tänker sig en referensriktning för den DNA-kedja som ska kartläggas, så vet man *inte* vid läsning och registrering av en contig om det sker i referensriktningen eller ej. Så därför testas contiger för matchning emellan i båda riktningarna och det sker då genom att den andra contigen läses i både framåt och bakåt relativt hur den registrerades. Om matchningen sker i inläsningsriktningen så kodas det med en 0, annars med 1.

## Egenskaper och problem med data
För genomföra uppgiften så måste data rensas innan den faktiska analysen av olika contiger och deras kopplingar till varandra analyseras. Det ursprungliga datasetet är på 64,1 miljoner rader så en reducering är också önskad för att göra analysen hanterlig. Mycket av detta sker med UNIX-verktyg.

### Icke destruktiv datareducering
Allra först så kan en icke destruktiv rensning göras. Vid en granskning så visar det sig t.ex. att vissa rader upprepas med exakt samma data, vilka kan tas bort utan att reducera mängden information. Detta görs enkelt med programmet `uniq`, detta ger en beskedlig minskning av data med 14 tusen observationer.
Det finns fler rader som innehåller samma information men, då utan att raderna är identiska. Det sker om två observationer för samma överlappning görs men där ordningen dem emellan är spegelvänd.
Detta kan korrigeras genom att ordningen på kolumnerna i raderna standardiseras med `awk`. Därefter sorteras data med `sort` för att till sist reduceras med `uniq`. Detta ger ingen större minskning, men helt unika dataobservationer.
Efter den icke destruktiva datareduceringen så innehåller datasetet `64042260` observationer.

### Ytterligare datareducering
Ytterligare reducering av data sker utifrån datas beskaffenhet är till syfte att ta bort onödig och överflödig information för att minska datamängden och förenkla senare dataanalys. Nedan presenteras var för sig ett antal koncept och idéer om hur detta kan göras, och sedan följer en diskussion om hur och i vilken ordning det bäst genomförs.

#### Helt överlappade contiger
Om man undersöker data så finner man ett stort antal överlappningar där den ena mindre contigen helt ryms inom sekvensen hos den andra.

> **Illustration av hur en contig helt överlappar en annan contig** 
> ```
> C1 :  [~~{4~~~~10}~~] |12|%.f
> C2 :     {0~~~~~6}    | 6|/Rx
> ```
> Som det kan ses i den undre contigen så börjar överlappningen på position 0, och slutpositionen är den samma som längden.

Detta innebär att den kortare contigen inte tillför något data som inte den längre contigen redan innehåller. Utifrån det resonemanget så kan denna observation kastas. Den skulle dock kunna vara informativ om det är så att den kortare contigen innehåller överlappningar till relevanta contiger som den längre contigen saknar överlappningar till. Detta borde dock inte vara fallet i de intressanta delarna av DNA-t med hög komplexitet. Det borde också vara så att många observationer där felaktiga matchningar gjorts är då korta contiger med låg komplexitet matchat mot andra sekvenser med låg komplexitet. Dessa överlappningar försvinner om dessa observationer tas bort.

#### Fler-överlappande contiger


# Slask

I en graf kan ett snitt betraktas som en kant mellan två sekvenser som då utgör hörn, där kanten innebär att de har en relation.


I exemplet

Andelen matchande positioner i snittet skulle kunna ses som ett avstånd, eller för att välja snitt när två stycken är i konflikt.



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



## Daganteckningar

**2017-05-18**
-Started up GitHub repository
-Invited group-members and Lars
-Set up a basic folder structure
-Började skriva om data för egen förståelse

**2017-05-23**
Skrev bash-script för att undersöka, städa och reducera data.

**2017-05-24**
Fortsatte med scriptet, lade till funktionalitet och generaliserade det.

**2017-05-25**
