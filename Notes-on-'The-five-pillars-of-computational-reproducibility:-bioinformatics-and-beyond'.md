### Reading Time

_Reading Time_: 1 hour

### Notes
- Proposed framework includes:
  - Literate programming
    - Write code that is readable by humans and executable by machines, like Jupyter and R Notebooks
  - Code version control
    - Using version control software like git and platforms like GitHub to maintain version history and facilitate collaboration
  - Compute environment control
    - Use platforms like Docker to package code
  - Persistent data sharing
    - Maintain stable and persistent repos for data sharing
  - Thorough documentation
    - Detailed documentation of methodologies and workflows to clarify the research process and facilitate reproducibility
- Challenges with current practices
  - Example at Duke where gene therapy trials were halted due to corrupt data
- Broader implications for science
  - Enhancing reproducibility is a fundamental aspect of maintaining both public trust and advancing scientific knowledge

### Integration into my Workflow
- Adopt the pillars
- Use the provided Docker image and if I ever extend the image, make sure to package that with any assignment submission
- Upload datasets and where they were found

### Citation
```{BibTeX}
@ARTICLE{Ziemann2023-ah,
  title     = "The five pillars of computational reproducibility:
               bioinformatics and beyond",
  author    = "Ziemann, Mark and Poulain, Pierre and Bora, Anusuiya",
  abstract  = "Computational reproducibility is a simple premise in theory, but
               is difficult to achieve in practice. Building upon past efforts
               and proposals to maximize reproducibility and rigor in
               bioinformatics, we present a framework called the five pillars
               of reproducible computational research. These include (1)
               literate programming, (2) code version control and sharing, (3)
               compute environment control, (4) persistent data sharing and (5)
               documentation. These practices will ensure that computational
               research work can be reproduced quickly and easily, long into
               the future. This guide is designed for bioinformatics data
               analysts and bioinformaticians in training, but should be
               relevant to other domains of study.",
  journal   = "Brief. Bioinform.",
  publisher = "Oxford University Press (OUP)",
  volume    =  24,
  number    =  6,
  month     =  sep,
  year      =  2023,
  keywords  = "bioinformatics; computational research; reproducibility;
               research best practices",
  copyright = "https://creativecommons.org/licenses/by/4.0/",
  language  = "en"
}
```
