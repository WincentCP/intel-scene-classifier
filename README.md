# Proyek Klasifikasi Gambar: Intel Image Classification

Proyek ini adalah submission untuk membangun model klasifikasi gambar menggunakan **Convolutional Neural Network (CNN)** dengan arsitektur **Sequential**. Model ini dilatih untuk mengklasifikasikan gambar ke dalam 6 kategori (*buildings, forest, glacier, mountain, sea, street*) menggunakan dataset *Intel Image Classification*.

---

## Kriteria yang Terpenuhi
*   **Dataset Besar**: Menggunakan dataset dengan lebih dari 10.000 gambar.
*   **Data Splitting**: Dataset dibagi menjadi Train, Validation, dan Test Set (rasio 80:10:10).
*   **Arsitektur CNN**: Menerapkan arsitektur `Sequential` dengan layer `Conv2D` dan `MaxPooling2D`.
*   **Optimasi Callbacks**: Mengimplementasikan Callbacks (termasuk `EarlyStopping`) dengan target akurasi training dan validasi **>95%**.
*   **Visualisasi**: Menampilkan plot metrik evaluasi untuk Akurasi dan Loss.
*   **Multi-format Export**: Model diekspor ke dalam format:
    *   `SavedModel`
    *   `TF-Lite`
    *   `TFJS`
*   **Inference**: Termasuk skrip untuk melakukan pengujian menggunakan TF-Lite.

---

## Cara Menjalankan
1.  **Kredensial Kaggle**: Pastikan Anda memiliki file `kaggle.json` untuk mengunduh dataset secara otomatis melalui API Kaggle.
2.  **Dependencies**: Instal semua pustaka yang diperlukan:
    ```bash
    pip install -r requirements.txt
    ```
3.  **Execution**: Jalankan file notebook `.ipynb` secara berurutan.
4.  **Output**: Setelah proses training selesai, folder `submission/` akan secara otomatis terbuat dan dikompres menjadi `submission.zip`.