# inferCNV i6 HMM 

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

Todo, show boxplots for probabilities, show PNormal heatmap



## Filtering out low-probability CNVs

Todo, value of BayesPNormal, default value = 0.5
Maybe show before/after rerunning w/ lower BayesPNormal setting
