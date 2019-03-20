# Installing inferCNV

## Installing pre-requisites:

### GMD 

If you do not already have GMD installed, as it was archived in CRAN, you can install it by running the following in R:

```
packageurl <- "https://cran.r-project.org/src/contrib/Archive/GMD/GMD_0.3.3.tar.gz"
install.packages(packageurl, repos=NULL, type="source")
````
### NGHCM

To use the interactive Next Generation Clustering Heat Map, the package **infercnvNGCHM** along with **NGCHM** and **tsvio**. Try running the following from within R:

```R
devtools::install_github("broadinstitute/infercnvNGCHM")
devtools::install_github("bmbroom/tsvio")
devtools::install_github("bmbroom/NGCHMR", ref="stable")
```

## Installing inferCNV

There are several options for installing inferCNV. Choose whichever you prefer:

### Option A: Install inferCNV from the Release tar.gz file

If installing using command line, download the [latest release of InferCNV](https://github.com/broadinstitute/inferCNV/releases).
Then use the following command on command line.

```
R CMD install infercnv.tar.gz
```

### Option B: Install inferCNV from within R using devtools

If installing from directly within R, you can instead use the following command from within R.

```
library("devtools")
install_github("broadinstitute/inferCNV")
```

### Option C: Install inferCNV by pulling the code using git followed by source installation:

Alternatively, you can pull the code from github and install it like so:

```
git clone https://github.com/broadinstitute/inferCNV
cd inferCNV
R
> install.packages("./", repos=NULL, type="source")
```
