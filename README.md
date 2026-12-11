# Classical Iguana Instance Segmentation

Classical computer vision pipeline for segmenting occluded iguana instances using color difference channels, CLAHE, Gaussian blur, Otsu thresholding, morphological operations, and contour filtering. Developed for the Digital Image Processing mini project in Semester 4, 2026.

## Overview

This project was particularly challenging because we were required to rely on classical image processing, manually tuning parameters for each individual image. Occlusions from enclosure bars and varying lighting required careful calibration of color channels, thresholding, morphology, and contour selection to isolate target instances accurately.

## Pipeline Stages

1. **RGB Input**: Load raw image data.
2. **Grayscale / Color Difference**: Extract target contrast channel (such as green minus blue channel).
3. **CLAHE**: Enhance local contrast under uneven lighting.
4. **Gaussian Blur**: Smooth high-frequency noise prior to thresholding.
5. **Otsu Thresholding**: Binarize foreground and background automatically from intensity distribution.
6. **Morphological Opening**: Remove small noise specks outside target regions.
7. **Morphological Closing**: Fill internal gaps and bridge broken regions.
8. **Contour Filtering**: Select relevant object contours based on geometric criteria.
9. **Segmented Output**: Render isolated segmentation mask and masked object output.
10. **Ground Truth Comparison**: Evaluate segmentation alignment against reference masks, achieving a mean IoU of 72.25%.

## Visual Results

### Pipeline Image 1
![Pipeline Stage Overview - Image 1](pipeline_1.png)

### Pipeline Image 2
![Pipeline Stage Overview - Image 2](pipeline_2.png)

## Repository Contents

* `animal-classic-segmentation.ipynb` — Google Colab notebook containing the classical segmentation workflow, parameter settings, and evaluation.
* `pipeline_1.png` — Combined stage-by-stage pipeline visualization for Image 1.
* `pipeline_2.png` — Combined stage-by-stage pipeline visualization for Image 2.
