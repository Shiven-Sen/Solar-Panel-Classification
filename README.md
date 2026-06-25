# ☀️ Solar Panel Defect Classification

## Overview
This project is a deep learning-based web application that classifies solar panel images into different defect categories using a fine-tuned EfficientNet model. The application is built with Streamlit and allows users to upload an image of a solar panel to identify defects and display prediction confidence.

## Features
- Upload solar panel images (.jpg, .jpeg, .png)
- Detect six different panel conditions:
  - Bird-drop
  - Clean
  - Dusty
  - Electrical-damage
  - Physical-damage
  - Snow-Covered
- Displays prediction confidence
- Shows Top 3 predicted classes
- Displays probability for all classes
- User-friendly Streamlit interface

## Technologies Used
- Python
- TensorFlow / Keras
- EfficientNet
- Streamlit
- NumPy
- Pillow (PIL)

## Project Structure

```
├── app.py                         # Streamlit application
├── trained_effnet_finetune.h5     # Trained EfficientNet model
├── requirements.txt               # Required Python libraries
├── Deployment.txt                 # Deployment instructions
├── Solar_Panel_Classification.ipynb # Model training notebook
└── README.md
```

## Installation

1. Clone the repository

```bash
git clone https://github.com/yourusername/solar-panel-defect-classification.git
cd solar-panel-defect-classification
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Run the application

```bash
streamlit run app.py
```

## Model
The project uses a fine-tuned EfficientNet deep learning model trained to classify solar panel images into six categories.

## Input
Upload an image in one of the following formats:
- JPG
- JPEG
- PNG

## Output
The application displays:
- Predicted class
- Confidence score
- Top 3 predictions
- Probability distribution across all classes

## Future Improvements
- Support multiple image uploads
- Real-time camera detection
- Explainable AI (Grad-CAM visualization)
- Cloud deployment
- Larger training dataset for improved accuracy

## Author

**Shiven Senkumar**
