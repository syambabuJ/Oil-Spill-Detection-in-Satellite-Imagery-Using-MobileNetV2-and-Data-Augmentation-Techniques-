#  Oil Spill Detection in Satellite Imagery Using MobileNetV2

A lightweight deep learning model for detecting oil spills in satellite images using MobileNetV2 and synthetic data augmentation. The system processes EuroSAT satellite imagery, extracts water bodies, and classifies clean vs. oil-contaminated regions using transfer learning.

With 94% detection accuracy, it generates heatmaps and contamination reports for environmental monitoring and supports real-time deployment on edge or cloud platforms.

---

##  Features

- Transfer Learning (MobileNetV2): Efficient and accurate oil spill detection.  
- Synthetic Data Augmentation: OpenCV-based spill generation to enhance training.  
- Real-Time Detection: Fast image processing for immediate results.  
- Lightweight & Deployable: Runs efficiently on low-resource environments.  
- High Accuracy: 94% detection rate with balanced precision and recall.


##  Tech Stack

- Language: Python  
- Frameworks: TensorFlow / Keras  
- Libraries: OpenCV, NumPy  
- Dataset: EuroSAT Satellite Imagery  



##  System Overview

1. Image Acquisition: Load and preprocess EuroSAT satellite images.  
2. Water Body Extraction: Detect relevant ocean or coastal regions.  
3. Synthetic Spill Generation: Create realistic oil patches for augmentation.  
4. Model Training: Fine-tune MobileNetV2 using transfer learning.  
5. Detection & Visualization: Generate probability heatmaps and contamination reports.

---

##  Model Performance

| Metric      | Score |
|--------------|-------|
| Accuracy | 94.2% |
| Precision| 92.8% |
| Recall  | 95.1% |


