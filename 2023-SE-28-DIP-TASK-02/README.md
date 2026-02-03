# DIP Task 02: Image Segmentation and Connected Component Labeling

## Submitted By: IMAMA TANVEER AWAN 
## Roll No - 2023-SE-28

## Task Overview

This Digital Image Processing (DIP) task focuses on image segmentation and object detection techniques using connected component labeling. The task demonstrates how to identify and label individual objects within a binary image using OpenCV's connected components algorithm.

## What This Task Does

The task performs the following operations on a colored image (dip.jpeg):

1. **Image Loading**: Reads a colored image using OpenCV (BGR format)
2. **Color Space Conversion**: Converts the BGR image to RGB format for proper matplotlib display
3. **Channel Separation**: Splits the image into individual Blue, Green, and Red color components for analysis
4. **Grayscale Conversion**: Transforms the color image into grayscale representation
5. **Binary Thresholding**: Creates a binary image using a threshold value of 127
6. **Connected Components Labeling**: Identifies and labels all distinct objects/blobs in the binary image
7. **Object Counting**: Counts the total number of detected objects (excluding background)
8. **Visualization**: Displays labeled components with random colors for visual distinction

## Lab Task Prompt
```
### Objective
Develop a Python program using OpenCV and Matplotlib to demonstrate image segmentation and connected component labeling for object detection and analysis.

### Requirements

1. **Load and Prepare Image**:
   - Read a colored image file (dip.jpeg) from the specified path
   - Convert from BGR to RGB color space for correct display
   - Handle potential errors if the image file is not found

2. **Preprocess the Image**:
   - Extract color channels (Red, Green, Blue components)
   - Convert the color image to grayscale
   - Apply binary thresholding with a threshold value of 127
   - Create a binary image suitable for connected components analysis

3. **Detect Connected Components**:
   - Use OpenCV's `cv2.connectedComponents()` function to identify all distinct objects
   - Understand the concept of connected components and blob detection
   - Recognize the difference between 4-connectivity and 8-connectivity

4. **Count Objects**:
   - Determine the total number of objects detected in the image
   - Exclude the background (label 0) from the count
   - Print the results in a user-friendly format

5. **Label and Color Components**:
   - Assign a unique label to each connected component
   - Create a colored visualization where each object is assigned a random color
   - Enhance visual distinction between adjacent objects

6. **Visualize Results**:
   - Display original image components (R, G, B channels)
   - Show the binary image used for detection
   - Display the final labeled image with color-coded components
   - Use appropriate titles and remove axes for clean presentation
```
### Key Concepts to Understand

- **Connected Components**: Groups of adjacent pixels with the same value
- **Blob Detection**: Identifying and labeling distinct objects in binary images
- **Binary Image**: Image with only two values (0 and 255), suitable for object detection
- **Thresholding**: Converting grayscale images to binary based on intensity values
- **Image Labeling**: Assigning unique identifiers to different objects in an image

### Expected Output

The program should produce:
1. Individual visualizations of color channels
2. Grayscale and binary image representations
3. A labeled image showing all detected objects with distinct colors
4. Console output with the total count of detected objects

### Libraries Used

- **OpenCV (cv2)**: Image loading, color space conversion, thresholding, connected components
- **Matplotlib**: Image visualization and display
- **NumPy**: Array manipulation and random color generation

### Applications

This technique is used in real-world scenarios such as:
- Counting coins or objects in images
- Medical image analysis (tumor detection)
- Quality control in manufacturing
- Cell counting in microscopy
- Shape and size analysis of detected objects
