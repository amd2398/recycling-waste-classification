# Waste Classification Using Deep Learning

## Project Overview

This project investigates the use of deep learning and transfer learning for automated waste image classification. Using a pretrained ResNet18 architecture, the project compares a baseline model with a fine-tuned model to evaluate whether fine-tuning improves classification accuracy and generalization to real-world images.

The models classify waste into six categories:

- Cardboard
- Glass
- Metal
- Paper
- Plastic
- Trash

## Datasets

### TrashNet

The TrashNet dataset is used for model training, validation, and testing. It contains labeled images of waste across the six material categories.

Original dataset: https://github.com/garythung/trashnet

### Real-World Dataset

An independently collected dataset of 30 photographs is used to evaluate model generalization beyond TrashNet. The dataset contains five images per category and includes variations in lighting, background, object orientation, and appearance.

These images are included in the repository and are used exclusively for evaluation.

## Methodology

The project compares two ResNet18-based classification models:

- **Baseline model:** Uses pretrained features for waste classification.
- **Fine-tuned model:** Adapts pretrained network parameters to the waste classification task.

The models are evaluated using:

- Classification accuracy and loss
- Precision, recall, and F1-score
- Confusion matrices
- Visual analysis of misclassified images
- Comparison of in-distribution and real-world performance
- Prediction confidence scores

## Results

| Model | TrashNet Test Accuracy | Real-World Accuracy |
|---|---:|---:|
| Baseline ResNet18 | 78.95% | 60.00% |
| Fine-Tuned ResNet18 | 89.47% | 46.67% |

Fine-tuning improved TrashNet test accuracy by 10.52 percentage points but reduced real-world accuracy by 13.33 percentage points.

These findings highlight the challenges of domain shift and demonstrate that improved performance on a benchmark dataset does not necessarily translate to improved real-world generalization.

## Repository Structure

```text
recycling-waste-classification/
├── waste_classification.ipynb
├── real_world_images/
│   ├── cardboard/
│   ├── glass/
│   ├── metal/
│   ├── paper/
│   ├── plastic/
│   └── trash/
├── .gitignore
└── README.md
```

## Technologies

- Python
- PyTorch
- Torchvision
- ResNet18
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Pillow
- Google Colab

## How to Run

1. Open `waste_classification.ipynb` in Google Colab.

   [Open in Google Colab](https://colab.research.google.com/github/amd2398/recycling-waste-classification/blob/main/waste_classification.ipynb)

2. Enable GPU acceleration by selecting:

   Runtime → Change runtime type → T4 GPU

3. Execute the notebook cells sequentially.

4. The notebook prepares the datasets, trains and evaluates both models, and generates performance visualizations.

5. The real-world evaluation images are automatically downloaded from this repository during execution.

Training time and numerical results may vary depending on hardware and random initialization.

## Interactive Classification Demo

The final section of the notebook provides an interactive image classification demo.

To use the demo:

1. Complete the model training and setup cells.
2. Navigate to Section 13.
3. Run the interactive classification cell.
4. Upload a photograph of a waste item.
5. View the predicted category and confidence score from both the baseline and fine-tuned models.

This demonstration illustrates the complete inference pipeline, from image upload and preprocessing to classification and visualization.

## Limitations and Future Work

The real-world evaluation dataset is relatively small, containing only 30 images. Differences between TrashNet and real-world photographs may also contribute to reduced generalization performance.

Future improvements could include collecting a larger and more diverse dataset, incorporating additional data augmentation, and investigating domain adaptation techniques.

## Author

Amelie Dequito

Columbia University — Deep Learning Final Project

## Links

Final 3-minute presentation : https://youtu.be/91zBK0UPk9I?si=3f1xwHkLkeFlwkuP

Short demo (within presentation) : https://youtu.be/gYmNxaTIb0o?si=pIkzEhTqBxtlCnLj
