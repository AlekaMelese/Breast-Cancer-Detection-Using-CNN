## Breast cancer detection from MRI images: CNN baseline

This repository contains the convolutional neural network (CNN) baseline notebook for the research paper:

**Title:** _Smart Breast Cancer Detection: Enhancing Early Breast Cancer Diagnosis-Transitioning from Convolutional Neural Network to Involutional Neural Network and Using Smart Wearable Devices_  
**Published in:** [Sensing and Imaging, Springer (2025), 26: 26](https://link.springer.com/article/10.1007/s11220-025-00561-1)  
**DOI:** [10.1007/s11220-025-00561-1](https://doi.org/10.1007/s11220-025-00561-1)

### Objective

The paper classifies breast cancer from MRI images with involutional neural networks (InvNets), within an IoT setting where wearable devices (a smart bra) and sensors monitor breast tissue and an MRI scan follows when symptoms appear. This repository holds the CNN that InvNets is compared against.

### Notebooks included

- `Breast_Cancer_before_preprocessing.ipynb`: CNN trained on the resized MRI images, plus CNN-feature classifiers (Random Forest; SVM) and HOG features.

### Key methods used

- **Preprocessing:** data augmentation to balance the dataset and median filtering to reduce noise in the MRI images.
- **Models:** CNN (this repository) and InvNets (paper).
- **Evaluation metrics:** accuracy, precision, recall, F1-score.

### Important results (from the paper)

- InvNets achieved **100% training accuracy**, **98.5% validation accuracy** and **98.6% test accuracy** after data augmentation, with fewer parameters than the CNN.

> Note: For full details on dataset preparation, training setup, and hyperparameters, refer to the paper.

### Citation

If you use this code or reference the methodology in your research, please cite our paper:

```bibtex
@article{Ayalew2025BreastCancer,
  title={Smart Breast Cancer Detection: Enhancing Early Breast Cancer Diagnosis-Transitioning from Convolutional Neural Network to Involutional Neural Network and Using Smart Wearable Devices},
  author={Ayalew, Aleka Melese and Oussalah, Mourad and Abuhayi, Biniyam Mulugeta and Bezabh, Yohannes Agegnehu},
  journal={Sensing and Imaging},
  volume={26},
  pages={26},
  year={2025},
  publisher={Springer},
  doi={10.1007/s11220-025-00561-1}
}
```
