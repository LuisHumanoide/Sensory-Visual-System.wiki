# System Nodes
The implementation is composed of the following nodes:

**RETINA:**
* _**RetinaProcess:**_ It is in charge of transduction, converting RGB images into activations of the LMS cones.
* _**BasicMotion:**_ Perform motion detection by lighting difference, creating a binary matrix with the areas where there is movement or change.

**LGN:**
* _**LGNSimpleOpponentCells: **_Convert LMS activations to DKL color space

**V1:**
* _**V1DoubleOpponent:**_ Performs the double opponent process on the DKL matrices, obtaining the D'K'L' matrices
* _**V1SimpleCells:**_Obtaining edges with specific orientations through convolutions with Gabor filters
* _**V1ComplexCells:**_Obtaining the spatial invariance of the edges
* _**V1HyperComplex: **_Obtaining the selectivity of edges with specific lengths
* _**V1BinocularSimpleCells**_: Obtains activation of binocular simple cells
* _**V1BinocularComplexCells**_:Obtains activation of binocular complex cells and normalized complex cells
* _**V1BinocularMergeProcess**_: It performs a fusion of the binocular activations of different filter types.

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
