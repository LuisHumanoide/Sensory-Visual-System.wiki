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
	<!--DEFAULT IMAGES OF THE FILTER EDITORS-->
	<filterEditorImage>ConfigFiles/Paris.JPG</filterEditorImage>
	<filterImageWidth>250</filterImageWidth>
	<filterImageHeight>250</filterImageHeight>
	<curvatureEditorImage>ConfigFiles/circles.JPG</curvatureEditorImage>
	<curvatureImageWidth>200</curvatureImageWidth>
	<curvatureImageHeight>200</curvatureImageHeight>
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

•	**DEFAULT IMAGES OF THE FILTER EDITORS:** Settings for configuring the filter editing tools.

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

The meaning of the colums of the table are described below:

•	**kSize:** This is the kernel size of the filter.

•	**Sigma:** It is the sigma value of the Gabor filter.

•	**Lambda:** It is the lambda value of the Gabor filter; it helps to set the spatial frequency of the filter.

•	**Gamma:** Gamma value of the Gabor filter.

•	**Psi(even):** It is helpful for setting the phase of the even filter; in the simple cells, one filter has psi=0, and the second has psi=the defined value by the user. The recommended value is 1.57.

•	**Theta:** Rotation of the filter, it is recommend to keep it at 0.

Once the list of configured filters is ready, it is very important to save it by pressing the **Save** button.

To understand better how the values of the table affect the shape of the Gabor filter, it’s better to use the editor of Gabor filters.

## Editing the Gabor filters

The Gabor filter editor allows to set the Gabor filter values and to observe its effect when convolving an image. Once we have selected a row of the table, we can click on Edit Filter and the following window will be displayed:

