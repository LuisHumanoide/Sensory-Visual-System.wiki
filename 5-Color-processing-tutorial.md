This part describes the process of transduction and color processing, which involves the areas Retina, LGN, V1, and V4.

# Retina

The area of Retina is in charge of transforming an RGB image to LMS activations. LMS means the activations of the Low, Medium, and Short frequency cones.
In the system, the result is performed by multiplying each vector RGB of the original image by a 3x3 matrix that represents the conversion from RGB->XYZ->LMS. However, the matrix conventions matrices need to be separate for better understanding. The matrix is:

```java
    private static final float[][] BGR_TO_LMS = 
    {{0.4275f, 0.4990f, 0.0472f},
    {0.2206f, 0.7030f, 0.0918f},
    {0.0270f, 0.0707f, 0.9911f}};
```

And the section of code that performs the operation in each pixel of the color RGB image is:

```java
int p = 0;

        for (int i = 0; i < src.rows(); i++) {
            for (int j = 0; j < src.cols(); j++) {
                colorData[2] = imgData[p];
                colorData[1] = imgData[p + 1];
                colorData[0] = imgData[p + 2];
                dstData[p++] = colorData[0] * M[0][0] + colorData[1] * M[0][1] + colorData[2] * M[0][2];
                dstData[p++] = colorData[0] * M[1][0] + colorData[1] * M[1][1] + colorData[2] * M[1][2];
                dstData[p++] = colorData[0] * M[2][0] + colorData[1] * M[2][1] + colorData[2] * M[2][2];
            }
        }
```