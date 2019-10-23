### To find out the differentially expressed transcripts between the wildtype and mutant of the given 3 samples each 

**Introduction**

Transcripts from wildtype and Mutants may express differently at different levels. They could be due to various factors.To find the differentially expressed transcripts, we need to download the basic library packages and customise the salmon to obtain the differentially expressed transcripts. \
Done using the following: \
* As transcripts could be many and would arise from one gene, it would be nice to associate it to a gene, so we could have a count table easily.
* After creating a vector to the quantification files, the samples have been read and analysed accordingly to associate the transcripts with gene-ID for summary at gene-level. We try to load data for tximport. \

To remember that there are two kinds of data available. One is the extdata having the annotation files and the other are the Test data(which we have at the moment) and we integrate them into R studio. Any information on the code is given [here](https://github.com/shrijas/UjjwalNeogiLab/blob/master/Code/Assignment1.Rmd). \


