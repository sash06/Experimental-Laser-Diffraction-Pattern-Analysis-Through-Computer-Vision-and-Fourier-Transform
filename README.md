# Experimental Laser Diffraction Pattern Analysis Using Computer Vision and Frequency Domain Processing

## Overview

This project combines experimental physics and computer vision to analyze laser diffraction patterns.

A physical diffraction setup consisting of a laser source, slit arrangement, and projection screen was designed to generate diffraction patterns. The resulting diffraction image was captured using a camera and analyzed using computer vision and digital image processing techniques.

The workflow includes image preprocessing, feature extraction, frequency-domain analysis, and peak detection to study diffraction characteristics automatically.

---

## Project Workflow

### 1. Experimental Setup

A custom optical setup consisting of:

- Laser source
- Diffraction slit
- Projection screen
- Camera for image acquisition

was used to generate diffraction patterns.

---

### 2. Image Acquisition

The diffraction pattern projected on the screen was captured as a high-resolution image.

---

### 3. Image Preprocessing

- Image loading
- RGB conversion
- Grayscale conversion
- Non-Local Means Denoising

---

### 4. Edge Detection

Diffraction fringes were extracted using the Canny Edge Detection algorithm.

---

### 5. Texture Analysis

Local Binary Pattern (LBP) was used to analyze texture variations within the diffraction image.

---

### 6. Frequency Domain Analysis

Fast Fourier Transform (FFT) was applied to transform the diffraction image into the frequency domain.

---

### 7. Frequency Peak Detection

Dominant frequency peaks were detected from the Fourier spectrum using two-dimensional local peak detection.

---

### 8. Intensity Profile Analysis

The central intensity profile of the diffraction pattern was extracted and analyzed using signal peak detection.

---

## Technologies Used

- Python
- OpenCV
- NumPy
- Matplotlib
- SciPy
- Scikit-image
- Google Colab

---

## Computer Vision Techniques

- Image Preprocessing
- Noise Reduction
- Edge Detection
- Texture Analysis
- Fast Fourier Transform
- Frequency Domain Analysis
- Peak Detection
- Intensity Profile Analysis

---

## Applications

- Optical Physics
- Laser Experiments
- Diffraction Pattern Analysis
- Scientific Image Processing
- Computer Vision
- Digital Signal Processing

---

## Project Outcome

This project demonstrates how classical computer vision techniques can automate the analysis of experimentally generated laser diffraction patterns, enabling efficient extraction of structural and frequency-domain information.

---

## Achievement

🏆 Winner – IBM Competition Day 2025

This project was presented during IBM Competition Day and received the Winner Award for successfully integrating an experimental optical setup with computer vision-based diffraction pattern analysis.

---

## Future Enhancements

- Automatic diffraction pattern classification
- Deep learning-based pattern recognition
- Real-time camera integration
- Measurement of slit spacing from diffraction data
- Interactive analysis dashboard
