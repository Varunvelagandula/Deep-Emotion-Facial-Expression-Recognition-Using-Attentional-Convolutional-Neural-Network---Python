# DeepFER – Facial Emotion Recognition Using Deep Learning

## Overview

DeepFER is a facial emotion recognition application built using Python, TensorFlow, Keras, OpenCV, and Streamlit.

The application detects faces in an uploaded image and predicts the corresponding facial emotion using a pre-trained deep learning model.

## Features

- Upload an image for facial emotion recognition.
- Detect faces using OpenCV Haar Cascade.
- Predict emotions using a pre-trained Keras model.
- Display detected faces with emotion labels.
- Support seven emotion categories.

## Emotion Categories

- Angry
- Disgust
- Fear
- Happy
- Sad
- Surprise
- Neutral

## Technology Stack

- **Programming Language:** Python
- **Deep Learning:** TensorFlow, Keras
- **Computer Vision:** OpenCV
- **Web Application:** Streamlit
- **Numerical Processing:** NumPy
- **Image Processing:** Pillow

## How It Works

1. The user uploads an image through the Streamlit interface.
2. OpenCV detects faces using a Haar Cascade classifier.
3. Each detected face is resized to 48 × 48 pixels.
4. The face image is converted to grayscale and normalized.
5. The pre-trained CNN model predicts the facial emotion.
6. The application displays the predicted emotion with a bounding box.

## Project Structure

```text
DeepFER/
│
├── app.py
├── best_emotion_model.keras
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Varunvelagandula/Deep-Emotion-Facial-Expression-Recognition-Using-Attentional-Convolutional-Neural-Network---Python.git
cd Deep-Emotion-Facial-Expression-Recognition-Using-Attentional-Convolutional-Neural-Network---Python
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the environment (Windows)

```powershell
.\venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
streamlit run app.py
```

The application will open in your browser.

## Model

The application uses the pre-trained model `best_emotion_model.keras` to classify facial expressions into seven emotion categories.

## Current Testing

The image-upload workflow, face detection, and emotion prediction have been tested locally.

## Future Improvements

- Improve face detection under different lighting conditions.
- Evaluate model performance on additional datasets.
- Extend testing to webcam and real-time video input.

## Author

**Varun Velagandula**

GitHub: https://github.com/Varunvelagandula