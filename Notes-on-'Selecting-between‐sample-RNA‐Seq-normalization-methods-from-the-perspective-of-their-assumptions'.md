### Reading Time
__Reading time__: 60 minutes

### Notes
- Crucial role of normalization in RNA-Seq data analysis
  - Adjusts raw data to allow for meaningful comparisons across samples
- Assumptions underpinning normalization methods
  - Discusses various normalization methods, such as TPM, RPKM, and library size adjustment, highlighting that each method is based on specific assumptions about the data (following normal, poisson distribution)
  - Incorrect assumptions leads to error in downstream analyses
- Guidance for method selection
  - Choice of normalization method depends on specific characteristics of dataset and experimental design.

### Integration in my Work
- Incorporate assumption checks of data to validate our normalization methods
  - For example, potentially normalize data if prior requires a dataset following a normal distribution
- Switch methodologies as necessary

### Citation
```{BibTeX}
@ARTICLE{Evans2018-kl,
  title     = "Selecting between-sample {RNA-Seq} normalization methods from
               the perspective of their assumptions",
  author    = "Evans, Ciaran and Hardin, Johanna and Stoebel, Daniel M",
  abstract  = "RNA-Seq is a widely used method for studying the behavior of
               genes under different biological conditions. An essential step
               in an RNA-Seq study is normalization, in which raw data are
               adjusted to account for factors that prevent direct comparison
               of expression measures. Errors in normalization can have a
               significant impact on downstream analysis, such as inflated
               false positives in differential expression analysis. An
               underemphasized feature of normalization is the assumptions on
               which the methods rely and how the validity of these assumptions
               can have a substantial impact on the performance of the methods.
               In this article, we explain how assumptions provide the link
               between raw RNA-Seq read counts and meaningful measures of gene
               expression. We examine normalization methods from the
               perspective of their assumptions, as an understanding of
               methodological assumptions is necessary for choosing methods
               appropriate for the data at hand. Furthermore, we discuss why
               normalization methods perform poorly when their assumptions are
               violated and how this causes problems in subsequent analysis. To
               analyze a biological experiment, researchers must select a
               normalization method with assumptions that are met and that
               produces a meaningful measure of expression for the given
               experiment.",
  journal   = "Brief. Bioinform.",
  publisher = "Oxford University Press (OUP)",
  volume    =  19,
  number    =  5,
  pages     = "776--792",
  month     =  sep,
  year      =  2018,
  keywords  = "RNA-Seq; assumptions; differential expression; normalization;
               spike-in control; transcriptome size",
  copyright = "https://academic.oup.com/journals/pages/open\_access/funder\_policies/chorus/standard\_publication\_model",
  language  = "en"
}
```