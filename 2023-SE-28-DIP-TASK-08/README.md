# DIP TASK-08: Motion Blur Restoration

## Submitted By: IMAMA TANVEER AWAN 
## Roll No - 2023-SE-28

## Task Overview

This task focuses on **restoring images affected by motion blur** using multiple complementary image processing techniques. Motion blur occurs when there is relative motion between the camera and the subject during exposure, resulting in streaked or blurred images.

## Objectives

1. **Understand motion blur degradation** and its effects on image quality
2. **Implement multiple restoration techniques** to recover sharp details
3. **Compare different methods** to identify the most effective approach
4. **Evaluate restoration quality** using sharpness metrics
5. **Save and download results** in a Google Colab environment

## Restoration Methods Implemented

### Method 1: Unsharp Masking
- Creates a blurred version of the image using Gaussian blur
- Subtracts the blurred version from the original to find edges
- Adds these edges back to enhance sharpness
- **Characteristics**: Most stable, artifact-free, good edge enhancement

### Method 2: Simple Deconvolution
- Uses a motion blur kernel to model the blur effect
- Applies inverse filtering to restore the image
- Implements a simplified deconvolution approach
- **Characteristics**: Attempts to reverse the blur process mathematically

### Method 3: Bilateral Filter + Sharpening
- Applies bilateral filtering for edge-preserving smoothing
- Combines with a strong sharpening kernel
- Reduces noise while enhancing edges
- **Characteristics**: Good for noise reduction while preserving edges

### Method 4: Adaptive Sharpening
- Calculates local variance to identify blurred regions
- Applies stronger sharpening to areas with high blur
- Preserves already-sharp regions
- **Characteristics**: Targets sharpening where needed most

### Method 5: Wiener-inspired Frequency Domain Filtering
- Uses FFT (Fast Fourier Transform) for frequency analysis
- Applies high-pass filtering in frequency domain
- Enhances high-frequency components (edges and details)
- **Characteristics**: Works in frequency domain for global enhancement

## Lab Prompt / Instructions
```
### Setup
1. Upload a motion-blurred image to the notebook
2. Ensure OpenCV and necessary libraries are installed
3. The code will automatically read and process the image

### Execution Steps
1. **Image Upload**: Upload your motion-blurred image file
2. **Method Application**: All 5 restoration methods are applied automatically
3. **Visualization**: A comparison grid shows all methods side-by-side
4. **Quality Assessment**: Sharpness metrics are calculated and displayed
5. **Result Saving**: Results are saved and ready for download

### Input Requirements
- **Format**: JPG, PNG, or BMP image
- **Content**: Motion-blurred image (horizontal motion blur works best)
- **Size**: Any reasonable resolution (tested up to 4K)

### Output Files Generated
- `original_blurred.jpg` - Grayscale version of the input
- `restored_unsharp.jpg` - Result from Unsharp Masking (recommended)
- `restored_bilateral.jpg` - Result from Bilateral + Sharpening
- `restored_adaptive.jpg` - Result from Adaptive Sharpening
- `comparison_before_after.jpg` - Side-by-side before/after comparison
```
## Key Findings

### Best Method: Unsharp Masking ✓
- **Why**: Most stable and artifact-free
- **Advantages**:
  - Preserves original image structure
  - Good edge enhancement without noise amplification
  - Fast computation
  - No complex parameter tuning required
  
### Why Others May Not Work as Well
- **Deconvolution**: Can amplify noise if PSF is not accurately known
- **Richardson-Lucy**: Tends to produce artifacts with unknown motion parameters
- **Frequency Domain**: Can create ringing artifacts at sharp edges

## Quality Metrics

The task calculates **Laplacian variance** as a sharpness metric:
- Higher variance = sharper image
- Improvement percentage shows the enhancement relative to original blur
- Typical improvement: 30-50% depending on blur severity

## Formula Reference

**Unsharp Masking Formula**:
$$\text{Output} = \text{Original} + \lambda(\text{Original} - \text{Blur})$$

Where $\lambda$ (unsharp_amount) controls the enhancement strength

**Sharpness Metric (Laplacian Variance)**:
$$\text{Sharpness} = \text{Var}(\nabla^2 I)$$

## Requirements

```
opencv-python-headless (or opencv-python)
numpy
matplotlib
Google Colab (or Python environment with similar libraries)
```

## How to Use This Task

1. **Open the notebook** in Google Colab or Jupyter
2. **Run the cells** in order
3. **Upload your image** when prompted
4. **View the results** in the output visualizations
5. **Download the best result** (restored_unsharp.jpg)

## Expected Behavior

✅ **Should Work Well For:**
- Horizontal motion blur
- Vertical motion blur
- Images with clear edge details
- Uniform motion blur across the image

⚠️ **May Have Limitations With:**
- Complex multi-directional blur
- Very severe blur (beyond recovery)
- Extreme noise in the original image
- Variable blur across different regions

## Conclusion

This task demonstrates that **simple enhancement techniques often outperform complex deconvolution methods** when the motion parameters are unknown. Unsharp masking provides a practical, stable solution for motion blur restoration without introducing significant artifacts.

## Related Concepts
- Convolution and deconvolution
- Frequency domain processing (FFT)
- Kernel-based filtering
- Sharpness metrics and quality assessment
- Image degradation and restoration

---
**Task Type**: Digital Image Processing (DIP)  
**Student ID**: 2023-SE-28  
**Task**: 08 - Motion Blur Restoration
