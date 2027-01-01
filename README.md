<div align="center">

# Computer Vision

**Image Classification · Semantic Segmentation · Representation Learning · Object Detection**

A collection of practical computer vision experiments, competition tasks, and learning notebooks.

[Explore the projects](#projects) · [Getting started](#getting-started)

<p>
  <img src="https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=00FFFF" alt="Python"/>
  <img src="https://img.shields.io/badge/PyTorch-000000?style=for-the-badge&logo=pytorch&logoColor=00FFFF" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/OpenCV-000000?style=for-the-badge&logo=opencv&logoColor=00FFFF" alt="OpenCV"/>
</p>

</div>

## Overview

I use this repository to develop practical computer vision skills, from preparing datasets to training models, evaluating their predictions, and investigating their limitations.

My goal is not only to learn different architectures, but also to understand how they behave on real visual data and share work that others can learn from or build upon.

---

## Projects

| Project | Techniques | Recorded outcome |
| --- | --- | --- |
| [Intel Image Classification](#intel-image-classification) | ResNet50, transfer learning | **93.57% test accuracy** |
| [Tree Segmentation](#tree-segmentation) | U-Net-style model, pixel-level prediction | Visual mask comparisons |
| [Image Clustering](#image-clustering) | TinyViT, contrastive learning, K-means | 32 clusters; silhouette score 0.1105 |
| [Aerial Cactus Identification](#aerial-cactus-identification) | fastai, ResNet50, test-time augmentation | Kaggle submission generated |
| [Underfitting in Computer Vision](#underfitting-in-computer-vision) | TinyViT fine-tuning, representation analysis | Training and feature analysis |
| [Fashion MNIST](#additional-learning-notebooks) | CNN classification | Learning notebook |
| [YOLO Training](#additional-learning-notebooks) | Custom object detection workflow | Tutorial/reference notebook |

### Intel Image Classification

A six-class natural-scene classification experiment using a pretrained ResNet50 and image augmentation. The notebook prepares custom datasets, trains the classifier, evaluates it, and inspects incorrect predictions.

**Recorded test accuracy:** 93.57% on 3,000 test images.

<div align="center">
  <a href="assets/notebook-outputs/intel-misclassified-predictions.png">
    <img src="assets/notebook-outputs/intel-misclassified-predictions.png" width="100%" alt="Intel scene classifier misclassified images with actual and predicted labels"/>
  </a>
  <p><em>Misclassified test examples — studying where the model makes mistakes.</em></p>
</div>

[View notebook](intel%20housing%20image%20classification.ipynb)

### Tree Segmentation

This experiment explores semantic segmentation of tree imagery with a U-Net-style PyTorch model. Images and their masks are loaded together, and predictions are compared visually with ground-truth masks.

<div align="center">
  <a href="assets/notebook-outputs/tree-masks-and-predictions.png">
    <img src="assets/notebook-outputs/tree-masks-and-predictions.png" width="85%" alt="Tree segmentation examples showing source images, ground-truth masks, and predicted masks"/>
  </a>
  <p><em>Input image → ground-truth mask → model prediction.</em></p>
</div>

[View notebook](Tree%20segmentation%20task.ipynb)

### Image Clustering

An NEOAI 2025 task exploring how learned image representations can be grouped without relying directly on class labels. The notebook explores TinyViT features, SimCLR-style contrastive learning, t-SNE visualization, K-means, and spectral clustering.

| Clustering method | Saved silhouette score |
| --- | ---: |
| K-means | 0.1105 |
| Spectral clustering | 0.0963 |

The notebook also reports a LightGBM cross-validation accuracy of 0.8742 ± 0.0180 for predicting cluster assignments. This measures predictability of those assignments, not independent accuracy against true image classes. The modest silhouette scores indicate that the clusters are not strongly separated.

<div align="center">
  <a href="assets/notebook-outputs/tinyvit-kmeans-clusters.png">
    <img src="assets/notebook-outputs/tinyvit-kmeans-clusters.png" width="75%" alt="t-SNE visualization of TinyViT representations colored by 32 K-means clusters"/>
  </a>
  <p><em>Two-dimensional visualization of 32 K-means clusters.</em></p>
</div>

[View notebook](Image%20Clustering.ipynb)

### Aerial Cactus Identification

A binary image classification experiment that identifies whether an aerial image contains a cactus. The notebook uses fastai, a pretrained ResNet50, fine-tuning, and test-time augmentation to generate predictions for a Kaggle submission.

<div align="center">
  <a href="assets/notebook-outputs/cactus-training-samples.png">
    <img src="assets/notebook-outputs/cactus-training-samples.png" width="100%" alt="Aerial cactus training examples labeled as cactus present or absent"/>
  </a>
  <p><em>Training samples with binary labels — 1 indicates cactus present, 0 indicates absent.</em></p>
</div>

[View notebook](Cactus%20Image%20Classification.ipynb)

### Underfitting in Computer Vision

An NEOAI 2025 task focused on improving a provided TinyViT classifier on underperforming classes while preserving existing capabilities. The notebook explores fine-tuning, cross-entropy and similarity-based losses, and the risk of catastrophic forgetting.

<div align="center">
  <a href="assets/notebook-outputs/underfitting-feature-visualization.png">
    <img src="assets/notebook-outputs/underfitting-feature-visualization.png" width="95%" alt="Train and validation image embedding visualizations from the underfitting notebook"/>
  </a>
  <p><em>Training and validation feature spaces from the initial model analysis.</em></p>
</div>

[View notebook](Underfitting%20computer%20vision.ipynb)

### Additional Learning Notebooks

- [Fashion MNIST](Fashion%20MNIST.ipynb): exploring convolutional neural networks, preprocessing, image augmentation, and classification.
- [Train YOLO Models](Train_YOLO_Models.ipynb): a reference notebook for learning custom object detection training workflows with Ultralytics YOLO. It includes material from the [EdjeElectronics training guide](https://github.com/EdjeElectronics/Train-and-Deploy-YOLO-Models).

---

## Getting Started

Open any project notebook directly on GitHub or use its associated notebook environment. The experiments use different datasets, dependencies, and checkpoint paths, so these may need to be adjusted before rerunning.

**Main tools:** Python, PyTorch, torchvision, fastai, timm, scikit-learn, OpenCV, NumPy, Pandas, Matplotlib and Ultralytics.

## Next Steps

- Record more evaluation metrics, configurations, and model predictions.
- Compare architectures and analyze failure cases more systematically.

## Results and Attribution

Figures and metrics are taken from saved notebook outputs rather than newly reproduced runs. Competition datasets and reference materials belong to their respective creators. The [figure sources](assets/notebook-outputs/README.md) identify the original notebooks for the displayed visuals.

---

<div align="center">
  <a href="https://github.com/popodrago">Mugisha Pacifique</a> · <a href="https://www.kaggle.com/mugishapacifique">Kaggle</a>
</div>
