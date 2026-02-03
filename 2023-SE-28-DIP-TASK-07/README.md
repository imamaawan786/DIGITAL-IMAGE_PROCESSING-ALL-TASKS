# 2023-SE-28 DIP Task 07: Frequency Domain Image Filtering

## Submitted By: IMAMA TANVEER AWAN 
## Roll No - 2023-SE-28

## Task Overview

This task focuses on **Frequency Domain Image Processing** using the Fourier Transform. The objective is to implement and compare various low-pass and high-pass filtering techniques in the frequency domain and compare them with spatial domain filtering approaches.

### What This Task Does

This lab task demonstrates:

1. **Fourier Transform Processing**: Converting images from spatial domain to frequency domain using 2D FFT
2. **Low-Pass Filtering (LPF)**: Implementing three types of LPF filters to blur/smooth images:
   - Ideal LPF: Sharp cutoff in frequency domain
   - Butterworth LPF: Smooth transition filter
   - Gaussian LPF: Gaussian curve-based filtering

3. **High-Pass Filtering (HPF)**: Implementing three types of HPF filters to enhance edges/details:
   - Ideal HPF: Sharp edge enhancement
   - Butterworth HPF: Smooth edge enhancement
   - Gaussian HPF: Gaussian-based edge enhancement

4. **Frequency Domain vs Spatial Domain**: Comparing frequency-based filtering with traditional spatial Gaussian blur

## Key Concepts

### Low-Pass Filters (LPF)
- **Purpose**: Remove high-frequency components (noise, edges) to blur/smooth images
- **Effect**: Blurs the image, reduces detail, removes noise
- **Cutoff Frequency**: Determines which frequencies are suppressed

### High-Pass Filters (HPF)
- **Purpose**: Emphasize high-frequency components (edges, details)
- **Effect**: Enhances edges, sharpens image, highlights rapid intensity changes
- **Mathematical Relationship**: HPF = 1 - LPF

### Filter Types

#### Ideal Filter
```
Mathematical Form: Circular mask with sharp cutoff at distance D₀
Characteristics: Sharp frequency cutoff, may cause ringing artifacts
```

#### Butterworth Filter
```
Mathematical Form: H(u,v) = 1 / (1 + (D(u,v)/D₀)^(2n))
Characteristics: Smooth transition, no ringing, adjustable order (n)
```

#### Gaussian Filter
```
Mathematical Form: H(u,v) = exp(-(D(u,v)²)/(2D₀²))
Characteristics: Smoothest transition, no ringing, natural appearance
```

## Code Structure

### Main Functions

1. **`load_image(image_path)`**
   - Loads image and converts to grayscale
   - Input: Image file path
   - Output: Grayscale image array

2. **`compute_fft(image)`**
   - Computes 2D Fourier Transform with FFT shift
   - Converts spatial domain to frequency domain

3. **Low-Pass Filter Creators**
   - `create_lpf_ideal(shape, cutoff)`: Ideal LPF mask
   - `create_lpf_butterworth(shape, cutoff, order)`: Butterworth LPF mask
   - `create_lpf_gaussian(shape, cutoff)`: Gaussian LPF mask

4. **High-Pass Filter Creators**
   - `create_hpf_ideal(shape, cutoff)`: Ideal HPF mask (1 - LPF)
   - `create_hpf_butterworth(shape, cutoff, order)`: Butterworth HPF mask
   - `create_hpf_gaussian(shape, cutoff)`: Gaussian HPF mask

5. **`apply_filter(image, filter_mask)`**
   - Applies filter in frequency domain
   - Performs inverse FFT to return to spatial domain
   - Returns filtered image

6. **`display_image(image, title)`**
   - Displays image with title using matplotlib

## Implementation Details

### Process Flow
1. Load grayscale image
2. Compute 2D FFT and shift zero frequency to center
3. Create filter mask (LPF or HPF)
4. Multiply FFT with filter mask
5. Perform inverse FFT to get filtered image
6. Display results

### Parameters
- **`cutoff_value`**: Frequency cutoff (default: 60 pixels)
  - Lower values: More aggressive filtering
  - Higher values: Less filtering
