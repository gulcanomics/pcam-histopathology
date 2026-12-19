# Classifying histopathology patches with PyTorch

A medical AI coursework project comparing three models on a 15,000-patch subset of [PatchCamelyon](https://github.com/basveeling/pcam). Each model predicts whether the central 32 × 32 region of a 96 × 96 RGB patch contains tumor tissue.

[View the notebook](PCam.ipynb) · [Test metrics](test_metrics.csv)

## Test results

| Model | Accuracy | Precision | Recall | F1 | ROC AUC |
|---|---:|---:|---:|---:|---:|
| Flatten | 0.6917 | 0.6533 | 0.7825 | 0.7121 | 0.7909 |
| CNN | 0.7683 | 0.9041 | 0.5869 | 0.7117 | 0.8983 |
| ResNet18 | 0.8073 | 0.8236 | 0.7695 | 0.7956 | 0.8954 |

ResNet18 achieved the highest accuracy and F1. The custom CNN had the highest precision but missed about 41% of positive patches at the 0.5 threshold. Its ROC AUC was close to ResNet18's despite the difference in recall.

![Validation loss and accuracy over 10 epochs](validation.png)

## Experiment

- Split the training pool by whole-slide ID into 9,596 training and 2,404 validation patches. Held out the supplied 3,000 validation patches for testing as specified in Lab 5.
- Applied flips and 90-degree rotations only during training to preserve the central label region.
- Compared a fully connected network, a three-block CNN and a frozen ImageNet ResNet18 with a trainable classification head.
- Trained each model for 10 epochs and restored the checkpoint with the lowest validation loss.

## Running on Kaggle

Import PCam.ipynb (Turkish annotations), enable a GPU and attach the course-specific pcam15k folder. It must contain train_x.npy, train_y.npy, train_meta.csv and the corresponding val files. Metadata must include wsi and center_tumor_patch. Enable internet for ImageNet weights or attach resnet18-f37072fd.pth. Run all cells.

The notebook is a clean source copy. The CSV files are from the Kaggle run. The validation figure was generated from those logs. The course subset and model weights are excluded. Reproducing the exact split requires the same subset and row order.

## Limitations

These results describe one run on image patches. They do not establish patient-level performance or clinical utility.
