# System Nodes
The implementation is composed of the following nodes:

**RETINA:**
* _**RetinaProcess:**_ It is in charge of transduction, converting RGB images into activations of the LMS cones.
* _**BasicMotion:**_ Perform motion detection by lighting difference, creating a binary matrix with the areas where there is movement or change.

**LGN:**
* _**LGNSimpleOpponentCells:**_ Convert LMS activations to DKL color space

**V1:**
* _**V1DoubleOpponent:**_ Performs the double opponent process on the DKL matrices, obtaining the D'K'L' matrices
* _**V1SimpleCells:**_ Obtaining edges with specific orientations through convolutions with Gabor filters
* _**V1ComplexCells:**_ Obtaining the spatial invariance of the edges
* _**V1HyperComplex:**_ Obtaining the selectivity of edges with specific lengths
* _**V1BinocularSimpleCells:**_ Obtains activation of binocular simple cells
* _**V1BinocularComplexCells:**_ Obtains activation of binocular complex cells and normalized complex cells
* _**V1BinocularMergeProcess:**_ It performs a fusion of the binocular activations of different filter types.
* _**V1MotionCellsNew:**_ Detect edge movement with specific orientations, method is different compared to 2018 implementation

**V2:**
* _**V2AngularCells:**_ Obtaining angular selectivity
* _**V2CurvatureCells:**_ Specific curvature maps are obtained
* _**V2CornerMotion:**_ Obtaining the movement of corners

**V3:**
* _**V3DisparityRange:**_ Performs the relative disparity calculation

**V4:**
* _**V4SimpleShapeCells:**_ Performs simple shape selectivity, without scale invariance
* _**V4SimpleShapeScaleInv:**_ Join the simple shape patches of various scales into an activation map
* _**V4Color:**_ Assign the color labels

**MT:**
* _**MTComponentCells:**_ Merges V1 motion maps from different filter types, plus reduces resolution
* _**MTPatternCells:**_ Calculates the pattern motion, then it creates an matrix of colors to display

**MST:**
* _**MSTPolarCells:**_ Get the polar motion matrices
* _**MSTTemplateCells:**_ Not implemented

**Alert:**
* _**AlertProcess:**_ Change the sample rate or system animation with 3 alert levels

**TestAttention:**
* _**FeedbackProcess:**_ Process to test the modulation mechanism, send a modulation matrix to several matrices

# Activity diagram
This is the activity diagram where the arrows correspond to the spikes sent to small nodes
![image](https://user-images.githubusercontent.com/23487475/203215322-cc9cfc12-f045-4aa8-b835-455d82df9aa7.png)


# Packacke diagram

The system package diagram is as follows

![image](https://user-images.githubusercontent.com/23487475/203017365-fe271d86-b087-4d19-aed2-eff7fffb990a.png)

##  SRC folder structure

```
├───generator
│   └───graph
├───gui
│   └───components
├───imgio
├───mapOpener
├───matrix
├───middlewareVision
│   ├───config
│   └───nodes
│       ├───External
│       └───Visual
│           ├───LGN
│           ├───MST
│           ├───MT
│           ├───Retina
│           ├───V1
│           ├───V2
│           ├───V3
│           └───V4
├───MiniPrograms
├───spike
├───utils
│   └───filters
└───VisualMemory
    ├───LGNCells
    ├───MSTCells
    ├───MTCells
    ├───V1Cells
    ├───V2Cells
    ├───V3Cells
    └───V4Cells
```





