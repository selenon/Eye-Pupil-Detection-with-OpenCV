# Eye Pupil Detection with OpenCV

A computer vision implementation for robust pupil detection and tracking using OpenCV and Python.

## Overview

This project provides reliable pupil detection from eye images, building upon OpenCV's face and eye detection capabilities. While OpenCV offers HAARCASCADE classifiers for basic face and eye detection, this implementation focuses specifically on accurate pupil localization.

## Technical Approach

### Detection Algorithm

1. **Image Preprocessing**
   - Input eye image acquisition
   - Color denoising and Gaussian blur for noise reduction
   - Grayscale conversion
   - Image inversion for enhanced contrast

2. **Morphological Processing**
   - Erosion transform to reduce noise artifacts
   - Binary thresholding (threshold value: 220)
   - Contour detection and hierarchy analysis

3. **Pupil Localization**
   - Identify largest detectable object
   - Filter contour with center nearest to image center
   - Calculate object center point and dimensions
   - Circle highlighting for visualization

### Enhanced Detection (v2)

The improved version incorporates:
- Advanced color image denoising
- Gaussian blur for superior pre-processing
- Smart contour filtering based on center proximity
- Optimized segmentation for eyeball detection

## Implementation

### Requirements
- OpenCV 3+
- Python 3.6+

### Usage
```bash
# Basic pupil detection
python detect_pupil.py --image_dir /path/to/eye/images

# Enhanced detection with improved accuracy
python detect_pupil_v2.py --image_dir /path/to/eye/images
```

## Technical References

- **Morphological Erosion**: OpenCV documentation on structural operations
- **Contour Analysis**: Advanced contour detection and hierarchy management
- **Image Denoising**: Non-local means denoising techniques
- **Smoothing Filters**: Gaussian and bilateral filtering methods

## Project Structure

```
├── detect_pupil.py          # Basic pupil detection implementation
├── detect_pupil_v2.py       # Enhanced accuracy version
├── Eye Images/              # Sample eye image dataset
└── LICENSE
```

## Applications

This pupil detection system serves as a foundation for:
- Eye-tracking systems
- Behavioral analysis
- Accessibility interfaces
- Biometric authentication
- Human-computer interaction research
