# Installing inferCNV

If you do not already have GMD installed, as it was archived in CRAN, you can install it by running the following in R:

```
packageurl <- "https://cran.r-project.org/src/contrib/Archive/GMD/GMD_0.3.3.tar.gz"
install.packages(packageurl, repos=NULL, type="source")
````

If installing using command line, download the [latest release of InferCNV](https://github.com/broadinstitute/inferCNV/releases).
Then use the following command on command line.

```
R CMD install infercnv.tar.gz
```

If installing from directly within R, you can instead use the following command from within R.

```
library("devtools")
install_github("broadinstitute/inferCNV")
```

Alternatively, you can pull the code from github and install it like so:

```
git clone https://github.com/broadinstitute/inferCNV
cd inferCNV
R
> install.packages("./", repos=NULL, type="source")
```
