
# White Blood Cell Classification Using MobileNetV2

Application of MobileNetV2 Transfer Learning to White Blood Cell Classification and Model Explainability

## Research Notebooks

| Notebook | Description |
|---|---|
| [Original Research Notebook](./WBC_Classification_GitHub.ipynb) | Steps 1–10: Dataset preparation, transfer learning, model evaluation, misclassification analysis, and Grad-CAM visualization |
| [Extended Research Notebook](./WBC_Extended_Analysis_GitHub.ipynb) | Steps 11–12: Confidence threshold analysis, comprehensive misclassification analysis, and supplementary visualization |

## 1. Project Overview

This self-directed learning project explores the application of deep learning to peripheral blood cell image classification.

With a background in Medical Laboratory Science, this project aims to integrate hematological morphology with artificial intelligence through transfer learning, classification performance evaluation, misclassification analysis, and Grad-CAM visualization.

## 2. Research Objectives

- Develop a deep learning model for five normal white blood cell classes.
- Evaluate the effectiveness of two-stage transfer learning.
- Analyze classification errors from a hematological perspective.
- Explore model interpretability using Grad-CAM.
- Investigate prediction reliability through confidence threshold analysis.
- Investigate the potential of AI-assisted blood cell classification.

## 3. Dataset

The project uses the publicly available PBC_dataset_normal_DIB dataset.

Five normal white blood cell classes were included:

- Basophil
- Eosinophil
- Lymphocyte
- Monocyte
- Neutrophil

### Dataset Distribution

| Dataset | Number of Images |
|---|---:|
| Training | 7,198 |
| Validation | 1,542 |
| Testing | 1,543 |
| Total | 10,283 |

A total of 39 files, including 21 non-image files and 18 duplicate images, were excluded during dataset cleaning.

### Dataset Citation and License

Acevedo, A., Merino, A., Alférez, S., Molina, Á., Boldú, L., & Rodellar, J. (2020).

*A dataset for microscopic peripheral blood cell images for development of automatic recognition systems.*

Mendeley Data, V1.

- [Original Dataset](https://doi.org/10.17632/snkd93bnjr.1)
- [Original Publication](https://doi.org/10.1016/j.dib.2020.105474)
- [License: CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Selected dataset images have been resized, augmented, annotated, or combined with Grad-CAM heatmaps for research visualization.

All original dataset images are credited to their respective authors.

The dataset license is separate from the licensing of the project source code.

## 4. Methodology

- Framework: TensorFlow / Keras
- Development environment: Google Colab
- Backbone: MobileNetV2
- Pretrained weights: ImageNet
- Input size: 224 × 224 × 3
- Total model parameters: 2,264,389

### Two-stage Transfer Learning

| Stage | Training Strategy | Validation Accuracy |
|---|---|---:|
| Stage 1 | Feature Extraction | 96.6278% |
| Stage 2 | Fine-tuning | 98.8975% |

The final model was selected based on validation loss.

## 5. Final Test Performance

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 98.4446% |
| Macro Precision | 98.0845% |
| Macro Recall | 98.1645% |
| Macro Specificity | 99.6080% |
| Macro F1-score | 98.1212% |
| Weighted F1-score | 98.4455% |
| Correct Predictions | 1,519 |
| Incorrect Predictions | 24 |
| Total Test Images | 1,543 |

## 6. Model Interpretability and Error Analysis

Gradient-weighted Class Activation Mapping (Grad-CAM) was applied to visualize image regions associated with model predictions.

The initial analysis included representative correctly classified images from all five white blood cell classes and selected misclassified images.

Morphological observations were used to explore potential causes of classification errors.

## 7. Extended Research Analysis

The extended analysis was conducted using the original trained model without retraining or modifying its weights.

### STEP 11 — Confidence Threshold Analysis

Twelve candidate confidence thresholds were evaluated using the validation dataset.

A confidence threshold of 97% was selected because it achieved the highest coverage among the evaluated thresholds with no remaining classification errors in the validation dataset.

The selected threshold was subsequently applied to the existing test dataset without further adjustment.

| Evaluation Metric | Validation Set | Test Set |
|---|---:|---:|
| Confidence Threshold | 97% | 97% |
| Total Images | 1,542 | 1,543 |
| Accepted Predictions | 1,457 | 1,453 |
| Images Referred for Review | 85 | 90 |
| Coverage | 94.49% | 94.17% |
| Manual Review Rate | 5.51% | 5.83% |
| Selective Accuracy | 100.00% | 99.79% |
| Error Detection Rate | 100.00% | 87.50% |
| Remaining Errors | 0 | 3 |

Selective accuracy refers to classification accuracy among accepted predictions rather than the entire dataset.

The threshold was selected for exploratory research purposes and does not represent a clinically validated decision threshold. Manual review was simulated rather than performed by clinical personnel.

### STEP 12 — Comprehensive Misclassification Analysis

All 24 misclassified test images were examined from a hematological morphology perspective.

The analysis included:

- Nuclear morphology
- Cytoplasmic and granular morphology
- Staining and image quality
- Multiple-cell and background interference
- Cellular structural alterations
- Potential annotation review requirements
- Unexplained classification errors

Nuclear morphology and cytoplasmic or granular morphology were the most frequently identified potential factors.

Thirteen images were identified as candidates for further annotation review. This does not establish that their original labels were incorrect.

The three remaining high-confidence misclassifications identified in STEP 11 were further investigated using class-specific Grad-CAM visualizations based on pre-softmax logits.

Potential model improvement strategies were proposed based on these exploratory findings.

### Supplementary White Blood Cell Visualization

Representative images of the five normal white blood cell classes were selected from the training dataset to illustrate their characteristic morphological features.

## 8. Research Limitations

- The model was trained and evaluated using images from a single public dataset.
- External validation has not yet been performed.
- Systematic hyperparameter optimization was not conducted.
- Morphological observations were exploratory and were not independently validated by experts.
- Potential misclassification factors do not establish causal relationships.
- Model confidence scores have not been formally calibrated.
- The confidence threshold was selected through exploratory validation analysis.
- The manual review mechanism was simulated and has not been clinically evaluated.
- The model is limited to the classification of five normal white blood cell types.

## 9. Future Work

- External image validation
- Hyperparameter optimization
- Baseline model comparison
- Confidence calibration and uncertainty estimation
- Clinically informed confidence threshold selection
- Independent expert review of image annotations
- Attention-based image classification
- Further development of explainable AI methods
- AI-assisted secondary review mechanisms
- Mobile and edge-device deployment

## 10. Reproducibility

The experimental workflow was developed in Google Colab.

Reproducing the original experiments requires the original dataset, the appropriate Python environment, and configuration of the dataset and output paths.

The extended analysis additionally requires the trained model and relevant experimental artifacts generated during the original research.

Both notebooks retain their experimental outputs for research review. Local file paths may require modification before execution.

## 11. Disclaimer

This project was conducted for educational and research purposes only. The model has not been clinically validated and is not intended for clinical diagnosis.

## Project Status

- [x] Dataset preparation and preprocessing
- [x] Two-stage transfer learning
- [x] Classification performance evaluation
- [x] Initial misclassification and Grad-CAM analysis
- [x] Confidence threshold analysis
- [x] Comprehensive misclassification analysis
- [x] High-confidence error investigation
- [x] Supplementary white blood cell visualization

The original computational experiments and extended analyses have been completed.

## Version Note

This repository contains both the original implementation (Steps 1–10) and the subsequent extended analyses (Steps 11–12).

The extended research notebook is provided separately to preserve the original experimental workflow and research records.

No model retraining or modification of the original trained model weights was performed during the extended analysis.
