Task 10:Image Segmentation Using Thresholding and Clustering Techniques
Detailed Work Performed 
1. Image Loading 

First, a sample image was loaded using OpenCV.

The image was displayed to understand its content and quality.

This image served as the input for all segmentation techniques.

2. Image Preprocessing 

The image was converted from RGB to grayscale where required.

Preprocessing helped in reducing complexity and improving segmentation accuracy.

Noise handling and resizing were done if needed.

3. Global Thresholding 

A single fixed threshold value was applied to the entire image.

Pixels with intensity values greater than the threshold were set to white.

Pixels with intensity values lower than the threshold were set to black.

This method helped in understanding basic foreground and background separation.

4. Local Thresholding 

The image was divided into small regions.

Each region was assigned its own threshold value.

This method performed better than global thresholding in uneven lighting conditions.

5. Adaptive Thresholding 

Threshold values were automatically calculated based on local pixel neighborhoods.

This method handled changes in illumination very effectively.

It produced clearer object boundaries compared to global thresholding.

6. K-Means Segmentation 

The image pixels were treated as data points.

K-means clustering algorithm was applied to group pixels into clusters.

Segmentation was performed for different values of k (e.g., k = 2, 3, 4).

Increasing the value of k resulted in more detailed segmentation.

7. Mean Shift Segmentation 

Mean Shift algorithm was applied to group pixels based on color similarity and density.

This method did not require specifying the number of clusters.

It produced smooth and natural segmented regions.

Mean Shift segmentation was computationally more expensive but gave good quality results.

8. Visualization of Results 

Original and segmented images were displayed side by side using Matplotlib.

Visual comparison helped in understanding the effectiveness of each technique.

Differences between segmentation methods were clearly observed.

Observations from the Task 

Global thresholding is simple but fails under uneven lighting.

Adaptive thresholding gives better results for real-world images.

K-means segmentation is effective for color-based separation.

Mean Shift segmentation produces smooth regions but takes more processing time.

Learning Outcomes 

After completing this task, the following concepts were clearly understood:

How segmentation techniques work on digital images.

The importance of preprocessing in image analysis.

Strengths and weaknesses of different segmentation methods.

Practical implementation of segmentation using Python and OpenCV.

Conclusion 

This task successfully demonstrated the working of multiple image segmentation techniques. By applying and comparing different methods, it became clear that no single segmentation technique is perfect for all images. The selection of a segmentation method depends on image characteristics and application requirements. This task improved practical understanding of image segmentation in digital image processing.

