# Abstract
- Why histopathologic cancer detection is important
- why deep learning is such a good solution here
- What we did
- How good our results were

# Introduction
- Why is this field so important
- Deep Learning new
- Medical Intro
    - Lymph Node Cancer Overview
    - Epidemiology Problem Statement
    - How it can be diagnosed by doctors
- Deep Learning Intro
    - Processing of Images 
    - Connection to medical/histopathologic domain


# Related Work
- Method focus: Deep Learning for histopathologic cancer detection 
    - Are there papers out there that solve our problem
    - Kaggle competition
    - Are there papers out there that solve similar problems
    - What nets do above use?

# Approach 
- Theory Focus: Hier leiten wir ein, warum wir das in der Implementation gemacht haben
- Experiment Setup (Systematischer Versuchsaufbau)
    - Preprocessing and Data Foundation
        - What we did and why we did it?
        - Normalization
        - Color Augmentation
    - General Training Setup/ Testing Framework
        - What we did and why we did it?
        - Train-Test-Split
        - Cross Validation...
        - How did we measure Success?
        - Why we did not use Hyperparameter Search

- Architectures and their characteristics / (dis-)advantages / hyperparameter
    - LeNet
    - VGG
    - ResNet
    - DenseNet

# Implementation (exact match with theory from approach)
- Preprocessing and Data Foundation
    - How big are the images => 96x96 Pixel; 27.935 Bytes pro Bild
    - How many do we have? => 220025
    - How are the classes? HOw many per class
    - Other 
- General Training Setup / Testing Framework
    - Data on Google Drive with Colab
    - Frameworks we used, Jupyter NOtebook
    - Saved Outputs/Model Results to Google Drive
    - Logging with neptune.ai

# Results
- Describe Results

# Discussion of Results
- Discuss Results/metrics
- meaningfulness of the metric accuracy

# Conclusion