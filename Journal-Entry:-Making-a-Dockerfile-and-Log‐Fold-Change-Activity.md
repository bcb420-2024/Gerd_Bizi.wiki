This entry will document making a Dockerfile and the associated activity.
The accompanying code can be found [here](https://github.com/bcb420-2024/Gerd_Bizi/tree/main/docker_homework).

_Time taken:_ 45 minutes

## Making a Dockerfile
- I looked up how to pull from a docker file using the `FROM` command
- I then made my own Dockerfile based on Ruth Isserlin's file, adding `DESeq2`, `pheatmap`, and `enrichplot`
- I learned that `8787` is the supposed default port for RStudio, and when I tried connecting to other ports, it didn't work for some reason
- I learned that without specifying the calling command, the Dockerfile should just be called `Dockerfile`

## Associated activity
- I made the random matrix with integers up to 100
- I tried getting fold change with both `DESeq2` and manually computing, and found that they had different results
- This is likely because `DESeq2` uses its negative binomial distribution to come up with its predictions.