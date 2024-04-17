### Reading Time:
_Reading time_: 90 minutes

### Notes
- Reproducible, scalable, and shareable analysis pipelines with bioinformatics workflow managers
  - Emphasis on Reproducibility
    - Essential role of workflow managers in ensuring the reproducibility of bioinformatics analyses.
  - Integration of New Technologies
    - New high-throughput tech necessitates scalable and shareable pipelines for computational analyses
- Data provenance
  - Importance of Detailed Tracking
    - Need for comprehensive tracking of data, methods, and parameters to ensure reproducibility
      - Personal note: I just had a final project in CSC311 (Intro to ML), and we saw the critical need to specify hyperparameters being used. The difference in model performance can be immense due to parameter selection.

- Portability
  - Ensuring Consistent Execution
    - Consistent execution across different computing environments by using containerization and package managers (Docker, conda/pip in python)
- Scalability
  - Handling Large-Scale Data
    - Challenge of large-scale data processing with efficient resource management and scalability features

- Re-entrancy
  - Efficient Use of Resources
    - Workflow managers improve resource efficiency by allowing pipelines to resume from the last successfully executed step instead of restarting completely
  - Graphical workflow managers
    - Point-and-click pipeline development such that non-tech people can also use the same tools
  - Workflow specifications: portability across workflow systems
    - Standardization and Flexibility to discuss the role of workflow specifications in enhancing portability and flexibility by standardizing pipeline definitions across different systems
  - Ready-to-use pipelines provide easy access to complex workflows
    - Accessibility and Best Practices to emphasize the availability of ready-to-use pipelines that adhere to best practices, making advanced analyses accessible to a broader range of users.

### Integration into Our Own Findings:
- Utilize community-shared pipelines to accelerate analyses
- Track all computational steps and parameters to enhance the transparency and reproducibility of our results

### Citation
```{BibTeX}
@ARTICLE{Wratten2021-iq,
  title     = "Reproducible, scalable, and shareable analysis pipelines with
               bioinformatics workflow managers",
  author    = "Wratten, Laura and Wilm, Andreas and G{\"o}ke, Jonathan",
  abstract  = "The rapid growth of high-throughput technologies has transformed
               biomedical research. With the increasing amount and complexity
               of data, scalability and reproducibility have become essential
               not just for experiments, but also for computational analysis.
               However, transforming data into information involves running a
               large number of tools, optimizing parameters, and integrating
               dynamically changing reference data. Workflow managers were
               developed in response to such challenges. They simplify pipeline
               development, optimize resource usage, handle software
               installation and versions, and run on different compute
               platforms, enabling workflow portability and sharing. In this
               Perspective, we highlight key features of workflow managers,
               compare commonly used approaches for bioinformatics workflows,
               and provide a guide for computational and noncomputational
               users. We outline community-curated pipeline initiatives that
               enable novice and experienced users to perform complex,
               best-practice analyses without having to manually assemble
               workflows. In sum, we illustrate how workflow managers
               contribute to making computational analysis in biomedical
               research shareable, scalable, and reproducible.",
  journal   = "Nat. Methods",
  publisher = "Springer Science and Business Media LLC",
  volume    =  18,
  number    =  10,
  pages     = "1161--1168",
  month     =  oct,
  year      =  2021,
  language  = "en"
}
```
