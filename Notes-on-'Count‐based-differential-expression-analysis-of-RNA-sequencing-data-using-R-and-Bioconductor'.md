### Reading Time
__Reading time__: 120 minutes

### Notes
- Using DESeq2 and edgeR for identifying
- Workflow
  - QC checks
    - Tools like FastQC to generate reports that highlight issues like:
      - Poor quality score
      - Presence of adaptors
  - Read trimming and filtering
    - Trim/filter adaptors, low-quality bases, contaminants
  - Aligning reads to reference genome
    - Use splice-aware aligner like:
      - STAR
      - TopHat
      - HISAT2
  - Post-alignment QC
  - Quantifying expression
    - Counting reads that map to known genes or transcripts
    - Tools like HTSeq
  - Normalization
  - Statistical modeling
    - Negative binomial distribution comes up often
  - Interpretation
  - Downstream analyses
    - Understand DGEs with tools like GOseq or GSEA to find processes, pathways, and functions associated with the DGEs
- Comparing edgeR to DESeq
  - DESeq is conservative in estimating dispersion
  - edgeR is flexible in modelling and has great efficiency for larger datasets
- QC and batch effects
  - Use visual assessments like PCA and MDS plots
- Emphasize modularity in design


### Integration in my Work
- Standardize workflow to improve usability

### Citation
```{BibTeX}
@ARTICLE{Anders2013-ck,
  title     = "Count-based differential expression analysis of {RNA} sequencing
               data using {R} and Bioconductor",
  author    = "Anders, Simon and McCarthy, Davis J and Chen, Yunshun and
               Okoniewski, Michal and Smyth, Gordon K and Huber, Wolfgang and
               Robinson, Mark D",
  abstract  = "RNA sequencing (RNA-seq) has been rapidly adopted for the
               profiling of transcriptomes in many areas of biology, including
               studies into gene regulation, development and disease. Of
               particular interest is the discovery of differentially expressed
               genes across different conditions (e.g., tissues, perturbations)
               while optionally adjusting for other systematic factors that
               affect the data-collection process. There are a number of subtle
               yet crucial aspects of these analyses, such as read counting,
               appropriate treatment of biological variability, quality control
               checks and appropriate setup of statistical modeling. Several
               variations have been presented in the literature, and there is a
               need for guidance on current best practices. This protocol
               presents a state-of-the-art computational and statistical
               RNA-seq differential expression analysis workflow largely based
               on the free open-source R language and Bioconductor software
               and, in particular, on two widely used tools, DESeq and edgeR.
               Hands-on time for typical small experiments (e.g., 4-10 samples)
               can be <1 h, with computation time <1 d using a standard desktop
               PC.",
  journal   = "Nat. Protoc.",
  publisher = "Springer Science and Business Media LLC",
  volume    =  8,
  number    =  9,
  pages     = "1765--1786",
  month     =  sep,
  year      =  2013,
  language  = "en"
}
```