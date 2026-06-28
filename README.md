# 🦷 OrthoFinix.AI

> **AI-Powered Clinical Smile & Dental X-ray Analysis using Computer Vision and Deep Learning**

OrthoFinix.AI is an AI-powered **Clinical Decision Support System (CDSS)** that assists dentists and orthodontists in analyzing **facial smile photographs** and **dental radiographs (X-rays)**. The application leverages **MediaPipe Face Landmarker** for smile analysis and a **YOLOv8 Instance Segmentation** model for dental pathology detection, producing annotated images, quantitative clinical measurements, AI-assisted recommendations, and professional PDF reports.

> **Disclaimer:** This application is intended to assist dental professionals and should not be used as a substitute for professional diagnosis.

---

# ✨ Features

## 😊 Smile Analysis

* 468 facial landmark detection
* Automatic face alignment
* Smile symmetry analysis
* Dental midline deviation measurement
* Commissural plane cant estimation
* Upper incisor display estimation
* Esthetic score calculation
* AI-generated clinical recommendations
* Annotated facial image generation

---

## 🦷 Dental X-ray Analysis

* YOLOv8 Instance Segmentation
* Automatic dental pathology detection
* Confidence score estimation
* Clinical classification of findings
* AI-assisted recommendations
* Annotated radiographs
* Professional PDF report generation

---

## 📄 Clinical Report Generation

* Patient demographic information
* AI findings
* Clinical measurements
* Clinical interpretation
* Confidence scores
* HTML report preview
* Downloadable PDF report

---

# 🏗️ System Architecture

```text
                    Patient Image
                           │
         ┌─────────────────┴─────────────────┐
         │                                   │
         ▼                                   ▼
   Smile Photograph                  Dental X-ray
         │                                   │
         ▼                                   ▼
 MediaPipe Face Landmarker       YOLOv8 Instance Segmentation
         │                                   │
         ▼                                   ▼
 Facial Landmark Extraction      Dental Object Segmentation
         │                                   │
         ▼                                   ▼
 Clinical Measurements        Clinical Classification
         │                                   │
         └───────────────┬───────────────────┘
                         ▼
             Clinical Knowledge Base
                         ▼
          AI Clinical Recommendations
                         ▼
             HTML & PDF Report Generator
                         ▼
                Gradio Web Interface
```

---

# 🤖 AI Models

## Smile Analysis Model

| Property         | Value                       |
| ---------------- | --------------------------- |
| Framework        | MediaPipe Tasks             |
| Model            | Face Landmarker             |
| Facial Landmarks | 468                         |
| Input            | Frontal Smile Photograph    |
| Output           | Clinical Smile Measurements |

### Measurements

* Smile Symmetry
* Dental Midline Deviation
* Commissural Plane Cant
* Upper Incisor Display
* Esthetic Score

---

## Dental X-ray Model

### Model Details

| Property              | Value                                |
| --------------------- | ------------------------------------ |
| **Model Name**        | **YOLOv8 for Dental X-ray Analysis** |
| **Model Type**        | **Instance Segmentation**            |
| **Framework**         | Ultralytics YOLOv8                   |
| **Input**             | Dental X-ray Image                   |
| **Output**            | Segmented Dental Findings            |
| **Number of Classes** | **8**                                |

### Classes

| Class ID | Class                 |
| -------- | --------------------- |
| 1        | Caries                |
| 2        | Crown                 |
| 3        | Filling               |
| 4        | Implant               |
| 5        | Missing-tooth-between |
| 6        | Periapical-lesion     |
| 7        | Root Piece            |
| 8        | Root-Canal-Treatment  |

---

# ⚙️ Workflow

## Smile Analysis

```text
Smile Image
     │
     ▼
Face Detection
     │
     ▼
468 Landmark Detection
     │
     ▼
Face Alignment
     │
     ▼
Clinical Measurements
     │
     ▼
Esthetic Score
     │
     ▼
Annotated Image
     │
     ▼
Clinical Report
```

## Dental X-ray Analysis

```text
Dental X-ray
      │
      ▼
YOLOv8 Instance Segmentation
      │
      ▼
Object Detection
      │
      ▼
Clinical Classification
      │
      ▼
Knowledge Base Mapping
      │
      ▼
AI Recommendations
      │
      ▼
Annotated X-ray
      │
      ▼
Clinical PDF Report
```

---

# 🛠️ Technology Stack

* Python
* Gradio
* OpenCV
* MediaPipe Tasks
* Ultralytics YOLOv8
* NumPy
* Hugging Face Hub
* WeasyPrint
* HTML/CSS

---

# 📁 Project Structure

```text
OrthoFinix-AI/
│
├── app.py
├── README.md
├── requirements.txt
│
├── models/
│   ├── face_landmarker.task
│   └── 8024.pt
│
├── assets/
├── outputs/
├── reports/
└── images/
```

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/OrthoFinix-AI.git

cd OrthoFinix-AI
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
python app.py
```

---

# 📦 Required Packages

```text
gradio
opencv-python
mediapipe
numpy
ultralytics
huggingface_hub
weasyprint
```

---

# 💡 Use Cases

* Orthodontic Smile Assessment
* AI-assisted Dental Radiograph Screening
* Clinical Decision Support System (CDSS)
* Prosthodontic Evaluation
* Endodontic Assessment
* Patient Consultation
* Digital Dental Record Generation
* Tele-dentistry
* Dental Education
* Clinical Research

---

# 📊 Outputs

The application generates:

* Annotated smile image
* Annotated dental X-ray
* Clinical measurements
* Detection confidence scores
* AI-generated recommendations
* HTML clinical report
* Downloadable PDF report

---

# 🔮 Future Improvements

* Tooth numbering (FDI notation)
* Individual tooth segmentation
* CBCT image analysis
* Cephalometric analysis
* Gingival display measurement
* Occlusion analysis
* Multi-face support
* Cloud deployment
* Explainable AI (Grad-CAM)
* Electronic Health Record (EHR) integration

---

# ⚠️ Limitations

* Smile measurements use an estimated interpupillary distance (63 mm) and are approximate without calibration.
* The dental X-ray model detects only the eight trained classes.
* Image quality and positioning affect prediction accuracy.
* AI predictions should always be verified by qualified dental professionals.

---

# 📜 License

This project is intended for **research, educational, and clinical decision support** purposes. Please comply with applicable healthcare regulations before deployment in clinical environments.

---

# 🙏 Acknowledgements

This project is built using:

* **MediaPipe Face Landmarker**
* **Ultralytics YOLOv8**
* **Gradio**
* **OpenCV**
* **NumPy**
* **Hugging Face Hub**
* **WeasyPrint**

---

## ⭐ Star this repository if you found it useful!
