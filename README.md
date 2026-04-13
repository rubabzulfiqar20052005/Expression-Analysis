<div align="center">

# 🎭 Facial Expression Analysis AI

### Real-time emotion detection powered by Deep Learning

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://tensorflow.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org)
[![License](https://img.shields.io/badge/License-MIT-2ed573?style=for-the-badge)](LICENSE)

<br>

> **Upload a photo or use your camera — AI detects your emotion in real-time!**

<br>

---

</div>

## ✨ Features

- 🎯 Detects **7 human emotions** with high accuracy
- 📸 **Live camera** capture and instant analysis
- 🖼️ **Image upload** support — JPG, PNG, WEBP
- 📊 **Interactive confidence chart** for all 7 emotions
- 👥 **Multi-face detection** — multiple faces in one image
- 🎨 Beautiful **dark-themed** professional UI
- ⚡ Fast inference with **MobileNetV2** architecture

---

## 🎯 Emotions Detected

| Emotion | Emoji | Description |
|---------|-------|-------------|
| Happy | 😊 | Joy and happiness |
| Sad | 😢 | Sadness or unhappiness |
| Angry | 😠 | Anger or frustration |
| Fear | 😨 | Fear or anxiety |
| Surprise | 😲 | Shock or surprise |
| Disgust | 🤢 | Disgust or disapproval |
| Neutral | 😐 | Calm, no strong emotion |

---

## 🧠 Model Architecture

```
Input Image (96 × 96 × 3)
         ↓
 MobileNetV2 Backbone
 (Pretrained on ImageNet)
         ↓
 GlobalAveragePooling2D
         ↓
  BatchNormalization
         ↓
   Dense(256) + ReLU
    Dropout(0.4)
         ↓
   Dense(128) + ReLU
    Dropout(0.3)
         ↓
  Dense(7) + Softmax
         ↓
   Emotion Prediction
```

### Training Strategy
- **Phase 1** — MobileNetV2 frozen, only custom layers trained
- **Phase 2** — Fine-tuning: last 30 layers unfrozen, low learning rate
- **Early Stopping** — prevents overfitting automatically
- **ReduceLROnPlateau** — adaptive learning rate

---

## 📊 Results

| Metric | Value |
|--------|-------|
| Test Accuracy | ~58% |
| Training Images | ~28,000 |
| Test Images | ~7,000 |
| Total Classes | 7 |
| Model Size | ~10MB |
| Input Size | 96 × 96 px |

> Note: Accuracy is limited due to class imbalance in the FER2013 dataset,
> particularly in the disgust category (~350 samples vs ~7000 for happy).
> Fine-tuning and data augmentation were applied to partially address this.

---

## Project Structure

```
Expression-Analysis/
|
|-- app.py                   Web application (Streamlit)
|-- model.py                 Model training script
|-- preprocessing.py         Data loading, EDA, augmentation
|-- webcam.py                Real-time webcam detection
|-- evaluate.py              Model evaluation script
|
|-- best_model.h5            Trained model weights
|
|-- class_distribution.png   Dataset class balance visualization
|-- sample_images.png        Sample training images
|-- training_history.png     Accuracy and loss curves
|-- confusion_matrix.png     Per-class prediction results
|-- per_class_accuracy.png   Accuracy breakdown by emotion
|
|-- README.md
```

---

## ⚙️ Installation & Setup

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/expression-analysis-ai.git
cd expression-analysis-ai
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Download Dataset
Download **FER2013** from Kaggle:
👉 [kaggle.com/datasets/msambare/fer2013](https://www.kaggle.com/datasets/msambare/fer2013)

Place it in the project folder:
```
expression-analysis-ai/
└── fer2013/
    ├── train/
    └── test/
```

### 4. Train the model
```bash
python model.py
```
> Training takes 45-90 mins on CPU, 15-20 mins on GPU.
> Best model saved automatically as `best_model.h5`

### 5. Run the web app
```bash
streamlit run app.py
```

### 6. Real-time webcam detection
```bash
python webcam.py
```

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Python 3.8+ | Core programming language |
| TensorFlow 2.x | Deep learning framework |
| Keras | Model building API |
| MobileNetV2 | Transfer learning backbone |
| OpenCV | Face detection & image processing |
| Streamlit | Web application framework |
| Plotly | Interactive charts |
| NumPy | Numerical computing |
| Matplotlib/Seaborn | Data visualization |

---

## 🔄 How It Works

```
1. Input         →  Camera capture or image upload
2. Face Detection →  OpenCV Haar Cascade finds faces
3. Preprocessing  →  Resize to 96x96, normalize 0-1
4. Prediction     →  MobileNetV2 model inference
5. Output         →  Emotion label + confidence %
```

---

## 📈 Training Curves

> Training history plot generated after model training completes.

- **Blue line** — Training accuracy
- **Orange line** — Validation accuracy
- **Dotted line** — Fine-tuning phase starts

---

## 🚀 Future Improvements

- [ ] Deploy on Streamlit Cloud (free hosting)
- [ ] Add real-time video stream support
- [ ] Improve disgust class accuracy (class imbalance)
- [ ] Export model to TensorFlow Lite for mobile
- [ ] Add emotion history tracking over time

---

## 👩‍💻 Author

<div align="center">

**Rubab**

BS Computer Science — University of Narowal (2023–2027)

ML Internship Project

[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=flat-square&logo=github)](https://github.com/rubabzulfiqar20052005)

</div>

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use and modify.

---

<div align="center">

**⭐ If you found this helpful, please star the repository!**

</div>
