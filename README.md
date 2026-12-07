# ISC 6733 — Group Project

This repository contains the group project for **ISC 6733** at the University of Texas at San Antonio.

The project classifies chest X-rays as normal or pneumonia, then tests how noise and blur change the result. A small CNN is compared with a pretrained ResNet18, each trained on clean images and again with noise and blur.

## Course Information

- **Instructor:** Dr. Nishant Vishwamitra
- **Course:** ISC 6733
- **Institution:** University of Texas at San Antonio

## Student Information

- Urmi Sen (Team leader)
- Md Mahmudul Alam Imon
- Emrah Akbas
- Irving Ricardo Cedilloramirez
- **Program:** PhD in Information Technology
- **University:** University of Texas at San Antonio

## What's in this folder

- `pneumonia_detection.ipynb` — the full experiment: data, both models, the four training runs, and the 224×224 results
- `requirements.txt` — the Python packages needed to run the notebook
- `results/metrics.csv` — accuracy, precision, recall, and F1 for every run and every test condition
- `results/sample_images.png` — example normal and pneumonia training images
- `results/degradation_examples.png` — one film shown clean, noisy, and blurred
- `results/confusion_matrices.png` — where each model is right and wrong on the clean test and on strong blur
- `results/performance_drop.png` — clean F1 and the accuracy drop under noise and blur
- `results/checkpoints/small_cnn_clean.pt` — weights for the small CNN trained on clean images
- `results/checkpoints/small_cnn_augmented.pt` — weights for the small CNN trained with noise and blur
- `results/checkpoints/resnet18_clean.pt` — weights for ResNet18 trained on clean images
- `results/checkpoints/resnet18_augmented.pt` — weights for ResNet18 trained with noise and blur
