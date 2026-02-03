# 2023-SE-28-DIP-TASK-05: Image Filtering Techniques

## Submitted By: IMAMA TANVEER AWAN 
## Roll No - 2023-SE-28

## Task Overview

This task focuses on applying various image filtering techniques to demonstrate how different filters affect image processing outcomes. The lab involves implementing and comparing four different types of filters: **Mean Filter**, **Median Filter**, **Mode Filter**, and **Gaussian Filter**.

## Lab Prompt
```
**Apply mean, median, mode, and Gaussian filters to an image and display the original along with all filtered versions for comparison.**

### Specific Requirements:
1. Load an image from the specified path (`/content/img5.jpg`)
2. Apply the following filters:
   - **Mean Filter (Box Blur)** with radius 3
   - **Median Filter** with size 3
   - **Mode Filter** with size 3
   - **Gaussian Filter** with radius 2
3. Display the original image alongside all filtered versions in a comparative grid layout
4. Analyze and document the effects of each filter on the image
```
## Filters Explained

### 1. Mean Filter (Box Blur)
- **How it works:** Replaces each pixel with the average value of pixels in its neighborhood
- **Use case:** General-purpose smoothing and noise reduction
- **Effect:** Creates a blurred image with softened edges
- **Parameter:** Radius 3 creates a 7×7 kernel size
- **Pros:** Simple and computationally efficient
- **Cons:** May blur important image features and edges

### 2. Median Filter
- **How it works:** Replaces each pixel with the median value from its neighborhood
- **Use case:** Highly effective for salt-and-pepper noise removal
- **Effect:** Preserves edges while reducing noise
- **Parameter:** Size 3 evaluates a 3×3 neighborhood
- **Pros:** Better edge preservation than mean filter
- **Cons:** May remove fine image details

### 3. Mode Filter
- **How it works:** Replaces each pixel with the most frequent value in its neighborhood
- **Use case:** Useful for categorical data or specific noise types
- **Effect:** Creates a posterized appearance
- **Parameter:** Size 3 evaluates a 3×3 neighborhood
- **Pros:** Effective for certain specialized use cases
- **Cons:** Limited applicability for general image filtering

### 4. Gaussian Filter
- **How it works:** Applies a weighted average using a Gaussian function to neighborhood pixels
- **Use case:** Natural-looking blur and smooth noise reduction
- **Effect:** Produces a smooth, natural blur while maintaining image structure better
- **Parameter:** Radius 2 provides moderate smoothing
- **Pros:** Produces aesthetically pleasing results, good for Gaussian noise
- **Cons:** May slightly reduce image sharpness

## Implementation Structure

The notebook contains the following cells:

1. **Image Loading Cell:** Loads and displays the original image
2. **Individual Filter Cells:** Apply each filter separately with side-by-side comparison
   - Mean Filter cell
   - Median Filter cell
   - Mode Filter cell
   - Gaussian Filter cell
3. **Comparative Analysis Cell:** Displays all filters in a single 2×3 grid for direct comparison
4. **Summary Cell:** Provides key findings and insights

## How to Run This Lab

### Prerequisites
- Python 3.x
- PIL (Pillow) library
- Matplotlib library
- NumPy (optional, may be required by PIL)

### Installation
```bash
pip install pillow matplotlib
```

### Execution Steps
1. Open the notebook file: `2023-SE-28-DIP-TASK-05.ipynb`
2. Ensure the image file exists at `/content/img5.jpg` (or update the path accordingly)
3. Run the cells in sequence:
   - Execute the first cell to load the image
   - Execute subsequent filter cells to apply and visualize each filter
   - Execute the comparative analysis cell to view all filters at once
4. Examine the outputs to understand how each filter affects the image

## Key Findings

- **Noise Reduction:** All filters effectively reduce noise, but with different trade-offs
- **Edge Preservation:** Median filter provides the best edge preservation among standard filters
- **Visual Quality:** Gaussian filter produces the most natural-looking smoothing for general use
- **Processing Speed:** Mean filter is the fastest; Mode filter is relatively slower
- **Use Case Specificity:** Choice of filter depends on the type of noise and desired output quality

## Expected Output

The lab produces visual outputs showing:
- Original image as baseline
- Mean filtered version with general blur
- Median filtered version with edge preservation
- Mode filtered version with potential posterization
- Gaussian filtered version with smooth, natural blur
- A comprehensive comparison grid showing all results together

## Insights and Further Analysis

### Quantitative Evaluation
For deeper understanding, consider:
- Computing Signal-to-Noise Ratio (SNR) improvements
- Measuring Structural Similarity Index (SSIM) between original and filtered images
- Evaluating edge preservation using edge detection metrics

### Practical Applications
- **Medical Imaging:** Median filter for artifact removal
- **Photography:** Gaussian filter for aesthetic blur effects
- **Satellite/Remote Sensing:** Combination of filters for preprocessing
- **Document Scanning:** Mode filter for text preservation

## Notes for Student

- Modify image paths as needed based on your environment
- Experiment with different filter parameters to observe changes
- Consider what type of noise your image contains before selecting a filter
- Compare the visual results to understand filter characteristics
- Think about computational efficiency vs. quality trade-offs when choosing filters

## References

- [PIL Documentation - ImageFilter](https://pillow.readthedocs.io/en/stable/reference/ImageFilter.html)
- [Matplotlib Image Display](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.imshow.html)
- Image Processing fundamentals on filtering techniques
