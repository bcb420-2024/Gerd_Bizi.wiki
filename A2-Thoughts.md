**Objective**: Document any thoughts or findings I had while working on A2

*Estimated Time*: 24 hours

*Time Taken*: 40 hours

* Even despite conversation with the course instructor regarding how to normalize data, it seems that the experimenters in the original study combined both hPSC data and patient data and normalized at the same time.
> * This is evidenced by the their PCA, where the shape of it strongly resembles my MDS plot from assignment 1
> * These facts thus lead me to normalizing the data together
> * It should be noted that the group used DeSeq2 instead of EdgeR for their analysis

* Creating the design matrix was particularly fickle. Instead of having range of values for its cells, it all becomes categorical data, with the variable being a column header, and a `1` denoting it's of that condition

* Use [@foo] for references, this took too long to figure out
* Use [section] to refer to specific section