
**Alzheimer Disease Detection**

This project explores the use of  **self-attention mechanisms and their variants** , specifically  **Relevance-Augmented Self-Attention (Rel-SA)** , for **Alzheimer’s disease (AD) classification** using **3D structural MRI scans** from the **ADNI (Alzheimer’s Disease Neuroimaging Initiative)** dataset.
The core objective is to **enhance both classification accuracy and interpretability** by embedding **neuroanatomical domain knowledge** directly into the attention mechanism.

---

**Key Contributions**

* Developed a **relevance-augmented self-attention framework** for 3D MRI-based disease classification.
* Incorporated **neuroanatomical priors** using standard brain atlases (AAL3 and JHU) to guide attention weights.
* Achieved approximately  **87% classification accuracy** , outperforming a standard ViT baseline by around  **4%** .
* Built a complete **end-to-end preprocessing and training pipeline** with  **5-fold stratified cross-validation** .

---

 **Dataset Acquisition**

1. Register and request access at: [https://adni.loni.usc.edu/](https://adni.loni.usc.edu/)
2. Log in via the IDA portal: [https://ida.loni.usc.edu/login.jsp?project=ADNI](https://ida.loni.usc.edu/login.jsp?project=ADNI)
3. Navigate to  **Advanced Search** :
   [https://ida.loni.usc.edu/pages/access/search.jsp?project=ADNI&amp;tab=advSearch&amp;page=SEARCH&amp;subPage=NEW_ADV_QUERY](https://ida.loni.usc.edu/pages/access/search.jsp?project=ADNI&tab=advSearch&page=SEARCH&subPage=NEW_ADV_QUERY)
4. Apply the following filters (as used in the reference study):
   **Project / Phase**

   * Project: ADNI

   **Subject**

   * Research Group: AD, CN

   **Study / Visit**

   * Subject has at least one of:
     * ADNI Baseline
     * ADNI1/GO Month 6
     * ADNI1/GO Month 12
     * Month 24
     * Month 36

   **Image**

   * Modality: MRI

   **Imaging Protocol**

   * Acquisition Type: 3D
   * Weighting: T1
5. Download the filtered imaging data along with the corresponding CSV metadata.
6. Upload both the dataset and metadata to Google Drive.
7. Update file paths in the notebook accordingly.

---

**Dataset Overview**

* **Source** : ADNI
* **Modality** : 3D T1-weighted MRI
* **Classes** : Alzheimer’s Disease (AD), Cognitively Normal (CN), and other diagnostic categories
* **Visit Selection** : Baseline scans only
* **Note** : Final dataset size varies depending on data availability after filtering.

---

**Preprocessing Pipeline**

* Conversion from **DICOM to NIfTI** format
* **Z-score normalization**
* Spatial resampling to **128 × 128 × 128** voxels
* Cached preprocessing outputs to accelerate training

---

**Setup Instructions**

1. Mount Google Drive in Google Colab.
2. Update file paths in the notebook:
   * ZIP file: `/content/drive/MyDrive/[YOUR_ZIP_FILE].zip`
   * CSV file: `/content/drive/MyDrive/[YOUR_CSV_FILE].csv`
   * Output and extraction directories as needed
3. Run the preprocessing pipeline (this step generates cached data).
4. Launch model training.

---

**Core Components**

1. Vision Transformer (ViT) baseline model
2. Relevance-Augmented Self-Attention (Rel-SA) module
3. Neuroanatomical guidance using AAL3 and JHU brain atlases
4. Stratified **5-fold cross-validation** framework

---

**Requirements**

* Python 3.8 or higher
* PyTorch (CUDA support recommended)
* nibabel, pydicom
* scikit-learn, numpy, pandas
* monai, einops, timm, wandb

---

**Usage Workflow**

1. Acquire and filter the ADNI dataset as described above.
2. Upload imaging data and metadata to Google Drive.
3. Update file paths in the notebook.
4. Run preprocessing to generate cached volumes.
5. Train models using cross-validation.
6. Evaluate performance using accuracy, AUC, sensitivity, and specificity.

---

**Expected Performance**

* **Rel-SA** : ~83% accuracy
* **Enhanced Rel-SA with neuroanatomical priors** : ~87% accuracy
* Improved interpretability through attention-based visualizations

---

**Runtime and Reproducibility Notes**

* Preprocessing (DICOM to NIfTI, normalization, resampling) may require several hours.
* Training with 5-fold cross-validation can take multiple days on a single GPU.
* The notebook is designed as a  **research-oriented pipeline** , not a lightweight demo.
* Reported results were obtained from fully completed experimental runs.

This repository emphasizes **methodology, architectural design, and experimental evaluation** rather than rapid prototyping.

---

**Reference**

*“Relevance-Augmented Self-Attention for Alzheimer’s Disease Detection”*
CVPR Workshops, 2025


