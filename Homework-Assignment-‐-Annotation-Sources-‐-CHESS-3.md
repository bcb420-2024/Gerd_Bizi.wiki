**Objective**: Here, I found the **CHESS3** dataset, and I will talk about it below.

*Estimated Time*: 1 hour

*Time Taken*: 30 minutes

## Why did I pick this dataset?
I'm always interested in trying to related protein structure into my analyses, and seeing that AlphaFold predictions are used with this dataset made me choose it.

## Answers to questions
1. What sort of data is it? What sort of information does it offer us?
> CHESS 3 catalogs human transcript data from RNASeq experiments. It takes the gene annotations from RefSeq, GENCODE, and MANE and 'augments' them such that they also include structural predictions in their annotations. The new version of CHESS, CHESS3 specifically filters out for non-functional isoforms of proteins such that downstream analysis is 'cleaner'.

2. When and where was it published? Was it published?
> The [paper for the original CHESS dataset](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-018-1590-2) was published on November 18, 2018.
> The [paper for CHESS 3](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-023-03088-4#:~:text=CHESS%203%20represents%20an%20improved,new%20protein%20structure%20prediction%20methods.) was published on October 30, 2023.

3. Is this annotation set updated regularly or is it a static source?
> It seems to be updated around every year or two, shown by their [release page](https://ccb.jhu.edu/chess/index.shtml?t=release).

4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)
> All versions of CHESS, including CHESS 3.0.1 can be found at this [link](https://ccb.jhu.edu/chess/index.shtml?t=release).

5. How is the data formatted and released? Does it exist in some sort of standard file format?
> GFFs and GTFs files were mainly used to store gene annotations, while proteins were stored in the FASTA file format. For mapping to RefSeq, GENCODE, and MANE, mapfiles were used.

6. What identifiers are associated with these annotations?
> Genes have their own identifiers, such as `CHS.1.1`, but they also have mappings to other identifiers for the other aforementioned databases.