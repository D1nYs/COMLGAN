# COMLGAN: Concurrent Optimisation via Mutual Learning GAN for Wear Defect Detection

<div align="center">

[![Paper](https://img.shields.io/badge/Paper-Materials%20Today%20Communications-blue.svg)](https://www.sciencedirect.com/science/article/pii/S2352492826020908)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-1.9+-red.svg)](https://pytorch.org/)

**Official implementation of the paper:**  
"Detecting localized wear on friction surfaces via concurrent optimisation and mutual learning in generative adversarial network"  
Published in *Materials Today Communications* (Elsevier), 2026

<br>

<!-- GRAPHICAL ABSTRACT GOES HERE -->
<div align="center">
  <img src="graphical_abstract.jpg" alt="COMLGAN Graphical Abstract" width="850">
</div>

</div>
---

## 📖 Overview

This repository contains the official implementation of **COMLGAN** (Concurrent Optimisation via Mutual Learning Generative Adversarial Network), a novel deep learning architecture for anomaly detection and segmentation on friction surfaces. The model combines a U-Net branch for precise semantic segmentation with an Auxiliary Classifier GAN (ACGAN) for robust feature learning and high-frequency anomaly reconstruction. This synergistic fusion enables accurate, pixel-level detection of complex wear patterns, including adhesive wear, abrasive wear, fatigue cracks, and delamination.

---

## 📄 Publication & Citation

If you use this code, architecture, or dataset in your research, please cite our published paper:

**🔗 URL Link:**  
[https://www.sciencedirect.com/science/article/pii/S2352492826020908](https://www.sciencedirect.com/science/article/pii/S2352492826020908)

**📝 Text Citation:**  
Yessimova, D., Zhang, P., Xu, J., Ying, P., Yang, T., Levchenko, V., Wu, J., & Kovalev, A. (2026). Detecting localized wear on friction surfaces via concurrent optimisation and mutual learning in generative adversarial network. *Materials Today Communications*, 58, 116701. Elsevier. https://doi.org/10.1016/j.mtcomm.2026.116701

**📚 BibTeX:**
```bibtex
@article{yessimova2026detecting,
  title={Detecting localized wear on friction surfaces via concurrent optimisation and mutual learning in generative adversarial network},
  author={Yessimova, Diana and Zhang, Ping and Xu, Jiaming and Ying, Puyou and Yang, Tao and Levchenko, Vladimir and Wu, Jianbo and Kovalev, Alexander},
  journal={Materials Today Communications},
  volume={58},
  pages={116701},
  year={2026},
  publisher={Elsevier},
  doi={10.1016/j.mtcomm.2026.116701},
  url={https://www.sciencedirect.com/science/article/pii/S2352492826020908}
}
```


## 🏗️ Model Architecture

COMLGAN transforms standard segmentation into a joint optimization problem by fusing generative and discriminative priors. The architecture consists of three core, synergistic components:

### 1. U-Net Branch (Segmentation Generator)
- **Structure**: Symmetrical encoder-decoder architecture with skip connections.
- **Function**: Extracts multi-scale features to provide robust, pixel-wise semantic segmentation of wear mechanisms.
- **Advantage**: Preserves global spatial context and fine-grained localization, preventing the blurring of delicate defect boundaries (e.g., thin fatigue cracks).

### 2. ACGAN Branch (Adversarial Generator + Classifier)
- **Structure**: A dual-task network comprising a Generator and a Discriminator.
- **Function**: 
  - *Generator*: Reconstructs high-frequency anomaly features from latent noise and class conditions.
  - *Discriminator*: Simultaneously evaluates image authenticity (real vs. fake) and predicts the specific wear class (auxiliary classification).
- **Advantage**: Enforces morphological fidelity and learns class-specific textural representations that standard autoencoders miss.

### 3. Mutual Learning Fusion
- **Structure**: A concurrent optimization module that bridges the U-Net and ACGAN branches.
- **Function**: Computes a GAN difference map (residual error between real and generated images) to dynamically highlight structural anomalies. This map is fused with the U-Net's semantic predictions.
- **Advantage**: Enables bidirectional knowledge transfer and cross-regularization. The U-Net provides robust spatial priors to clean up GAN noise, while the GAN difference map injects high-frequency sensitivity to refine defect boundaries and suppress background artifacts.

---
*Note: The entire framework is trained end-to-end via a concurrent joint objective, ensuring spatial coherence and morphological accuracy across all wear mechanisms (adhesive, abrasive, cracks, and delamination).*

## 📁 Repository Structure

```text
.
├── Dataset Images/          # Training dataset containing SEM micrographs
│   ├── Adhesive/            # Images showing adhesive wear patterns
│   ├── Abrasive/            # Images showing abrasive wear damage
│   ├── Cracks/              # Images containing fatigue crack defects
│   └── Delamination/        # Images showing material delamination
│
├── GAN_codes/               # Baseline and auxiliary models
│   # Contains Python files where standard GAN and ACGAN models 
│   # are implemented, trained, and tested for comparative analysis.
│
├── COMLGAN_codes/           # Proposed COMLGAN implementation
│   # Contains Python files where the full COMLGAN architecture 
│   # is realized, trained via concurrent optimisation, and used 
│   # to test and evaluate real continuous friction surfaces.
│
├── graphical_abstract.jpg   # Visual summary of the COMLGAN architecture
├── README.md                # This file
├── requirements.txt         # Python dependencies
└── LICENSE                  # MIT License
```
### 📁 Dataset Description

The `Dataset Images/` directory contains Scanning Electron Microscope (SEM) images of friction surfaces, organized into four distinct subfolders based on the dominant wear mechanism. Each subfolder contains the images used to train the model to recognize specific defect morphologies:

- **Adhesive:** Material transfer and smeared topography.
- **Abrasive:** Directional furrows and cutting wear.
- **Cracks:** Fatigue crack initiation and propagation.
- **Delamination:** Surface flaking and material separation.

## 🚀 Installation & Usage

> **Note:** Full installation instructions and the complete `requirements.txt` will be publicly updated shortly following the final publication release.

### Prerequisites

- **Python:** 3.8 or higher
- **PyTorch:** 1.9 or higher
- **Hardware:** CUDA-compatible GPU (highly recommended for training)

### Basic Workflow

1. **Prepare the Dataset:** Ensure the `Dataset Images/` folder is correctly populated with the four wear-class subfolders.
2. **Train Baseline Models:** Use scripts in `GAN_codes/` to train and evaluate standalone U-Net or ACGAN baselines.
3. **Train COMLGAN:** Run the concurrent optimisation script in `COMLGAN_codes/` to train the full mutual-learning architecture.
4. **Test on Real Surfaces:** Execute the inference scripts in `COMLGAN_codes/` to process continuous SEM friction tracks and generate color-coded segmentation masks with class probabilities.

## ✨ Key Features

- **Dual-Branch Architecture:** Combines adversarial learning (ACGAN) with semantic segmentation (U-Net).
- **Mutual Learning Mechanism:** Cross-regularization between branches for enhanced feature extraction and boundary refinement.
- **Concurrent Optimisation:** Joint training objective ensuring spatial coherence and morphological accuracy.
- **Multi-Class Detection:** Identifies adhesive, abrasive, fatigue cracks, and delamination wear mechanisms.
- **Real-World Application:** Validated on continuous SEM friction tracks, not just isolated image patches.

## 📧 Contact

For questions about the paper, code implementation, or research collaboration, please contact the corresponding authors or open an issue in this repository.

<div align="center">

---

### If you find this work useful, please consider starring ⭐ the repository!
</div>