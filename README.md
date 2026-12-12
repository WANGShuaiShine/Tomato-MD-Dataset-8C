# Tomato-MD-Dataset-8C (Tomato-Maturity-and-Defect-Dataset)
A comprehensive dataset for field-based tomato maturity grading and surface defect detection. It contains 8 classes in total, covering 4 maturity stages (Mature-green, Turning, Pink, Red) and 4 defect types (Malformed, Cracked, Spotted, Rotten).

## 📖 Overview

This repository provides the official open-source dataset for our paper TMDD-LiteNet. 

This dataset is specifically constructed for **fine-grained tomato detection** in complex field environments. Unlike standard agricultural datasets that primarily focus on fruit counting, this dataset integrates both maturity grading and appearance defect recognition into a unified framework, posing new challenges for agricultural vision models.

### 🍅 Key Features
- **8 Classes**: 
  - **4 Maturity Stages**: Mature-green, Turning, Pink, Red.
  - **4 Appearance Defects**: Malformed, Cracked, Spotted, Rotten.
- **Complex Field Conditions**: Includes severe foliage occlusion, uneven illumination (strong light & backlighting), and dense fruit clusters.
- **Fine-Grained Challenges**: Contains numerous tiny defects (e.g., early spots and micro-cracks) and visually similar adjacent maturity stages.
- **Standard Format**: Annotated in standard YOLO format (`.txt`), ready for direct use in modern object detection frameworks.

---

## 💾 Download

**Download Link:** 👉 **[Baidu Netdisk]([https://pan.baidu.com/s/Your_Real_Link_Here](https://pan.baidu.com/s/1jXn79lgneRNlTAWxhUFHDA?pwd=8888 提取码: 8888))** 
**Extraction Code:** `8888`
**Unzip Password (if any):** `8888`

### ❓ Why Baidu Netdisk?
We chose Baidu Netdisk over GitHub LFS for the following practical reasons:
1. **High-Speed Access**: For researchers in China, Baidu Netdisk provides significantly faster download speeds without the need for a VPN or proxy.
2. **File Size Limitations**: The dataset contains thousands of high-resolution images. GitHub restricts large files (files > 100MB require Git LFS, which has strict bandwidth limits). Using Baidu Netdisk prevents the repository from bloating and ensures users do not hit Git LFS quota errors.
3. **Network Stability**: Direct downloads from GitHub servers can sometimes be unstable in domestic networks, whereas Baidu Netdisk is highly accessible and reliable.

---

## 🗂️ Dataset Structure
```text
Tomato-Dataset/
├── images/
│   ├── train/
│   ├── val/
│   └── test/
└── labels/
    ├── train/
    ├── val/
    └── test/
