
# White Blood Cell Classification Using MobileNetV2

Application of MobileNetV2 Transfer Learning to White Blood Cell Classification and Model Explainability

**Research Notebook:** [View the complete experimental workflow](./WBC_Classification_GitHub.ipynb)

## 1. Project Overview

This self-directed learning project explores the application of deep learning to peripheral blood cell image classification.

With a background in Medical Laboratory Science, this project aims to integrate hematological morphology with artificial intelligence through transfer learning, classification performance evaluation, misclassification analysis, and Grad-CAM visualization.

## 2. Research Objectives

- Develop a deep learning model for five normal white blood cell classes.
- Evaluate the effectiveness of two-stage transfer learning.
- Analyze classification errors from a hematological perspective.
- Explore model interpretability using Grad-CAM.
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

A total of 39 images or image files were excluded during dataset cleaning.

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

The analysis included representative correctly classified images from all five white blood cell classes and selected misclassified images.

Morphological observations were used to explore potential causes of classification errors.

## 7. Research Limitations

- The model was trained and evaluated using images from a single public dataset.
- External validation has not yet been performed.
- Systematic hyperparameter optimization was not conducted.
- Morphological observations were exploratory and were not independently validated by experts.
- The model is limited to the classification of five normal white blood cell types.

## 8. Future Work

- External image validation
- Hyperparameter optimization
- Baseline model comparison
- Confidence threshold and model reliability analysis
- Systematic classification of misclassification causes
- Attention-based image classification
- Mobile and edge-device deployment

## 9. Reproducibility

The experimental workflow was developed in Google Colab.

Reproducing the experiments requires the original dataset, the appropriate Python environment, and configuration of the dataset and output paths.

## 10. Disclaimer

This project was conducted for educational and research purposes only. The model has not been clinically validated and is not intended for clinical diagnosis.

## Project Status

The initial computational experiments have been completed. Further improvements and extended analyses are planned.

## Version Note

This repository contains the initial implementation of the project (Steps 1–10). Subsequent extended analyses (Steps 11–12) are documented in the final research report and are not included in this repository.
