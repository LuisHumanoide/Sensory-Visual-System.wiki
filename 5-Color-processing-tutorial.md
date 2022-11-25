This part describes the process of transduction and color processing, which involves the areas Retina, LGN, V1, and V4.

# Retina
## RetinaProcess
The area of Retina is in charge of transforming an RGB image to LMS activations. LMS means the activations of the Low, Medium, and Short frequency cones.
In the system, the result is performed by multiplying each vector RGB of the original image by a 3x3 matrix that represents the conversion from RGB->XYZ->LMS. However, the matrix conventions matrices need to be separate for better understanding. The matrix is:

![image](https://user-images.githubusercontent.com/23487475/204057760-7be7d03f-815d-49c9-b34a-705428475895.png)

The LMS activations can be viewed in the left part of the visualizer, where the images are in grayscale, because the matrices are of one channel:

![image](https://user-images.githubusercontent.com/23487475/204058039-e4b26431-2fdb-4475-b164-751cbb8c4ee6.png)

# Lateral Geniculate Nucleus 
## LGNSimpleOponnentCells

In this stage, LMS activations are converted into the DKL color space. Where the activation D,K,L are obtained performing a difference of the activations of the LMS matrices as follows:
* **D** = L-M
* **K** = S-(L+M)
* **L** = L+M

The DKL color space can be represented in a 3D image:

![image](https://user-images.githubusercontent.com/23487475/204058586-a7645f4b-428c-41ae-b0fa-ab875b20db03.png)

In the implementation, this operation is not a simple summation, a convolution is made in the LMS activation. There are two methods we can choose to perform the operation. 
**Method 1** is to perform convolutions with normalized gaussian filters (Filter where the sum of all pixels is 1) and then summing using a proportion as follows.

![image](https://user-images.githubusercontent.com/23487475/204059437-15b7e6de-b94f-4b6f-95ed-5973bfe0830d.png)

Where 
![image](https://user-images.githubusercontent.com/23487475/204059570-7779afdb-79f3-4f96-bad5-f83adb370598.png)
and 
![image](https://user-images.githubusercontent.com/23487475/204059597-2ce33879-89ce-4c9f-ab9a-333dfeec98f3.png)
are the normalized Gaussian filters.

Method 2 is also performing convolutions but with non-normalized filters, and we are in charge of deciding whether to normalize or not the filters, this method is useful for becoming crazy and experimenting with weird values. 




