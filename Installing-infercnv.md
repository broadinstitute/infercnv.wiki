# Installing inferCNV

## Installing pre-requisites:

<!--
### JAGS & rjags 

In order to run infercnv, **JAGS** (Just Another Gibbs Sampler) along with the R package **rjags** must be installed. 
-->

### JAGS 

In order to run infercnv, **JAGS** (Just Another Gibbs Sampler) must be installed.

#### Install JAGS
Install the [JAGS](https://sourceforge.net/projects/mcmc-jags/files/JAGS/4.x/) package.  This can be installed for Mac, Windows, or Linux. Be sure to download and install the corresponding package matching your OS.

<!--
#### 2. Install rjags

rjags is a way for R to communicate with JAGS for the Gibbs sampling process, and can be installed preforming the following in R: 
```R
install.packages("rjags")
```
-->

# Installing infercnv

There are several options for installing inferCNV. Choose whichever you prefer:

### Option A: Install infercnv from BioConductor (preferred)
From within R, run the following:
```
if (!requireNamespace("BiocManager", quietly = TRUE))
     install.packages("BiocManager")
BiocManager::install("infercnv")
```


#### Option B: Install infercnv from the Release tar.gz file

If installing using command line, download the [latest release of InferCNV](https://github.com/broadinstitute/inferCNV/releases).
Then use the following command on command line.

```
R CMD install infercnv.tar.gz
```

#### Option C: Install infercnv from within R using devtools

If installing from directly within R, you can instead use the following command from within R.

```
library("devtools")
devtools::install_github("broadinstitute/infercnv", ref="RELEASE_3_9")
```

#### Option D: Install inferCNV by pulling the code using git followed by source installation:

Alternatively, you can pull the code from github and install it like so:

```
git clone https://github.com/broadinstitute/infercnv
cd infercnv
R
> install.packages("./", repos=NULL, type="source")
```


