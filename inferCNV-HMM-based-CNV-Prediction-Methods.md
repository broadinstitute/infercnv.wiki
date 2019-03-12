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

