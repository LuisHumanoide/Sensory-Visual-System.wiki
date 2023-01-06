# Selectivity to the motion of borders with specific orientations

For starting is important to set the velocities with the tool _Motion Bank List_ as shown in the next picture:

![image](https://user-images.githubusercontent.com/23487475/210925881-2fcd950c-f2cd-4824-9dc4-b50be25da93b.png)

and also activating the process _V1MotionProcessNew_. 

The system detects the motion in one direction and the opposite direction to reduce the fake positives, as shown in the following diagram:

![image](https://user-images.githubusercontent.com/23487475/210928350-c70d8c98-e08c-41fd-baf1-52b4caa1a0c9.png)

if we want to activate or deactivate the difference operation, we need to go to the configuration file and put 1 (true), or 0 (fake) in the part of `V1MotionSubs` depending of what we want

```xml
	<!--MOTION-->
	<V1MotionSubs>1</V1MotionSubs>
	<MTMotionSubs>1</MTMotionSubs>
```

The visualization of the activation is shown as follows where each square represents one direction, and the directions are $2n$, where $n$ is the number of orientations:

![image](https://user-images.githubusercontent.com/23487475/210928950-fe590f96-d015-4493-b469-9559ffbbb680.png)