- **`order`**: For Butterworth filter (default: 2)
  - Higher values: Sharper transition

## Running the Task

### Prerequisites
```bash
pip install numpy opencv-python matplotlib
```

### Execution
1. Open the Jupyter Notebook `2023-SE-28-DIP-TASK-07.ipynb`
2. Update image paths as needed (e.g., `/content/cat.jpg`, `/content/building.jpg`)
3. Run all cells to generate filtered output

### Customization
Modify these parameters to observe different effects:
```python
cutoff_value = 60  # Change this value to observe effects
order = 2          # For Butterworth filter (higher = sharper)
```

## Expected Results

### Low-Pass Filtering Effects
- Image becomes blurred/smoothed
- Fine details are reduced
- Noise is suppressed
- Ideal filter may show ringing artifacts

### High-Pass Filtering Effects
- Edges are enhanced
- Details become more prominent
- Background is suppressed
- Suitable for edge detection and sharpening

### Comparison
The task compares:
- Frequency domain filtering (theoretical approach)
- Spatial domain Gaussian blur (practical approach)
- Different filter types and their characteristics

## Learning Objectives

Upon completing this task, you should understand:
1. ✓ How to compute and interpret the Fourier Transform
2. ✓ Difference between frequency and spatial domain filtering
3. ✓ How different filter types (Ideal, Butterworth, Gaussian) affect images
4. ✓ The relationship between HPF and LPF (complementary filters)
5. ✓ Trade-offs between filter types (sharpness vs artifacts)
6. ✓ Practical applications of filtering in image processing

## Original Lab Task Prompt
```
---

### **Lab Task 7: Frequency Domain Image Filtering**

**Objective**: Implement and analyze frequency domain filtering techniques using the Fourier Transform for image processing.

**Task Description**:

Design and implement a comprehensive image filtering system that:

1. **Load and Prepare Image**
   - Load any grayscale image
   - Compute 2D FFT to convert to frequency domain
   - Properly shift zero frequency to center for visualization

2. **Implement Low-Pass Filters (LPF)**
   - Create an Ideal Low-Pass Filter mask
   - Create a Butterworth Low-Pass Filter mask with adjustable order
   - Create a Gaussian Low-Pass Filter mask
   - Apply each filter and display results

3. **Implement High-Pass Filters (HPF)**
   - Create corresponding Ideal HPF (derived from LPF)
   - Create corresponding Butterworth HPF
   - Create corresponding Gaussian HPF
   - Apply each filter and display results

4. **Frequency Domain Analysis**
   - Compare filtering results from different filter types
   - Observe and document effects of cutoff frequency variations
   - Analyze characteristics of each filter type

5. **Comparison with Spatial Domain**
   - Apply spatial Gaussian blur for comparison
   - Document differences between frequency and spatial filtering
   - Discuss computational aspects
```
**Requirements**:
- Implement all filter types (Ideal, Butterworth, Gaussian)
- Implement both LPF and HPF variants
- Test on at least 2 different images
- Display original and filtered results
- Include proper FFT shifting and inverse operations
- Use adjustable cutoff frequencies and parameters

**Deliverables**:
- Working Jupyter Notebook with all implementations
- Visual results showing:
  - Original image
  - All 3 LPF variants (with same cutoff)
  - All 3 HPF variants (with same cutoff)
  - Spatial filtering comparison
- Clear output titles and legends
- Documented code with explanations

**Key Points to Explore**:
- How does cutoff frequency affect filtering results?
- What are the differences between filter types?
- Why do Ideal filters show ringing artifacts?
- How does Butterworth order parameter affect results?
- How do frequency domain filters compare to spatial domain filters?

---

## Files

- `2023-SE-28-DIP-TASK-07.ipynb`: Main implementation notebook
- `README.md`: This documentation file

## Conclusion

This task provides practical experience with frequency domain image processing, a fundamental technique in Digital Image Processing. The implementation demonstrates how mathematical transformations enable different approaches to achieve similar results with varying characteristics and trade-offs.

---

**Student ID**: 2023-SE-28  
**Course**: Digital Image Processing (DIP)  
**Task**: Task 07 - Frequency Domain Image Filtering
