# Deep Autoencoder for FashionMNIST Image Reconstruction

## 📌 Overview

This project implements a fully connected deep autoencoder trained on the FashionMNIST dataset.  
The model learns a compressed latent representation of images and reconstructs them with minimal loss using unsupervised learning.

The encoder compresses each image from a 256-dimensional vector down to a 3-dimensional latent space.

---

## 🧠 Model Architecture

**Encoder:**
```

256 → 128 → 64 → 12 → 3

```

**Decoder:**
```

3 → 12 → 64 → 128 → 256

````

Activation functions:
- ReLU for hidden layers
- Sigmoid for output layer

---

## 📂 Dataset

- Dataset: FashionMNIST
- Image size: 28×28 → resized to 16×16
- Task: Unsupervised reconstruction

---

## ⚙️ Technologies Used

- Python
- PyTorch
- torchvision
- Matplotlib

---

## 🚀 Training Details

- Loss Function: Binary Cross Entropy (BCELoss)
- Optimizer: Adam
- Learning Rate: 0.001
- Epochs: 45
- Batch Size: 128

---

## 📊 Results

- Final Reconstruction Accuracy: ~94%
- Stable convergence across training epochs
- Low reconstruction loss on test data

---

## 🖼️ Sample Output

The model reconstructs input images with high similarity, preserving overall structure while compressing information into a 3D latent space.

(You can add plotted images here from matplotlib output.)

---

## 📈 Key Features

- Fully connected autoencoder architecture
- Extreme dimensionality reduction (256 → 3)
- Pixel-wise reconstruction evaluation
- Visualization of original vs reconstructed images

---

## 💾 How to Run

```bash
pip install torch torchvision matplotlib
python autoencoder.py
````

---

## 📌 Notes

* This model prioritizes compression over perfect reconstruction.
* The 3-dimensional latent space is intentionally very restrictive.
* CNN-based autoencoders can achieve higher reconstruction quality if needed.

---

## 🧾 License

This project is for educational purposes only.
