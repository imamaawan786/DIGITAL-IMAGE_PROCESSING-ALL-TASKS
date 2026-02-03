# 2023-SE-28-DIP-TASK-04: Image Enhancement Techniques

## Submitted By: IMAMA TANVEER AWAN 
## Roll No - 2023-SE-28

## Task Overview

This task focuses on implementing and comparing various **Image Enhancement Techniques** in Digital Image Processing. The goal is to improve image quality and visibility by adjusting contrast, brightness, and pixel intensity distributions using different transformation methods.

## Objectives

Students will learn and implement the following image enhancement methods:

1. **Histogram Equalization**
   - Built-in OpenCV implementation
   - Manual implementation from scratch
   - Understanding of Cumulative Distribution Function (CDF)

2. **Contrast Stretching**
   - Stretching pixel values to utilize full intensity range
   - Improving contrast in low-contrast images

3. **Log Transform**
   - Applying logarithmic transformations to compress dynamic range
   - Useful for images with very bright regions

4. **Gamma Correction**
   - Power-law transformations for non-linear enhancement
   - Adjusting image brightness while preserving detail

## What This Task Does

### Task Implementation Steps:

1. **Image Loading and Display**
   - Reads an image using OpenCV (`cv2.imread`)
   - Converts BGR color space to RGB for proper matplotlib display
   - Displays the original image

2. **Histogram Equalization (Built-in)**
   - Converts image to YCrCb color space
   - Applies `cv2.equalizeHist()` to the Y channel (luminance)
   - Converts back to RGB and displays result
   - Improves visibility by redistributing pixel intensity values

3. **Histogram Equalization (Manual Implementation)**
   - Converts image to grayscale
   - Computes histogram (frequency of each pixel intensity)
   - Calculates Cumulative Distribution Function (CDF)
   - Normalizes CDF to map old pixel values to new enhanced values
   - Creates equalized image without using OpenCV's built-in function

4. **Histogram Comparison**
   - Plots original histogram vs. equalized histogram
   - Shows how pixel distribution changes after enhancement
   - Demonstrates the stretching of intensity values

5. **Contrast Stretching**
   - Normalizes pixel values to utilize full 0-255 range
   - Formula: `stretched = ((gray - min) / (max - min)) * 255`
   - Effective for images with limited contrast

6. **Log and Gamma Transforms**
   - **Log Transform**: `output = c * log(1 + pixel_value)` where c = 255/log(1+max_value)
   - **Gamma Transform**: `output = pixel_value ^ (1/gamma)` for gamma correction
   - Both are non-linear transformations used for different enhancement effects

## Lab Task Prompt (As Requested)
```
### **Lab Task: Implement and Compare Image Enhancement Techniques**

**Objective:** Understand and implement various image enhancement algorithms and compare their effectiveness.

**Requirements:**

1. **Load and Preprocess**
   - Load an image of your choice
   - Display the original image with its histogram

2. **Implement Histogram Equalization**
   - Use OpenCV's built-in `cv2.equalizeHist()` method
   - Implement manual histogram equalization from scratch:
     - Compute histogram (frequency distribution)
     - Calculate Cumulative Distribution Function (CDF)
     - Normalize CDF values to [0, 255] range
     - Create transformation map and apply to original image
   - Compare results visually and statistically

3. **Implement Contrast Stretching**
   - Stretch pixel values from [min, max] to [0, 255]
   - Demonstrate on a low-contrast image if available

4. **Implement Non-Linear Transforms**
   - **Log Transform**: Apply logarithmic transformation with scaling constant
   - **Gamma Correction**: Apply power-law transformation with different gamma values
   - Test with gamma < 1 (brightening) and gamma > 1 (darkening)

5. **Analysis and Visualization**
   - Display all enhanced images side-by-side
   - Plot histograms before and after enhancement
   - Discuss which technique is most suitable for different image types
   - Compare performance and visual quality
```
**Expected Outcomes:**

- Students will understand how pixel intensity distributions affect image quality
- Ability to implement histogram equalization algorithms
- Knowledge of when to apply different enhancement techniques
- Understanding of CDF-based enhancement methods
- Practical experience with non-linear transformations

**Deliverables:**

1. Jupyter Notebook with all implementations
2. Visual outputs showing original and enhanced images
3. Histogram comparisons
4. Brief explanation of each technique and its applications

## Code Structure

### Cell 1: Import Libraries
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
```

### Cell 2: Load and Display Image
- Reads image from file path
- Converts from BGR to RGB
- Displays original image

### Cell 3: Histogram Equalization (Built-in)
- Uses YCrCb color space to equalize only luminance
- Applies `cv2.equalizeHist()`

### Cell 4: Histogram Equalization (Manual)
- Custom implementation of histogram equalization
- Demonstrates algorithm fundamentals

### Cell 5: Histogram Comparison
- Visualizes original vs. equalized histograms
- Shows intensity distribution changes

### Cell 6: Contrast Stretching
- Implements min-max normalization technique

### Cell 7: Log and Gamma Transforms
- Implements both logarithmic and power-law transformations
- Displays comparative results

## Key Concepts

| Technique | Formula | Use Case |
|-----------|---------|----------|
| Histogram Equalization | CDF-based mapping | Images with poor contrast |
| Contrast Stretching | (x - min) / (max - min) * 255 | Low-contrast images |
| Log Transform | c * log(1 + x) | High dynamic range compression |
| Gamma Correction | x^(1/gamma) | Non-linear brightness adjustment |

## Files Required

- An input image file (JPEG, PNG, etc.)
- Python environment with OpenCV, NumPy, and Matplotlib

## How to Run

1. Update the image file path in the notebook to point to your image
2. Run each cell sequentially
3. Observe the output images and histograms
4. Experiment with different gamma values and images

## Learning Outcomes

After completing this task, students will be able to:

✅ Understand image histogram and CDF concepts  
✅ Implement histogram equalization manually  
✅ Apply various image enhancement techniques  
✅ Compare enhancement techniques quantitatively and qualitatively  
✅ Choose appropriate enhancement for different image types  
✅ Work with color spaces (BGR, RGB, YCrCb, Grayscale)  

## References

- OpenCV Documentation: https://docs.opencv.org/
- Digital Image Processing Fundamentals
- Histogram Equalization Algorithm
- Non-linear Transformation Techniques
