# Document Detection and OCR using ORB and Tesseract

A computer vision-based identity document detection and text extraction system built using OpenCV and Tesseract OCR. The project detects Aadhaar and PAN cards from complex background images using feature matching and homography, extracts the document region, enhances it for OCR, and classifies the document type based on extracted textual content.

The system was validated using a custom dataset of Aadhaar and PAN card images captured under varied real-world conditions.

## Overview

This pipeline performs:

1. ORB-based feature detection between reference and input images  
2. Keypoint matching using Brute Force Matcher  
3. Homography estimation with RANSAC  
4. Perspective correction of the detected document  
5. Image preprocessing for OCR enhancement  
6. Multilingual OCR extraction (English + Hindi)  
7. Keyword-based document classification

## Custom Dataset

A custom dataset was created consisting of Aadhaar and PAN card images captured with:

- Different lighting conditions  
- Rotations and perspective distortions  
- Background variations  
- Camera-captured and scanned formats  

Document classes are inferred from filenames:
training/
adhaar_01.jpg
pan_01.jpg

---

## Features

- ORB feature detection and descriptor matching  
- Homography-based document localization  
- Perspective transformation  
- Adaptive thresholding and denoising for OCR  
- Multilingual text extraction  
- Rule-based document classification  

---


## Tech Stack

- Python  
- OpenCV  
- NumPy  
- Matplotlib  
- PyTesseract  
- Tesseract OCR Engine  

## Project Workflow

### 1. Custom Dataset Preparation

- A custom dataset of Aadhaar and PAN card images was created.
- All images are stored in a single folder.
- Document labels are automatically inferred from filenames:
  - Files containing "adhaar" → Aadhaar class
  - Files containing "pan" → PAN class
- The dataset includes real-world variations such as lighting changes, rotation, and background noise.

---

### 2. Data Preprocessing and Augmentation

- Images are resized to 224x224.
- Random horizontal flipping and rotation are applied.
- Pixel normalization is performed using ImageNet standards.
- Dataset is split into training and validation sets (80/20 split).

---

### 3. Document Classification (Transfer Learning)

- A pretrained ResNet18 model is used.
- The final fully connected layer is modified for binary classification (Aadhaar vs PAN).
- Model is trained using CrossEntropyLoss and Adam optimizer.
- Validation accuracy is computed to evaluate performance.

---

### 4. Feature-Based Document Detection

- ORB detects keypoints in both reference and input images.
- Descriptors are computed and matched using Brute Force Matcher.
- Top matches are selected based on Hamming distance.

---

### 5. Homography Estimation

- Matching keypoints are used to compute homography using RANSAC.
- The document boundary is projected onto the input image.

---

### 6. Perspective Correction

- The detected document region is warped to a fronto-parallel view.
- Ensures clean alignment for OCR processing.

---

### 7. Image Preprocessing for OCR

- Convert to grayscale  
- Apply bilateral filtering for denoising  
- Apply adaptive thresholding  
- Resize image to improve OCR readability  

---

### 8. Text Extraction

- Tesseract OCR extracts multilingual text:
  - English language model  
  - Hindi language model  

---

### 9. Document Classification via Text Verification

Extracted text is searched for document-specific keywords.

**For Aadhaar:**
- aadhaar  
- government of india  
- uidai  
- आधार  
- भारत सरकार  

**For PAN:**
- income tax department  
- permanent account number  
- pan  

Final document type is determined based on model prediction and keyword validation.

---

## Usage

1. Upload or prepare the custom dataset inside the training folder.
2. Train the classification model.
3. Provide an input image containing the document.
   python main.py

The system will:
- Classify the document (Aadhaar or PAN)
- Detect and localize the document
- Apply perspective correction
- Perform OCR
- Validate and output final document type

## Output

- Validation accuracy of classification model
- Detected document boundary visualization
- Warped document image
- Extracted OCR text
- Final document classification

## Future Improvements

- Multi-class document support
- Deep learning-based object detection (YOLO/Faster R-CNN)
- Structured field extraction using NLP
- Automated batch document processing
- Deployment as web application (Flask/FastAPI)

## Conclusion

This project presents a complete end-to-end identity document processing system combining deep learning-based document classification with classical computer vision techniques and OCR. By training on a custom dataset and validating under real-world conditions, the system demonstrates robustness, scalability, and practical applicability in automated identity verification and document digitization workflows.
