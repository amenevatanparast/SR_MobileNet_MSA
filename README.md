# SR-MobileNet-MSA: Super-Resolution Enhanced Multi-Scale Attention Network for Automated Diagnosis of Dandy-Walker Malformation in Fetal Ultrasound

This repository contains the official implementation of the paper:

**"SR-MobileNet-MSA: A Lightweight Multi-Scale Attention Network with Super-Resolution for Automated Diagnosis of Dandy-Walker Malformation in Fetal Ultrasound"**

---

## 🚀 Overview
Dandy-Walker Malformation (DWM) is a rare congenital anomaly affecting the posterior fossa, where subtle structural abnormalities can be difficult to detect in noisy, low-resolution ultrasound images.  
This project introduces **SR-MobileNet-MSA**, a deep learning framework that integrates:

- **Efficient Sub-Pixel Convolutional Network (ESPCN)** for super-resolution enhancement, improving input image quality.  
- **MobileNetV3Small backbone** for lightweight feature extraction.  
- **Multi-Scale Feature Fusion head** to capture both fine-grained and contextual information.  
- **Squeeze-and-Excitation (SE) block** to adaptively emphasize diagnostically relevant channels.  

The model achieves **99.34% accuracy** and a **perfect 100% recall** on our curated dataset, while maintaining only ~1.01M trainable parameters — making it suitable for deployment in clinical settings.

---

## 📊 Dataset
The dataset consists of **894 fetal brain ultrasound images**:
- **446 normal** images (public dataset)  
- **448 abnormal (DWM)** images (sourced from three video sequences and online collections)  

Split:  
- **Training:** 680 images (339 normal, 341 abnormal)  
- **Validation:** 62 images (31 normal, 31 abnormal)  
- **Test:** 152 images (76 normal, 76 abnormal)  

👉 Dataset download link:  
[Download Dataset](https://drive.google.com/drive/folders/1CvmXGhaIGjn_ZBLIRoPtPuQTi6nQTaSr?usp=sharing)  


📦 Requirements

Python 3.8+

TensorFlow 2.8+

OpenCV

NumPy, Matplotlib

scikit-learn

Install dependencies:

pip install -r requirements.txt

🏋️ Training

To train the model:

python train.py --dataset_path /path/to/dataset --epochs 50 --batch_size 16

📈 Results
| Model                | Accuracy   | Precision  | Recall      | F1-score   | #Params    |
| -------------------- | ---------- | ---------- | ----------- | ---------- | ---------- |
| Baseline MobileNet   | 95.39%     | 96.00%     | 94.74%      | 95.36%     | ~0.94M     |
| MobileNet-MS         | 98.03%     | 98.67%     | 97.37%      | 98.04%     | ~0.94M     |
| MobileNet-MSA        | 98.68%     | 100.00%    | 97.37%      | 98.69%     | ~0.98M     |
| **SR-MobileNet-MSA** | **99.34%** | **98.70%** | **100.00%** | **99.35%** | **~1.01M** |



📑 Citation

If you use this code or dataset, please cite:

@  title={SR-MobileNet-MSA: A Lightweight Multi-Scale Attention Network with Super-Resolution for Automated Diagnosis of Dandy-Walker Malformation in Fetal Ultrasound},
  author={Amene Vatanparast, Mansoor Fateh, Hoda Mashayekhi},
  journal={To be submitted},
  year={2026}
}

📧 Contact

For questions, please contact:
Mansoor Fateh:mansoor_fateh@shahroodut.ac.ir
Amene Vatanparast : amene.vatanparast@gmail.com


---
