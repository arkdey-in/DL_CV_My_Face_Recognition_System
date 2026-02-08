# Custom Face Recognition System (PyTorch)

**Repository:** [https://github.com/arkdey-in/Face_Recognition_System](https://github.com/arkdey-in/Face_Recognition_System)

A complete end-to-end Face Recognition pipeline built with **PyTorch** and **OpenCV**. This project allows you to create a custom dataset using your own photos, train a Convolutional Neural Network (CNN) to distinguish between "Me" vs. "Strangers", and run real-time inference via webcam.

## Features
- **Custom Dataset Creator:** Python scripts to process raw images, detect faces, and crop/resize them for training.
- **Deep Learning Model:** A custom CNN architecture trained on grayscale face images.
- **Real-Time Inference:** Live webcam feed that identifies the user with a confidence score.
- **Privacy First:** All processing happens locally on your machine.

## Tech Stack
- **PyTorch:** Model training and tensor operations.
- **OpenCV:** Face detection (Haar Cascades) and video capture.
- **Torchvision:** Image transformations and data loading.

## Project Structure
```text
├── src/
│   ├── preprocess.py    # Prepares the dataset (crop & resize)
│   ├── train.py         # Trains the CNN model
│   └── inference.py     # Runs the live webcam recognition
├── requirements.txt     # Dependencies
└── README.md            # Documentation