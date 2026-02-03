# DIP TASK-06: Frequency Domain Filtering using FFT

## Submitted By: IMAMA TANVEER AWAN 
## Roll No - 2023-SE-28

## Task Overview

This task demonstrates **Frequency Domain Image Processing** using the Fast Fourier Transform (FFT). The objective is to decompose images into their frequency components (magnitude and phase spectra) and apply frequency-based filtering to separate low-frequency and high-frequency information from images.

## What This Task Does

The task performs the following operations on grayscale images:

1. **Load Images**: Read images in grayscale format (cat.jpg and building.jpg)
2. **Compute 2D FFT**: Apply Fast Fourier Transform to convert images from spatial domain to frequency domain
3. **Frequency Shift**: Shift the zero-frequency component to the center using `fftshift()` for better visualization
4. **Compute Spectra**:
   - **Magnitude Spectrum**: Logarithmic scale representation of frequency components' amplitude
   - **Phase Spectrum**: Angular information of frequency components
5. **Frequency Filtering**:
   - **Low-Pass Filter**: Creates a circular mask to extract low-frequency components (smooth regions, overall structure)
   - **High-Pass Filter**: Complements the low-pass filter to extract high-frequency components (edges, fine details)
6. **Inverse FFT**: Transform filtered frequency-domain data back to spatial domain
7. **Visualization**: Display original image alongside low-frequency and high-frequency filtered results

## Learning Objectives

- Understand frequency domain representation of images
- Learn how to apply FFT to images
- Understand the relationship between magnitude and phase spectra
- Apply frequency-based filtering techniques (low-pass and high-pass)
- Visualize frequency components and their effects on image reconstruction

## Task Prompt & Instructions
```
### **Lab Task Prompt:**

**"Perform Frequency Domain Image Analysis using FFT"**

**Instructions:**
1. Load a grayscale image from disk
2. Compute the 2D Fast Fourier Transform (FFT) of the image
3. Shift the zero-frequency component to the center using `fftshift()`
4. Compute and visualize:
   - Magnitude spectrum (use logarithmic scale for better visualization)
   - Phase spectrum
5. Design and apply:
   - A **low-pass circular filter** with radius r=30 to extract low-frequency components
   - A **high-pass filter** (complement of low-pass) to extract high-frequency components
6. Apply inverse FFT (`ifft2()`) to convert filtered frequency data back to spatial domain
7. Compare and display:
   - Original image
   - Low-frequency filtered image (smooth, blurred version)
   - High-frequency filtered image (edges and fine details)
8. Repeat the process for at least two different images to validate the filtering approach
```
## Key Concepts

| Concept | Description |
|---------|-------------|
| **FFT (Fast Fourier Transform)** | Algorithm to convert image data from spatial domain to frequency domain |
| **Magnitude Spectrum** | Represents the amplitude of each frequency component |
| **Phase Spectrum** | Represents the angular/directional information of frequency components |
| **Low-Pass Filter** | Attenuates high frequencies; results in blurred, smoothed images |
| **High-Pass Filter** | Attenuates low frequencies; enhances edges and fine details |
| **Frequency Domain** | Representation of image as a sum of sinusoidal components at different frequencies |

## Code Structure

The implementation is organized in the following steps:

1. **Import Libraries**: NumPy, OpenCV, Matplotlib
2. **Image Processing Pipeline**:
   - Load image → Compute FFT → Shift zero frequency → Compute spectra
   - Create filter masks → Apply filters → Inverse FFT → Display results
3. **Visualization**: Side-by-side comparison of magnitude and phase spectra, and filtered results

## Expected Output

For each input image, you should observe:

- **Low-Frequency Image**: A smoothed, blurred version emphasizing overall image structure and intensity variations
- **High-Frequency Image**: Edges, boundaries, and fine details of the image become prominent

## Usage

Run each cell in the Jupyter notebook sequentially to:
1. Import necessary libraries
2. Load the first image (cat.jpg)
3. Perform FFT analysis and filtering
4. Display frequency spectra
5. Compare low-pass and high-pass filtered results
6. Repeat for the second image (building.jpg)

## Requirements

- **Python 3.x**
- **Libraries**: OpenCV (cv2), NumPy, Matplotlib
- **Input Images**: cat.jpg, building.jpg (located in `/Dip_Tasks/` directory)

## Notes

- The log-scale transformation (`np.log()`) of the magnitude spectrum improves visualization by compressing the dynamic range
- The circular filter mask with radius 30 is a Gaussian-like cutoff; you can experiment with different radii for different filtering effects
- The phase spectrum is crucial for image reconstruction; losing phase information results in significant image degradation

