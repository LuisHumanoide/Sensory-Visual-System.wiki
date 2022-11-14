# System Nodes
The implementation is composed of the following nodes:

**RETINA:**
* RetinaProcess: It is in charge of transduction, converting RGB images into activations of the LMS cones.
* BasicMotion: Perform motion detection by lighting difference, creating a binary matrix with the areas where there is movement or change.

**LGN:**
* LGNSimpleOpponentCells: Convert LMS activations to DKL color space

**V1:**
* V1DoubleOpponent: Performs the double opponent process on the DKL matrices, obtaining the D'K'L' matrices
* V1SimpleCells
* V1ComplexCells
* V1HyperComplex
* V1BinocularSimpleCells
* V1BinocularComplexCells
* V1BinocularMergeProcess

**V2:**
* V2AngularCells
* V2CurvatureCells
* V2CornerMotion

**V3:**
* V3DisparityRange

**V4:**
* V4SimpleShapeCells
* V4SimpleShapeScaleInv
* V4Color

**MT:**
* MTComponentCells
* MTPatternCells

**MST:**
* MSTPolarCells
* MSTTemplateCells

**Alert:**
* MTComponentCells
* MTPatternCells

**TestAttention:**
* FeedbackProcess
