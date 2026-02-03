# DIP Task 10: Image Compression using Huffman Coding and JPEG-like DCT Compression

## Submitted By: IMAMA TANVEER AWAN 
## Roll No - 2023-SE-28

## Task Overview

This task focuses on implementing and comparing two fundamental image compression techniques:

1. **Huffman Coding**: A lossless entropy encoding method that assigns variable-length binary codes to pixel values based on their frequency.
2. **JPEG-like DCT (Discrete Cosine Transform) Compression**: A lossy compression technique that transforms image blocks into frequency domain and quantizes the coefficients.

The task analyzes the performance of these compression methods using standard image quality metrics.

---

## Objectives

- Implement Huffman coding to build a frequency-based binary tree and generate optimal codes for pixel values
- Apply JPEG-like compression using 8×8 block-based DCT transformation
- Calculate and compare compression metrics including:
  - **Compression Ratio (CR)**: Ratio of original size to compressed size
  - **Mean Squared Error (MSE)**: Measure of pixel-level differences
  - **Peak Signal-to-Noise Ratio (PSNR)**: Logarithmic measure of compression quality
  - **Rate-Distortion (RD)**: Bits per pixel after compression

---

## Implementation Details

### Components

#### 1. **HuffmanNode Class**
- Represents nodes in the Huffman tree
- Stores symbol (pixel value), frequency, and left/right child references
- Implements comparison operator for heap operations

#### 2. **Huffman Coding Functions**

- `build_huffman_tree(image)`: 
  - Extracts pixel values and their frequencies
  - Constructs a min-heap of nodes
  - Builds the Huffman tree by repeatedly merging smallest frequency nodes
  - Returns the root node and frequency dictionary

- `generate_codes(node, code="", codes={})`:
  - Recursively traverses the Huffman tree
  - Assigns binary codes: "0" for left, "1" for right
  - Returns a dictionary mapping pixel values to their Huffman codes

#### 3. **JPEG-like DCT Compression**

- `dct2(block)`: Applies 2D Discrete Cosine Transform using OpenCV
- `idct2(block)`: Applies inverse DCT to reconstruct the image
- `jpeg_compress(image, q=50)`:
  - Pads image to multiple of 8 pixels
  - Divides image into 8×8 blocks
  - Applies DCT to each block
  - Quantizes coefficients using a standard JPEG quantization matrix scaled by quality factor
  - Applies inverse DCT to reconstruct the block
  - Removes padding and clips values to [0, 255] range

#### 4. **Metric Functions**

- `mse(original, compressed)`: Calculates mean squared error
- `psnr(mse_val)`: Computes PSNR (higher is better, typically 30-50 dB for good quality)
- `compression_ratio(original_size, compressed_size)`: Calculates CR

---

## Algorithm Flow

### Huffman Coding Process:
1. Flatten the image into a 1D array of pixel values
2. Count frequency of each pixel value
3. Create leaf nodes for each unique pixel value
4. Build binary tree by repeatedly:
   - Extracting two nodes with minimum frequency
   - Creating a parent node with combined frequency
   - Inserting parent back into heap
5. Generate Huffman codes by traversing tree
6. Calculate total encoded bits: $\sum (\text{frequency} \times \text{code length})$

### JPEG-like DCT Compression Process:
1. Pad image to ensure dimensions are multiples of 8
2. Subtract 128 from all pixel values (center around zero)
3. For each 8×8 block:
   - Apply DCT transformation
   - Quantize by dividing by quality matrix and rounding
   - Dequantize by multiplying back by quality matrix
   - Apply inverse DCT
4. Add 128 back and clip to valid range [0, 255]

---

## Input/Output Specifications

### Input
- **Image file**: `image11.jpeg` (grayscale format)
- Load using: `cv2.imread("image11.jpeg", cv2.IMREAD_GRAYSCALE)`

### Output
Printed metrics:
```
Compression Ratio: <float>
MSE: <float>
PSNR: <float> dB
Rate Distortion: <float> bits/pixel
```

Visual output:
- Side-by-side comparison of original and compressed images displayed using Matplotlib

---

## Key Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| Quality Factor (q) | 50 | Controls JPEG quantization (1-100, higher = better quality but less compression) |
| Block Size | 8 | Fixed block size for DCT transformation |
| Quantization Matrix | JPEG Standard | Perceptually-weighted quantization coefficients |

---

## Expected Outcomes

- **Huffman Coding**: Reduces data by exploiting pixel value frequency distribution (typically 10-30% reduction for natural images)
- **JPEG Compression**: Achieves higher compression (5-10x) with controlled quality loss
- **PSNR**: Typically 30+ dB for acceptable image quality
- **Compression Ratio**: Higher CR indicates better compression
- **Rate-Distortion**: Lower RD indicates efficient compression

---

## Code Execution Steps

1. Ensure required libraries are installed:
   ```bash
   pip install opencv-python numpy matplotlib
   ```

2. Ensure `image11.jpeg` is in the same directory as the notebook

3. Run all cells in sequence:
   - Import libraries and define classes
   - Define Huffman coding functions
   - Define DCT compression functions
   - Define metric functions
   - Execute main compression pipeline
   - Display results

---

## Lab Task Prompt (As Given)
```
**Implement image compression using Huffman Coding and JPEG-like DCT Compression. Your task is to:**

1. **Implement Huffman Coding:**
   - Build a Huffman tree from image pixel frequencies
   - Generate Huffman codes for each pixel value
   - Calculate theoretical compression ratio based on entropy

2. **Implement JPEG-like Compression:**
   - Apply DCT transformation on 8×8 image blocks
   - Quantize the DCT coefficients using a standard quantization matrix
   - Reconstruct the image using inverse DCT

3. **Evaluate Performance:**
   - Calculate compression ratio (original bits / compressed bits)
   - Compute Mean Squared Error (MSE) between original and compressed
   - Calculate Peak Signal-to-Noise Ratio (PSNR)
   - Determine Rate-Distortion (bits per pixel)

4. **Visualize Results:**
   - Display original and compressed images side-by-side
   - Print all compression metrics
```
---

## Learning Outcomes

By completing this task, you will understand:
- How entropy-based compression works (Huffman coding)
- How transform-based lossy compression works (DCT/JPEG)
- How to measure and balance compression vs. quality
- Practical applications of signal processing in image compression
- Trade-offs between lossless and lossy compression techniques

---

## References

- Huffman Coding: https://en.wikipedia.org/wiki/Huffman_coding
- JPEG Standard: https://en.wikipedia.org/wiki/JPEG
- Discrete Cosine Transform: https://docs.opencv.org/master/d2/de8/group__core__array.html#gadd6cf9baf2b8b704a11b5f04aae4d014

---

## Notes

- The current implementation has a potential bug in `generate_codes()` function: the `codes={}` default parameter is mutable and persists across calls. Consider using `codes=None` and initializing inside the function.
- Quality factor (q) in JPEG compression inversely affects compression (higher q = larger file, better quality)
- Huffman codes are optimal only when symbol frequencies follow the entropy distribution

---

**Author**: DIP Lab Tasks 2023  
**Code ID**: 2023-SE-28-DIP-TASK-10  
**Date**: 2023
