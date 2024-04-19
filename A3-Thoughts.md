### fgsea Issues
  - [This issue](https://github.com/ctlab/fgsea/issues/151#issue-2225837844) on the the fgsea repo describes an infinite hang that occurred for me multiple times
    - It turns out that just re-running the analysis can randomly make it work
    - I hypothesize that there might be some sort of randomization that their implementation of gsea uses that causes some infinite looping error
    - I kept getting errors saying:
    ```
    Warning: There were 14 pathways for which P-values were not calculated properly due to unbalanced (positive and negative) gene-level statistic values. For such pathways pval, padj, NES, log2err are set to NA. You can try to increase the value of the argument nPermSimple (for example set it nPermSimple = 10000)
    ```
      - I found that the best way to avoid this was to set `nPermSimple` to a really high number, `100000`
        - This may not be a universal fix, since I'm lucky that my machine has the capability to run that many iterations per sample in a timely manner
        - Additionally, the conditions `results_lvVS60` and `results_rvVS60` still had this warning, even with this many iterations. As a result, it was excluded from my analysis. This is unfortunate since the iPSC-derived cardiomyocytes were supposed to resemble LV CMs, so being unable to do this comparison for patient conditions using HSEA isn't ideal.
        - In the future, I'd probably try to use another GSEA software
  - As a result of using fgsea instead of the recommended gsea, I used the instructor's, Ruth Isserlin, [provided function](https://q.utoronto.ca/courses/336715/discussion_topics/2453769) on Quercus to re-format the result of the gsea analysis for the cytoscape pipeline
    - I kept using the gene_set instead of the ranks, and was getting errors for a few hours. This was fixed.

### Cytoscape Issues
- Lots of issues running Cytoscape
  - Make sure to first install the Cytoscape desktop app
  - Ensure that the cyREST app is installed in Cytoscape--it can be automatic sometimes, but this was fickle to troubleshoot
  - Once the libraries are loaded in, check for a connection
    - Since we are using a Docker image, the `base.url` has to be `http://host.docker.internal:1234/v1` rather than `http://localhost:1234/v1`
      - This caused significant issues for me