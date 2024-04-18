### Reading Time
__Reading time__: 60 minutes

### Notes
- Reproducible benchmarking of enrichment methods focussing on
  - Applicability
  - Gene set prioritization
  - Detection of biological processes
- Curated 75 expression datasets across 42 human diseases
- Details about ORA and GSEA


### Integration in my Work
- We use the most up-to-date annotations from g:Profiler

### Citation
```{BibTeX}
@ARTICLE{Geistlinger2021-ga,
  title     = "Toward a gold standard for benchmarking gene set enrichment
               analysis",
  author    = "Geistlinger, Ludwig and Csaba, Gergely and Santarelli, Mara and
               Ramos, Marcel and Schiffer, Lucas and Turaga, Nitesh and Law,
               Charity and Davis, Sean and Carey, Vincent and Morgan, Martin
               and Zimmer, Ralf and Waldron, Levi",
  abstract  = "MOTIVATION: Although gene set enrichment analysis has become an
               integral part of high-throughput gene expression data analysis,
               the assessment of enrichment methods remains rudimentary and ad
               hoc. In the absence of suitable gold standards, evaluations are
               commonly restricted to selected datasets and biological
               reasoning on the relevance of resulting enriched gene sets.
               RESULTS: We develop an extensible framework for reproducible
               benchmarking of enrichment methods based on defined criteria for
               applicability, gene set prioritization and detection of relevant
               processes. This framework incorporates a curated compendium of
               75 expression datasets investigating 42 human diseases. The
               compendium features microarray and RNA-seq measurements, and
               each dataset is associated with a precompiled GO/KEGG relevance
               ranking for the corresponding disease under investigation. We
               perform a comprehensive assessment of 10 major enrichment
               methods, identifying significant differences in runtime and
               applicability to RNA-seq data, fraction of enriched gene sets
               depending on the null hypothesis tested and recovery of the
               predefined relevance rankings. We make practical recommendations
               on how methods originally developed for microarray data can
               efficiently be applied to RNA-seq data, how to interpret results
               depending on the type of gene set test conducted and which
               methods are best suited to effectively prioritize gene sets with
               high phenotype relevance. AVAILABILITY:
               http://bioconductor.org/packages/GSEABenchmarkeR. CONTACT:
               ludwig.geistlinger@sph.cuny.edu.",
  journal   = "Brief. Bioinform.",
  publisher = "Oxford University Press (OUP)",
  volume    =  22,
  number    =  1,
  pages     = "545--556",
  month     =  jan,
  year      =  2021,
  keywords  = "RNA-seq; gene expression data; gene set analysis; microarray;
               pathway analysis",
  copyright = "http://creativecommons.org/licenses/by/4.0/",
  language  = "en"
}
```