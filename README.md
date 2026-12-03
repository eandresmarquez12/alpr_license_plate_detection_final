
# License Plate Detection and Cropping Using YOLOv8

## ITAI 1378 – Computer Vision and AI

**Final Group Capstone Project | Fall 2026**  
**Houston Community College**  
**Project Tier: Tier 1 – Core**

## 1. Team Members

- Chris Roy
- Njeh Ababio
- Unnati Shakya
- Edwin Marquez

## 2. Project Overview

This project presents a computer vision system designed to automatically detect and crop vehicle license plates using YOLOv8.

The system receives a vehicle image, identifies the license plate, generates a bounding box with a confidence score, and extracts the detected plate as a separate image.

The main objective is to develop a functional proof of concept that demonstrates the practical application of object detection in computer vision.

The project focuses on license plate detection and cropping, not Optical Character Recognition (OCR).

## 3. Project Objectives

- Develop a functional license plate detection system.
- Achieve a precision of at least 80%.
- Achieve a mAP@50 of at least 70%.
- Achieve a mean prediction latency below or equal to 100 ms per image.
- Generate annotated images and cropped license plates.
- Evaluate model performance and analyze detection errors.

## 4. Technologies Used

- Python
- YOLOv8 Nano
- Ultralytics
- PyTorch
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Gradio
- Google Colab
- NVIDIA Tesla T4 GPU
- Kaggle

## 5. Dataset

The project uses the License Plate Dataset provided by Ronak Gohil on Kaggle.

