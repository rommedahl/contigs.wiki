## 24.5

Sätter mig in i problemet, läser om textsökning
Diskuterar problemet med gruppen. Skapar en datafil med 10 000 rader för att vi ska kunna testa idéer på en mindre datamängd. Börjar använda git. 

Vi kom fram till att vi vill försöka hitta de områden som innehåller kromosomer. Vi funderade på vad som utmärker en intressant region kontra ointressanta områden. 

Vi funderar på hur lösningar eventuellt kan se ut. Vi diskuterade grafer som representerar delproblem och om det är möjligt att rensa ut alla onödiga contigs så att vi kan representera hela genomet med contiger som endast har ett överlapp i var ände. 

Slutligen diskuterade vi hur vi ska samarbeta på bästa sätt, på plats och via github.


## 25.5

Vi diskuterar olika sätt att filtrera datamängden. Magnus och jag fokuserar på att först sortera data efter hur många overlap som finns för en contig. Vår hypotes är att contiger med väldigt många overlap är ointressanta och att vi vill bevara contiger med få overlap. 

Scriptet nedan räknar hur många overlaps var enskild contig hör

    cat overlaps.m4 | uniq | awk '{OFS="n"};{print $1,$2}' | sort | uniq -c | sort -nr | awk '{print $1"    "$2}' > overlaps.freq.txt

Vi funderar på hur vi kan visualisera den data vi får. Kan vi minska dataunderlaget på ett rimligt sätt?

https://stats.stackexchange.com/questions/7415/how-to-make-representative-sample-set-from-a-large-overall-dataset

När vi anlyserade utdatan visade sig att antalet overlaps per kontig var väldigt starkt koncentrerat runt ett och de flesta val av tröskelvärde för bortrensning av kontiger med många overlaps filtrerar bort väldigt få kontiger. Från dett kom vi fram till att detta inte var en särskilt effektiv metod.

Googlat lite allmänt på hur man kan hantera contigs. I allmänhet verkar bortsortering av korta kontiger vara bra. 

Scriptet nedan har jag använt för att sortera alla unika contiger efter längd

    cat contigs/data/sample.m4 | awk '{print $8" "$1"\n"$12" "$2}' | sort -n | uniq | awk '{print $1"    "$2}' > contiglengths.txt


Lyckades till slut skapa en fil med alla kontiger och deras längd

## 26.5
![](https://i.imgur.com/m4Ss7iJ.png)


Här kan vi se hur långa kontigerna är. Det verkar som att korta kontiger redan är bortsorterade. Jag provar att titta på samma information utifrån den redan filtrerade datan

![](https://i.imgur.com/ZLYzE3v.png)

![](https://i.imgur.com/Hu9D35H.png)

Här ser vi att korta kontiger har sorterats bort i hög grad av de bash-script vi använt för att sortera datan.


### Matematisk beskrivning av problemet

Vi kan beskriva datan som en graf där varje contig är ett hörn och ett overlap representerar en kant. På så vis kan vi hitta sammanhängande datamängder, eller delgrafer. I dess delgrafer är vi nyfikna på att rensa bort överflödig information. 

Magnus och jag börjar skriva tester för grafstrukturen samt diskutera hur vi ska använda den på vår data. Idén är att ska kanter mellen två contigs om de har ett overlap, sedan hitta diametern på de grafer som skapas och filtrera bort alla noder utom de som finns på den stig som diametern representerar. Tanken är då att vi ska få en sammanhängande serie contiger och filtrerade bort onödiga overlaps. Jag undrar mest över vad som händer när contigerna har riktning, på vilket vis bör vi ta fasta på detta i våra algoritmer och hur viktigt är det?

För att hitta denna stig kan vi använda en implementation av BFS där varje nod håller reda på sin förälder - eller den nod varifrån den upptäcktes.


### Diameteralgoritm

Avslutade dagen med att skriva en diameteralgoritm och tillhörande test. Algoritmen är probabilistisk och tar som argument ett BFS-träd som skapas vid BFS i grafen och hittar diametern på den. Algoritmen itererar över element i trädet och hittar det som är längst bort. Därefter gör den en ny BFS-sökning utifrån detta hörn och väljer på nytt det hörn som är längst bort från detta. Detta upprepas k gånger (k ges som argument av användaren, default 5). Det längsta uppmätta avståndet från proceduren sparas som diametern. Funktionen returnerar också de hörn som utgör stigen som diametern representerar

## 27.5

Vi börjar testa de sista stegen i vår plan. Vi diskuterade hur vi kan rensa datan vidare. Jag skrev en metod i grafen som räknar ut diametern på alla delgrafer till huvudgrafen och skriver ut de noder som finns på diameterns stig till filer. Varje file representerar då en partition av datan som enbart behåller de kontiger som utgör stommen av varje delgraf

Syntax för att mata in data i grafstrukturen

    cat path/to/dataset | python path/to/graph_representation.py 0 -stdin

Detta fungerar när vi kör scriptet på sample-filen, men när vi provar att köra den på huvuddatafilen dyker det upp
 
    RecursionError: maximum recursion depth exceeded

Som verkar gå igång på iteratorn för bfs-trädet. Jag kommer skriva om bfs-trädstrukturen så att den sparar varje branchpoint i en lista så att vi kan komma runt rekursionsproblemet. 


## 29.5

Ändrade iteratorn i bfs-trädet till att gå på trädet. I skrivande stund har algoritmen i en dryg timme och tuffar på bra. Den skriver kontinuerligt ut stigarna till för de olika subgraferna tillsammans med information om hur stor diametern är samt hur stor delgrafen är (detta ger ett analysverktyg för att se hur mycket som har rensats bort i varje kluster). 

Marcus skickade en fil med id på alla kontiger som aldrig täcks helt av någon annan kontig. Jag har skrivit ett bash-script för att välja ut rader från vår redan reducerade datamängd som innehåller dessa kontiger. Jag inser dock att scriptet inte kommer ge rätt resultat då vi ska spara enbart de rader där båda kontiger matchar id från listan, mitt script kollar bara om ett id finns i en rad. 

