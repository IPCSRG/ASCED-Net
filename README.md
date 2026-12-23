# ASCED-Net

Official PyTorch implementation of **Mural Line Drawing Extraction via Axial–Spatial Collaborative Attention and Edge Denoising**.

## Overview

ASCED-Net is a lightweight network for line drawing extraction from degraded murals. Built upon the Tiny and Efficient Edge Detector (TEED), it integrates Axial–Spatial Collaborative Attention (ASCA) and Edge Denoising (ED) to enhance weak line features, preserve structural continuity, and suppress degradation-induced artifacts while maintaining high computational efficiency.

## Highlights

- Lightweight network architecture for efficient mural line drawing extraction.
- Axial–Spatial Collaborative Attention for multiscale line feature enhancement.
- Convolutional Edge Denoising for suppressing spurious edges and background noise.
- Effective extraction of weak lines and preservation of structural details.
- Low model complexity and high inference efficiency.

## Environment

- Python
- PyTorch 1.7.1
- CUDA 11.0
- NVIDIA GeForce RTX 3080 Ti

Install PyTorch according to your hardware configuration:

https://pytorch.org/get-started/locally/

Install the required dependencies:

```bash
pip install numpy opencv-python scikit-image scikit-learn lpips thop tensorboard
```

## Installation

Clone this repository:

```bash
git clone https://github.com/IPCSRG/ASCED-Net.git
cd ASCED-Net
```

## Project Structure

```text
ASCED-Net/
├── main.py
├── ted.py
├── dataset.py
├── loss2.py
├── utils/
│   └── img_processing.py
├── data/
├── checkpoints/
│   └── MURAL_NEW/
│       └── best_model.pth
├── result/
└── README.md
```

- `main.py`: Main script for training and testing.
- `ted.py`: Network architecture of ASCED-Net.
- `dataset.py`: Dataset loading and configuration.
- `loss2.py`: Loss function implementation.
- `utils/`: Image processing and visualization utilities.
- `data/`: Input images and datasets.
- `checkpoints/`: Trained model weights.
- `result/`: Generated line drawings.

## Datasets

The following datasets are used in this study:

- **DhMural1714**: A mural image dataset for line drawing extraction.
- **BIPED**: A benchmark dataset for edge detection.

Please obtain the datasets from their original providers and configure the corresponding dataset paths in `dataset.py`.

The default mural dataset identifier is `MURAL_NEW`.

## Training

To train ASCED-Net, set the testing flag in the main entry point of `main.py` to:

```python
is_testing = False
```

Configure the training and validation dataset paths in `dataset.py`, and then run:

```bash
python main.py
```

The trained model weights will be saved in:

```text
checkpoints/MURAL_NEW/
```

## Testing

To perform line drawing extraction using a trained model, follow the steps below.

### 1. Configure the testing mode

Set the testing flag in `main.py` to:

```python
is_testing = True
```

### 2. Prepare the pretrained model

Place the trained model weights in:

```text
checkpoints/MURAL_NEW/best_model.pth
```

### 3. Prepare input images

Place the input images in the `data/` directory and configure the corresponding dataset paths and sample lists in `dataset.py`.

The input data should follow the format required by `TestDataset`.

### 4. Run inference

```bash
python main.py
```

The generated line drawings will be saved in:

```text
result/MURAL_NEW2MURAL_NEW/
```

The program automatically selects CUDA when available and otherwise runs on the CPU.

## Experimental Results

### Quantitative Results on DhMural1714

| Method | SSIM ↑ | PSNR (dB) ↑ | LPIPS ↓ |
| :--- | :---: | :---: | :---: |
| M2S | 0.7251 | 12.0067 | 0.2540 |
| Informative Drawings | 0.6649 | 13.0328 | 0.2555 |
| Semi-ref2sketch | 0.6117 | 12.1162 | 0.3720 |
| DiffusionEdge | **0.8473** | **16.1657** | **0.1053** |
| DDN | 0.6707 | 14.0596 | 0.2314 |
| ASCED-Net (Ours) | 0.8331 | 15.9077 | 0.1271 |

### Ablation Study

| Method | SSIM ↑ | PSNR (dB) ↑ | LPIPS ↓ |
| :--- | :---: | :---: | :---: |
| TEED | 0.6849 | 13.0803 | 0.2137 |
| TEED-ASCA | 0.7763 | 14.2506 | 0.1529 |
| TEED-ED | 0.8014 | 15.1863 | 0.1402 |
| **ASCED-Net** | **0.8331** | **15.9077** | **0.1271** |

### Model Efficiency

| Metric | ASCED-Net |
| :--- | :---: |
| Parameters | 0.48 M |
| Inference Speed | 52.62 FPS |

ASCED-Net achieves competitive line drawing extraction performance while maintaining low model complexity and high inference efficiency.

## Acknowledgements

This project is built upon the following work:

- [TEED: Tiny and Efficient Model for Edge Detection Generalization](https://github.com/xavysp/TEED)

We sincerely thank the authors of TEED and the developers of the publicly available datasets for their valuable contributions.

## Citation

If you find this work useful in your research, please consider citing our accompanying manuscript:

**Mural Line Drawing Extraction via Axial–Spatial Collaborative Attention and Edge Denoising**

Weirong Liu, Hewei Wang, Zhijun Li, Yihao Ma, and Quan Lui.

## Contact

For questions or suggestions regarding this project, please contact:

**Weirong Liu**

School of Automation and Electrical Engineering,
Lanzhou University of Technology, China.

Email: liuwr@lut.edu.cn
