<p align="center">
  <img src="assets/fundus-banner.svg" width="100%" alt="Fundus Eye Disease Detection Banner">
</p>
# 👁️ Fundus Eye Disease Detection using OpenCV

<p align="center">
  <b>Automated Retinal Image Analysis | Blood Vessel Segmentation | Lesion Detection</b>
</p>

---

## 🌟 Project Overview

This project focuses on automated analysis of retinal fundus images using computer vision techniques. It uses Python and OpenCV to enhance retinal image quality, identify blood vessel patterns, detect bright retinal lesions, and support normal/abnormal retinal image classification.

The system combines image preprocessing, morphological operations, and image analysis techniques to examine important retinal characteristics.

## 🎯 Objectives

- Enhance retinal fundus images using CLAHE.
- Identify and segment retinal blood vessels.
- Detect bright retinal lesions.
- Extract vessel density and lesion-related measurements.
- Support normal and abnormal retinal image classification.
- Generate visual outputs for retinal image analysis.

## ⚙️ Technologies Used

- Python
- OpenCV
- NumPy
- Matplotlib

## 🔬 Image Processing Workflow

1. **Image Acquisition:** Load the retinal fundus image.
2. **Preprocessing:** Resize the image and convert it into appropriate color spaces.
3. **Contrast Enhancement:** Apply Contrast Limited Adaptive Histogram Equalization (CLAHE).
4. **Blood Vessel Segmentation:** Apply morphological operations and adaptive thresholding.
5. **Lesion Detection:** Analyze bright retinal regions.
6. **Feature Extraction:** Calculate vessel density, lesion count, and lesion area.
7. **Classification:** Support normal/abnormal image categorization based on the extracted findings.

## 📊 Experimental Results

The system evaluates retinal images using the following parameters:

- Vessel Density
- Lesion Count
- Lesion Area
- Detected Abnormalities
- Final Classification

### Analysis Results

![Fundus Analysis Results](results/analysis-results.png)

## 📁 Project Structure

```text
fundus-eye-disease-detection-opencv/
│
├── assets/
│
├── src/
│   └── fundus_detection.py
│
├── results/
│   ├── [Three result images]
│   └── analysis-results.png
│
├── docs/
│
├── requirements.txt
│
└── README.md
```

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/Kamaliramesh64/fundus-eye-disease-detection-opencv.git
```

Navigate to the project directory:

```bash
cd fundus-eye-disease-detection-opencv
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

## 💡 Applications

- Retinal fundus image analysis
- Computer-aided ophthalmic screening research
- Retinal vessel analysis
- Automated lesion identification research
- Biomedical image processing

## ⚠️ Disclaimer

This project is developed for academic and research purposes. Its image-processing outputs are not a substitute for professional ophthalmological examination or clinical diagnosis.

## 👩‍💻 Author

**Kamali R**

B.E. Biomedical Engineering

[GitHub Profile](https://github.com/Kamaliramesh64)

---

<p align="center">
  ⭐ If you find this project interesting, consider giving it a star!
</p>
