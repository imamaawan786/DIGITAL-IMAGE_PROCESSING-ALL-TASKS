# Task 03: Display RGB Components, Grayscale, and Binary Image

## Submitted By: IMAMA TANVEER AWAN 
## Roll No - 2023-SE-28

## Overview
This task focuses on fundamental image processing operations using Python, OpenCV, and Matplotlib. It demonstrates how to manipulate color images by extracting individual color channels, converting color spaces, and applying thresholding for binary image generation.

---

## Objective
To read a colored image and perform the following operations:
1. **Extract RGB Components**: Display the Red, Green, and Blue channels separately
2. **Convert to Grayscale**: Transform the colored image into grayscale
3. **Generate Binary Image**: Apply thresholding to create a binary (black and white) image

---

## Key Concepts Covered

### 1. **Image Reading**
   - Load images using `cv2.imread()` from the OpenCV library
   - Understand that OpenCV reads images in BGR format (not RGB)

### 2. **Color Space Conversion**
   - Convert BGR format to RGB for proper color display: `cv2.cvtColor(img, cv2.COLOR_BGR2RGB)`
   - Convert image to Grayscale: `cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)`

### 3. **Channel Splitting**
   - Separate an image into its individual color channels using `cv2.split()`
   - Understand how each channel represents intensity information

### 4. **Thresholding**
   - Apply binary thresholding using `cv2.threshold()` to convert grayscale to binary
   - Binary images have only two intensity values: 0 (black) and 255 (white)

### 5. **Visualization**
   - Use Matplotlib to display multiple images in a grid layout
   - Apply different colormaps to enhance visualization of individual channels

---

## Implementation Steps

1. **Import Libraries**
   - `cv2` (OpenCV): For image processing operations
   - `matplotlib.pyplot`: For image visualization

2. **Read the Image**
   - Load `Coin.jpg` using `cv2.imread()`

3. **Convert Color Space**
   - Transform BGR to RGB for correct color representation

4. **Split RGB Channels**
   - Extract R, G, B components separately

5. **Convert to Grayscale**
   - Create a single-channel representation of the image

6. **Apply Thresholding**
   - Convert grayscale to binary using a threshold value of 127

7. **Display Results**
   - Create a subplot grid (2×3) showing:
     - Original RGB image
     - Red component (with red colormap)
     - Green component (with green colormap)
     - Blue component (with blue colormap)
     - Grayscale image
     - Binary image

---

## Input File
- **Filename**: `Coin.jpg`
- **Location**: Same directory as the notebook
- **Expected Type**: Colored image (RGB/BGR format)

---

## Expected Output
A figure displaying a 2×3 grid with:
- Original image in full color
- Individual color channels (R, G, B) with appropriate colormaps
- Grayscale conversion
- Binary thresholding result

---

## Learning Outcomes
After completing this task, you should understand:
- How to read and manipulate images using OpenCV
- The difference between color spaces (RGB, BGR, Grayscale)
- How to decompose images into channels
- How binary images are created through thresholding
- How to visualize image processing results using Matplotlib

---

## Technical Requirements
- **Python Version**: 3.x
- **Libraries**:
  - `opencv-python` (cv2)
  - `matplotlib`
  - `numpy` (required by OpenCV)

---

## Lab Task Prompt (as instructed)
```
**"Develop a Python script using OpenCV and Matplotlib that accomplishes the following:**

1. **Read and Process a Colored Image**: Load the image file `Coin.jpg` and convert it from BGR (OpenCV's default format) to RGB for proper visualization.

2. **Extract Individual Color Channels**: Decompose the RGB image into its three color components (Red, Green, and Blue) and prepare them for individual analysis.

3. **Convert to Grayscale**: Transform the original colored image into a single-channel grayscale representation.

4. **Apply Binary Thresholding**: Convert the grayscale image into a binary image using a threshold value of 127, where pixels below the threshold become black (0) and pixels above become white (255).

5. **Visualize All Components**: Create a comprehensive visualization using Matplotlib with a 2×3 subplot grid that displays:
   - The original RGB image
   - The Red channel (using a red colormap)
   - The Green channel (using a green colormap)
   - The Blue channel (using a blue colormap)
   - The grayscale image
   - The binary image
```
**Deliverables:**
- A working Python notebook that correctly processes the image
- Proper visualization showing all required components
- Clean, well-commented code explaining each step
- Output figure clearly labeled with subplot titles"

---

## Notes
- Ensure the image file `Coin.jpg` is in the same directory as the notebook
- The threshold value (127) is a midpoint; experiment with different values to see how it affects the binary output
- Different colormaps enhance visualization of individual channels

