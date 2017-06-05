### 24 Maj, 2017

Dear notebook,
Today, so far, I've read "A Quick Guide to Organizing Computational Biology" and discussed a lil' with my teammates, and considered how to integrate Bash in our project, I have an idea that pipelining yo and from python scripts should be the main role of Bash, but this seems not to be a shared idea. 

http://journals.plos.org/ploscompbiol/article/file?id=10.1371/journal.pcbi.1000424&type=printable

We have established a common understanding of the task at hand, discussing subjects such as what does an overlap mean, what does "partition into subproblems mean", what is complexity, graph representation etc

A major question is: Can we safely assume that all overlaps are represented in the data? What is worse that we filter too much or too little? Can a certain percentage of a contig not be chromosome while the remaining percentage is? Are we to keep contigs that are only partially interesting? 

An idea for gameplan is:
1. Filter 
2. Represent as graph
3. Find component graphs
4. Only keep those vertices on the diameter of the graph and thusly create nice "stairs".

### 25th of May, 2017

Dear notebook, sorry if the vocabulary used below to describe the problem is insufficient and wrong. I am not a biologist.

Yesterday I thought some more about the graph representation and how to use it. Finding the end vertices  of the diameter of a component graph will perhaps give us the longest "stair of contigs", bound by overlaps, but it will give us the stair with the most contigs in it, which I guess isn't optimal. One thing we can do to resolve this is to use some algorithm to find the shortest path between the end-vertices of the diameter, giving us the simplest stair.

But, a major problem, I think, is that the contigs containing the endpairs of the chromosome are likely to contain some percentage of monotone sequences, elongating  the stair into uninteresting sequences.

Filtering might lose information about the number of overlaps. It is worth considering whether we can use this information before filtering, perhaps through some rough cluster analysis or similar.


#### second update

I created a python script for generating histograms from an overlapdata in bokeh:

https://ibb.co/fVdYDF
https://ibb.co/egm9na
https://ibb.co/cYxh7a

![contigs with below 20 overlaps](https://image.ibb.co/fywmYF/below_20.png)
![over 100](https://image.ibb.co/fznh7a/over_100.png)
![the whole shebang](https://image.ibb.co/gtZjLv/bokeh_plot.png)

If we filter all contigs with overlaps > 20 we lose 8 percent of contigs.

#### third update

I have created a graph class with bfs capable of importing graphs from the data. Seems to be working nicely. Needs testing and some additional functionality.

### 26 Maj, 2017

#### 1st update


The graph class can now identify component graphs and which vertices that belong to each component. I read up on pytest hand have written a test for the vertex.add_neighbour() function. Walter is also writing tests for pytest.

Working on pipeability of the two python scripts I have created so far. Usage:

    cat /path/to/file | python *scriptname* *arguments* -stdin


#### Second update
Have refactored some code in both the graph_representation and in the connection_distribution script. Fixed stdin information reading in the histogram generator. Not sure if we want to pipe to the graph representation. 

Now the graph representation python program have similar pipeability. I read through some bash scripts to understand how we filter data better. Personally I prefer have functionality bound to python scripts because of debuggability and testability and extensibility, but piping sure is concise.

### 27th of May 2017
Dear notebook, today I have spent some time reading the other team members notebooks, thinking about how we can let these notebooks constitute the foundation of a report in sharelatex. Considering whether this might constitute a good structure for the report: 

http://www.cs.ucl.ac.uk/current_students/msc_cgvi/projects/project_report_structure/

I have begun tinkering with the ShareLatex document. And I have added some errorhandling to the graph_representation.py file. I have also written some bashscripts togheter with Marcus and argued that we need a mother-script, easily configurable, coordinating the data filtering with the graph-algorithm.


### 28th of May 2017

Dear notebook, today I have mostly outlined and written on the report and discussed various programming challenges, results and strategies with my teammates. The deadline is approaching quite rapidly, and that worries me quite some.

### 29th of May 2017

Dear notebook,today I have discussed assumptions about the database and specifics about what is expected from  us with Lars Arvestad and my team. Other than that, we have discussed which filtering algorithms that is appropriate in the team and I have worked quite a bit on the report.  

### 30th of May 2017
Dear notebook, today I have worked on the report. Adding to and rewriting the text and improving the disposition and the formatting. 

### 31th May - 7th of July 
I have spent a lot of time on the report and reading up on code that others have written. We also fixed an obscure bug that only occurred on really large graphs.