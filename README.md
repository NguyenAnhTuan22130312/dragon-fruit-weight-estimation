
# Dragon Fruit Weight Estimation from RGB Images

**Individual Computer Vision & Machine Learning Project | March 2026 – July 2026**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

## Project Overview

This project estimates dragon fruit weight in grams from RGB images without physically weighing the fruit during inference. It explores image segmentation, geometric and deep feature extraction, regression, and conveyor-based video inference.

The project was developed independently using Python and Google Colab.

## Dataset

The model evaluation uses **231 labeled samples** with measured fruit weights.

The full research dataset and feature tables remain private to protect the original research data. Only selected visual examples and aggregate results are shared in this portfolio; the full training experiment cannot be reproduced from these examples alone.

## Methodology

<img width="2762" height="160" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/3072b5e0-a81d-40a1-a56f-40aacf63ee56" />


- **Image processing:** foreground segmentation, binary mask generation and background removal using OpenCV and pretrained U²-Net.
- **Feature extraction:** geometric descriptors and deep image features. A recorded feature-selection experiment used LASSO to retain 58 of 512 deep features, combined with nine geometric features (67 total).
- **Model training:** Ridge regression with StandardScaler and five-fold cross-validation; RidgeCV was used to select the regularization parameter within each training fold.
- **Video inference:** position-based capture, fruit segmentation and weight prediction on conveyor video. PCA-based orientation alignment was explored in a video-processing experiment.

## Image Processing Results

### U²-Net Segmentation

<img width="1790" height="1924" alt="02_u2net_segmentation" src="https://github.com/user-attachments/assets/46584e90-894c-403f-ae79-cc9b2eff2d1f" />


### Background Removal

<img width="1990" height="1815" alt="03_background_removal" src="https://github.com/user-attachments/assets/925c44dd-b78a-4e90-ad5c-89fb33435440" />


### PCA Orientation Alignment

<img width="1990" height="1815" alt="04_pca_rotation" src="https://github.com/user-attachments/assets/10377c95-5f6d-4f1b-9dc0-fe7b1d6904e7" />


### Geometric Feature Extraction

<img width="1978" height="512" alt="05_geometric_features" src="https://github.com/user-attachments/assets/c922b36d-2611-49b9-bf97-34adc91b8a6b" />


## Model Evaluation — 5-Fold Cross-Validation

The following results were reported by the RidgeCV experiment on the 231-sample feature table.

| Metric | Result |
| --- | ---: |
| Dataset Size | 231 samples |
| Selected Features | 67 |
| Cross-validation | 5-fold |
| Mean R² | 0.8391 |
| Standard Deviation R² | 0.0262 |
| Mean RMSE | 49.28 g |

| Fold | R² | RMSE (g) |
| --- | ---: | ---: |
| 1 | 0.8537 | 54.02 |
| 2 | 0.8511 | 41.54 |
| 3 | 0.8079 | 56.28 |
| 4 | 0.8090 | 47.15 |
| 5 | 0.8737 | 47.40 |

## Conveyor Video Evaluation

The conveyor experiment uses a camera measurement zone and position-based triggering to capture fruit images for inference.

<img width="1105" height="652" alt="01_measurement_zone" src="https://github.com/user-attachments/assets/4b4dcaf0-eb13-4f96-b941-980f33e3353e" />


A separate video experiment evaluated predictions for **four fruits** against their measured weights. These results are distinct from the 231-sample cross-validation experiment.

| Fruit | Actual Weight (g) | Predicted Weight (g) | Signed Error (g) |
| --- | ---: | ---: | ---: |
| 1 | 752 | 763.99 | +11.99 |
| 2 | 504 | 725.53 | +221.53 |
| 3 | 565 | 521.08 | −43.92 |
| 4 | 650 | 584.56 | −65.44 |

| Metric | Result |
| --- | ---: |
| MAE | 85.72 g |
| RMSE | 117.72 g |
| MAPE | 15.85% |
| Mean Signed Error | +31.04 g |

### Actual vs. Predicted Weight

<img width="989" height="590" alt="06_actual_vs_predicted" src="https://github.com/user-attachments/assets/2e361f8b-5e71-4552-8e0f-bdd11da57abc" />


### Prediction Error

<img width="989" height="490" alt="07_prediction_error" src="https://github.com/user-attachments/assets/978e8c82-91b9-4be4-971e-27213203c7e5" />


## Challenges and Limitations

- Lighting reflections and incomplete fruit masks may affect feature quality and weight predictions.
- Capture timing and fruit position can influence inference on moving conveyor footage.
- The four-fruit video experiment includes a substantial overestimate for Fruit 2; further validation under varied capture conditions is needed.
- The cross-validation scores are reported as recorded in the notebook. Feature selection before fold splitting may introduce leakage; future evaluation should fit feature selection within each training fold and use fruit-level grouped splits if multiple images belong to the same fruit.
- The conveyor experiment is a prototype evaluation, not evidence of production-ready accuracy.

## Repository Contents

```text
dragon-fruit-weight-estimation/
├── README.md
└── results/
    ├── 01_measurement_zone.png
    ├── 02_u2net_segmentation.png
    ├── 03_background_removal.png
    ├── 04_pca_rotation.png
    ├── 05_geometric_features.png
    ├── 06_actual_vs_predicted.png
    └── 07_prediction_error.png
```

The original implementation was developed in Google Colab. Public notebooks and sample data may be added separately after reviewing research confidentiality. No full dataset or trained model is included in this package.

## Author

**Nguyen Anh Tuan** — Individual Project

