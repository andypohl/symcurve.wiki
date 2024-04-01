### FASTA reading
In terms of reading FASTA input, there are two candidates:
* [needletail](https://github.com/onecodex/needletail)
* [noodles-fasta](https://github.com/zaeleus/noodles)

Right now I'm leaning towards noodles-fasta, because there's an async reader and who knows maybe the indexed reader could be useful too.  

### Output writing
The choice of output could be [Wiggle](https://genome.ucsc.edu/goldenPath/help/wiggle.html). [BedGraph](https://genome.ucsc.edu/goldenPath/help/bedgraph.html) isn't a good choice because it's better for sparse signal, and symcurve will be quite dense. [D4](https://github.com/38/d4-format) was promising but it doesn't appear to be a maintained project anymore.  [bigWig](https://genome.ucsc.edu/goldenPath/help/bigWig.html) is a good way to go and there seems to be a good lib for this called [bigtools](https://github.com/jackh726/bigtools/tree/master).