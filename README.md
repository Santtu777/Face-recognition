# Face Recognition

A real-time face detection and tracking system using TensorFlow and OpenCV.

## Overview

This project provides:
- **Image collection** (`collect_images.ipynb`): Capture face images from a webcam for training data
- **Face tracking** (`model.ipynb`): Real-time face detection with bounding box visualization using a trained model

## Requirements

- Python 3.10+
- Webcam/camera
- ~500MB disk space (model + dependencies)

## Installation

```bash
pip install -r requirements.txt
```

## Usage

### 1. Collect training images

Open `collect_images.ipynb` and run all cells. Images will be saved to `data/images/`.

Configure in the notebook:
- `number_images`: how many images to capture (default: 30)
- `cv2.VideoCapture(1)`: change `1` to `0` if your webcam is not detected

### 2. Run face detection

Open `model.ipynb` and run all cells. Requires a trained model file `facetracker.h5` in the project root.

Press `q` to quit the video stream.

## Model

The face tracker is a TensorFlow/Keras model that predicts:
- **Classification**: whether a face is present (confidence score)
- **Regression**: bounding box coordinates `[x1, y1, x2, y2]` (normalized 0–1)

The pre-trained model (`facetracker.h5`) is not included in this repository due to file size. Download it separately and place it in the project root.

## Privacy Notice

This project involves capturing and processing face images, which are biometric personal data. If you use this project:
- Only collect images of yourself or people who have given explicit consent
- Do not commit face images to version control
- Comply with applicable privacy laws (GDPR, CCPA, etc.)

## License

MIT — see [LICENSE](LICENSE)
