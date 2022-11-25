This part describes the process of transduction and color processing, which involves the areas Retina, LGN, V1, and V4.

# Retina

The area of Retina is in charge of transforming an RGB image to LMS activations. LMS means the activations of the Low, Medium, and Short frequency cones.
In the system, the result is performed by multiplying each vector RGB of the original image by a 3x3 matrix that represents the conversion from RGB->XYZ->LMS. However, the matrix conventions matrices need to be separate for better understanding. The matrix is:

![image](https://user-images.githubusercontent.com/23487475/204057760-7be7d03f-815d-49c9-b34a-705428475895.png)



