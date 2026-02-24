# Document Detection and OCR using ORB and Tesseract

A computer vision-based document detection and text extraction system built using OpenCV and Tesseract OCR. The project detects an Aadhaar card from a complex background image using feature matching and homography, extracts the document region, enhances it for text recognition, and classifies the document type based on keyword analysis.

## Overview

This system performs the following steps:

1. Detects an Aadhaar card inside a larger image using ORB feature detection.
2. Matches keypoints between reference and input images.
3. Computes homography to locate the document.
4. Warps the detected region to a fronto-parallel view.
5. Applies image preprocessing for better OCR accuracy.
6. Extracts multilingual text (English + Hindi) using Tesseract.
7. Classifies the document as Aadhaar, Driving Licence, or Unknown.

## Features

- ORB feature detection and descriptor matching
- Brute Force Matcher with Hamming distance
- Homography estimation using RANSAC
- Perspective transformation for document extraction
- Image enhancement for OCR (denoising, adaptive thresholding, resizing)
- Multilingual OCR support (English and Hindi)
- Keyword-based document classification

## Tech Stack

- Python
- OpenCV
- NumPy
- Matplotlib
- PyTesseract
- Tesseract OCR Engine

## Project Workflow

### 1. Feature Detection

- ORB detects keypoints in both reference and input images.
- Descriptors are computed for matching.

### 2. Feature Matching

- Brute Force Matcher matches descriptors.
- Top matches are selected based on distance.

### 3. Homography Estimation

- Matching keypoints are used to compute homography.
- The reference card boundary is projected onto the input image.

### 4. Perspective Correction

- The detected card region is warped to a straight, front-facing view.

### 5. Image Preprocessing

- Convert to grayscale
- Bilateral filtering for denoising
- Adaptive thresholding
- Image resizing for improved OCR accuracy

### 6. Text Extraction

- Tesseract OCR extracts text using:
  - English language model
  - Hindi language model

### 7. Document Classification

The extracted text is searched for keywords such as:

For Aadhaar:
- aadhaar
- government of india
- uidai
- आधार
- भारत सरकार

For Driving Licence:
- driving
- licence
- union

Based on keyword presence, the document is classified accordingly.

## Installation

1. Clone the repository:
   git clone https://github.com/your-username/your-repo-name.git

2. Install required Python packages:
   pip install opencv-python numpy matplotlib pytesseract

3. Install Tesseract OCR:
   - macOS: brew install tesseract
   - Ubuntu: sudo apt install tesseract-ocr
   - Windows: Install from official Tesseract repository

4. Update the Tesseract path in the script if required:
   pytesseract.pytesseract.tesseract_cmd = 'path_to_tesseract'

## Usage

1. Replace the reference image path with a clean, cropped Aadhaar template.
2. Replace the input image path with an image containing the document.
3. Run the script:
   python script_name.py

The system will:
- Display detected keypoints
- Show matched features
- Highlight detected document region
- Display extracted card
- Print extracted text
- Classify document type

## Output

- Visualized keypoints and matches
- Detected document boundary
- Warped document image
- Extracted OCR text
- Final document classification

## Future Improvements

- Support for multiple document types
- Deep learning-based document detection
- Improved OCR accuracy with preprocessing optimization
- Structured data extraction (Name, DOB, ID number)
- Real-time webcam-based detection

## Conclusion

This project demonstrates a complete end-to-end document detection and OCR pipeline using classical computer vision techniques. By combining feature-based matching, homography estimation, perspective correction, and multilingual OCR, the system effectively detects and extracts structured information from identity documents. The implementation highlights practical applications of computer vision in document verification, automation, and intelligent data extraction systems.
