# Real-Time Sign Language Detection

A collaborative computer vision project exploring webcam-based sign recognition using Python, OpenCV, MediaPipe and PyTorch.

## Features
- Live hand landmark detection and image preprocessing.
- Static letter recognition using two EfficientNet-B0 models (edge and finger representations).
- Temporal smoothing of predictions.
- Separate one-hand motion recognition pipeline with nine gesture labels.
- Data collection utilities for hand and face landmarks.

## Project structure
```
model/              Static inference and trained weights
motion_filter/      Motion collection, training and inference
pre_processing/     Image filters and live capture
```

## Setup
Use a Python environment with a webcam and install dependencies:
```bash
python -m pip install -r requirements.txt
```

Once the source and trusted model weights are uploaded, run static recognition from the model directory:
```bash
cd model
python static_prediction.py
```

For motion recognition, from the repository root:
```bash
cd motion_filter
python one_hand_prediction.py
```

## Scope and limitations
The supplied static classifier defines 24 letters (A–Y excluding J); Z and numeric gestures are not included in that classifier. The motion classifier is separate. This version uses a desktop webcam interface, not a Flask web application. Training datasets are not included. Runtime and accuracy have not been independently verified.

## Credits
Collaborative academic project. Harshali Itkar contributed to the project as a team member, including image preprocessing work. Credit remains with the original project contributors.

## Upload status
Documentation is available; source files and trained weights must be present before running the commands above.