[Original Kaggle Dataset](https://www.kaggle.com/datasets/ronakgohil/license-plate-dataset)

The original dataset contained 1,695 images. Using SHA-256 duplicate detection, 45 duplicate images were identified and removed, leaving 1,650 unique images.

### Dataset Distribution

| Dataset | Images | Percentage |
|---|---:|---:|
| Training | 1,320 | 80% |
| Validation | 165 | 10% |
| Testing | 165 | 10% |
| Total | 1,650 | 100% |

The dataset contains one object class: `license_plate`.

## 6. System Architecture

The computer vision pipeline follows these steps:

1. Vehicle image input.
2. Image preprocessing.
3. YOLOv8 object detection.
4. Bounding box and confidence score generation.
5. Annotated image output.
6. License plate cropping.

## 7. Model Training

The model was developed using transfer learning with YOLOv8 Nano.

| Parameter | Configuration |
|---|---|
| Model | YOLOv8n |
| Training epochs | 50 |
| Image size | 640 × 640 |
| Batch size | 16 |
| Random seed | 42 |
| Early stopping patience | 10 |
| Number of classes | 1 |
| Training environment | Google Colab |
| GPU | NVIDIA Tesla T4 |

The best model checkpoint is available in the repository:

[Download trained model – best.pt](models/best.pt)

The final evaluation notebook reuses this trained checkpoint instead of requiring the model to be trained again.

## 8. Experimental Results

The following results were recorded during the final experimental evaluation.

| Metric | Original Target | Measured Result | Status |
|---|---:|---:|---|
| Precision | ≥ 80% | 99.87% | Achieved |
| Recall | Not specified | 100.00% | Recorded |
| mAP@50 | ≥ 70% | 100.00% | Achieved |
| mAP@50-95 | Not specified | 88.65% | Recorded |
| Mean latency | ≤ 100 ms | 16.49 ms | Achieved |
| 95th percentile latency | Not specified | 23.48 ms | Recorded |

All three numerical targets established in the original project proposal were achieved in the recorded evaluation.

The measured mean prediction latency was approximately six times lower than the original target.

These results represent experimental proof-of-concept performance and should not be interpreted as guaranteed performance in real-world environments.

### Precision-Recall Curve

![Precision Recall Curve](results/test/BoxPR_curve.png)

### Confusion Matrix

![Confusion Matrix](results/test/confusion_matrix.png)

### Evaluation Files

- [Evaluation Metrics](results/test_metrics.csv)
- [Latency Measurements](results/latency.csv)
- [Target Comparison](results/target_comparison.csv)
- [Failure Analysis](results/failure_cases.csv)
- [Evaluation Summary](results/summary.md)

## 9. Working Demonstration

The system generates an annotated vehicle image and a cropped license plate.

### Detection Example

![License Plate Detection](results/predictions/test_00005.jpg)

### Cropped License Plate

![Cropped License Plate](results/crops/license_plate/test_00005.jpg)

The final demonstration will be conducted live in class with all four team members present, following the instructor's guidance.

## 10. Failure Analysis

Two images contained unmatched predictions during the fixed-threshold error analysis.

| Image | Observation |
|---|---|
| test_00128.jpg | A vehicle grille was incorrectly detected as a license plate. |
| test_00152.jpg | A secondary registration marking was detected. Additional label verification is required. |

These cases demonstrate the importance of annotation quality and testing under different visual conditions.

Additional testing should include:

- Different lighting conditions.
- Different viewing angles.
- Partially obstructed license plates.
- Different vehicle types and distances.

[View Failure Analysis Images](results/failure_cases/)

## 11. Changes from the Original Blueprint

Several improvements were implemented during project development:

- Removed 45 duplicate images using SHA-256.
- Selected YOLOv8 Nano as a lightweight detection model.
- Added explicit latency measurements.
- Implemented license plate cropping.
- Added failure case analysis.
- Exported evaluation metrics and visual results.
- Saved a manifest of the reconstructed dataset split.

The original single-class detection approach and 80/10/10 dataset distribution were maintained.

## 12. Limitations

The original training split manifest was not preserved. Therefore, complete independence between the original training dataset and the reconstructed test dataset cannot be guaranteed.

The final evaluation results should be interpreted as provisional evidence of model performance rather than confirmed independent test performance.

Three annotations also failed the notebook's strict coordinate validation check.

Future work should include an independently collected test dataset, verified annotations, and additional evaluation under challenging environmental conditions.

This project is intended for controlled educational use with authorized images.

## 13. How to Run the Project

### Recommended Environment: Google Colab

[Open Project Notebook in Google Colab](https://colab.research.google.com/github/eandresmarquez12/alpr_license_plate_detection_final/blob/main/notebooks/Final_Project_ITAI1378.ipynb)

1. Open the project notebook in Google Colab.
2. Select Runtime > Change runtime type.
3. Select a GPU runtime if available.
4. Download the trained model from the models directory.
5. Execute the notebook cells in order.
6. Upload best.pt when requested.
7. Review the evaluation metrics, detection examples, and cropped license plates.
8. Run the demonstration section.

The notebook includes dependency installation, dataset preparation, model evaluation, latency measurement, failure analysis, and results export.

### Python Dependencies

The required Python libraries are listed in:

[requirements.txt](requirements.txt)

For a local Python environment, the dependencies can be installed using:

    pip install -r requirements.txt

The notebook is designed primarily for Google Colab and may require path adjustments when running locally.

## 14. Repository Structure

    alpr_license_plate_detection_final/
    |
    |-- docs/
    |   |-- AI_usage_log.md
    |   |-- Final_Capstone.pdf
    |   |-- Final_Technical_Report_ITAI1378.pdf
    |   |-- proposal.pdf
    |
    |-- models/
    |   |-- best.pt
    |   |-- README.md
    |
    |-- notebooks/
    |   |-- Final_Project_ITAI1378.ipynb
    |   |-- README.md
    |
    |-- results/
    |   |-- crops/
    |   |-- failure_cases/
    |   |-- predictions/
    |   |-- test/
    |   |-- data.yaml
    |   |-- failure_cases.csv
    |   |-- latency.csv
    |   |-- split_manifest.json
    |   |-- summary.md
    |   |-- target_comparison.csv
    |   |-- test_metrics.csv
    |   |-- README.md
    |
    |-- .gitignore
    |-- requirements.txt
    |-- README.md

## 15. Project Documentation

- [Final Project GitHub Repository](https://github.com/eandresmarquez12/alpr_license_plate_detection_final)
- [Demo Video – YouTube](https://youtu.be/IL7_vn3KBw4)
- [Final Presentation – PowerPoint](docs/FP_VisionSquad_ITAI1378.pptx)
- [Final Presentation – PDF](docs/Final_Capstone.pdf)
- [Final Technical Report](docs/Final_Technical_Report_ITAI1378.pdf)
- [Original Midterm Proposal](docs/proposal.pdf)
- [AI Usage Log](docs/AI_usage_log.md)
- [Project Notebook](notebooks/Final_Project_ITAI1378.ipynb)
- [Original Blueprint Repository](https://github.com/eandresmarquez12/alpr_license_plate_detection)
- [GitHub Profile](https://github.com/eandresmarquez12)

## 16. AI Assistance

ChatGPT was used to support selected coding tasks, troubleshooting, project organization, and technical documentation.

The use of AI assistance is documented in the project's AI usage log.

## 17. Conclusion

The project successfully demonstrates a functional computer vision proof of concept for license plate detection and cropping using YOLOv8.

The recorded experimental results exceeded the original numerical performance targets while maintaining a lightweight model architecture.

The project also highlights the importance of dataset quality, reproducibility, error analysis, and transparent reporting of evaluation limitations.

Future improvements could include independent testing, improved annotation quality, and evaluation under more diverse environmental conditions.

## 18. References

1. [Kaggle – License Plate Dataset](https://www.kaggle.com/datasets/ronakgohil/license-plate-dataset)
2. [Ultralytics YOLO Documentation](https://docs.ultralytics.com/)
3. [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)
4. [OpenCV Documentation](https://docs.opencv.org/)
5. [Gradio Documentation](https://www.gradio.app/docs)
6. [Google Colab](https://colab.research.google.com/)

---

**Houston Community College**  
**ITAI 1378 – Computer Vision and AI**  
**Final Group Capstone Project | Fall 2026**
