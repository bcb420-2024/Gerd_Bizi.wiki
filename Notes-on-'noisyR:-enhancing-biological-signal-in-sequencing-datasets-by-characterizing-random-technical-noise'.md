### Reading Time
__Reading time__: 120 minutes

### Notes
- Tool to enhance biological signal by filtering out noise
- Assesses variation in signal distribution across samples and replicates
  - Uses a noise filtering algorithm
  - Calculates thresholds specific for each sample
- Effective for bulk and sc analyses
- Leads to more consistent predictions in DE, enrichment, and gene regulatory network inference
- Can be applied to count matrices and sequencing data

### Integration in my Work
- This could be used before or after the normalization step, to filter for biological noise immediately
  - Alas, finding this tool came too late into my projects, and I've elected not to use it

```{BibTeX}
@ARTICLE{Moutsopoulos2021-ep,
  title     = "noisyR: enhancing biological signal in sequencing datasets by
               characterizing random technical noise",
  author    = "Moutsopoulos, Ilias and Maischak, Lukas and Lauzikaite, Elze and
               Vasquez Urbina, Sergio A and Williams, Eleanor C and Drost,
               Hajk-Georg and Mohorianu, Irina I",
  abstract  = "High-throughput sequencing enables an unprecedented resolution
               in transcript quantification, at the cost of magnifying the
               impact of technical noise. The consistent reduction of random
               background noise to capture functionally meaningful biological
               signals is still challenging. Intrinsic sequencing variability
               introducing low-level expression variations can obscure patterns
               in downstream analyses. We introduce noisyR, a comprehensive
               noise filter to assess the variation in signal distribution and
               achieve an optimal information-consistency across replicates and
               samples; this selection also facilitates meaningful pattern
               recognition outside the background-noise range. noisyR is
               applicable to count matrices and sequencing data; it outputs
               sample-specific signal/noise thresholds and filtered expression
               matrices. We exemplify the effects of minimizing technical noise
               on several datasets, across various sequencing assays: coding,
               non-coding RNAs and interactions, at bulk and single-cell level.
               An immediate consequence of filtering out noise is the
               convergence of predictions (differential-expression calls,
               enrichment analyses and inference of gene regulatory networks)
               across different approaches.",
  journal   = "Nucleic Acids Res.",
  publisher = "Oxford University Press (OUP)",
  volume    =  49,
  number    =  14,
  pages     = "e83",
  month     =  aug,
  year      =  2021,
  copyright = "http://creativecommons.org/licenses/by/4.0/",
  language  = "en"
}
```