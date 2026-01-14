Image Alignment is the process of taking different images and spatially transforming them into the same coordinate system. This allows for the accurate merging or comparison of images taken at different times, viewpoints, or even sensors. Although there are many different approaches to image alignment, this article focuses on feature based image stitching -- an approach that depends on the identification of matching distinctive points or "features" (ie edges, blobs, corners). 

For this article, we will walk through the steps of the image alignment process. Note that each of these topics could be deeply explored, but we will center on the overview of the process. Let's consider the two images below taken of the same place, yet at different camera perspectives. How can we stitch these pictures together to reveal the full scene? [6]

<img width="864" height="315" alt="Screenshot 2025-11-05 at 4 33 09 PM" src="https://github.com/user-attachments/assets/5c7fe2b9-2cbf-4304-acfc-61695bcd55ca" />

## Image Stitching Pipeline
<img width="379" height="499" alt="image" src="https://github.com/user-attachments/assets/61c24177-e82b-4b88-93f0-f7e815b68a16" />

Feature-based image stitching follows four main stages
1. Find distinctive features using SIFT
2. Match these features between both images
3. Remove incorrect matches with RANSAC
4. Align images using homography and warping

All of these stages together seamlessly put two separate images into one panorama. 


## SIFT (Scale-Invariant Feature Transform)
SIFT is a 5 step algorithm used for detecting features in an image. Hence the name, SIFT is both scale and rotation invariant, meaning whether the image is resize or rotated the features remain consistent. 


### 1. Detection of Scale-space Extrema

Key features in an image are seen during multiple blur levels. In order to mimic zooming in and out, the image is repeatedly blurred at different levels. These blurred images and then subtracted from one another (Difference of Gaussian). Subtraction highlights the regions with the strongest intensity changes. This could include corner or edges, while excluding background information with minimal changes. 

This process is mathematically represented as the scale-space function or the convolution of Gaussian Blur with the image input. 

$L(x, y, \sigma) = G(x, y, \sigma) * I(x, y)$

Image Input Function: $I(x, y)$

Gaussian Blur Function:  $G(x, y) = \frac{1}{2 \pi \sigma^2} e^{-\frac{x^2 + y^2}{2 \sigma^2}}$

