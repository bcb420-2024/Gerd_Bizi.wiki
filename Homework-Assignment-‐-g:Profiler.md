**Objective**: Document using the g:Profiler as per the homework assignment guidelines.

_Estimated time:_ 1 hour

_Time taken:_ 30 minutes

## Getting started
- First, I viewed the Bader Lab's [tutorial](https://baderlab.github.io/CBW_Pathways_2023/gprofiler-lab.html#gprofiler-lab) on using the g:Profiler. The UI was intuitive.
- I had no further questions and began working.

## Loading in Genes and Running Query
- First, I copied the [list of genes](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) and then went to the [g:Profiler](https://biit.cs.ut.ee/gprofiler/gost) site.
- I pasted the list of genes into the textbox, and checked off the following, with all other options remaining as deault:
> - Data sources: GO biological process, Reactome, and WikiPathways
> - Advanced options > Significance threshold > Benjamini-Hochberg FDR

## Answering the Assigned Questions
1. What is the top term returned in each data source?
> - GO:BP - GO:0003276, immune system process
> - REAC - REAC:R-HSA-168256, Immune System
> - WP - WP:WP2328, Allograft rejection

2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)
> - GO:BP - 2776
> - REAC - 2052
> - WP - 88

3. How many genes from our query are found in the above genesets?
> - GO:BP - 290
> - REAC - 222
> - WP - 32

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?
> It did change the result. The new top results are shown below:
> - GO:BP - GO:0019882, antigen processing and presentation
> - REAC - REAC:R-HSA-198933, Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell
> - WP - WP:WP2328, Allograft rejection (stayed the same)

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?
> Based on the top hits from this list, I predict that it's most likely an immunoreactive ovarian cancer. It's top hits are hallmarks of this kind of ovarian cancer, including antigen processing and presentation, leukocyte proliferation, T cell activation, immunoregulatory interactions, interferon signalling, and more.

6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?
> I re-ran the query with our same parameters, and nothing was found.