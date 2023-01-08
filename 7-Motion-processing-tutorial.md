# Motion detection in V1

For starting is important to set the velocities with the tool _Motion Bank List_ as shown in the next picture:

![image](https://user-images.githubusercontent.com/23487475/210925881-2fcd950c-f2cd-4824-9dc4-b50be25da93b.png)

and also activating the process _V1MotionProcessNew_. 

The system detects the motion in one direction and the opposite direction to reduce the fake positives, as shown in the following diagram:

![image](https://user-images.githubusercontent.com/23487475/210928350-c70d8c98-e08c-41fd-baf1-52b4caa1a0c9.png)

if we want to activate or deactivate the difference operation, we need to go to the configuration file and put 1 (true), or 0 (fake) in the part of `V1MotionSubs` depending on what we want

```xml
	<!--MOTION-->
	<V1MotionSubs>1</V1MotionSubs>
	<MTMotionSubs>1</MTMotionSubs>
```

The visualization of the activation is shown as follows where each square represents one direction, and the directions are $2n$, where $n$ is the number of orientations:

![image](https://user-images.githubusercontent.com/23487475/210928950-fe590f96-d015-4493-b469-9559ffbbb680.png)

The position of the visualizations are down to the shape visualizations.

# Component motion in MT

MT component cells join the motion detection performed with different Gabor filters, and also the resolution is decreased. For that, we need to activate _MTComponentCells_ process. We can also change the resolution of the MT matrices in the configuration file in this field:

```xml
	<motionDimensions>70</motionDimensions>
```

The visualization is shown as the following, at the right of the V1 motion:

![image](https://user-images.githubusercontent.com/23487475/210930775-394bf94e-2333-4de7-912f-c95a6c6bb1c2.png)

# Pattern motion in MT

The way the pattern motion is calculated is by using the Intersection of constraints.

![image](https://user-images.githubusercontent.com/23487475/211178245-0b116cd1-21a0-42d5-8c97-968a44fcdc2f.png)

The Intersection of Constrains consists in calculate the real velocity using a geometric operation, where having two velocities vectors of component motion, on each vector, it's traced a constrain, which is a perpendicular line of the vector, and the intersection of these two constraints is the resulting velocity vector.

When the program starts, the MT cells are calculated by combining the pairs of MT component cells. Then the MT pattern motion is calculated in a process similar to the multiplication of two matrices.

The Process _MTPatternCell_ have the methods for performing the pattern activation. We can modify some values in the following method

```java
    Mat PatternActivation(Cell cell) {

        mul = MatrixUtils.multiply(MatrixUtils.basicDilate(cell.previous, 3, 9));

        Imgproc.GaussianBlur(mul, blur, new Size(31, 31), 5);

        Core.multiply(blur, Scalar.all(15), blur);

        sum = MatrixUtils.maxSum(cell.previous);
        Core.multiply(blur, sum, m);
        
        Core.multiply(mul, Scalar.all(0.1), mul);
         
        return MatrixUtils.maxSum(m, mul);

    }
```

First, a dilatation is done on the two-component motion matrices and then multiplied. After a gaussian blur is applied to the multiplication. And after all, the previous result is multiplied by the max sum of the two source component motion matrices.

The activations are represented in a color matrix, where the Hue represents the motion direction, shown in the next image:

![image](https://user-images.githubusercontent.com/23487475/211178501-717a0a1e-b4ce-4105-ae77-c969bae9778c.png)

Also, to visualize that process, it's necessary to activate the _MTPatternCell_ process in the process list

The visualization of the MT pattern cell is at the right of the MT component activations as shown below:

![image](https://user-images.githubusercontent.com/23487475/211178631-84dd4e01-83cd-452d-b3b7-6dd75665ddc1.png)



