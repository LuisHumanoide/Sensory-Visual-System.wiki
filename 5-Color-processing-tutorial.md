This part describes the process of transduction and color processing, which involves the areas Retina, LGN, V1, and V4.

# Retina
## RetinaProcess
The area of Retina is in charge of transforming an RGB image to LMS activations. LMS means the activations of the Low, Medium, and Short frequency cones.
In the system, the result is performed by multiplying each vector RGB of the original image by a 3x3 matrix that represents the conversion from RGB->XYZ->LMS. However, the matrix conventions matrices need to be separate for better understanding. The matrix is:

$$\begin{bmatrix}
L\\ 
M\\ 
S
\end{bmatrix}=\begin{bmatrix}
 0.4275&  0.4990 &  0.0472\\
 0.2206& 0.7030 & 0.0918\\ 
 0.0270&  0.0707& 0.9911
\end{bmatrix}
\begin{bmatrix}
R\\ 
G\\ 
B
\end{bmatrix}$$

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

$D=\alpha_{LMM}(L*\sigma_1)-\beta_{LMM}(M*\sigma_2)$

$K=\alpha_{SMLPM}(S*\sigma_1)-\beta_{SMLPM}(\gamma L + \delta M)$

$L=\alpha_{LPM}(L*\sigma_1)+\beta_{LPM}(M*\sigma_2)$

Where 
$\sigma_{1}$
and 
$\sigma_{2}$
are the normalized Gaussian filters.

Method 2 is also performing convolutions but with non-normalized filters, and we are in charge of deciding whether to normalize or not the filters, this method is useful for becoming crazy and experimenting with weird values. 





