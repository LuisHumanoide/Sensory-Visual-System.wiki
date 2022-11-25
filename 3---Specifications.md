# System Nodes
The middleware part of the implementation is composed of the following nodes:

**RETINA:**
It is in charge of the transduction, this retina only includes the cones (A retina with rods is a future project)
* _**RetinaProcess:**_ It is in charge of transduction, converting RGB images into activations of the LMS cones.
* _**BasicMotion:**_ Perform motion detection by lighting difference, creating a binary matrix with the areas where there is movement or change.

**LGN:**
The Lateral Geniculate Nucleus is a relay center of information in the Thalamus, it also has cells that perform the simple opponent color processes from the information provided by the retina cones.
* _**LGNSimpleOpponentCells:**_ Convert LMS activations to DKL color space. The DKL space is obtained by performing a difference of the activations of the cones where:
![image](https://user-images.githubusercontent.com/23487475/203928628-5d001948-c647-4ce7-8f68-27128c6ab136.png)


The *DKL* color space can be represented in a 3D space, as shown in the image

![image](https://user-images.githubusercontent.com/23487475/203925539-3a12a1a5-1b26-483a-ab93-11f583b7512e.png)



**V1:**
* _**V1DoubleOpponent:**_ Performs the double opponent process on the DKL matrices, obtaining the D'K'L' matrices. The double opponent performs a kind of difference of the activations D and K:

   ![image](https://user-images.githubusercontent.com/23487475/203927018-6922fd2e-6b91-4ffd-83cf-143152c7bb6e.png)

Where the activations D and K are convolved with filters 
![image](https://user-images.githubusercontent.com/23487475/203927411-74e06e28-1697-4992-9c80-3da8850b89e5.png)
 and ![image](https://user-images.githubusercontent.com/23487475/203927479-519d9fe6-b1ac-45fe-afca-fd5faf6deeb6.png)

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

##  Project structure

```
├───generator
│   │   DirectoryFrame.form
│   │   DirectoryFrame.java
│   │   Java2sAutoComboBox.java
│   │   Java2sAutoTextField.java
│   │   NodeGenerator.form
│   │   NodeGenerator.java
│   │   ProcessList.java
│   │   SmallNodeList.form
│   │   SmallNodeList.java
│   │   test.java
│   │   visualizerTest.form
│   │   visualizerTest.java
│   │
│   └───graph
│           GArea.java
│           GSmallNode.java
│           MGraph.java
│
├───gui
│   │   ActivityFrame.java
│   │   Controls.form
│   │   Controls.java
│   │   ControlsPanel.form
│   │   ControlsPanel.java
│   │   Frame.form
│   │   Frame.java
│   │   FrameActivity.java
│   │   GUI.form
│   │   GUI.java
│   │   GUIActivity.java
│   │   GUITest.form
│   │   GUITest.java
│   │   ImageSelection.java
│   │   Listener.java
│   │   RetinaPanel.java
│   │   RetinaPanel3.form
│   │   RetinaPanel3.java
│   │   ToolsJPanel.form
│   │   ToolsJPanel.java
│   │   Visualizer.java
│   │   VisualizerFrame.form
│   │   VisualizerFrame.java
│   │
│   └───components
│           DisparityPanel.form
│           DisparityPanel.java
│           ListPanel.form
│           ListPanel.java
│           VisPanel.form
│           VisPanel.java
│
├───imgio
│       RetinalImageIO.java
│       RetinalTextIO.java
│
├───mapOpener
│       ActivationMaps.java
│       AmapViewer.form
│       AmapViewer.java
│       Convertor.java
│       OpenObjectTest.java
│
├───matrix
│       ArrayMatrix.java
│       DoubleArray.java
│       FloatLabel.java
│       FloatLabelMatrix.java
│       Label.java
│       labelMatrix.java
│       matrix.java
│       MatrixSerialization.java
│       MultiChannelMatrix.java
│       SimpleCellMatrix.java
│
├───middlewareVision
│   ├───config
│   │       AreaNames.java
│   │       Init.java
│   │       XMLReader.java
│   │
│   └───nodes
│       ├───External
│       │       Alert.java
│       │       AlertFrame.form
│       │       AlertFrame.java
│       │       AlertProcess.java
│       │       AttentionTrigger.form
│       │       AttentionTrigger.java
│       │       FeedbackProccess.java
│       │       TestAttention.java
│       │
│       └───Visual
│           ├───LGN
│           │       LGN.java
│           │       LGNSimpleOpponentCells.java
│           │
│           ├───MST
│           │       MST.java
│           │       MSTPolarCells.java
│           │       MSTTemplateCells.java
│           │
│           ├───MT
│           │       MT.java
│           │       MTComponentCells.java
│           │       MTPatternCells.java
│           │
│           ├───Retina
│           │       BasicMotion.java
│           │       Retina.java
│           │       RetinaProccess.java
│           │
│           ├───V1
│           │       ReichardtMotion.java
│           │       V1.java
│           │       V1BinocularComplexCells.java
│           │       V1BinocularMergeProcess.java
│           │       V1BinocularSimpleCells.java
│           │       V1ComplexCells.java
│           │       V1DoubleOpponent.java
│           │       V1HyperComplex.java
│           │       V1MotionCells.java
│           │       V1MotionCells2.java
│           │       V1MotionCellsNew.java
│           │       V1SimpleCells.java
│           │
│           ├───V2
│           │       V2.java
│           │       V2AngularCells.java
│           │       V2CornerMotion.java
│           │       V2CurvatureCells.java
│           │
│           ├───V3
│           │       V3.java
│           │       V3DisparityRange.java
│           │
│           └───V4
│                   V4.java
│                   V4Color.java
│                   V4SimpleShapeCells.java
│                   V4SimpleShapeScaleInv.java
│
├───MiniPrograms
│       CurvatureRF.form
│       CurvatureRF.java
│       DisparityList.form
│       DisparityList.java
│       GaborFilterVisualizer.form
│       GaborFilterVisualizer.java
│       GaborList.form
│       GaborList.java
│       GaussianVisualizer.form
│       GaussianVisualizer.java
│       IoCImplementation.form
│       IoCImplementation.java
│       MotionV1Speeds.form
│       MotionV1Speeds.java
│       RF.java
│       RFGeneratorNew.form
│       RFGeneratorNew.java
│       RFlist.java
│
├───spike
│       Location.java
│       LongSpike.java
│       Modalities.java
│
├───utils
│   │   ColorUtils.java
│   │   Config.java
│   │   Convertor.java
│   │   FileUtils.java
│   │   Functions.java
│   │   layoutManager.java
│   │   MathFunctions.java
│   │   MatrixUtils.java
│   │   MotionLabelIndex.java
│   │   Msg.java
│   │   numSync.java
│   │   PairFilter.java
│   │   Scalr.java
│   │   SpecialKernels.java
│   │
│   └───filters
│           CurvatureFilter.java
│           GaborFilter.java
│
└───VisualMemory
    │   Cell.java
    │   InitCellMemory.java
    │   LabeledCells.java
    │   MotionCell.java
    │
    ├───LGNCells
    │       LGNBank.java
    │       SimpleOpponentCells.java
    │
    ├───MSTCells
    │       MSTPolar.java
    │
    ├───MTCells
    │       ComponentCells.java
    │       MTBank.java
    │       PatternCells.java
    │
    ├───V1Cells
    │       ComplexCells.java
    │       DoubleOpponentCells.java
    │       HypercomplexCells.java
    │       MotionCellsV1.java
    │       SimpleCells.java
    │       StereoscopicCells.java
    │       StereoscopicMergedCells.java
    │       V1Bank.java
    │
    ├───V2Cells
    │       AngleCells.java
    │       CornerMotionCells.java
    │       CurvatureCells.java
    │       V2Bank.java
    │
    ├───V3Cells
    │       StereoscopicRangeCells.java
    │       V3Bank.java
    │
    └───V4Cells
            GaussianFilter.java
            ScaleMergeCells.java
            SimpleShapeCells.java
            V4Bank.java
```





