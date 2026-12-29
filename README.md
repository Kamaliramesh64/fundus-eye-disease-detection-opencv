 <div align="center">
  <img src="assets/fundus-banner.svg" width="100%" alt="Fundus Eye Disease Detection Banner">
</div>

<div align="center">

### Automated Retinal Image Analysis Using Computer Vision

<br>

![Research](https://img.shields.io/badge/Research-Biomedical%20Image%20Processing-E85D87?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-Biomedical%20Engineering-C084FC?style=for-the-badge)
![Technology](https://img.shields.io/badge/Technology-OpenCV-67C8E8?style=for-the-badge)
![Analysis](https://img.shields.io/badge/Analysis-Retinal%20Image%20Analysis-F4779B?style=for-the-badge)

</div>

---

## 🔬 Project Overview

Retinal fundus imaging provides valuable visual information about the internal structures of the eye. Changes in retinal blood vessels and the presence of abnormal bright regions can be important indicators for ophthalmic screening and research.

This project develops a computer vision-based retinal image analysis system using **Python, OpenCV, NumPy, and Matplotlib**.

The system processes fundus images to enhance image contrast, segment retinal blood vessels, identify bright lesion-like regions, and extract quantitative measurements for normal/abnormal image classification.

The analysis focuses on three retinal image categories: Age-related Macular Degeneration (AMD), Diabetic Retinopathy (DR), and Normal Retina.

## 🎯 Research Objectives

- Enhance retinal fundus image quality using CLAHE.
- Identify and segment retinal blood vessel structures.
- Detect bright retinal regions using image-processing techniques.
- Extract vessel density, lesion count, and lesion area.
- Analyze differences between normal and abnormal retinal images.
- Generate visual outputs and quantitative analysis results.

## ⚙️ Technologies & Techniques

<div align="center">

| Technology | Application |
|:---|:---|
| **Python** | Core implementation |
| **OpenCV** | Image processing and segmentation |
| **NumPy** | Numerical computations |
| **Matplotlib** | Image visualization and result presentation |

</div>

### Image Processing Techniques

| Technique | Purpose |
|:---|:---|
| Image Resizing | Standardize input images to 512 × 512 |
| Grayscale Conversion | Prepare images for intensity-based processing |
| CLAHE | Improve local contrast |
| Morphological Top-Hat | Highlight vessel-related structures |
| Adaptive Thresholding | Support blood vessel segmentation |
| Bright Region Thresholding | Identify bright retinal regions |
| Morphological Opening | Reduce small unwanted regions |
| Contour Detection | Identify and measure candidate regions |

## 🔍 Image Processing Workflow

The system follows a sequential image-processing pipeline.

1. **Image Acquisition:** Load the retinal fundus image.
2. **Image Preprocessing:** Resize the input image and perform color-space conversion.
3. **Contrast Enhancement:** Apply Contrast Limited Adaptive Histogram Equalization (CLAHE).
4. **Blood Vessel Segmentation:** Use morphological top-hat processing and adaptive thresholding.
5. **Bright Lesion Detection:** Identify bright retinal regions using intensity-based thresholding.
6. **Morphological Processing:** Apply morphological opening to refine detected regions.
7. **Feature Extraction:** Calculate vessel density, lesion count, and lesion area.
8. **Classification:** Apply the implemented rule-based classification approach to support normal/abnormal categorization.
9. **Visualization:** Generate processed images and quantitative results.

## 📊 Experimental Results

The system was evaluated using three representative retinal fundus images.

### Quantitative Analysis

The following table presents the extracted measurements.

| Image Category | Vessel Density | Lesion Count | Lesion Area (pixels) | Classification |
|:---|---:|---:|---:|:---|
| AMD Fundus Image | 0.456 | 8 | 1048.5 | Abnormal |
| Diabetic Retinopathy | 0.501 | 15 | 4547.0 | Abnormal |
| Normal Retina | 0.282 | 2 | 1793.0 | Normal |

### Analysis Results Table

<div align="center">
  <img src="results/analysis-results.png" width="95%" alt="Fundus Image Quantitative Analysis Results">
</div>


## 🖼️ Research Visualizations

The following visualizations present the image-processing outputs for the three evaluated retinal fundus images.

### 1. AMD Fundus Image Analysis

<div align="center">
  <img src="results/amd-defected-image.png" width="85%" alt="AMD Fundus Image Analysis">
</div>

### 2. Diabetic Retinopathy Image Analysis

<div align="center">
  <img src="results/diabetic-retinopathy-defected-image.png" width="85%" alt="Diabetic Retinopathy Image Analysis">
</div>

### 3. Normal Retina Image Analysis

<div align="center">
  <img src="results/normal-retina-image.png" width="85%" alt="Normal Retina Image Analysis">
</div>


## 💡 Key Findings

- Retinal vessel density was extracted from all three evaluated fundus images.
- The Diabetic Retinopathy sample produced the highest measured lesion count (15).
- The Diabetic Retinopathy sample also showed the largest measured lesion area (4547.0 pixels).
- The AMD sample showed 8 detected candidate lesions.
- The Normal Retina sample showed 2 detected candidate lesions.
- Quantitative image features were used to support the implemented normal/abnormal classification.

These findings describe the analyzed sample images and should not be interpreted as clinical diagnostic performance.

## ⚠️ Limitations

- Image quality and illumination variations may affect segmentation results.
- Retinal structures can create false-positive detections.
- Bright-region detection alone cannot reliably distinguish different retinal diseases.
- The evaluation uses a limited set of representative images.
- The system has not undergone independent clinical validation.

## 🔮 Future Scope

- Integration of deep learning models for improved retinal disease classification.
- Evaluation using larger and publicly available retinal image datasets.
- Improved lesion segmentation and feature extraction.
- Development of automated retinal disease screening support systems.
- Performance evaluation using sensitivity, specificity, precision, recall, and F1-score.
- Development of a user-friendly interface for retinal image analysis.

## 💻 Installation & Execution

### Clone the Repository

```bash
git clone https://github.com/Kamaliramesh64/fundus-eye-disease-detection-opencv.git
```

### Navigate to the Project Directory

```bash
cd fundus-eye-disease-detection-opencv
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
python src/fundus_detection.py
```

**Note:** The current script expects the input image at `/content/fundus.jpg`. The image path needs to be configured appropriately when running outside the original environment.

## 📁 Project Structure

```text
fundus-eye-disease-detection-opencv/
│
├── assets/
│   ├── fundus-banner.svg
│   └── .gitkeep
│
├── src/
│   └── fundus_detection.py
│
├── results/
│   ├── Three retinal analysis output images
│   └── analysis-results.png
│
├── docs/
│   └── .gitkeep
│
├── requirements.txt
│
└── README.md
```

## 🏥 Applications

- Biomedical image processing research
- Retinal fundus image analysis
- Blood vessel segmentation research
- Automated identification of candidate retinal abnormalities
- Computer-aided ophthalmic screening research

## ⚠️ Disclaimer

This project is developed for academic and research purposes. The detected bright regions and extracted measurements are image-processing outputs, not confirmed disease diagnoses. The system is not clinically validated and must not replace professional ophthalmological examination.

---

<div align="center">

### 👁️ Analyze • Process • Detect

*Academic Project | Biomedical Engineering*

**Developed by Kamali R**

[GitHub Profile](https://github.com/Kamaliramesh64)

⭐ If you find this project interesting, consider giving it a star!

</div>
