# Prediksi Penjualan Produk 📈

Aplikasi web sederhana untuk memprediksi jumlah penjualan produk berdasarkan rating menggunakan model Machine Learning Regresi Linear.

## ✨ Fitur

- **Prediksi Penjualan**: Masukkan rating produk (1.0-5.0) untuk mendapatkan estimasi penjualan
- **Transparansi Model**: Lihat parameter model, performa, dan detail persamaan regresi
- **UI Responsif**: Desain modern yang bekerja di desktop, tablet, dan mobile
- **Real-time Feedback**: Loading indicator dan animasi interaktif

## 🚀 Demo

![Screenshot Aplikasi](https://via.placeholder.com/800x400?text=Prediksi+Penjualan+Demo)

## 📋 Persyaratan Sistem

- Python 3.8 atau lebih baru
- Browser web modern (Chrome, Firefox, Safari, Edge)
- RAM minimal 2GB
- Storage minimal 100MB

## 🛠️ Instalasi

### 1. Clone Repository

```bash
git clone https://github.com/username/prediksi-penjualan.git
cd prediksi-penjualan
```

### 2. Setup Virtual Environment

```bash
# Buat virtual environment
python -m venv venv

# Aktifkan virtual environment
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Jalankan Aplikasi

```bash
python app.py
```

Aplikasi akan berjalan di `http://localhost:5000`

## 📖 Penggunaan

### Cara Menggunakan Aplikasi

1. **Buka Browser**: Kunjungi `http://localhost:5000`
2. **Halaman Prediksi**:
   - Masukkan rating produk antara 1.0 sampai 5.0
   - Klik tombol "Prediksi"
   - Lihat hasil estimasi penjualan
3. **Halaman Transparansi**:
   - Klik tab "Transparansi Model"
   - Lihat metrik performa model (R², RMSE)
   - Pelajari persamaan regresi yang digunakan

### Contoh Penggunaan

```
Input: Rating = 4.5
Output: Estimasi Penjualan: 1,250 unit
```

## 🏗️ Struktur Proyek

```
prediksi-penjualan/
├── app.py                    # Aplikasi Flask utama
├── main.ipynb               # Notebook Jupyter untuk training model
├── model_regresi.joblib     # Model ML yang sudah dilatih
├── training_results.json    # Hasil evaluasi model
├── tokopedia-product-reviews-2019.csv  # Dataset training
├── requirements.txt          # Dependencies Python
├── Procfile                  # Konfigurasi untuk deployment
├── static/
│   └── style.css            # Styling CSS
├── templates/
│   ├── index.html           # Halaman utama
│   └── transparency.html    # Halaman transparansi model
└── README.md                # Dokumentasi ini
```

## 🔧 API Endpoints

### GET /
Halaman utama dengan form prediksi

### POST /
Proses prediksi penjualan
- **Input**: `rating` (float, 1.0-5.0)
- **Output**: Estimasi penjualan dalam format teks

### GET /transparency
Halaman transparansi model dengan detail performa

## 📊 Model Machine Learning

### Algoritma
- **Regresi Linear Sederhana**
- Input: Rating produk (1 feature)
- Output: Estimasi jumlah penjualan

### Performa Model
- **R-squared (R²)**: Mengukur seberapa baik model menjelaskan variasi data
- **RMSE (Root Mean Square Error)**: Mengukur rata-rata error prediksi

### Persamaan Model
```
Penjualan = (koefisien × Rating) + intercept
```

## 🚀 Deployment

### Heroku
1. Install Heroku CLI
2. Login ke Heroku: `heroku login`
3. Buat app: `heroku create nama-app-anda`
4. Deploy: `git push heroku main`

### Local Development
```bash
# Development mode
export FLASK_ENV=development
python app.py
```

## 🐛 Troubleshooting

### Error: ModuleNotFoundError
Pastikan semua dependencies terinstall:
```bash
pip install -r requirements.txt
```

### Error: Port sudah digunakan
Ganti port di `app.py`:
```python
app.run(host='0.0.0.0', port=8000)
```

### Model tidak ditemukan
Pastikan file `model_regresi.joblib` ada di direktori root

## 🤝 Kontribusi

1. Fork repository
2. Buat branch fitur: `git checkout -b fitur-baru`
3. Commit perubahan: `git commit -m 'Tambah fitur baru'`
4. Push ke branch: `git push origin fitur-baru`
5. Buat Pull Request

## 📄 Lisensi

Proyek ini menggunakan lisensi MIT. Lihat file `LICENSE` untuk detail lebih lanjut.

## 👥 Kontak

- **Developer**: [Nama Anda]
- **Email**: your.email@example.com
- **GitHub**: [https://github.com/username](https://github.com/username)

## 🙏 Acknowledgments

- Dataset: Tokopedia Product Reviews 2019
- Framework: Flask, scikit-learn
- Icons: Font Awesome
- Fonts: Google Fonts (Poppins)

---

**Catatan**: Aplikasi ini untuk tujuan edukasi dan demonstrasi. Untuk penggunaan produksi, lakukan validasi dan testing lebih lanjut.