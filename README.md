# Biomed-R2Gen-LLM-Fusion

This project integrates **R2Gen** and **BiomedGPT** with a **Large Language Model (LLM)** to generate radiology reports through a fusion-based approach.  
The goal is to combine **image-based report generation** (R2Gen) with **clinical text enrichment** (BiomedGPT), and fuse them using an LLM for more fluent and clinically accurate reports.

## Overview
- **Step 1:** The R2Gen model generates initial draft reports from chest X-ray images.  
- **Step 2:** The BiomedGPT model improves these drafts in terms of clinical accuracy and linguistic quality.  
- **Step 3:** An LLM fuses the outputs into the final radiology report.  

Experiments were conducted on the **IU-XRAY dataset**, with fine-tuning and optimization applied.  
Performance was evaluated using **BLEU, ROUGE, METEOR, and CIDEr** metrics.  

## Based on Prior Work
- **[R2Gen](https://github.com/cuhksz-nlp/R2Gen)** – *Generating Radiology Reports via Memory-driven Transformer (EMNLP 2020)*  
- **[BiomedGPT](https://github.com/taokz/BiomedGPT)** – *A generalist vision–language foundation model for diverse biomedical tasks (Nature Medicine, 2024)*  

## Collaboration
This project was collaboratively developed by **Ozan Orhan** and **İrfan Şenel** for research purposes.  

*Strictly for academic use; not intended for clinical or commercial applications.*  
