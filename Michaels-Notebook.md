**Inlägg 1**

Datum: 2017-05-24

Idag klonade jag repon och satte mig in projektets problem. Vi hade ett gruppmöte där vi diskuterade data och problemformuleringar. Det viktigaste vi kom fram till var att vi kunde reducera data med de DNA-segment som helt innehölls i ett annat (givet antagande om att vi har data på alla matchningar). Vi kom även fram till att vi genom en grafstuktur kunde dela upp DNA-segmenten i grupper genom att bilda delgrafer med bfs. 


**Inlägg 2**

Datum: 2017-05-25

Idag kom vi fram till två huvudspår för den initiala datareduktionen.

Spår A: Ta bort alla rader där en contig helt innehåller den andra.

Spår B: Ta bort rader som innehåller contigs med många överlapp.

Det var oklart om man skulle använda båda spåren och i så fall vilken som skulle komma först. Vi gick vidare med att testa båda på orginaldata. Jag jobbade främst på spår A. Efter uteslutandet av helt inneslutna contigs och identiska rader, var antalet rader som återstod: 22399179 vilket innebar en reduktion på cirka två tredjedelar. 
I Spår B kom man fram till att fördelningen för antalet överlapp per contig var skev (likt en expo-fördelning). Sannolikhetsmassan var koncentrerad kring 3-5 överlapp.

**Inlägg 3**

Datum: 2017-05-26

Fördelningen för antal överlapp efter datareduktion (Spår A).
![](https://image.ibb.co/iA75Ca/bokeh_plot.png)

Inzoomad fördelning för antal överlapp efter datareduktion (Spår A)
![](https://image.ibb.co/gRGXsa/bokeh_plot_2.png)

Som vi ser har dem flesta contigerna ett överlapp i vår reducerade data. Det skulle innebära att vi sannolikt kommer få många seperata kluster i vår grafreprsentation.

**Inlägg 4**

Datum: 2017-05-26

Testat att läsa in det reducerade data på 22399179 rader med pythonscriptet: graph_representation.py. Det tog cirka 16 min att skapa en graf. Frågan är om man behöver göra mer initial reduktion. Den initiala reduktionen av data görs i princip endast för att bf-sökningarna och "klusteringen" ska var genomförbara. Den slutliga outputen kommer bestå av flera filer (kluster) som innehåller de matchningar som ligger på den kortaste vägen mellan ändpunkterna.   

**Inlägg 5**

Datum: 2017-05-27

Idag har jag skrivit ett test för funktionen graph_dictionary_creator i modulen graph_representation. Sen la jag upp en ShareLatex sida som vi ska skriva rapporten i. Vidare har vi haft ett gruppmöte. Strukturen på resultatet kommer se ut som följande:

1. Ett shellscript för datareduktion kommer finnas som förmodligen kommer bestå av tre alternativ: 'kvotreduktion' (Utveckling av tidigare spår B) ,'reduktion av helt inneslutna contigs' (tidigare spår A), 'reduktion av inneslutna contigs' (Utveckling av tidigare spår A). Närmare beskrivning av alternativen kommer.

2. Ett pythonprogram som läser in reducerad data på överlapp och skapar en graf där hörnen är contigs och kanterna är överlappen. programmet klustrar sedan data genom att först dela upp alla sammanhängande hörn i subgrafer (genom bfs) och sedan markerar de contigs som ligger på diametern. Därefter skapar programmet filer som innehåller dem markerade contigsen.


En idé är att ha en python interface interface där användaren väljer vilken initial datareduktion som ska användas. Efter användaren har valt så sätter reduktionen igång, det reducerade data pipas sedan till graphmodulen som tillslut skickar ut filerna.  


**Inlägg 6**

Datum: 2017-05-30

Ett mindre bakslag, vi kan inte använda diametern för den slutliga rensningen på grund av att alla matchningar inte existerar i data. Den slutgiltiga outputen blir således klustrena som skrivs ut till filer.

Vidare hade jag skrivit om  "write_diameter_path_to_file" funktionen så att den körde "component_diameter" funktionen med multiprocessing. Detta funkade på 10000 men gav ett rekursionsfel vid större datamängder. Eftersom component_diameter inte kommer att användas i slutprogrammet är detta inte ett problem.  

**Inlägg 7**

Datum: 2017-06-02

Dom senaste tre dagarna har jag skrivit på rapporten. Den börjar närma sig sitt slutstadium. Dom initiala filtreringsmetoderna; spår A och B är kvar. Den slutgiltiga versionen av spår A är att alla rader med contiger som är inneslutna av en eller två andra contiger tas bort. Två olika tröskelvärden för spår B ska testas (15 och 20). Tanken är att ett moderscript ska finnas där användaren ska kunna välja dels vilken filtreringsmetod som ska köras innan det pipas till grafrepresentationen som delar upp data i sammanhängande contiger och dels vilket tröskelvärde som ska användas om metod B väljs.

Det finns två tydliga invändningar till rensningsmetoderna.

**Invändning mot metod A**: Rader med contiger som bara har ett överlapp och där överlappet helt innesluter den andra contigen kommer tas bort. Detta är en oönskad konsekvens av implementeringen av filtreringsmetod A. Eftersom metoden avser att rensa bort överflödig (dubbel) information kommer borttagandet av den beskrivna raden strida mot syftet med metod A.

**Invändning mot metod B**: Antagandet om att monotona områden har många falska överlapp leder till att monotona områden borde ha fler överlapp än komplexa områden. Däremot antar vi att komplexa områden är transitiva (alla överlapp existerar) vilket förmodligen inte är fallet i de monotona. Bortsett från falska överlapp borde då komplexa områden ha fler överlapp än monotona områden.

Invändningarna kommer redas ut lite i rapporten.

Vidare skrev jag också ett bashscript som räknade ut medianen.

**Inlägg 8**

Datum: 2017-06-05

Sista finjusteringarna på rapporten har gjorts och projektet har skickats in.
   

  