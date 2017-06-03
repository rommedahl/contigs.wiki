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
> I den första raden är id1 en kod för identiteten för den första contigen. S1 och E1 är den första positionen och sista positionen i den första contigen som är gemensam med den andra contigen, som markeras med {klammer}-parenteser. Positioner räknas från 0. L1 är längden för den första sekvensen. %.f anger andelen positioner i snittet som överensstämmer mellan två contiger.
I den andra raden så är S2, E2 och L2 mått för den andra contigen som motsvarar dem i den första contigen. Rx är ett värde på i vilken riktning som den andra contigen har matchats mot den första contigen. Om man tänker sig en referensriktning för den DNA-kedja som ska kartläggas, så vet man *inte* vid läsning och registrering av en contig om det sker i referensriktningen eller ej. Så därför testas contiger för matchning emellan i båda riktningarna och det sker då genom att den andra contigen läses i både framåt och bakåt relativt hur den registrerades. Om matchningen sker i inläsningsriktningen så kodas det med en 0, annars med 1.

## Avsnitt om problemet, anteckningar (ska skrivas/redigeras)

* Contigernas sammanlagda längd är 70,3 miljarder (`70319884554`) baspar (bp), eller 70,3 Gbp. Granens genom är ca. 20 Gbp, så om contigerna i data är jämt fördelade så täcks varje baspar i snitt av 3,5 contiger.
* Vi ska hitta grupper av observationer vars överlappningar har hög komplexitet.
* Antal contiger total längd relativt hela granens DNA-sträng samt längd på de delar som tror innehålla gener. Referens till texterna nedan. Andel av strängen som innehåller gener.
* Felaktiga matchningar hjälper inte till med att lösa denna gruppering. Men de kan kanske hjälpa till att hitta delar på contiger som har låg komplexitet. Med detta så kan contiger i kanterna kortas ned. Kanske kan det också användas för att dela upp en kedja i två delar om det ligger ett område med låg komplexitet i dess mitt. Detta kan kanske göras med grafer genom algoritmer så att en sökstruktur i så fall inte sammanbinder två delgrafer eftersom de har en contig emellan sig som verkar ha mycket brus i dess mitt. Kanske kan detta göras i en sökning, eller som i ett andra steg. 

## Egenskaper och problem med data

För genomföra uppgiften så måste data rensas innan den faktiska analysen av olika contiger och deras kopplingar till varandra analyseras. Det ursprungliga datasetet är på 64,1 miljoner rader och 11,4 miljoner contiger så en reducering är också önskad för att göra analysen hanterlig. Mycket av detta sker med UNIX-verktyg.

### Icke destruktiv datareducering

Allra först så kan en icke destruktiv rensning göras. Vid en granskning så visar det sig t.ex. att vissa rader upprepas med exakt samma data, vilka kan tas bort utan att reducera mängden information. Detta görs enkelt med programmet `uniq`, detta ger en beskedlig minskning av data med 14 tusen observationer.
Det finns fler rader som innehåller samma information men, då utan att raderna är identiska. Det sker om två observationer för samma överlappning görs men där ordningen dem emellan är spegelvänd.
Detta kan korrigeras genom att ordningen på kolumnerna i raderna standardiseras med `awk`. Därefter sorteras data med `sort` för att till sist reduceras med `uniq`. Detta ger ingen större minskning, men helt unika dataobservationer.
Efter den icke destruktiva datareduceringen så innehåller datasetet `64042260` observationer samt `11393435` contiger och beräkningar i avsnitten nedan görs på detta.

### Ytterligare datareducering

Ytterligare reducering av data sker utifrån datas beskaffenhet är till syfte att ta bort onödig och överflödig information för att minska datamängden och förenkla senare dataanalys.
Hur reduceringen sker påverkar också den senare grafanalysen som diskuteras senare.
Om datareducering sker seriellt så kan ett steg påverka vilka observationer som senare tas bort.
Så en väg är att istället exportera listor på contiger eller överlappningar som man vill behålla eller kasta för att sedan göra denna reduktion på ursprunglig data. Ett annat sätt är att lagra vissa koncept nedan som grafinformation eller låta graffunktioner/metoder beräkna dessa. Det är nog dock bra att i hög utsträckning göra beräkningar innan och skicka med dem som argument till hörn och kanter så att algoritmerna kan fokusera på att finna delgrafer.

