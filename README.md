# DNS Exfiltration Detection with XAI

Proyek ini bertujuan mendeteksi *data exfiltration* pada trafik DNS menggunakan Deep Neural Network (DNN) yang dapat dijelaskan (*explainable*) dengan metode seperti SHAP, LIME, Anchor, dan Permutation Feature Importance (PFI).  

Model dilatih pada dataset **[CIC-Bell-DNS-Exfiltration-2021](https://www.kaggle.com/datasets/dhoogla/cicbelldnsexf2021)** dan dilengkapi proses *feature engineering* serta evaluasi kontribusi fitur untuk memberikan penjelasan yang lebih transparan.

---

## 🔍 Fitur Utama
- **Preprocessing campuran**
  - One-Hot Encoding untuk `rr_type`
  - Label Encoding untuk `unique_country`, `unique_ttl`
  - Feature hashing untuk kolom berdimensi tinggi (`longest_word`, `reverse_dns`, `distinct_domains`, `sld`, `unique_asn`)
- **Model**: DNN berbasis Keras/TensorFlow
- **Evaluasi**: akurasi, classification report, confusion matrix
- **Explainability (XAI)**:
  - SHAP (global & lokal)
  - Permutation Feature Importance (PFI)
  - LIME Tabular
  - Anchor explanations

---

## 📂 Dataset
Dataset yang digunakan:  
**[CIC-Bell-DNS-Exfiltration-2021](https://www.kaggle.com/datasets/dhoogla/cicbelldnsexf2021)**  

Dataset ini berisi lalu lintas DNS yang telah dilabeli sebagai *benign* atau *attack*.  
Silakan unduh dari Kaggle, kemudian ekstrak file `.parquet` ke folder `data/`:
project/

│── data/

│ ├── minimalistic-clean-Heavy.parquet

│ ├── minimalistic-clean-Light.parquet

│── dns_exfiltration_xai.ipynb

│── README.md


---

## ⚙️ Instalasi
Pastikan Python 3.9+ sudah terpasang.  

```bash
# (Opsional) Buat virtual environment
python -m venv .venv
source .venv/bin/activate  # Mac/Linux
# .venv\Scripts\activate   # Windows

# Install dependencies
pip install --upgrade pip
pip install pandas numpy pyarrow scikit-learn matplotlib seaborn tensorflow shap lime interpret anchor-exp

Jika anchor-exp tidak ditemukan, gunakan:
pip install alibi

```
---

## ▶️ Cara Menjalankan
1. Unduh dataset dari link Kaggle di atas.

2. Simpan file .parquet ke dalam folder data/.

3. Buka notebook:
jupyter notebook

4. Jalankan semua sel (Run All).

---

## 🔄 Alur Kerja
- **Load & Split dataset**

- **Encoding & Feature Hashing**

- **Kombinasi fitur menjadi matriks final**

- **Pelatihan model DNN dengan early stopping**

- **Evaluasi performa**

- **XAI Analysis**:

  - SHAP

  - Permutation Feature Importance

  - LIME

  - Anchor
 
## 📊 Output Utama
- Akurasi model

- Classification report

- Confusion matrix

- Visualisasi SHAP & PFI

- Penjelasan lokal dari LIME & Anchor

## 📌 Referensi
Dataset: [minimalistic-CIC-Bell-DNS-Exfiltration-2021 - Kaggle](https://www.kaggle.com/datasets/dhoogla/cicbelldnsexf2021)

SHAP: https://shap.readthedocs.io

LIME: https://github.com/marcotcr/lime

Anchor: https://homes.cs.washington.edu/~marcotcr/anchor/

