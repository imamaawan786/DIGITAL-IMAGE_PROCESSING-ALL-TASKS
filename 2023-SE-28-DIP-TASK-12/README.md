# LAB 12 – SEGMENTATION TECHNIQUES

## Submitted By: IMAMA TANVEER AWAN 
## Roll No - 2023-SE-28

## Overview
This lab task focuses on implementing various **image segmentation techniques** in Digital Image Processing. Segmentation is a fundamental technique used to partition an image into multiple segments or regions to simplify representation and enable easier analysis.

---

## Task Description

This lab covers three major segmentation approaches:

### ✅ **TASK 1: Thresholding Techniques**

Thresholding converts a grayscale image into a binary image by comparing pixel intensities against a threshold value.

#### (a) Global Thresholding
- Uses **Otsu's method** to automatically determine a single optimal threshold value for the entire image
- Segments pixels into foreground and background based on this global threshold
- **Implementation**: `threshold_otsu()` from scikit-image

#### (b) Local Thresholding
- Computes a different threshold for each pixel based on its local neighborhood
- Useful for images with uneven lighting conditions
- **Parameters**: Block size (51×51 in this task), offset value (0.4)

#### (c) Adaptive Thresholding
- Similar to local thresholding but uses a different approach to compute local thresholds
- Adapts the threshold value based on the intensity distribution in local regions
- **Parameters**: Block size (51×51), offset value (0)

---

### ✅ **TASK 2: K-Means Segmentation**

K-Means clustering segments pixels based on intensity values by iteratively assigning pixels to the nearest cluster center.

#### Implementation Details:
- **K=2**: Divides image into 2 clusters
- **K=3**: Divides image into 3 clusters
- **K=4**: Divides image into 4 clusters

**Process**:
1. Flatten the grayscale image to 1D array
2. Apply K-Means clustering algorithm
3. Reshape cluster labels back to original image dimensions
4. Visualize results with colormap

---

### ✅ **TASK 3: Mean Shift Segmentation**

Mean Shift is a non-parametric clustering technique that finds modes in the probability density function.

#### Implementation Details:
- Works on color images (RGB pixel vectors)
- Automatically estimates bandwidth using `estimate_bandwidth()`
- Uses quantile=0.2 for bandwidth estimation
- Generates segmented output with cluster labels mapped to image regions

**Advantages**:
- No need to pre-specify number of clusters
- Finds natural modes in the data distribution
- Useful for multi-dimensional feature spaces (color channels)

---

## Requirements

### Libraries Used:
```
- scikit-image (skimage)
- scikit-learn (sklearn)
- matplotlib
- numpy
```

### Installation:
```bash
pip install scikit-image scikit-learn matplotlib numpy
```

---

## Input Data

- **Image File**: `image22.jpeg` (should be placed in the task directory)
- **Fallback**: If image not found, dummy images are generated for demonstration

---

## Expected Outputs

1. **Binary segmentation images** for global, local, and adaptive thresholding
2. **Colored segmentation maps** for K-Means (K=2, 3, 4)
3. **Mean Shift segmentation visualization**

All outputs are displayed using matplotlib with appropriate colormaps for visualization.

---

## Lab Task Prompt (As Requested)

### **Complete Lab 12: Segmentation Techniques**

**Objectives**:
1. Understand and implement different thresholding techniques (global, local, adaptive)
2. Apply K-Means clustering for pixel-level segmentation
3. Perform Mean Shift clustering on color images
4. Compare results from different segmentation methods
5. Analyze the impact of parameters on segmentation quality

**Deliverables**:
- Execute all three tasks in the notebook
- Generate segmentation outputs for each method
- Document observations about:
  - How different thresholding methods handle varying image lighting
  - Effect of K value on K-Means segmentation results
  - Advantages and limitations of Mean Shift vs K-Means
  - Computational efficiency of each approach

**Parameters to Experiment With**:
- Thresholding block size (adjust from 51 to other values)
- Threshold offset values (try 0, 0.2, 0.4, 0.6)
- K-Means cluster counts (2, 3, 4, 5+)
- Mean Shift bandwidth quantile (0.1, 0.2, 0.3)

**Questions to Answer**:
1. Which thresholding method works best for your test image and why?
2. How does increasing K in K-Means affect the segmentation granularity?
3. What are the computational trade-offs between Mean Shift and K-Means?
4. How would you choose between these methods for a real-world application?

---

## Notes

- Ensure `image22.jpeg` is available in the working directory for optimal results
- The code includes fallback mechanisms to use dummy data if the image is not found
- All visualizations use colormaps for better distinction between segments
- Parameters can be tuned based on specific image characteristics

---

## References

- Scikit-image Documentation: https://scikit-image.org/
- Scikit-learn K-Means: https://scikit-learn.org/stable/modules/clustering.html#k-means
- Image Segmentation Techniques in Digital Image Processing
