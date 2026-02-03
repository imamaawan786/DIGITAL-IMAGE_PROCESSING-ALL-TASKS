# DIP Task 01: Image Color Space Conversion and Component Analysis

## Submitted By: IMAMA TANVEER AWAN 
## Roll No - 2023-SE-28

## Task Overview

This Digital Image Processing (DIP) task focuses on understanding and implementing basic image preprocessing techniques using OpenCV. The task demonstrates fundamental concepts in image processing including color space conversions, color channel separation, grayscale conversion, and binary thresholding.

## What This Task Does

The task performs the following operations on a colored image (coins.jpeg):

1. **Image Loading**: Reads a colored image using OpenCV (BGR format)
2. **Color Space Conversion**: Converts the BGR image to RGB format for proper matplotlib display
3. **Channel Separation**: Splits the image into individual Blue, Green, and Red color components
4. **Grayscale Conversion**: Transforms the color image into grayscale representation
5. **Binary Thresholding**: Creates a binary image using a threshold value of 127
6. **Visualization**: Displays all six processed versions side-by-side in a 2×3 grid layout

## Lab Task Prompt
```
### Objective
Develop a Python program using OpenCV and Matplotlib to demonstrate image processing fundamentals.

### Requirements

1. **Load an Image**: Read a colored image file (coins.jpeg) from the specified path
   - Handle potential errors if the image file is not found
   - Verify successful image loading with appropriate feedback

2. **Convert Color Spaces**:
   - Convert the image from BGR (OpenCV default) to RGB for correct display in Matplotlib
   - Understand the importance of color space in image processing

3. **Split Color Channels**:
   - Separate the image into individual Blue, Green, and Red channels
   - Create separate visualizations for each color component using appropriate colormaps

4. **Create Grayscale Image**:
   - Convert the color image to grayscale
   - Understand the relationship between color and luminance

5. **Apply Binary Thresholding**:
   - Convert the grayscale image to binary using a threshold value of 127
   - Understand the concept of image binarization and its applications

6. **Visualize Results**:
   - Create a comprehensive display showing:
     - Original Image (RGB)
     - Red Channel Component
     - Green Channel Component
     - Blue Channel Component
     - Grayscale Image
     - Binary Image
   - Arrange visualizations in a 2×3 grid layout
   - Use appropriate titles and remove axes for clarity
```
## Expected Output

The program generates a figure containing six subplots showing the progression of the image through different processing stages, from the original colored image to the final binary representation.

## Technologies Used

- **OpenCV (cv2)**: For image reading and color space conversions
- **Matplotlib (pyplot)**: For image visualization
- **NumPy**: Implicit dependency for array operations

## Key Concepts Covered

- Color space theory (BGR vs RGB)
- Color channel decomposition
- Grayscale conversion algorithms
- Binary thresholding techniques
- Image visualization using matplotlib

## Files Required

- `coins.jpeg`: Input image file containing coins to be processed

## How to Run

1. Ensure the image file `coins.jpeg` is in the accessible path `/content/coins.jpeg`
2. Execute all cells in the notebook sequentially
3. View the generated visualization displaying all processed image versions
