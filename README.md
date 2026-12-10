# Lightweight Industrial Safety Requirement Classification Using DistilBERT and LoRA

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Celestine-JingJing/Lightweight-Classification-Industrial-Safety-Requirements-Using-DistilBERT-and-LoRA/blob/main/Lightweight_Classification_Industrial_Safety_Requirements_Using_DistilBERT_and_LoRA.ipynb)

## Project Overview
This repository contains the official implementation code and empirical benchmark evaluation for the research thesis.

- **Model Architecture:** DistilBERT + Low-Rank Adaptation (LoRA, Rank 8)
- **Datasets:** PROMISE_exp benchmark (In-Domain) & synthetic industrial safety dataset (Out-of-Domain), available in the Dataset folder.
- **Key Empirical Results:**
  - **In-Domain Performance:** Safety Recall of **0.9200** while updating only **1.09%** of total parameters (739,586 weights).
  - **Out-of-Domain Adaptation:** Few-Shot LoRA Adaptation achieves **1.0000** across all classification metrics within **3.99 seconds** and an ultralow inference latency of **0.703 ms/sample**.

## Quick Links
Click the **"Open in Colab"** badge above to view and execute the full experimental pipeline directly in Google Colab.
