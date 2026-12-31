# Indian Sign Language Recognition (PRAICP-1000)

Recognises 24 alphabet signs (J and Z not included) from still images.

## Dataset
4,972 images in 24 classes. The dataset is not included in this repository.

## Approach
1. Data visualization
2. Image preprocessing (pad and resize to 96×96, ordered train/validation/test split)
3. Models: SVM, Random Forest, CNN, MobileNetV2
4. Model comparison, evaluation and prediction

## Results
| Model | Validation Accuracy | Test Accuracy |
|---|---|---|
| MobileNetV2 | 98.12% | 93.42% |
| CNN | 93.14% | 86.97% |
| SVM | 87.75% | 75.39% |
| Random Forest | 82.64% | 70.92% |

## How to Run
Open the notebook in Google Colab, select a T4 GPU and click Run all.

## Limitations
Plain backgrounds, limited variety and still images only.
