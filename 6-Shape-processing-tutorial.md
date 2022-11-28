# V1 Simple Cells
## Selectivity to borders with specific orientations

The simple cells of V1 are selective to the borders with specific orientations

![image](https://user-images.githubusercontent.com/23487475/204123713-facf85d7-d075-4f63-ba21-b79efe48dbd5.png)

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

There is nothing to configure in this stage, but anyways, there is an explanation of how the process works:

The receptive fields of the complex cells of V1 are invariant to the position of edges, this means they will have a similar activation if an oriented bar is in the middle or not of the receptive field, as shown in the next figure:

![image](https://user-images.githubusercontent.com/23487475/204207364-36bc4dd7-5568-4386-91b0-58f4c5eb6f5b.png)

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

Finally, the visualization of the Complex Cell activations are located at the right of the Simple Cells:

![image](https://user-images.githubusercontent.com/23487475/204211261-3b45c83e-9a09-4e70-b4b0-7a7842393a43.png)





