### Reading Time
__Reading time__: 30 minutes

### Notes and Implementation
- I was having trouble using GSEA in the image provided by instructor, Ruth Isserlin, so I used her recommendation of just using fGSEA instead
- Lightweight, easy to use


### Code Conversion
Because we're plugging fGSEA into Cytoscape, we needed to re-format the output of fGSEA. I modified the instructor code to fit for multiple tests (due to how my analysis was set up). See below:

```{r Reformatting fgsea results for cytoscape}
# Code is courtesy of Ruth Isserlin, modified for multiple analyses
format_fgsea_results<- function(gsea_list, current_ranks){
  # Make new gsea list to store formatted data
  formatted_gsea_list <- list()
  
  for (analysis in names(gsea_list)) {
    current_fgsea_results <- gsea_list[analysis]
    print(current_fgsea_results)
    
    # Calculate the rank at max
    # fgsea returns the leading edge. Just need to extract the highest rank fromset to get the rank at max
    
    calculated_rank_at_max <- apply(current_fgsea_results,1,FUN=function(x){max(which(names(current_ranks) %in% unlist(x[8])))})
    
    #The last column is a comma separated list of genes that are found in the leading edge.
    gsea_results <- cbind(current_fgsea_results$pathway,
                                     current_fgsea_results$pathway,
                                     "Details",
                                     current_fgsea_results$size,
                                     current_fgsea_results$ES,
                                     current_fgsea_results$NES,
                                     current_fgsea_results$pval,
                                     current_fgsea_results$padj,
                                     0,
                                     calculated_rank_at_max,
                                     apply(current_fsea_results,
                                           1,
                                           FUN=function(x){
                                             paste(unlist(x[8]),collapse=",")}
                                           )
                          ) 
    
    colnames(gsea_results) <- c("name","description","GS details","SIZE","ES","NES","pval","padj","FWER","Rank at Max","leading edge genes")
    
    formatted_gsea_list[[analysis]] <- gsea_results
  }
  return(formatted_gsea_results)
}
```

### Citation

```{BibTeX}
@UNPUBLISHED{Korotkevich2016-yy,
  title       = "Fast gene set enrichment analysis",
  author      = "Korotkevich, Gennady and Sukhov, Vladimir and Budin, Nikolay
                 and Shpak, Boris and Artyomov, Maxim N and Sergushichev,
                 Alexey",
  abstract    = "AbstractGene set enrichment analysis (GSEA) is an ubiquitously
                 used tool for evaluating pathway enrichment in transcriptional
                 data. Typical experimental design consists in comparing two
                 conditions with several replicates using a differential gene
                 expression test followed by preranked GSEA performed against a
                 collection of hundreds and thousands of pathways. However, the
                 reference implementation of this method cannot accurately
                 estimate small P-values, which significantly limits its
                 sensitivity due to multiple hypotheses correction
                 procedure.Here we present FGSEA (Fast Gene Set Enrichment
                 Analysis) method that is able to estimate arbitrarily low GSEA
                 P-values with a high accuracy in a matter of minutes or even
                 seconds. To confirm the accuracy of the method, we also
                 developed an exact algorithm for GSEA P-values calculation for
                 integer gene-level statistics. Using the exact algorithm as a
                 reference we show that FGSEA is able to routinely estimate
                 P-values up to 10−100 with a small and predictable estimation
                 error. We systematically evaluate FGSEA on a collection of 605
                 datasets and show that FGSEA recovers much more statistically
                 significant pathways compared to other implementations.FGSEA
                 is open source and available as an R package in Bioconductor
                 (http://bioconductor.org/packages/fgsea/) and on GitHub
                 (https://github.com/ctlab/fgsea/).",
  journal     = "bioRxiv",
  institution = "bioRxiv",
  month       =  jun,
  year        =  2016
}
```