# Installing inferCNV

## Installing pre-requisites:

### GMD 

If you do not already have GMD installed, as it was archived in CRAN, you can install it by running the following in R:

```
packageurl <- "https://cran.r-project.org/src/contrib/Archive/GMD/GMD_0.3.3.tar.gz"
install.packages(packageurl, repos=NULL, type="source")
````

### JAGS & rjags 

In order to run infercnv, **JAGS** (Just Another Gibbs Sampler) along with the R package **rjags** must be installed. [JAGS](https://sourceforge.net/projects/mcmc-jags/files/JAGS/4.x/) can be installed for both Mac and Windows. rjags is a way for R to communicate with JAGS for the Gibbs sampling process, and can be installed preforming the following in R: 
```R
install.packages("rjags")
```

### NGHCM

To use the interactive Next Generation Clustering Heat Map, the package **infercnvNGCHM** along with **NGCHM** and **tsvio**. Try running the following from within R:

```R
devtools::install_github("broadinstitute/infercnvNGCHM")
devtools::install_github("bmbroom/tsvio")
devtools::install_github("bmbroom/NGCHMR", ref="stable")
```

# Installing inferCNV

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
devtools::install_github("broadinstitute/infercnv", ref="RELEASE_0_99_4")
```

### Option C: Install inferCNV by pulling the code using git followed by source installation:

Alternatively, you can pull the code from github and install it like so:

```
git clone https://github.com/broadinstitute/inferCNV
cd inferCNV
R
> install.packages("./", repos=NULL, type="source")
```
