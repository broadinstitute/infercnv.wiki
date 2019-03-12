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