Nedan presenteras var för sig ett antal koncept och idéer om hur detta kan göras, och sedan följer en diskussion om hur och i vilken ordning det bäst genomförs.

#### Helt överlappade contiger

Om man undersöker data så finner man överlappningar där den ena mindre contigen helt ryms inom sekvensen hos den andra.

> **Illustration av hur en contig helt överlappar en annan contig** 
> ```
> C1 :  [~~{4~~~~10}~~] |12|%.f
> C2 :     {0~~~~~6}    | 6|/Rx
> ```
> Som det kan ses i den undre contigen C2 så börjar överlappningen på position 0, och slutpositionen 6 är den samma som längden.

Detta innebär att den kortare contigen inte tillför något data som inte den längre contigen redan innehåller. Utifrån det resonemanget så kan denna observation kastas. Den skulle dock kunna vara informativ om det är så att den kortare contigen innehåller överlappningar till relevanta contiger som den längre contigen saknar överlappningar till. Detta borde dock inte vara fallet i de intressanta delarna av DNA-t med hög komplexitet. En hypotes som skulle tala för att ta bort dessa observationer är att de är felaktiga matchningar av korta contiger med låg komplexitet matchat mot andra sekvenser med låg komplexitet. En enskild borttagning av dessa observationer innebär en stor minskning med 65 % till 22,4 miljoner `(22399179)` observationer på ursprunglig data. En borttagning av en observation enligt denna princip beror bara på information som ryms inom observationen. Därmed så påverkas inte den av hur data reducerats i övrigt. Borttagning kan göras med `awk` genom en villkorssats för observationer enligt illustrationen ovan.

#### Återkommande par av contiger

