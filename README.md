# 🚢 Proyek Data Mining: Prediksi Kelangsungan Hidup Penumpang Titanic

Proyek ini menggunakan metodologi **CRISP-DM** (Cross-Industry Standard Process for Data Mining) untuk mempelajari dan mempraktikkan alur kerja Data Science dari awal hingga deployment.

## 📁 Struktur Folder

```
crisp-dm/
│
├── data/                    # Folder untuk dataset
│
├── notebooks/               # Jupyter Notebooks untuk analisis
│   ├── 1_supervised_learning.ipynb
│   ├── 2_unsupervised_learning.ipynb
│   └── 3_semi_supervised_learning.ipynb
│
├── models/                  # Folder untuk menyimpan model yang telah dilatih
│
├── dashboard/               # Folder untuk aplikasi Streamlit
│   └── dashboard.py
│
├── requirements.txt         # Daftar library yang dibutuhkan
└── README.md               # Dokumentasi proyek
```

## 🚀 Cara Menjalankan Proyek

### 1. Install Library
```bash
pip install -r requirements.txt
```

### 2. Jalankan Notebook
```bash
jupyter notebook
```
Buka file di folder `notebooks/` sesuai urutan fase.

### 3. Jalankan Dashboard Streamlit
```bash
streamlit run dashboard/dashboard.py
```

## 📚 Fase CRISP-DM

1. **Business Understanding** - Memahami masalah dan tujuan
2. **Data Understanding** - Eksplorasi dan analisis data
3. **Data Preparation** - Pembersihan dan transformasi data
4. **Modeling** - Pembuatan model ML (Supervised, Unsupervised, Semi-Supervised)
5. **Evaluation** - Evaluasi performa model
6. **Deployment** - Dashboard interaktif dengan Streamlit

## 📝 Dataset

Dataset **Titanic** dari Seaborn Library - Informasi penumpang kapal RMS Titanic yang tenggelam pada 15 April 1912.

**Target**: Prediksi `survived` (0 = Tidak Selamat, 1 = Selamat)

**Fitur**:
- `pclass` - Kelas tiket (1, 2, 3)
- `sex` - Jenis kelamin
- `age` - Umur
- `sibsp` - Jumlah saudara/pasangan di kapal
- `parch` - Jumlah orang tua/anak di kapal
- `fare` - Harga tiket
- `embarked` - Pelabuhan keberangkatan
- `class` - Kelas penumpang (kategorikal)
- `who` - Kategori (man/woman/child)
- `adult_male` - Apakah laki-laki dewasa
- `deck` - Dek kabin
- `embark_town` - Kota keberangkatan
- `alive` - Status hidup (yes/no)
- `alone` - Apakah bepergian sendiri
