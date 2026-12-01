# Trained Model

This directory contains the trained YOLOv8n model for license plate detection.

## Model Configuration

- Architecture: YOLOv8n
- Training epochs: 50
- Image size: 640 x 640
- Batch size: 16
- Number of classes: 1
- Class name: license_plate
- Framework: Ultralytics and PyTorch
- Training environment: Google Colab with NVIDIA Tesla T4 GPU

## Model File

- `best.pt`: Best model weights selected during training.

The model detects and localizes license plates in vehicle images. The project focuses on detection and cropping, not optical character recognition (OCR).
