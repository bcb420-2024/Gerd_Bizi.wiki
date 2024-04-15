* Lots of issues running fgsea
> * [This issue](https://github.com/ctlab/fgsea/issues/151#issue-2225837844) on the the fgsea repo describes an infinite hang that occurred for me multiple times
> > * It turns out that just re-running the analysis can randomly make it work
> > * I hypothesize that there might be some sort of randomization that their implementation of gsea uses that causes some infinite looping error
> * As a result of using fgsea instead of the recommended gsea, I used the instructor's, Ruth Isserlin, [provided function](https://q.utoronto.ca/courses/336715/discussion_topics/2453769) on Quercus to re-format the result of the gsea analysis for the cytoscape pipeline
