# Medical Image Segmentation: ACDC Dataset

This project implements and evaluates deep learning architectures for the automated segmentation of cardiac MRI scans. Using the **ACDC (Automated Cardiac Diagnosis Challenge)** dataset, the system identifies and masks critical heart structures to assist in medical diagnosis and volumetric analysis.

### Project Overview
The pipeline covers the entire medical imaging workflow, from raw data preprocessing to the deployment of high-accuracy segmentation models. It specifically focuses on comparing standard architectures against attention-based models to improve boundary detection in noisy MRI slices.

### Key Architectures
The project benchmarks three primary neural network designs:
* **Attention ResUNet (Primary Model):** Combines residual blocks for deep feature learning with Attention Gates that focus the model on relevant spatial regions, ignoring background noise.
* **UNet++ (Nested UNet):** Utilizes nested, dense skip pathways to reduce the semantic gap between encoder and decoder feature maps.
* **ResUNet:** A baseline architecture using residual connections to prevent vanishing gradients during training.

### Features
* **Automated Preprocessing:** Converts ACDC training volumes into normalized 2D slices (256x256) with 1st-99th percentile intensity scaling.
* **Data Stratification:** Intelligent splitting of data by Patient ID to ensure the model generalizes to new patients rather than just new slices.
* **Architecture Selection Matrix:** A built-in benchmarking suite that evaluates models based on Dice Coefficient, parameter count, and inference latency.
* **Failure Mode Analysis:** Post-processing scripts to identify where the model struggles (e.g., empty slices or low-contrast boundaries).

### Technical Stack
* **Framework:** PyTorch
* **Data Processing:** NumPy, Scipy, h5py
* **Visualization:** Matplotlib
* **Environment:** Optimized for Kaggle/Colab with NVIDIA Tesla T4 GPU support

### How to Use
1. **Prepare Data:** Ensure the ACDC dataset is accessible in your input directory.
2. **Preprocess:** Run Phase 1 of the notebook to generate the `.pt` tensor files.
3. **Train:** Execute Phase 2 to initialize and train the selected architectures.
4. **Evaluate:** Use the "Architecture Selection Matrix" to view the performance comparison and identify the "Champion" model.

### Performance
The **Attention ResUNet** was identified as the champion model, providing the best balance between segmentation accuracy (Dice Score) and computational efficiency for real-time medical analysis.

---
*Developed as part of the Digital Image Processing (DIP) course at the American University in Dubai.*
