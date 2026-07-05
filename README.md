# Natural Scene Image Classifier using EfficientNetB0 & Edge AI

This repository contains an end-to-end computer vision project implementing deep learning image classification on the **Intel Image Classification** dataset. It achieves high accuracy using transfer learning and compiles the trained model into optimized formats for mobile, edge, and web deployment.

---

## 🚀 Key Features

* **Advanced Transfer Learning:** Leverages **EfficientNetB0** as a pre-trained feature extractor, optimized with global average pooling and dropout regularization.
* **Overfitting Resolution (BatchNormalization Lock):** Implements a Functional API layout that keeps BatchNormalization layers in inference mode (`training=False` on the base model) during fine-tuning, preserving pre-trained weights and preventing validation loss divergence.
* **Varying Image Resolution Support:** Designed to process datasets with non-uniform image sizes, verified dynamically through image dimension inspection.
* **Production-Ready Multi-Format Compilation:** Exports the finalized model into:
  - **SavedModel** (for production servers)
  - **TensorFlow Lite (TF-Lite)** (for low-latency mobile/IoT edge inference)
  - **TensorFlow.js (TFJS)** (for client-side browser deployment)

---

## 📈 Model Performance Metrics

| Phase / Set | Accuracy | Loss |
| :--- | :---: | :---: |
| **Training Set** (Phase 2, Epoch 6) | **94.96%** | 0.1449 |
| **Validation Set** (Phase 2, Epoch 6) | **92.87%** | 0.2018 |
| **Test Set** (Evaluation) | **93.96%** | 0.1685 |

---

## 🛠️ Tech Stack & Dependencies

* **Core Framework:** Python, TensorFlow 2.16+, Keras 3.x
* **Dataset Management:** split-folders, Pillow
* **Data Visualization:** Matplotlib, Numpy
* **Export Tooling:** tensorflowjs, tflite-converter

---

## 📂 Project Structure

```
├── notebook.ipynb         # Complete executed Jupyter Notebook
├── requirements.txt       # Dependencies listing
├── README.md              # Project documentation
├── tflite/
│   ├── model.tflite       # Compiled TF-Lite model
│   └── label.txt          # Class labels (buildings, forest, glacier, etc.)
├── saved_model/           # Exported SavedModel directory
└── tfjs_model/            # Exported TensorFlow.js shards and model JSON
```

---

## 💻 How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com/WincentCP/intel-scene-classifier.git
   cd intel-scene-classifier
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Notebook:**
   Open `notebook.ipynb` in your local Jupyter instance, or upload it to Google Colab and select a **GPU runtime** for 3-minute training execution.