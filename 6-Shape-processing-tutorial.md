# V1 Simple Cells
## Selectivity to borders with specific orientations

The simple cells of V1 are selective to the borders with specific orientations

<img src="https://user-images.githubusercontent.com/23487475/204123713-facf85d7-d075-4f63-ba21-b79efe48dbd5.png" width=40%/>


To achieve this behavior in computation, convolutions are performed with Gabor filters for each orientation. It's relevant to mention that we obtain 2 types of simple cells here, those which have a receptive field with excitatory zones in the middle and those which have excitatory zones in the periphery.

![image](https://user-images.githubusercontent.com/23487475/204190801-2f8c0aaf-3ca2-48b9-b769-460fbce0777e.png)

For $n$ orientations, the system obtain $2n$ simple cell activation maps, $n$ maps for the filters with phase $\phi_1$ and another $n$ with the filter $\phi_2$:

<img src="https://user-images.githubusercontent.com/23487475/204207019-488fae67-6320-4fe5-b8f7-9753f0145ce6.png" width="300"/>



### Setting the Gabor filters

To set the Gabor filters, it's needed to go to _Tools_ > _Gabor Bank List_ and we can create a list of different types of Gabor filters; To visualize the filter, we can press the button _Edit filter_, and this window will appear.

![image](https://user-images.githubusercontent.com/23487475/204191522-e238ad4d-e66a-46ee-ab64-8da9312aa53f.png)

The parameters to control in the editor are the following:

* _Kernel Size_ : Is the dimensions of the filter; the dimensions are in a 1:1 proportion.

* $\sigma$ : Represents the length of the filter

* $\lambda$ : Is the wavelength of the filter

* $\gamma$ : Controls the length and height proportion or the ellipticity

* $\phi$ : Is the phase of the filter; this value will be used for assigning the filters with $\phi_2$, because all filters with phase $\phi_1$ are settled to 0.

* $\theta$ : Is the angle of the filter; note: *The value must be 0 because the filter will be rotated automatically in the detection of borders*.

* _Kernel angle_ : Is the rotation of the kernel *It also must be 0*.

Is important to check that the **filter sum** should be 0. Once the filter is settled, click on **Copy values** and paste it into a row of the Gabor Bank List. And finally is important to *save* the list.

Using different Gabor filters with different frequencies helps to detect orientations with different levels of detail. Filter with higher frequencies detects borders with higher details, and borders with lower frequencies detect coarse details, as shown in the next figure, where the activation maps are divided by orientations.

<p align="center">
<img src="https://user-images.githubusercontent.com/23487475/204210599-170cd480-4d22-4e6c-8131-a271bcf38625.png" width="400"/>
</p>
<p align="center">
<img src="https://user-images.githubusercontent.com/23487475/204202432-c10c0644-eea5-4ab9-949d-f8ff7af559d9.png" width="800"/>
</p>



The portion of the code in charge of making the convolutions is located in the class _V1SimpleCells.java_ where the filters are loaded into the Simple cells. This call the convolution for each orientation, where `x1` is the index of the Gabor filter type, `x2` is the index of the eye, `src` is the source image:

```java
    void convolve(int x1, int x2, Mat src) {
        for (int i = 0; i < Config.gaborOrientations; i++) {
            V1Bank.SC[x1][x2].Even[i].mat = filterV1(src, V1Bank.SC[x1][x2].evenFilter[i], 0.2);
            V1Bank.SC[x1][x2].Odd[i].mat = filterV1(src, V1Bank.SC[x1][x2].oddFilter[i], 0.2);
        }
    }
```

and the function _filterV1_ is the following. It performs a convolution between `img` and `filter`, then the values are divided by `max` for keeping the activations under than 1 and finally a threshold is applied where `thresh` is the threshold value.

```java
    Mat filterV1(Mat img, Mat filter, double thresh) {
        //initialize the filter Matrix
        Mat filt = Mat.zeros(img.rows(), img.cols(), CvType.CV_32FC1);
        img.convertTo(img.clone(), CV_32F);
        //perform the convolution
        Imgproc.filter2D(img, filt, CV_32F, filter);
        //Block for keeping the activations under than 1
        double max = Core.minMaxLoc(filt).maxVal;
        if (max > 1) {
            Core.divide(filt, Scalar.all(max), filt);
        }
        //Aplying a threshold, where thresh<=x<=1
        Imgproc.threshold(filt, filt, thresh, 1, Imgproc.THRESH_TOZERO);
        return filt;
    }
```

Finally, the activations of the simple cells are located at the right of the V1 Double Opponent activations.

![image](https://user-images.githubusercontent.com/23487475/204203197-a2c29439-04aa-4907-9d56-169b310e2061.png)

# V1 Complex Cells
## Spatial invariance of edges

There is nothing to configure at this stage, but anyways, there is an explanation of how the process works:

The receptive fields of the complex cells of V1 are invariant to the position of edges, this means they will have a similar activation if an oriented bar is in the middle or not of the receptive field, as shown in the next figure:

<img src="https://user-images.githubusercontent.com/23487475/204207364-36bc4dd7-5568-4386-91b0-58f4c5eb6f5b.png" width=40%/>

To achieve this, the activations of each oriented simple cell of different phases $\phi$ are squared and summed.

![image](https://user-images.githubusercontent.com/23487475/204208136-4160b3b7-0c3e-496a-9bee-a117da82b873.png)

The activation of the complex cells are

$cc_{\theta}=t(sc_{\theta,\phi_1}²+sc_{\theta,\phi_2}²)$

Where $cc_{\theta}$ is the activations of the complex cells with orientation $\theta$, and $sc_{\theta,\phi_1}$, $sc_{\theta,\phi_2}$ are the activations of the simple cells.

The portion of code that performs this process is located in _V1ComplexCells.java_ 

```java
    public void energyProcess(int x1, int x2) {
        int x = CC[x1][x2].Cells.length;
        for (int i = 0; i < x; i++) {
            CC[x1][x2].Cells[i].mat = Functions.sumPowProcess(CC[x1][x2].simpleCells.Even[i].mat, 
                    CC[x1][x2].simpleCells.Odd[i].mat, 2);
        }
    }
```

Where `sumPowProcess` function squares the inputs, and then it performs the sum.

The effect of the complex cell activations is smoothing in the border zones.

![image](https://user-images.githubusercontent.com/23487475/204209303-21ef8495-042e-4b5e-a656-ae9713f66730.png)

Finally, the visualization of the Complex Cell activations is located at the right of the Simple Cells:

![image](https://user-images.githubusercontent.com/23487475/204211261-3b45c83e-9a09-4e70-b4b0-7a7842393a43.png)

# V1 Hypercomplex Cells
V1 Hypercomplex cells perform the selectivity to the border with a specific length

<img src="https://user-images.githubusercontent.com/23487475/204405085-e628a7f7-c5d9-41bf-8880-3b5b851b1347.png" width=40%/>

For this, an end-stopped filter is used; this filter consists of two inhibitory regions and, in the middle, an excitatory region.

![image](https://user-images.githubusercontent.com/23487475/204401835-d76eac68-a09b-4bbe-88cb-edbf75d1218a.png)

The excitatory region is narrow because the convolution with that region keeps the activation of the previous stage almost the same.

The process is performed with a convolution of the activations from the complex cells with the end-stopped filters, for that various end-stopped filters can be used for having selectivity to different lengths; at the end, the activations are merged to go to the next stage. 

### Setting the filters

The filters of hypercomplex cells can be edited in the _Receptive Field List_ program; for that, we need to choose the folder *RFV1HC*, where every filter corresponds to a file. The file _endstopped_ is an example that contains two inhibitory regions; for setting a filter with selectivity to borders of 20 pixels, we need to set the values of $y0$ to -10 and 10. 

Formally for having the selectivity for borders with $d$ length, $y$ values should be $d/2$ and $-d/2$, but also we need to consider the values of $\sigma_x$ and $\sigma_y$, for that is helpful to see the plot.

![image](https://user-images.githubusercontent.com/23487475/204402970-93a2c7ae-ea0a-42ea-bcf2-740a93dce4d3.png)

We can generate more files with different names, however, is recommended to keep the files _endstopped_ and _base_.

The _base_ file contains only the excitatory region; in that file, we can set the value of A, which indicates that the proportion of the activations of the complex cells will remain. In the case of the base filter, the recommended values of $\sigma$ are 0.1 because the value of A will represent the summation of the filter.

![image](https://user-images.githubusercontent.com/23487475/204403538-800f139c-0c6d-4900-9e64-cb0897f1b220.png)

The system can show different activations of the hypercomplex cells representing selectivity for different lengths:

![image](https://user-images.githubusercontent.com/23487475/204404409-23eeb74a-afd2-40be-8e0b-a8d248c0708c.png)

However, the setting of this filter can allow a lot of freedom, so it is important to keep the example files in case we want to recover the original values.

### Visualizing the Hypercomplex Cells

![image](https://user-images.githubusercontent.com/23487475/204921115-26531276-ac36-4e0f-8eb6-a7f01ced883c.png)

The Hypercomplex cells images are located at the right of the Complex Cells activations; the _summation of hypercomplex cells_ is the merge of every hypercomplex cell bank. 


***

# V2 Angular Cells

## Selectivity to corners with specific angles

The selectivity of corners with specific angles is performed by joining the orientation maps from V1:

<img src="https://user-images.githubusercontent.com/23487475/204922654-d28da556-7469-4da0-b7ea-263c96bc14de.png" width=40%/>

Two images from V1 are convolved with filters indicating the direction of the border (Because each border has two directions):

![image](https://user-images.githubusercontent.com/23487475/204923529-dcbd1362-32c5-470e-b2d7-3168cff288ad.png)

and then the result is passed through an activation function. The activation function is defined as:

$$f(M_1, M_2)=\left(M_1 \circ M_2\right)\cdot \frac{\left(\frac{2}{l}+M_1+M_2\right)}{\left(\frac{1}{l^2}+\frac{1}{l}\left(M_1+M_2\right)+\left(M_1 \circ M_2\right)\right)}$$

Where $M_1$ and $M_2$ are the convolved matrices from V1 with the filter shown previously, and $l$ is a value that sets the shape of the function. When $l=1$, the function is similar to the multiplication of the values, and when $l$ is big, the behavior is like the sum of the activations.

The part of the code in _V2AngularCells_ that call the angular activation function is:

```java
for (int j = 0; j < Config.gaborOrientations * 2; j++) {
                V2Bank.AC[x1][x2].Cells[i][j].mat = angularActivation(filtered[j], filtered[(i + j + 1) % (Config.gaborOrientations * 2)], l3);
```

Where the activation function in the code is:

```java
  public Mat angularActivation(Mat M1, Mat M2, double l) {
        Mat dst = new Mat();
        Mat vlvr = new Mat();
        Mat vlpvr = new Mat();
        Mat num = new Mat();
        Mat den = new Mat();
        Mat h = new Mat();

        Scalar dl3 = new Scalar((double) 1 / l);
        Scalar d2l3 = new Scalar((double) 2 / l);
        Scalar dl3_2 = new Scalar((double) 1 / (l * l));

        Core.multiply(M1, M2, vlvr);

        Core.add(M1, M2, vlpvr);
        Core.add(vlpvr, d2l3, num);

        Core.multiply(vlpvr, dl3, den);

        Core.add(den, vlpvr, den);
        Core.add(den, dl3_2, den);

        Core.divide(num, den, h);

        Core.multiply(vlvr, h, dst);

        Imgproc.threshold(dst, dst, 1, 0, Imgproc.THRESH_TRUNC);

        return dst;
    }
```

### Setting the filter template

The template for setting the convolution for performing the process can be edited in the _Receptive Field List_ by choosing the folder **RFV2**.

The template is composed of two gaussian filters; the gaussian filter with a negative value of A is for making the activations sharp. Is important to keep the angle of the filter unmodified because the system will rotate the filter automatically, and also, *the filter should be in the north*. The template for the angular filter is shown in the next figure:

<img src="https://user-images.githubusercontent.com/23487475/204960338-0549fcc6-69dd-42ac-97f7-b03c147e2e2f.png" width=60%/>

The results will depend on the configuration of the filters; if the filters have a small value of $\sigma$, the results will show thin corners, as shown in the image; in this case, the filter is a center-surround ON-OFF filter:

![image](https://user-images.githubusercontent.com/23487475/204965826-09fdbfa8-87bb-41e7-8135-fe249d935e38.png)

When the second filter has some negative value of A, the activations are less intense than when there is no value of A in the surrounding filter. 
In the next image, there is another set of filters, the first experiment shows a narrow activation produced with another ON-OFF center-surround filter, and the second is only a gaussian with a wide value of $\sigma$ producing a smooth activation in the corners:

![image](https://user-images.githubusercontent.com/23487475/204966476-b3769746-ca64-4702-b7d3-0049a16121d5.png)

### Visualizing the activations

In the case of setting the system for 4 orientations, the activations are shown by groups of activations of 45,90,135 and 180 degrees; for that, all the matrices with a certain aperture are merged into one matrix, this code in _V2AngularCells.java_ performs the merge process

```java
public void mergeCells(int x1, int x2) {
        for (int i = 0; i < V2Bank.AC[x1][x2].mergedAC.length; i++) {
            V2Bank.AC[x1][x2].mergedAC[i] = MatrixUtils.maxSum(V2Bank.AC[x1][x2].Cells[i]);
        }
    }
```

For showing only the activations of all matrices of certain aperture but different directions, we need to modify the code for visualizing these matrices; that code is in the method _visualize()_ , where we need to uncomment the commented code and comment the original code:

```java
public void visualize() {
        for (int x0 = 0; x0 < Config.gaborBanks; x0++) {
            for (int i = 0; i < V2Bank.AC[0][0].mergedAC.length; i++) {
                Visualizer.setImage(V2Bank.AC[x0][0].mergedAC[i], "Angular Cells L", Visualizer.getRow("HC") + 1, i, "AC");
                Visualizer.setImage(V2Bank.AC[x0][1].mergedAC[i], "Angular Cells R", Visualizer.getRow("HC") + 2, i, "AC");
            }
        }
        //Uncomment for visualizing the activations of only one aperture and different directions
        /*
        int angularIndex=3;
        for (int i = 0; i < V2Bank.AC[0][0].Cells[0].length; i++) {
                Visualizer.setImage(V2Bank.AC[0][0].Cells[angularIndex][i].mat, "Angular Cells L", Visualizer.getRow("HC")+1, i, "AC");
                Visualizer.setImage(V2Bank.AC[0][1].Cells[angularIndex][i].mat, "Angular Cells R", Visualizer.getRow("HC")+1, i, "AC");
        }*/
    }
```

Finally, the place of the V2 Angular activations is right to the V1 Hypercomplex cells.

<img src="https://user-images.githubusercontent.com/23487475/204969327-623b0155-69aa-4fc8-8522-9a9df529440e.png" width=30%/>

# V2 Curvature Cells

To perform the selectivity to specific curvatures, the model consists of several Gabor filters located in a radial path as shown in the image:

![image](https://user-images.githubusercontent.com/23487475/204977659-bd64a96b-5f4a-4894-833e-3308d9c146c0.png)

Where the activation is proportional to the multiplication of a matrix from V1 convolved with each Gabor filter:

$$ C_{R,\theta}= (M * G_{R,\theta} ) \circ ( M * G_{ R, \theta + \Delta\theta} ) \circ (M * G_{ R, \theta - \Delta\theta} )  \circ ( M * G_{R,\theta + 2\Delta\theta} ) \circ ( M * G_{R,\theta - 2\Delta\theta} )  ... $$

For generating the curvature filters, we need to use the _Curvature editor_, but before that, we need to configure some of the `<curvatureImageHeight>` and `<curvatureImageWidth>` values in _Configuration.xml_ and set as the same as `<dimensions>`; this is to have a good reference for setting the curvature radius and using it in the system:

```xml
	<curvatureEditorImage>ConfigFiles/circles.JPG</curvatureEditorImage>
	<curvatureImageWidth>200</curvatureImageWidth>
	<curvatureImageHeight>200</curvatureImageHeight>
```

![image](https://user-images.githubusercontent.com/23487475/204979726-949752ef-9bb5-442b-9fec-8cec62dae9ef.png)

The parameters were explained in the section of _Configuration_ of the wiki. However, it is shown how some parameters affect the result.

#### Number of filters

In the editor, we can choose a file or create one; when the filter is selected with the button **generate**, we can see the result of the process. The number of filters affects the precision of the result; with more number of filters, the precision is more (This means less tolerance to errors), but the process is slower:

![image](https://user-images.githubusercontent.com/23487475/204981464-55434aee-44a3-4950-b8c4-0d034bba0ff9.png)

#### Angle offset $\Delta \theta$

The value $\Delta \theta$ affects the tolerance of the circularity; it means if the value is higher, it will be selective to the shape that covers the circumference, and if the value is lower, it will be selective to small portions of curvature. 

![image](https://user-images.githubusercontent.com/23487475/204983316-d7a2c5b4-d744-4c84-80b7-30837bd1c1f6.png)

The activation level or brightness can be controlled with the parameter **mul_factor**. And finally, we can save the filter, is recommended to include in the name the radius of the filter.

However, at the time of visualizing in the program, we need to make adjustments in the editor because it takes the combined activations of V1, so depending on the stimuli, the main adjustments are related to the Gabor filters and the multiplication factor. That process takes some time, so in the future, this module needs to be improved.

![image](https://user-images.githubusercontent.com/23487475/204993315-3177e61b-9f4f-4c83-bff3-91ad0e2e357d.png)

### Visualizing the activations

The activations are located to the right of the V2 angular activations.

![image](https://user-images.githubusercontent.com/23487475/205406055-5804a535-65ea-4316-85bc-f060b9f97eda.png)

It's important to mention that the curvature activation visualization is merged; this is to say, all the curvatures with different directions are joined into one matrix with all curvatures. 

# V4 Simple Shape Cells

In this process, we obtain the activations to a simple shape pattern of only one scale; for that, the previous activations (Corners and curvatures) are labeled as:

* For angular activations : `a(n1)(n2)-(i1)(i2)` where $n1$ is the index of type of gabor filter, $n2$ is the index of eye. $i1$ is the index of aperture, and $i2$ is the index of direction; for example, the names could be like: `a00-10`,`a00-23`,`a01-22`.

* For curvature activations: Similar to the previous point, but the format is `c(n1)(n2)`

For editing the receptive fields of V4, we need to open the tool _Receptive Field List_, and we need to make sure that the folder **RFV4** is selected. Then we can set the gaussian filters that will be part of the simple shape receptive field; the next image shows the receptive field for detecting a simple triangle:

![image](https://user-images.githubusercontent.com/23487475/210661989-0f234d33-1e31-48a8-8003-0e00294475ef.png)
 
The indexes `a0-13`, `a0-01`, and `a0-06` were chosen using this image as a reference for four Gabor orientations, where the vertical numbers correspond to the index _i1_ and the horizontal to _i2_ for the angular activations: 

![image](https://user-images.githubusercontent.com/23487475/210662532-f7f1ece1-ab8e-41cc-a670-b5eebeff8bf4.png)

To clarify more, the next image is shown the V2 angular patch associated with the combination:

![image](https://user-images.githubusercontent.com/23487475/210663021-7d339a73-2d0b-426a-a9d5-d6b1cc51abbe.png)

### Simple shape patches with different scales

When a simple shape patch is designed, we can save the file with different scales to have different scale activations. To achieve that, it is necessary to write in the field `Scales` the values of the scales separated by a comma, like this:

![image](https://user-images.githubusercontent.com/23487475/210663457-81403a0d-8074-4b89-8c4f-3ffc0e06be7c.png)

Then the files will be saved with this name, where after the _ is written the scale number, this will be necessary for joining all the activations with the same name but different scale numbers:


![image](https://user-images.githubusercontent.com/23487475/210663822-1932abca-3de3-4d54-92bd-37b609922da7.png)

The result can be seen in the next image, which shows the simple scale patches and the multi-scale patches:

![image](https://user-images.githubusercontent.com/23487475/210922348-e2320985-e31f-4d08-ae30-b1b1c7096c54.png)