#### Difference of Gaussian [2]
![sift_dog](https://github.com/user-attachments/assets/aeac4ca2-7799-497d-af60-f10f73a37e85)

The resulting blurs look like the picture below. [2]

<img src="https://github.com/user-attachments/assets/2436ff9a-73d4-431d-b565-5906839626c9" width="200" />


After the DoG, we are left with scale space sheets. To find the potential keypoints, we look for local extrema. In other words, we find the parts of the image that stand out by either being brighter or darker than the regions surrounding them. A pixel in the image is compared to the 8 neighbor pixels on its specific scale sheet, the 9 pixels in the above scale, and the 9 pixels in the below scale. Through these 26 checks, local extrema are declared as potential keypoints. 

#### Finding Local Extrema [2]
![sift_local_extrema](https://github.com/user-attachments/assets/caaf50a0-1139-43ef-852b-33b1542320dc)

### 2. Localization of Key Points
With a base of potential keypoints, we can refine further for the DoG provides too many keypoints. We want to remove more low contrast or edges which are not distinctive or reliable enough. We implement thresholds to remove such noise and gather the reliable keypoints. 

This refinement uses the taylor series expansion of the scale space to find a more accurate location of the extrema. 

$$
\text{Taylor Series} = \sum_{k=0}^{\infty} \frac{1}{k!} f^{(k)}(c) (x - c)^k
$$


This location's intensity is compared against a chosen threshold value (eg 0.03). If it is less than 0.03, we reject that key point. However, for edges, the DoG typically leads to high responses, therefore the simple 0.03 comparison is not enough. Instead we use the 2x2 Hessian matrix (H) to find the principal curvature as described below. [2]

<img src="https://github.com/user-attachments/assets/662caa7e-1d70-48b1-a6c0-18cf4935bda7" width="450">


### 3. Assignment of Orientation

Once the keypoint list is filtered, each keypoint must be given an orientation. An orientation is required to ensure rotation-invariant properties of SIFT (i.e. if an image is rotated we can still recognize the same features by using their local orientation rather than the image's global coordinates). 

To find this orientation, we calculate the gradients for each keypoint, and compare to the small region surrounding it. The gradient reveals where the image changes to be brighter or darker. These local gradients are collected into an orientation histogram, usually covering the full range from 0 to 360 degrees. The highest peak in the histogram represents the dominant orientation for that specific keypoint.

Gradient calculations:

Partial Derivatives: $I_x = \frac{\partial I}{\partial x}, \quad I_y = \frac{\partial I}{\partial y}$

Magnitude: $m(x, y) = \sqrt{(I_x)^2 + (I_y)^2}$

Direction: $\theta(x, y) = \tan^{-1}\left(\frac{I_y}{I_x}\right)$

Each bin in the histogram represents both a magnitude and direction of the gradient that contributes to that bin's weight.  Each keypoint is described relative to this peak and therefore is not affected by rotation.

Histogram Example [2]:

![0_HrkMSiOEvpWjyq2N](https://github.com/user-attachments/assets/a783a5f3-8183-4ec7-9727-88ed3a4aebcc)

### 4. Descriptor for Key Points
Now that each keypoint has a designated orientation, scale, and location, we need a numerical representation to describe the keypoint's region. This is referred to as finding the descriptor. A 16x16 window around the keypoint is taken and divided into 4x4 blocks. 

![0_r_IdkzMnVs0FfbdI](https://github.com/user-attachments/assets/f6bf921c-4888-4a56-9d15-6ee93b12fff7)

For each of the 16 sub-blocks another orientation histogram is created with 8 bins each.

![0_dTIaQNZYLrnr76Js](https://github.com/user-attachments/assets/bb655f3b-a574-4f01-bd0b-3bee0c42e9b5)

[2]

All 16 regions are then combined to create a final 128 dimension descriptor for that keypoint. 

### 5. Matching Keypoints
Finally, the two images are compared and matched with the keypoints by finding their nearest neighbors. It is important to note that due to noise or repetitive patterns, the second closest match could be more very close to the actual match. In these cases, we ratio test the closest to the second closest distance. If the ratio is greater than 0.8 the match is rejected. 


Here is the two images after applying SIFT only. The blue represents the found matches of the keypoint descriptors. [6]
<img width="774" height="299" alt="Screenshot 2025-11-05 at 7 07 54 PM" src="https://github.com/user-attachments/assets/4f248a0b-e36b-4f0d-863b-5c1b96bda37c" />


## RANSAC (RANdom SAmple Consensus)
Despite SIFT finding and describing many correct keypoints, it still provides some incorrect matches due to noise or repeating patterns. To counteract this, we use RANSAC, a detection algorithm used to find outliers, to further filter the data. RANSAC finds the best fit for a set of data that includes noise and errors. This is a 3 step iterative process

1. Sample (randomly) the number of points required to fit the model 
2. Solve for model parameters using sample
3. Score by the fraction of inliers within a preset threshold of the model

Repeat steps 1-3

We will use this algorithm when calculating the Homography matrix described in the next section. 

## Homography Matrix
The Homography Matrix is a 3x3 geometric transformation that maps points from one 2d plane to another 2d plane or in our case one image to another. Each point in the matrix (hij) represents a part of the geometric transformation. For example, h00 and h11 are scaling and rotation. X2 and Y2 are the points given in the second image. The homography matrix will compute the location where that same point (X2, Y2) will appear in the first image (X1, Y1). The matrix accounts for any transformation of rotation, translation, scaling, and perspective. 

Homography Matrix [4]:

<img width="403" height="132" alt="FT1K8" src="https://github.com/user-attachments/assets/7b8a6f46-2865-43ac-a357-824afa658808" />

Now the RANSAC algorithm can be implemented with the homography model.

1. Randomly sample 4 points for homography model
2. Compute the homography matrix from the subset of points
3. Score the points by determining how close the transformed point is to the actual matching point. The error is found by calculating the Euclidean Distance and comparing to a threshold (a few pixels). If the error is below the threshold the match is labeled an inlier, if not it is labeled an outlier. 

Repeat for desired confidence level


On our two images we can visualize the inliers versus the outliers after running RANSAC
(Inliers: Green, Outliers: Red) [6]
<img width="683" height="531" alt="Screenshot 2025-11-05 at 6 45 29 PM" src="https://github.com/user-attachments/assets/b46982b7-d18d-4577-bfd7-510f5e2fae6b" />

### Inverse Warping & Bilinear interpolation
With our outliers removed, we are ready to stitch the two images together with a method called inverse warping. For every pixel in image 1 we find the pixel in image 2. To do this we use the inverse of the homography matrix (H^-1). In other words, we are mapping backwards from the output image to the input image. This method ensures there is no gaps in the final image. Although, there is one problem, the point found in the input image may not exactly fall on the pixel grid, but instead in between pixels. To solve this we use bilinear interpolation. 

Bilinear Interpolation estimates pixel values by blending nearby pixels. Using the four closest integer pixel values around the main point, we compute the x and y distance and combine those pixels with a weighted average. The closer a pixel is to the point, the more it is weighted in the final pixel value. 

Calculate pixels:

$$
   I(x + \Delta x, y) = I(x, y)(1 - \Delta x) + I(x + 1, y)\Delta x
$$



$$
   I(x + \Delta x, y + 1) = I(x, y + 1)(1 - \Delta x) + I(x + 1, y + 1)\Delta x
$$



$$
   I(x + \Delta x, y + \Delta y) = I(x + \Delta x, y)(1 - \Delta y)+ I(x + \Delta x, y + 1)\Delta y
$$


Weighted Interpolation:

$$
I(x + \Delta x, y + \Delta y) = I(x, y)(1 - \Delta x)(1 - \Delta y) + I(x + 1, y)\Delta x(1 - \Delta y)+ I(x, y + 1)(1 - \Delta x)\Delta y + I(x + 1, y + 1)\Delta x \Delta y
$$



With the correct pixels values, we stitch the final image [6]:

<img width="656" height="349" alt="Screenshot 2025-11-05 at 6 46 15 PM" src="https://github.com/user-attachments/assets/54f1de69-398e-4b55-bc8a-c2783c7e9eec" />



To emphasis the importance of using RANSAC, here is the final image without RANSAC. 

<img width="771" height="398" alt="Screenshot 2025-11-07 at 12 07 37 PM" src="https://github.com/user-attachments/assets/43001df4-a636-4eb5-a4c1-cc94bad542a2" />

This article showed an overview of the methodology to feature based image stitching. Through SIFT, RANSAC, homography, inverse warping, and bilinear interpolation, one is able to quite seamlessly align two images to become one single view. 



## Resources
[1] https://docs.opencv.org/4.x/d9/dab/tutorial_homography.html

[2] https://medium.com/@deepanshut041/introduction-to-sift-scale-invariant-feature-transform-65d7f3a72d40

[3] https://www.warse.org/IJATCSE/static/pdf/file/ijatcse18911sl2020.pdf

[4] https://learnopencv.com/homography-examples-using-opencv-python-c/

[5] https://pages.cs.wisc.edu/~lizhang/courses/cs559-2010s/pub/Lectures/09-LiZhang-Warping.pdf

[6] Kadambi, A. (2025). EC ENGR 149: Computer Vision [Course materials]. University of California, Los Angeles.








