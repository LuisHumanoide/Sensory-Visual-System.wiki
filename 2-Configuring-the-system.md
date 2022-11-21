# Small Nodes Startup
The user can choose which nodes or cell groups can boot; this is useful to use some subfunctions of the system and save computational resources. To perform this task, it is necessary to go to the Tools tab and click on the **Small Nodes Startup** button.

It is important to consider the sequence in which operations are performed on the system because if you activate a node that depends on the information of a disabled node, the processes of that node will not be performed.


![image](https://user-images.githubusercontent.com/23487475/202976311-eb1f4680-c5cc-4f60-b9e8-43f78182b2c3.png)

# Configuration file

In the same Tools panel, you can find the Configuration File button, which opens an XML file with settings for changing certain system configurations. The example XML configuration file is:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration>
	<!--IP CONFIG-->
	<port>54321</port>
	<ip>127.0.0.1</ip>
	<!--CAMERA-->
	<device>0</device>
	<!--ORIENTATIONS AND SIZE-->
	<GaborOrientations>4</GaborOrientations>
	<dimensions>200</dimensions>
	<motionDimensions>70</motionDimensions>
	<!--V4 COLOR-->
	<NoConcentricCircles>10</NoConcentricCircles>
	<NoRadialDivisions>10</NoRadialDivisions>
	<NoHeightDivisions>10</NoHeightDivisions>
	<!--MST RADIAL-->
	<dxExpCont>4</dxExpCont>
	<dtExpCont>1</dtExpCont>
	<dxRotation>1</dxRotation>
	<dtRotation>1</dtRotation>
</Configuration>

```

The fields in the XML file are described below:

•	**port:** Port used for receiving images through sockets, useful to connect the system with a virtual environment such as Unity and receive the images from there.

•	**ip:** IP configuration for receiving images by sockets, the default value is 127.0.0.1.

•	**device:** Index of the webcam device, useful for using the system with a webcam.

•	**GaborOrientations:** Number of orientations for the oriented edge detection filter.

•	**dimensions:** Dimensions for ventral pathway processing.

•	**motionDimensions:** Dimensions for dorsal pathway processing, it is recommended that dimensions be less than _dimensions_.

•	**V4 COLOR:** Settings for configuring the color labeling process in V4.

•	**MST RADIAL:** Values for configuring radial motion detection in MST.

If the configuration file is modified, it is recommended to **close and restart the system.**

# About the images

The images accepted by the system must be in **jpg** extension. To save the images to be used in the program, the following folder needs to be accessed within the project:

_middlewareVision\images_

In such a folder, it is necessary to save the images in a specific folder or to create a folder for the images, not to save the images in the root folder.

## Saving sequences of images


Image sequences allow to perform case studies with animations, the images in each folder are displayed in alphabetical order, so for an animation sequence, the images will have to have in their name a numerical order, for example:

![image](https://user-images.githubusercontent.com/23487475/202977274-9ca749a9-8cb5-4ed2-80ab-8fe5e0769291.png)

Animation programs generally have the option to save video sequences as JPG images where they assign incremental number names to them.

## Using stereo images

The binocular images correspond to 2 image files, where in its name must include the keywords **Left** or **Right**. For example:

![image](https://user-images.githubusercontent.com/23487475/202977511-58fd6d69-d3c7-4e0c-8f5b-dac1577e7a9b.png)

## Drag and drop images

In the system it is also possible to drag and drop images. The images should be dragged into the original image visualizer, making sure that the **stereo checkbox** is unchecked.

# Setting the Gabor filters

Several types of Gabor filters can be used in the system to perform the edge detection process with specific orientations at various spatial scales. To do this, in the **Tools** tab, click on **Gabor Bank List**. A list of Gabor filter types will appear; it is essential to keep at least one type of filter.

![image](https://user-images.githubusercontent.com/23487475/202977738-bfd2aaf6-f8f8-4455-8568-fee740ea7a7f.png)