![image](https://user-images.githubusercontent.com/23487475/202978121-f0206ace-5467-4cbb-a69d-e490e5577774.png)

The values can be easily modified by positioning on a numeric field and pressing the **up** and **down** arrow keys. The filter value will be automatically modified, and the convolution will be performed automatically.

Using the Slider **Zoom filter**, we can increase the size of the Gabor filter image to appreciate it better.

Once the desired filter is obtained, press the **Copy Values** button and paste the values into the Gabor filter list by pressing the _Paste_ button. If we copy the values of a row from the Gabor filter list, they can be pasted into the filter editor by pressing the **Paste** button.

The **LatexCopy** button is used to copy the filter values in Latex format, which is useful for specifying the values performed in an experiment. The example output when pressing this button is:

```latex
\sigma=1.40,\lambda=0.42,\gamma=0.64
```

The label showing the **Filter Sum** value is the total sum of the Gabor filter; for the filter to work optimally, the sum must be 0. The value obtained is the sum total of the pixels of the positive and negative regions of the filter.

The tool also has a drag and drop function, which allows you to use another image as a test image when modifying Gabor filter values, as shown in the image below:

![image](https://user-images.githubusercontent.com/23487475/202978468-1029bb5e-744b-46b5-a930-18a34310905c.png)

# Velocity list

It is possible to configure the speeds at which the motion processing will be performed, the speed is a Delta x / Delta t ratio. The window where the speeds are configured is as follows:

![image](https://user-images.githubusercontent.com/23487475/202979486-e6ece261-a2e2-4f39-bdc2-73a9aa4c6102.png)

# Disparities list

The following tool is useful for editing the absolute and relative disparity values.

![image](https://user-images.githubusercontent.com/23487475/202981274-a0f7e9bd-1880-4d38-9c5a-ddd7b8ea1823.png)

To configure **absolute disparities**:
* The minimum value of the disparity must be set in the **From** field, which must be an integer (it can be positive or negative). 

* The maximum value of the disparity must be put in the **to** field.

* Finally, in the **steps** field, is the number of disparity steps to be taken. That is, if it is generated from 0 to 10 in 5 steps, the values will be: 0,2,4,6,8,10 (There is an extra step).

The **relative disparities** are configured in the central part of the window. The center field is the desired disparity, and the **range** field is the standard deviation of the Gaussian, which represents which disparity values will consider. To update the display of the graphs you have to save twice (due to a bug where it does not update the first time).


# Receptive field list

This tool functions as a general editor of receptive fields, which are composed of a combination of Gaussians. 

![image](https://user-images.githubusercontent.com/23487475/202996552-1799331a-9241-463f-a939-f7e14f64ddbf.png)

The left side consists of:

•	**A folder selector:** Used to choose the folder of the type of receptive fields. The receptive fields of hypercomplex cells are placed in RFV1HC, the angular selectivity template of V2 is in RFV2, and the simple shape patches of V4 are in RFV4.

•	Below the folder selector, you will find the list of files.

The central part consists of the list of values that make up the Gaussians. The Gaussians are the two dimensional version defined as:

![image](https://user-images.githubusercontent.com/23487475/202996708-b6d5e26b-ecc2-458e-b12c-b658d94130f3.png)

The values of the tables are:

* **rx** = is the x width of the gaussian, represent the value sigmaX.

* **ry** = is the y width, represents the value sigmaY.

* **x** = is the center in the x coordinate, represents x0.

* **y** = is the y center represents y0.

* **Amp** = Is, the amplitude, represents A.

* **angle** = Is the rotation angle of the Gaussian. When the Gaussian filter is generated, a rotation operation is then performed.

* **comb** = It is the label of the Gaussian, it is useful for simple form patches in V4, where V2 matrices have a key, and through that field, it is specified on which V2 matrix will be worked.

* **size** = the size of the receptive field. The size is changed in the first row; if that happens, automatically, the size of the other rows will change.

The name of the file is specified in the Name field. In the Scales field, specify the scales in which the file will be saved; the scale numbers must be written separated by commas. Example:

```
1,1.5,2,2.5
```

This would generate 4 files named:

```
Name_1.0.txt
Name_1.5.txt
Name_2.0.txt
Name_2.5.txt
```
The OpenGaussianVisualizer buttons open the Gaussian viewer and editor, where values can be copied and pasted.

## Editing the Gaussians

Gaussian components can be edited in this tool. It is useful to configure the parameters in an intuitive way, besides having functions to normalize values.

![image](https://user-images.githubusercontent.com/23487475/203003061-221043fe-1408-47b9-b3a5-c892d8ca9424.png)

The **normalize** button is used so that the sum of the Gaussian filter is 1, since when the Gaussian values are modified and the sum is greater than 1 there is a brightness saturation. The normalize button updates the value of A.

The **copy** button is used to copy the Gaussian values and paste them into the list of Gaussian filters. Just like the paste button, paste the values from the list of gaussians. Just like the **paste** button, paste the values from the list of gaussians **Copy/Paste for the visualizer**.
A second gaussian can be activated in the editor, useful for testing with gaussian difference filters.

![image](https://user-images.githubusercontent.com/23487475/203003225-46013dda-d2da-47d8-b061-20b13d8710a9.png)

•	**Balance in 0** is helpful for the sum of the two filters to be 0, useful for work with difference of Gaussians.

•	**Fill with 0** fills the second gaussian with 0s.

•	**Copy values** copy the values from the first gaussian to the second.

•	The second **normalize** button will normalize the second gaussian so that the summation will be -1.

Also, the editor supports the drag-and-drop function.
Finally, in other sections of the documentation, the steps for creating the receptive fields are mentioned in more details

# Curvature filter editor

The curvature editor allows the creation of files for the realization of the curvature detection process. These filters consist of a series of Gabor filters positioned on a curved radius, the display is as follows:

![image](https://user-images.githubusercontent.com/23487475/203188888-95806f91-40d5-41c7-95dd-129cd92fc1fa.png)

The Gabor Filter fields are the parameters of the Gabor filters that are positioned on a curved radius. 
The Curvature parameters are:
* **Radius:** The radius of curvature
* **Angle disp:** The angular displacement
* **Kernel rotation:** I think it is useless
* **N filters:** Number of Gabor filters to be positioned on the curved trajectory
* **Mul factor:** The value that multiplies activation
In **filter image** is shown the visualization of the filters, which shows the Gabor filters oriented in a curved path:

![image](https://user-images.githubusercontent.com/23487475/203188968-9198b9bb-e8a1-4eea-be0f-e2a0f3f25d71.png)

The **generate** button is used to perform the process of detecting the specific curvature once the values are set.

The **paste** button is used to paste the values that have been copied from the Gabor filter editor.

The **name** field is the name of the filter, it is recommended to name it with the radius of curvature, for example r32.

# Configure the example images 

it is possible to change the example images by changing the path in the configuration file

```xml
	<!--DEFAULT IMAGES OF THE FILTER EDITORS-->
	<filterEditorImage>ConfigFiles/Paris.JPG</filterEditorImage>
	<filterImageWidth>250</filterImageWidth>
	<filterImageHeight>250</filterImageHeight>
	<curvatureEditorImage>ConfigFiles/circles.JPG</curvatureEditorImage>
	<curvatureImageWidth>200</curvatureImageWidth>
	<curvatureImageHeight>200</curvatureImageHeight>
```

* **filterEditorImage** Refers to the images used in the Gabor and Gaussian filter editor.
* **curvatureEditorImage** Refers to the images used in the curvature editor.

Additionally the dimensions in which the images will be displayed can be changed.



