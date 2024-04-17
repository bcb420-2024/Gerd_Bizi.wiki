**Objective**: Document any thoughts or findings I had while working on A1

__Estimated Time__: 24 hours

__Time Taken__: 36 hours

- Most of what I wanted to write for A1 was included in the assignment itself.
- It took far longer than I anticipated due to illness, and then trying to reason with the fact that I needed to take the entire SuperSeries, not just the SubSeries that I previously picked.
- It's easier to load in information from the GEO using the GEO2R protocol than others, I found.
- I used the newer HGNC library rather than biomaRt, it was more natural to do this since I had more entrez_ids, the native way genes were tagged, than Ensemble_ids
- I feel a little suspect about normalization of everything in one massive matrix. Perhaps normalizing the stem cells samples and then the patient samples, independently, would have been better.
knitr makes much nicer tables than just printing out a df, and especially a matrix.
- I wanted to use violin plots instead of box plots for this data, but I found that it was far more difficult to get ggplot2 working, and went back to box plots. Additionally, the spread was high that it ruined the point of visualization. Perhaps trimming more at the ends could have made violin plots more viable, since violin plots are appreciated as more information-rich than box plots.