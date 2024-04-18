### Reading Time
__Reading time__: 90 minutes

### Notes
- Issues with standard normalization methods
  - Fail to account for variability in gene expression levels across samples
  - Limitations of RPKM and TPM, particularly when comparing different conditions/tissues
    - Biased by composition of RNA sample
    - Normalization scale issue
    - Variability in gene length (partially addressed by TPM)
    - Ignoring external factors
    - Non-robust estimates for low expressors
- TMM addresses issues by calculating scale factors to adjust for RNA composition across different samples

### Integration in my Work
- Possibly implement TMM normalization?

### Citation
```{BibTeX}
@ARTICLE{Robinson2010-zy,
  title     = "A scaling normalization method for differential expression
               analysis of {RNA-seq} data",
  author    = "Robinson, Mark D and Oshlack, Alicia",
  abstract  = "The fine detail provided by sequencing-based transcriptome
               surveys suggests that RNA-seq is likely to become the platform
               of choice for interrogating steady state RNA. In order to
               discover biologically important changes in expression, we show
               that normalization continues to be an essential step in the
               analysis. We outline a simple and effective method for
               performing normalization and show dramatically improved results
               for inferring differential expression in simulated and publicly
               available data sets.",
  journal   = "Genome Biol.",
  publisher = "Springer Nature",
  volume    =  11,
  number    =  3,
  pages     = "R25",
  month     =  mar,
  year      =  2010,
  language  = "en"
}
```