# Submission 4 - Opcode-Based Malware Classification Using N-Grams(Project 1)
This repository contains the deliverables for Submission 4, including preprocessing, feature extraction, and machine learning-based malware classification using opcode data.

## Overview
This project focuses on classifying malware families using opcode-based features. 
We applied machine learning models on unigram and bigram opcode representations.

## Payload Archive
Due to GitHub file size limitations, the scripts,dataset and output archive is
provided as a GitHub Release asset. Please download the ZIP file from the
**Releases** section of this repository:</br>
https://github.com/ArshdeepMCIT/Submission_4/releases/tag/submission_4 </br>

## Requirements:
- Python 3.14.3
- Libraries Used
- scikit-learn
- pandas
- matplotlib

## The submitted .zip file contains:</br>
- Dataset/ → processed data files
- Scripts/preprocessing/ → preprocessing pipeline
- Scripts/models/ → ML model implementations
- Outputs/ → confusion matrices and results
  
## Steps to run:
1. Run preprocessing scripts to clean opcode files
2. Generate chunked opcode dataset
3. Build unigram and bigram TF-IDF features
4. Run model scripts (SVM, KNN, Decision Tree)

## Dataset
- Opcode files extracted from malware samples
- Chunked into smaller sequences to increase training samples

## Features
- Unigram (1-gram)
- Bigram (2-gram)
- TF-IDF vectorization used

## Models Used
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Decision Tree

## Evaluation Metrics
- Accuracy
- Precision (Macro)
- Recall (Macro)
- F1 Score (Macro)
- Confusion Matrix

## Cross Validation
- Stratified K-Fold (with filtering for rare classes)
- GroupKFold (to eliminate data leakage)


## Notes
This project was completed as part of MCTI coursework. 
All results were validated and analyzed carefully.

## AI Usage Disclosure
This project was developed with assistance from AI tools (ChatGPT) for code support and grammar refinement. All outputs were reviewed and validated by the authors.


