# Multimodal Deep Learning for Parkinson's Disease Progression Prediction

Research internship · Paris Brain Institute (ICM) 

## Overview

Deep learning framework for predicting Parkinson's disease progression using 
multimodal neuroimaging data from 200+ patients (ICEBERG cohort, 3 longitudinal timepoints).

## Results

| Task | Model | Performance |
|------|-------|-------------|
| Disease staging (classification) | BiLSTM + Attention | 84% accuracy, AUC = 0.945 |
| Biomarker prediction (regression) | Random Forest | R² = 0.82 |
| Free water DTI prediction | Random Forest | R² = 0.86 |

## Modalities

- DATscan (dopamine transporter SPECT)
- Neuromelanin-sensitive MRI
- Diffusion Tensor Imaging (DTI, Free Water, NODDI, Multi-shell)
- Clinical assessments (MDS-UPDRS, MoCA, SCOPA-AUT)

## Architectures

- Random Forest / XGBoost (baselines)
- Bidirectional LSTM with multi-head attention
- Dynamic Multi-Modal Graph Networks (DMGN) · 19 brain ROIs

## Stack

Python · PyTorch · Scikit-learn · NumPy · Pandas
