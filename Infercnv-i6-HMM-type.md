## Outline
- [InferCNV i6 HMM](#infercnv-i6-hmm)
    * [Calibrating CNVs residual intensity distributions via the hspike](#calibrating-cnvs-residual-intensity-distributions-via-the-hspike)
- [Posterior Probabilities for CNV States as per Bayesian Network](#posterior-probabilities-for-cnv-states-as-per-bayesian-network)
    * [Probability Plots](#probability-plots)
- [Filtering out low-probability CNVs](#filtering-out-low-probability-cnvs)
- [Diagnostic Plots and Tables](#diagnostic-plots-and-tables)
    * [Density And Trace Plots](#density-and-trace-plots)
    * [Autocorrelation plots](#autocorrelation-plots)
    * [Gelman Plots](#gelman-plots)



## InferCNV i6 HMM

The inferCNV i6 HMM is a six-state CNV model that predicts the following CNV levels:

- 0x: complete loss
- 0.5x: loss of one copy
- 1x: neutral
- 1.5x: addition of one copy
- 2x: addition of two copies
- 3x: essentially a placeholder for >2x copies but modeled as 3x.

The model structure is illustrated below:

<img src="images/infercnv_i6HMM_model.png" />

The CNV state emission probabilities are modeled based on simulated data.  Specifically, an 'insilico spike-in' data set for normal and tumor cells is simulated based on characteristics of the input normal (reference) cells, matching both the mean/variance expression intensity trend and zero-inflation properties.  Tumor cells are simulated to have chromosomal regions with CNV levels that match each of the six states.  We refer to this 'insilico spike-in' as a 'hidden spike' (or 'hspike').  The hspike data travels along with the input data throughout the inferCNV processing, mirroring the operations applied to the input data (involving normal cell subtractions and chromosome-level smoothing).  The residual expression intensities for the hspike CNV levels are used to calibrate the expression intensity distributions for each CNV state of the i6 HMM.

As in our simpler [i3 HMM](infercnv-i3-HMM-type), the HMM state emissions do not directly reflect emission probabilities from these distributions, but rather the reflect the relative likelihood of being emitted from the corresponding distribution.

Emission probabilities are computed as:

<img src="images/iHMM_emission_formula.png" width=200 />

where 'i' is the residual expression intensity, and X corresponds to the CNV state parameterization.

As in HoneyBADGER and our i3 HMM, the alternative state transition probability is fixed to 1e-6 ( 'infercnv::run(HMM_transition_prob=1e-6)' )

## Calibrating CNVs residual intensity distributions via the hspike

Our approach involving simulating the hspike for calibrating the HMM state expression intensity distributions is shown below:

<img src="images/inferCNV_i6HMM_calibration.png" />


The variance for the CNV state residual expression intensity is estimated based on the number of cells targeted for HMM prediction (ie. the sample size, or size of a predefined tumor subcluster/clonal subtype). All modeled CNV expression intensity distributions are set to the same variance (the median variance of all hspike CNV modeled intensity distributions), and assigned the mean of the corresponding hspike CNV distribution.  Emission probabilities are then computed as described above. 

## Posterior Probabilities for CNV States as per Bayesian Network

Given the identified Copy Number Variation regions from the Hidden Markov Model, a Bayesian latent mixture model is implemented to identify the posterior probabilities of alteration status in each cell and whole CNV region. This method is leveraged to combat possible miss identification by the HMM of CNVs or cells that might not be true CNVs (false positives). 

CNV regions are defined as a subset of adjacent cells and genes that are labeled by the HMM as a single, non-normal CNV state. HMM provides CNV state predictions on an individual gene basis, the multi-state Bayesian mixture model compliments the HMM predictions by providing predictions on a individual cell basis. It is presumed that a single CNV event belongs to a single state, as you cannot have an amplification or deletion of different magnitude occur simultaneously in a single event. Given this notion, multi-state Bayesian mixture model allows for the contrast in probabilities of single CNV regions belonging to each individual CNV state. By default, CNVs with a probability of being normal (represented in the model by the normal state) above a user specified threshold are relabeled as normal states. 

The Bayesian latent mixture model is written in BUGS (Bayesian Inference Using Gibbs Sampling) and implemented using the R package rJAGS for Monte Carlo Markov Chain simulations (Plummer, M. 2013). rjags preforms 1000 iterations with a burn in of 500. 


<img align="left" src="images/BayesModelGraph.png" width="350" />
<em> <b>Graphical representation of the Bayesian Network mixture model used to estimate the posterior probability of each cell containing a given CNV.</b> The node GeneExp is the likelihood of the observed gene expression data given parameters &mu;<sub>k</sub> (mean expression for CNV state k) and &tau;<sub>k</sub> (precision = 1/var for CNV state k). C and G represents the number of cells and genes respectively. &epsilon;<sub>j</sub> is the latent variable representing cell specific CNV level (state membership), and &theta; is a hyperparameter corresponding to the probability of each CNV level. Squared values are observed variables, circles correspond to random variables. The &epsilon;<sub>j</sub> (cell-specific CNV whole region state prediction) is the main target of our prediction efforts.</em>

### Probability Plots: 
By default InferCNV generates several posterior probability plots. For each predicted CNV region, the posterior probability of the entire CNV region belonging to each of the 6 states is plotted in ***cnvProbs.pdf***, along with posterior probability of each cell line belonging to each state in ***cellProbs.pdf***. The plot ***NormalProbabilities.png*** visualizes the predicted CNVs on the heat map with color intensities corresponding to the posterior probability of that CNV region not being normal (1-P(cnv=normal)).

The 6 states correspond to the following CNV events:
- State 1; 0x, complete loss. 
- State 2; 0.5x, loss of one copy.
- State 3; 1x, neutral
- State 4; 1.5x, addition of one copy
- State 5; 2x, addition of two copies
- State 6; 3x, essentially a placeholder for >2x copies but modeled as 3x.
<br>


![](images/PosteriorProbBox.png)
***Box plots showing the posterior probability of each CNV belonging to each possible state.** The arrows point to which CNV regions the box plots correspond to on the heat map.*

<img align="left" src="images/NormalProbabilities.png" width="400" />
<em> 

<br><br><br>

<b> Heat map showing the probability of each CNV being not being normal. </b> Color intensities correspond to the posterior probability between 0 and 1 of the CNV regions not being normal (1 - P(CNV=normal)). The darker the red, the greater the probability that CNV is not normal. 
<br><br><br><br><br><br><br><br>
</em>

## Filtering out low-probability CNVs

CNV regions identified by the HMM are filtered out if the CNV region's posterior probability of being normal exceeds a specified threshold. This combats possibility of miss identified CNV's by removing CNV's that are most likely to be normal and not a true CNV events. 
By default this threshold is set to 0.5, given this any CNV region that has a posterior probability of being of a normal state greater than 0.5 is relabeled as "normal" and no longer considered an identified CNV region. A threshold of 0.5 was chosen for default as it tends to be more lenient threshold. 
This threshold can be adjusted by setting the ```R BayesMaxPNormal``` argument to a value between 0 and 1 in InferCNV's "R run()" function. 
The Bayesian network latent mixture model can be completely avoided by setting ```R BayesMaxPNormal``` to 0. 

<img src="images/DifferentThresholds.png" />
<em> 
<b> The following figure shows predicted CNVs and how CNV identification changes as the normal posterior probability threshold changes. </b> The arrows indicate what threshold value is being applied in the visualization. As the threshold decreases, more CNVs are filtered out as more CNVs have normal probabilities above the new decreased threshold. The colors correspond to the level of the deletion or amplification event (states); dark blue:0x, light blue:0.5x, white:1.0x (normal), light red:1.5x, red:2.0x, dark red:3x. These CNVs come from the InferCNV example dataset. 
</em>


## Diagnostic Plots and Tables:
Several diagnostic plots and tables are created for the Bayesian network model to ensure convergence along with providing credibility intervals. By default these plots are not generated but can be by setting the option ```R diagnostic = TRUE ```.

#### Density And Trace Plots
Density and trace plots are used to help determine if the Markov chains are stable and the symmetry of the data. 
Trace plots should appear flat, this ensures that simulations are coming from a stable Markov chain. 
Because of the stochastic nature of the simulation, continuous variables should look like flat 'fuzzy caterpillars'. 
Density show the distribution of the simulated values and should appear relatively symmetrical around the mean. 

<br>

<img align="left" src="images/CellDensityTrace.png" width="350" />
<img align="left" src="images/CNVDensityTrace.png" width="320" />

<br><br><br><br><br><br><br>

#### Autocorrelation plots 
Autocorrelation plots are a way to evaluate the randomness of the data, comparing simulated values at a specific iteration to previous iterations (lags). Autocorrelation plots show the correlation coefficients, a value between 1 and -1. values around 1 and -1 show correlation while values around 0 show no correlation. 

<img src="images/AutocorrellationPlots.png" />

#### Gelman Plots 
Gelman Plots are another source for determining convergence. Gelman plots are created for each CNV state probability (theta). The black line should converge onto the horizontal line stationary at 1. 
<img src="images/GelmanPlot.png" />