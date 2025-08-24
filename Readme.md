# Structural Change Detection in Facial Images

## Overview
This project detects and quantifies visual changes between two aligned RGB facial images, simulating anatomical changes. Sample images demonstrate the effects of red light treatment on patients.

## Methods Used
1. **Preprocessing**
   - Resize images to 256×256 pixels.
   - Apply Gaussian blur to reduce noise.
   - Convert to grayscale for improved processing.

2. **Change Detection**
   - Generate pixel-wise change maps and highlight changes via thresholding.
   - Compute structural differences using **SSIM** (Structural Similarity Index).
   - Visualize difference maps as heatmaps.
   - Quantify percent area changed using pixel-wise thresholding.

3. **Bonus Task #1: Anatomical Segmentation**
   - Detect edges using Canny edge detection.
   - Extract contours and identify largest areas.
   - Create masks from largest contour to compute overlap (IoU) and deviation.

4. **Bonus Task #2: Lip Segmentation**
   - Preprocess images with resizing and denoising.
   - Convert to HSV color space for better separation.
   - Apply thresholding in light/medium red range to segment lips.
   - Use morphological operations to filter the largest connected component.
   - Compute IoU between before/after masks.

## Quantitative Outputs
- SSIM difference map
- Percent area changed
- Contour deviation
- IoU

## Requirements
- Python 3.x
- OpenCV
- NumPy
- Matplotlib
- Scikit-image

## Usage
1. Place `before` and `after` images in the `data` folder.
2. Run the Jupyter Notebook to generate heatmaps, masks, and metrics.

