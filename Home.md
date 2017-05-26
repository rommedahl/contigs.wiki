## Möte 26.5

Möte med inriktning på hur vi kan gå vidare utifrån vår sorterade data. Vi började med att på nytt läsa igenom projektbeskrivelsen och sållade fram den väsentligate informationen

- Identifying sets of overlapping contigs using graph algorithms
- Describe the data mathematically
- Software to partition data guided by mathematical description

Och även nyckelinformationen

- Due to low-complexity regions there are a large number of false overlaps.

### Diskussion

I mötet började vi titta på hur vi kan vi ska använda grafer för att dela upp datan och analysera de olik partitionerna. Då vi har sett at det är vanligt att contiger har få och ofta bar en overlap så misstänker vi att vi kommer att få många partitioner av datan. 

Två saker vi funderade på är huruvida storleken på en delgraf säger något om contigerna innhållna i den. Vår hypotes är att stora delgrafer kan vara ett reultat av många falska överlapp och därför är mindre intressanta. Vi funderade också på vad betydelsen av ration storlek/diameter. Om grafen är stor i förhållande till diametern misstänker vi också att det tyder på många överlapp i området och mindre intressant data

### Hur går vi vidare

Nästa steg är att börja försöka mata in data i graferna för att lista ut hur våra datastrukturer hanterar stora mängder data. Vi vill också veta hur eventuella delgrafer ser ut, hur stora/små är de, hur många, allt som kan ge underlag för vidare analys. 

Vi tänker också titta igenom kurslitteraturen för att hitta ledtrådar till hur vi kan bäst använda grafer. 

### Random punkter att tänka på / göra

1. Alla gruppmedlemmar bör göra lite av varje.
2. Vi skulle kunna läsa igenom kapitlena om grafer i MIT boken för inspiration etc