# inferCNV HMM based CNV Prediction methods

We currently support two models for HMM-based CNV prediction, what we refer to as the i3 and i6 models.  These are set in the 'infercnv::run()' as HMM_type='i3' or HMM_type='i6' (i6 is default). Each method operates on the 'preliminary infercnv object' which has been processed through the [standard inferCNV processing routines](Running-InferCNV), involving subtraction of signal corresponding to 'normal (reference)' cells and smoothing operations.

- [i3 HMM](infercnv-i3-HMM-type): a three-state CNV model representing deletion, neutral, and amplification states.  This is very similar to the three-state model used by [HoneyBADGER](https://github.com/JEFworks/HoneyBADGER). This method leverages characteristics of the tumor cells residual expression intensities under the assumption that most signal corresponds to 'normal' and outlier intensities correspond to CNV.

- [i6 HMM](infercnv-i6-HMM-type): a six-state CNV model that predicts the following CNV levels:
    - 0x: complete loss
    - 0.5x: loss of one copy
    - 1x: neutral
    - 1.5x: addition of one copy
    - 2x: addition of two copies
    - 3x: essentially a placeholder for >2x copies but modeled as 3x.

The i6 HMM uses characteristics of the normal (reference) cells to generate an 'in silico spike-in' of single cell expression data containing varying levels of CNV that match the above six states.  This 'in silico spike-in' data progresses through the inferCNV processing steps along with the input data, and the resulting 'in silico spike-in' residual expression intensities are used to calibrate the HMM emission states for each of the corresponding CNV levels.  

Additionally, predicted CNV regions are further analyzed using a Bayesian Network (similar to [HoneyBADGER](https://github.com/JEFworks/HoneyBADGER) but with modifications) to compute the posterior probability of that CNV region belonging to a given state for each cell.  CNV regions with mean posterior probabilities of being normal (no CNV) that are above a maximum threshold are removed as likely false positive predictions.

Click the [i3 HMM](infercnv-i3-HMM-type) or [i6 HMM](infercnv-i6-HMM-type) links for more specific details for each method.

## CNV region prediction reports

CNV region reports are provided in the following files:

-  '*.pred_cnv_regions.dat' : summary containing the CNV region coordinates, state assignments, and cell groupings.  

The formatting is like so:

```
cell_group_name                         cnv_name        state   chr     start   end
malignant_MGH36.malignant_MGH36_s1      chr1-region_1   1       chr1    14363   6674667
malignant_MGH36.malignant_MGH36_s1      chr1-region_2   0.5     chr1    6684926 120935937
malignant_MGH36.malignant_MGH36_s1      chr1-region_3   1       chr1    121107124       151222012
malignant_MGH36.malignant_MGH36_s1      chr1-region_4   1.5     chr1    151227179       156629324
malignant_MGH36.malignant_MGH36_s1      chr1-region_5   1       chr1    156691683       249143716
malignant_MGH36.malignant_MGH36_s1      chr2-region_6   1       chr2    217730  242708231
malignant_MGH36.malignant_MGH36_s1      chr3-region_7   1.5     chr3    3168600 11599139
```