I datasetet så förekommer det att två contiger samtidigt förekommer i flera observationer, dvs de har inte ett unikt par av contiger. Det är inte rimligt och i dessa fall så kan högst en observation vara korrekt, och det är möjligt att någon av dessa observationer är det. Möjliga lösningar på detta skulle kunna vara att man behåller den observation som har som högst andel gemensamma positioner, eller att man hanterar detta med algoritmer den senare analysen av graferna. Det är dock möjligt att contiger som matchar på flera ställen gör det för att de har låg komplexitet, vilket skulle vara ett argument för att ta bort dem. I det ursprungliga datasetet så är det `1016616` observationer med denna egenskap och de kan tas bort med [`uniq`](http://www.thegeekstuff.com/2013/05/uniq-command-examples/). Denna status bygger dock på flera rader. En rad som med denna borttagningsmetod skulle raderas i det ursprungliga datasetet kan eventuellt bli kvar om tidigare reduktion av data  har gjort en observations par av contiger unikt.

#### Antal matchningar av contiger

* Contiger som matchar ofta har låg komplexitet och motsatt?
* Grafer?
* Histogram?
* Före och efter rensning ovan?

#### Överlappningsgrad

Vi har ursprungsdata som om den är jämt fördelad vilket påstås, täcker DNA-kedjan 3,5 ggr. Detta skulle kunna användas för en rensning. Om en summan för en contigs överlappningar är väldigt många gånger större än dess längd så är det nog sannolikt en contig som innehåller ett stort område som är monotont. Detta gäller nog framförallt korta contiger. Denna rensning måste göras på hela datasetet, så kanske då bör göras i Bash? Cata data med längd och längd på överlappning. Kollapsa data summerat på överlappning. Dela summan med längd för en ratio. Sortera. Exportera till fil. Kolla på histogram. Baserat på denna ration välj ut contig ID's som ska behållas/slängas och lagra i en fil. Rensa sedan med denna men då i ett senare steg.

#### Överlappningsregion

En tanke är att dela upp var på contigen som överlappningen sker. För att förenkla det kan man tänka sig tre fall som jag gett engelska uttryck: Det kan vara en överlappning i början på contigen (head); det kan vara en inre överlappning av en annan subcontig (inner); och det kan vara en överlappning i slutet på contigen (tail). Detta kan göras genom att ta måtten för överlappningen och jämföra med början (0) och slutet/längden på contigen. Det innebär att båda contigerna i en överlappning märks med en typ av överlappning. När det är gjort för alla overlappningar/contiger så summerar man för varje contig hur många head, inner och tailöverlappningar som den har. Dett blir då en data som tillhör hörnen i grafen.

Tanken med detta är att en region på DNA-kedjan med hög komplexitet innesluts av två regioner med låg comlexitet. Detta borde innebära att contigerna som helt ligger inom området med hög komplexitet matchas korrekt och därmed har få överlappningar. Men de contiger som passerar över in i ett område med låg monotonitet kommer att övergå till att ha väldigt mycket överlappningar. D.v.s. en slutcontig har få överlapp i änden som ansluter till grafen, men sedan väldigt många överlappningar i andra änden eller i mitten. Om det är mycket överlappningar i mitten på en contig kan det vara en contig som sammanbinder två grafer genom att vara en ände i dem båda.

Den första analysen ska göras på den ursprungliga datan innan rensning av rader. Det kan dock föras till en egen fil för separat inläsning av data till hörnen i datastrukturen.

#### Längd på contiger

-Contiger som är långa har fler matchningar? Grafer? Histogram? Före och efter rensning ovan?

#### Längd på överlappningar och utskjutande del

Det kan tänkas att överlappningar som är väldigt korta i större utsträckning skett p.g.a låg komplexitet. Långa contiger som har långa överlappningar borde vara det ideala.

#### Längd på överlappningar och utskjutande del

Missmatchningar i längden av det överlappade området mellan de två contigerna. Detta kan ske även vid en korrekt matchning, men vissa brott är på flera tusen bp. Kanske göra en rensning utifrån detta? 

## Implementering av datareducering och påverkar den fortsatta analysen

Om en reducering sker utifrån en överlappnings egenskaper som t.ex. den sker inom den ena contigen, eller längden på överlappningen, så kommer detta primärt att reducera antalet kanter. Detta kan skapa hörn utan några kanter, som om rensningen är väl utförd är önskvärd då de då inte är intressanta.
Rensning utifrån information om contiger, som till exempel dess längd eller hur många matchningar den har, så är det som att i grafen ta bort ett hörn, och därmed också alla kanter kopplade till den och då också eventuellt ännu fler hörn.

Enligt detta resonemang så är modellgrafen som vi letar efter sådan att den i sina ändar har har en contig med väldigt mycket överlappningar i den icke anslutande änden eller i mitten. Längden mellan dessa är sedan den samma oberoende vilken väg man tar. Skulle det finnas vägar med olika längden så får det hanteras på bästa sätt. Om det blir fler än två slutcontiger så kan det vara att samma övergång i monotonitet hittats på flera ställen. Då borde avståndet mellan dessa bli noll eller väldigt kort, och de bör sedan ha samma längd till contiger i andra änden. Problemet är dock när det blir fler än två slutcontiger till följd av missmatchning.

# Slask

> **Mått på data**
>
> | N              	| Ursp. 	| Första 	| Andra 	|
> |----------------	|:-----:	|:------:	|:-----:	|
> | Observationer  	|  64 M 	|  22 M  	|       	|
> | Contiger       	|  11 M 	|   8 M  	|       	|
> | Mesta contig   	| 4,4 k 	|   747  	|       	|
> | Längsta contig 	| 227 k 	| 227 k  	|       	|
> | Kortaste contig    	|  950 		|  968  	|       	|
> | Total längd    	|  70 G 	|  61 G  	|       	|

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
Samtalade med gruppen om olika strategier för hantering av data relativt analys.
Fortsatte att skriva på beskrivning av problemet samt förde in de tekniker som ännu använts för att hantera data. Förhoppningsvis kan jag imorgon förbättra de script som används för detta innan vi vi möts.
Lade till ytterligare några metoder om hur man kan hantera data. Saknas ännu bra sammanfattning av längd och matchningsförekomster.

**2017-05-26**  
Var hemma p.g.a. illamående. Jobbade ändå på med script för datahantering. Vissa funktioner hade blivit komplicerade så förenklade dem till mindre script. Fortsatt skrivit text om data och lagt in en tabell för förståelse av data. Börjat fundera på om ytterligare rensning av data kan göras med hjälp av längden på det överlappade området och när det är större brott i contigerna så att denna längd diffar stort mellan dem.

**2017-05-26**  
Fick en tanke om att en contigs längd relativt den sammanlagda längden av överlappningar kan användas för att tolka om det är en contig med stor andel monotona sekvenser. Jag kallar detta för överlappningsgrad.
Funderade på hur rensningen av data påverkar data utifrån grafanalysen och sammanfattade det i texten.
Funderar också på om en del data som nämns ovan kanske bör läggas till i M4 filen i ett visst skede, så att det sedan kan tas med in i grafanalysen istället för före dessa rensas bort.

**2017-05-28**  
Funderade mycket på problemet idag och kom på hur man genom att räkna matchningar i på olika delar av contigerna kan hitta ändarna på områdena med hög komplexitet. Har också en ide om man kan räkna ut denna statistik för hörnen i genom korsanalys över contigerna.
Har också funderat på hur detta kan införlivas i Python. Det bör göras en separat inläsning av hörnen med denna och annan information, och kanterna läggs till separat.
Har också funderat på parallellisering av programmet. Själva datainläsning borde vara enkel att göra med flera processer. Algoritmerna är svårare. Det är lätt att starta flera, men frågan är hur de ska hantera en situation där de finner en annan graf. Om en algoritm finner en komplett graf så skulle de helt enkelt kunna förenas. Frågan är dock hur två algoritmer som är aktiva och möts i ett hörn ska lösa det problemet. Det går säkert också att låta de sammanfogas och fortsätta i en egen process, men det är inte helt enkelt hur det ska lösas.

**2017-05-29**  
Rensat och förenklat i Bashscripten. Producerat information över datasetet för att kunna sortera ut observationer till körning i grafanalysen. Skrivit en Bashfunktion som i en m4-fil enbart behåller de contiger som finns i en lista.

**2017-05-30**  
Producerat fler filer till analys i graferna. Kvalitetssäkrat kod och påbörjat arbetet med enhetstester. Börjat att fundera på en huvudfunktion för hela processen. Den borde kunna skrivas rätt så kort i och med de modulära mindre programmen.

**2017-05-31**  
Huvudfunktionen är lite mer problematisk än vad jag tänkt då ordningen på urvalen kan påverka den slutliga filen. Har skrivit en funktion som kan behålla contiger som finns i en lista. Men det som är önskvärt är det motsatta, att kunna ta bort listade contiger. Dock så är det skriptet baserat på grep och det verkar göra att det hänger sig.

**2017-06-01**  
Fortsatt med huvudskriptet main.sh. Det är klart fram till den sista biten då contigerna ska rensas.

**2017-06-02**  
Trött efter tentan men skrev några fler enhetstester.

**2017-06-03**  
Har skrivit nästan hela avsnittet om bash, bara slutet klart vilket jag planerar färdigställa samtidigt som jag färdigställer main.sh.
Stort framsteg då jag lyckades skriva en funktion för att ta bort contiger som baserar sig på join istället för grep. Har hört igenom hela rensningsprocessen igen och har nu enhetstester för alla script. De har visat sig mycket händiga när jag kodade om funktioner då man lätt bara kan köra testet och se om scriptet fortfarande fungerar.