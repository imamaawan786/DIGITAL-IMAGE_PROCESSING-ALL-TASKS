# DIP Task 09: Color Space Analysis and Image Segmentation

## Submitted By: IMAMA TANVEER AWAN 
## Roll No - 2023-SE-28

## 📋 Task Overview

This Digital Image Processing (DIP) task focuses on **color space manipulation, analysis, and segmentation techniques**. Students will learn how different color spaces represent images and their effectiveness in image segmentation tasks.

## 🎯 Learning Objectives

By completing this task, you will:
- Extract and visualize individual color channels (R, G, B)
- Convert images between different color spaces (RGB, HSV, YCbCr, Lab)
- Apply white balance correction using the Gray World Algorithm
- Perform color-based image masking
- Compare segmentation performance across different color spaces

---

## 📝 Lab Task Details

### **Task 1: Extract R, G, B Channels**
Extract individual red, green, and blue channels from an RGB image and display them as grayscale images.

**Prompt:**
Write a Python function that separates an RGB image into its three color channels (R, G, B). Display each channel as a separate grayscale image using matplotlib. 

**Expected Output:**
Three grayscale images showing the intensity distribution of each color channel.

---

### **Task 2: Convert RGB → HSV, YCbCr, Lab**
Convert the original RGB image into three alternative color spaces and visualize the results.

**Prompt:**
Using OpenCV's `cv2.cvtColor()` function, convert the RGB image into:
- **HSV** (Hue, Saturation, Value) - useful for color-based segmentation
- **YCbCr** (Luma, Chroma Blue, Chroma Red) - used in video/image compression
- **Lab** (Lightness, a*, b*) - perceptually uniform color space

Display all three converted color spaces and compare their visual representation.

**Key Points:**
- Understand the purpose of each color space
- Analyze how each space distributes color information differently
- Note advantages of each representation

---

### **Task 3: White Balance Correction (Gray World Algorithm)**
Implement white balance correction to fix color casts in images.

**Prompt:**
Implement the **Gray World Assumption** algorithm for white balance correction:
1. Calculate the mean intensity for each RGB channel
2. Calculate the average gray level across all channels
3. Scale each channel by the ratio: `(average_gray / channel_mean)`
4. Clip values to [0, 255] range

**Algorithm:**
```
For each pixel:
    R' = R × (avg_gray / avg_R)
    G' = G × (avg_gray / avg_G)
    B' = B × (avg_gray / avg_B)
```

**Expected Output:**
A corrected image with balanced color channels, removing unwanted color casts.

---

### **Task 4: Color Masking (Red Color Extraction)**
Perform color-based masking to isolate specific colors in an image.

**Prompt:**
Create a mask to isolate red-colored objects in an image:
1. Convert the image to HSV color space
2. Define lower and upper bounds for red color in HSV:
   - `lower_red = [0, 120, 70]`
   - `upper_red = [10, 255, 255]`
3. Use `cv2.inRange()` to create a binary mask
4. Apply the mask using `cv2.bitwise_and()`

**Expected Output:**
- A binary mask showing red regions (white) and non-red regions (black)
- The original image with only red-colored pixels visible

**Challenge:** Try different color ranges to mask other colors (blue, green, yellow, etc.)

---

### **Task 5: Compare Segmentation Strength of Color Spaces**
Evaluate how effectively different color spaces perform segmentation tasks.

**Prompt:**
Perform binary thresholding on different color spaces and compare results:

1. **RGB Segmentation:** Threshold the Red channel
   - `cv2.threshold(R, 120, 255, cv2.THRESH_BINARY)`

2. **HSV Segmentation:** Threshold the Hue channel for color-based discrimination
   - `cv2.threshold(hsv[:,:,0], 50, 255, cv2.THRESH_BINARY)`

3. **YCbCr Segmentation:** Threshold the Cb (chroma blue) channel
   - `cv2.threshold(ycbcr[:,:,2], 120, 255, cv2.THRESH_BINARY)`

**Analysis Questions:**
- Which color space provides the best segmentation for color objects?
- Why is HSV better for color-based segmentation than RGB?
- When would you use YCbCr for image processing?
- How do thresholding results differ between the three color spaces?

**Expected Output:**
Three binary segmented images, with analysis on the effectiveness of each color space.

---

## 🛠️ Requirements

```
- Python 3.x
- OpenCV (cv2)
- NumPy
- Matplotlib
```

### Installation:
```bash
pip install opencv-python numpy matplotlib
```

---

## 📊 Implementation Notes

### Key Functions Used:
- `cv2.imread()` - Load image
- `cv2.cvtColor()` - Convert between color spaces
- `cv2.inRange()` - Create binary masks
- `cv2.bitwise_and()` - Apply masks
- `cv2.threshold()` - Binary thresholding
- `plt.imshow()` - Display images

### Color Space Conversions:
- `cv2.COLOR_BGR2RGB` - OpenCV default is BGR, convert to RGB for matplotlib
- `cv2.COLOR_RGB2HSV` - RGB to Hue-Saturation-Value
- `cv2.COLOR_RGB2YCrCb` - RGB to Luma-Chroma
- `cv2.COLOR_RGB2Lab` - RGB to Perceptually uniform Lab space

---

## 📌 Expected Deliverables

1. ✅ Extracted RGB channels visualization
2. ✅ Color space conversions (HSV, YCbCr, Lab)
3. ✅ White balanced image using Gray World Algorithm
4. ✅ Color mask for red color extraction
5. ✅ Segmentation comparison across three color spaces
6. ✅ Analysis and interpretation of results

---

## 🔍 Analysis & Evaluation Criteria

Your work will be evaluated on:
- **Correctness:** All color space conversions and algorithms implemented correctly
- **Visualization:** Clear and properly labeled outputs
- **Analysis:** Understanding of why different color spaces work for different tasks
- **Code Quality:** Well-commented, organized, and efficient code
- **Documentation:** Clear explanations of each task

---

## 💡 Additional Challenges (Optional)

1. **Extend Task 4:** Create masks for multiple colors (red, blue, green, yellow)
2. **Extend Task 3:** Implement alternative white balance methods (Max White, Perfect Reflector)
3. **Extend Task 5:** Test segmentation on different types of images (outdoor, indoor, textured, etc.)
4. **Advanced:** Implement histogram equalization in different color spaces and compare results

---

## 📚 References

- OpenCV Documentation: https://docs.opencv.org/
- Color Spaces in Image Processing: https://en.wikipedia.org/wiki/Color_space
- Gray World Assumption: https://en.wikipedia.org/wiki/Color_balance
- HSV vs RGB for Color Detection: Research papers on color segmentation

---

## ✍️ Submission Checklist

- [ ] All five tasks completed
- [ ] Code is well-commented
- [ ] All outputs are properly visualized
- [ ] Written analysis provided for each task
- [ ] Notebook runs without errors
- [ ] README.md updated with results

---

**Task Code:** 2023-SE-28-DIP-TASK-09  
**Subject:** Digital Image Processing (DIP)  
**Date Created:** 2025  
**Last Updated:** February 2026
