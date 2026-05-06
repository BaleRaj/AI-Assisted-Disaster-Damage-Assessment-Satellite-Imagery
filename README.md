# 🛰️ AI-Assisted Disaster Damage Assessment from Satellite Imagery

> **🏆 Best Paper Award** — Rajiv Gandhi Institute of Technology, Mumbai University, 2026

A deep learning system for automated **post-disaster building damage classification** using paired pre/post-disaster satellite imagery. Built with a novel **Siamese CNN + Cross-Attention Transformer** architecture achieving multi-class damage detection across 22,000+ image pairs.

---

## 📌 Overview

Natural disasters cause widespread structural damage that is slow and dangerous to assess manually. This system automates damage assessment by comparing pre- and post-disaster satellite images using a change detection deep learning pipeline — classifying buildings into 4 damage levels in real time.

| Class | Label |
|-------|-------|
| 0 | No Damage |
| 1 | Minor Damage |
| 2 | Major Damage |
| 3 | Destroyed |

---

## 🧠 Architecture

```
Pre-disaster image  ──►  CNN Encoder  ──►  │
                                            ├──► Cross-Attention Transformer Fusion ──► Classifier
Post-disaster image ──►  CNN Encoder  ──►  │
```

- **Siamese CNN Backbone** — twin encoder branches extract spatial features from both images independently
- **Cross-Attention Transformer Fusion** — fuses change features across 3 spatial scales using multi-head cross-attention
- **Multi-scale Feature Extraction** — captures both fine-grained and coarse structural changes
- **Classification Head** — outputs 4-class damage probability distribution

---

## 📊 Results

| Model | Accuracy | Notes |
|-------|----------|-------|
| CNN Baseline | 0.60 | Siamese CNN only |
| **CNN + Transformer (Ours)** | **0.70** | +10% with cross-attention fusion |

Evaluated using **Accuracy, Precision, Recall, and F1-Score** across all 4 damage classes.

---

## 📁 Dataset

**[xBD Dataset](https://xview2.org/)** — xView2 Benchmark Dataset
- 22,000+ paired pre/post-disaster satellite image pairs
- 7 disaster types (hurricanes, wildfires, floods, earthquakes, etc.)
- GeoTIFF format, multi-spectral imagery

---

## 🛠️ Tech Stack

| Category | Tools |
|----------|-------|
| Deep Learning | PyTorch |
| Computer Vision | OpenCV, torchvision |
| Preprocessing | GeoTIFF, Z-score normalisation, data augmentation |
| Experiment Tracking | MLflow |
| Model Export | ONNX |
| UI / Demo | Streamlit |
| LLM Integration | LangChain |

---

## 📂 Project Structure

```
├── model/
│   ├── final.py                  # Final Siamese CNN + Transformer model
│   └── major_project.py          # Training pipeline
├── preprocessing/
│   ├── preprocess_train.py       # Training data preprocessing
│   └── preprocessor.py           # GeoTIFF preprocessing utilities
├── EDA/
│   ├── data.ipynb                # Dataset exploration
│   └── disaster_damage_assistant.ipynb  # Analysis notebook
├── streamlit/
│   ├── app.py                    # Streamlit demo app
│   └── llm_integration.py        # LangChain LLM integration
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install torch torchvision opencv-python streamlit langchain mlflow onnx
```

### Run the Streamlit Demo
```bash
cd streamlit
streamlit run app.py
```

### Train the Model
```bash
cd model
python major_project.py
```

---



## 📄 Publication

> **AI-Assisted Disaster Damage Assessment System Using Siamese CNN and Cross-Attention Transformer Fusion**
> Raj Bale, Delzaan Bharucha, Khush Godani, Ganesh Khankal — 2026
> 🏆 *Best Paper Award*
> *Manuscript prepared; under consideration for journal submission.*

---

## 📜 License

This project is for academic and research purposes.
