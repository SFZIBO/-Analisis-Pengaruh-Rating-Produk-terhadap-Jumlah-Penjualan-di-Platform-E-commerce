# Panduan Pengguna Aplikasi Prediksi Penjualan 📖

Selamat datang di aplikasi Prediksi Penjualan Produk! Panduan ini akan membantu Anda memahami dan menggunakan aplikasi ini dengan mudah.

## 🎯 Apa itu Aplikasi Ini?

Aplikasi ini adalah tool sederhana yang menggunakan kecerdasan buatan (Machine Learning) untuk memprediksi berapa banyak unit produk yang akan terjual berdasarkan rating produk. Misalnya, jika sebuah produk mendapat rating 4.5 dari 5.0, aplikasi akan memberikan estimasi jumlah penjualan.

## 🚀 Memulai

### Langkah 1: Akses Aplikasi
1. Pastikan aplikasi sudah berjalan (lihat README.md untuk cara menjalankan)
2. Buka browser web Anda
3. Kunjungi alamat: `http://localhost:5000`

### Langkah 2: Navigasi Aplikasi
Aplikasi memiliki 2 halaman utama:
- **Prediksi**: Untuk melakukan prediksi penjualan
- **Transparansi Model**: Untuk melihat detail model AI

Gunakan tab di bagian atas untuk berpindah antar halaman.

## 📊 Cara Menggunakan Fitur Prediksi

### Langkah-demi-Langkah:

1. **Masukkan Rating Produk**
   - Klik pada kotak input "Rating Produk:"
   - Masukkan angka antara 1.0 sampai 5.0
   - Contoh: 4.2, 3.8, 5.0

2. **Klik Tombol Prediksi**
   - Klik tombol hijau bertuliskan "Prediksi"
   - Tunggu sebentar (akan muncul ikon loading)
   - Hasil akan muncul di bawah form

3. **Baca Hasil Prediksi**
   - Aplikasi akan menampilkan estimasi jumlah unit
   - Contoh: "Estimasi Penjualan: 1,250 unit"

### Tips Penggunaan:
- **Rating Realistis**: Gunakan rating yang masuk akal (1.0-5.0)
- **Input Valid**: Pastikan memasukkan angka, bukan huruf
- **Coba Berbagai Rating**: Bandingkan hasil untuk rating berbeda

## 🔍 Memahami Halaman Transparansi Model

Halaman ini menunjukkan "di balik layar" model AI yang digunakan.

### Metrik Performa:
- **R-squared (R²)**: Persentase variasi penjualan yang bisa dijelaskan oleh rating
  - Semakin mendekati 1.0, semakin baik model
  - Contoh: 0.75 berarti 75% variasi bisa dijelaskan

- **RMSE**: Rata-rata kesalahan prediksi
  - Semakin kecil, semakin akurat
  - Contoh: 150 berarti rata-rata meleset 150 unit

### Persamaan Matematika:
Model menggunakan rumus garis lurus:
```
Penjualan = (Koefisien × Rating) + Intercept
```

- **Koefisien**: Kemiringan garis (berapa banyak penjualan bertambah per poin rating)
- **Intercept**: Nilai dasar penjualan ketika rating = 0

## 📱 Menggunakan di Perangkat Mobile

Aplikasi ini fully responsif dan bekerja di:
- **Smartphone**: iOS dan Android
- **Tablet**: iPad, Android tablet
- **Desktop**: Windows, Mac, Linux

### Tips Mobile:
- Gunakan browser Chrome atau Safari
- Pastikan koneksi internet stabil
- Zoom in/out jika diperlukan

## ❓ Pertanyaan Umum (FAQ)

### Q: Mengapa hasil prediksi berbeda untuk rating yang sama?
A: Model menggunakan probabilitas, jadi ada sedikit variasi natural. Ini normal untuk model AI.

### Q: Apakah prediksi 100% akurat?
A: Tidak. Ini adalah estimasi berdasarkan data historis. Gunakan sebagai referensi, bukan keputusan final.

### Q: Bagaimana cara mengubah model atau data?
A: Lihat file `main.ipynb` untuk proses training model. Butuh pengetahuan Python dan Machine Learning.

### Q: Aplikasi tidak bisa dibuka?
A: Pastikan:
- Aplikasi sudah berjalan (`python app.py`)
- Browser tidak memblokir JavaScript
- Port 5000 tidak digunakan aplikasi lain

### Q: Bagaimana cara deploy ke server?
A: Lihat bagian Deployment di README.md untuk panduan Heroku atau server lain.

## 🆘 Masalah dan Solusi

### Error: "ModuleNotFoundError"
**Solusi**: Install ulang dependencies
```bash
pip install -r requirements.txt
```

### Error: "Port already in use"
**Solusi**: Ganti port di `app.py`
```python
app.run(host='0.0.0.0', port=8000)
```

### Aplikasi Lambat
**Solusi**:
- Restart aplikasi
- Tutup tab browser lain
- Pastikan RAM cukup (minimal 2GB)

### Model Tidak Ditemukan
**Solusi**: Pastikan file `model_regresi.joblib` ada di folder utama

## 📞 Dukungan

Jika Anda mengalami masalah:
1. Periksa bagian Troubleshooting di README.md
2. Restart aplikasi dan browser
3. Cek log error di terminal saat menjalankan `python app.py`

## 🎓 Tips untuk Pemula

- **Mulai Pelan**: Coba rating 3.0, 4.0, dan 5.0 untuk melihat perbedaannya
- **Bandingkan**: Catat hasil prediksi untuk rating berbeda
- **Pelajari**: Baca halaman Transparansi untuk memahami AI
- **Eksplorasi**: Coba berbagai rating untuk melihat pola

## 🔄 Update dan Perbaikan

Aplikasi ini terus dikembangkan. Untuk update terbaru:
- Periksa repository GitHub
- Update dependencies: `pip install -r requirements.txt --upgrade`
- Backup data penting sebelum update

## 📝 Catatan Penting

- **Disclaimer**: Hasil prediksi untuk referensi saja, bukan jaminan
- **Data Privacy**: Aplikasi tidak menyimpan data pribadi Anda
- **Offline**: Aplikasi membutuhkan koneksi internet untuk font dan icons
- **Browser Support**: Kompatibel dengan browser modern (Chrome 80+, Firefox 75+, Safari 13+)

---

**Selamat menggunakan aplikasi Prediksi Penjualan! 🚀**

Jika ada pertanyaan lebih lanjut, jangan ragu untuk bertanya.