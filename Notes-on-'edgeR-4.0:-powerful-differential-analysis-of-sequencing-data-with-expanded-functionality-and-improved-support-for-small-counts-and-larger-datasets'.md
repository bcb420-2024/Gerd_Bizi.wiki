### Reading Time
__Reading time__: 90 minutes

### Notes
- Introducing edgeR 4.0
  - New improvements for:
    - Handling fractional counts
    - Enhance processing of small counts
    - Optimizations for larger datasets
- Implementation of continuous generalization of NB distribution
  - Hence fractional counts
- Revision in quasi-likelihood pipeline
- Used C++ to optimize codebase to improve speed and reduce memory usage
- New functions
  - Methylation analyses
  - Differential transcript and exon usage
  - Advanced pathway analyses
- Continue to use empirical Bayes 

### Integration in my Work
- Likely won't be using since edgeR is a part of the image we all use

### Citation
```{BibTeX}
@UNPUBLISHED{Chen2024-ag,
  title    = "edgeR 4.0: powerful differential analysis of sequencing data with
              expanded functionality and improved support for small counts and
              larger datasets",
  author   = "Chen, Yunshun and Chen, Lizhong and Lun, Aaron T L and Baldoni,
              Pedro L and Smyth, Gordon K",
  abstract = "AbstractedgeR is an R/Bioconductor software package for
              differential analyses of sequencing data in the form of read
              counts for genes or genomic features. Over the past 15 years,
              edgeR has been a popular choice for statistical analysis of data
              from sequencing technologies such as RNA-seq or ChIP-seq. edgeR
              pioneered the use of the negative binomial distribution to model
              read count data with replicates and the use of generalized linear
              models to analyse complex experimental designs. edgeR implements
              empirical Bayes moderation methods to allow reliable inference
              when the number of replicates is small. This article announces
              edgeR version 4, which includes new developments across a range
              of application areas. Infrastructure improvements include support
              for fractional counts, implementation of model fitting in C++,
              and a new statistical treatment of the quasi-likelihood pipeline
              that improves accuracy for small counts. The revised package has
              new functionality for differential methylation analysis,
              differential transcript expression, differential transcript and
              exon usage, testing relative to a fold-change threshold and
              pathway analysis. This article reviews the statistical framework
              and computational implementation of edgeR, briefly summarizing
              all the existing features and functionalities but with special
              attention to new features and those that have not been described
              previously.",
  journal  = "bioRxiv",
  month    =  jan,
  year     =  2024
}
```