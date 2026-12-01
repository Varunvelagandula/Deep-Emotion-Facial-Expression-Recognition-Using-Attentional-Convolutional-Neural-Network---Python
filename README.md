# Deep Emotion – Facial Expression Recognition

## Overview
Deep Emotion is a facial emotion recognition application that uses a Convolutional Neural Network (CNN) to predict human facial expressions from camera input.

The project uses OpenCV for face detection and a trained deep learning model for emotion classification. A Streamlit interface allows users to interact with the application.

## Features
- Real-time webcam-based face detection
- Facial emotion classification
- Seven emotion categories
- Interactive Streamlit web interface

## Technologies Used
- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Streamlit
- Convolutional Neural Networks (CNN)

## Emotion Categories
The model predicts seven emotions:

1. Angry
2. Disgust
3. Fear
4. Happy
5. Neutral
6. Sad
7. Surprise

## Model Details
The application currently uses:

`cnn_custom_second_model.keras`

- Input image size: 48 × 48 pixels
- Input channels: Grayscale
- Output classes: 7
- Image normalization: Handled by the model's internal Rescaling layer

## Model Evaluation
The selected model achieved approximately **65.35% accuracy** on the available preprocessed validation dataset.

**Note:** This is a preliminary validation result, not an independent test-set result. Duplicate images were identified across the training and validation datasets, so data leakage may affect the reported performance.

## Project Structure
```text
DeepFER-GitHub/
│
├── app.py
├── best_emotion_model.keras
├── cnn_custom_second_model.keras
├── README.md
└── other project files
```

## Installation and Execution

### 1. Clone the repository
```bash
git clone https://github.com/Varunvelagandula/Deep-Emotion-Facial-Expression-Recognition-Using-Attentional-Convolutional-Neural-Network---Python.git
```

### 2. Navigate to the project directory
```bash
cd Deep-Emotion-Facial-Expression-Recognition-Using-Attentional-Convolutional-Neural-Network---Python
```

### 3. Install dependencies
Install the required Python packages used by the application:
```bash
pip install streamlit tensorflow opencv-python numpy
```

### 4. Run the application
```bash
streamlit run app.py
```

Open the local URL displayed in the terminal to access the application.

## Future Improvements
- Improve model accuracy and generalization.
- Evaluate the model on a separate, leakage-free test dataset.
- Improve recognition under different lighting conditions.
- Optimize real-time prediction performance.

## Author
**Varun Velagandula**