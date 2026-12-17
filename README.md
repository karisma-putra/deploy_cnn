# Deployment Intraoral TensorFlow.js untuk XAMPP

Paket ini adalah contoh deployment statis: **HTML (Apache/XAMPP) → TensorFlow.js → prediksi di browser**. Tidak ada Flask, Python server, atau CORS saat aplikasi dipakai. Aplikasi hanya untuk pembelajaran, bukan diagnosis klinis.

## Isi folder

```text
deployment-intraoral/
├── index.html                         # halaman statis TensorFlow.js
├── tfjs_model/
│   ├── model.json                      # TFJS GraphModel dari Google Colab
│   └── group1-shard1of1.bin            # bobot model
├── .htaccess
└── README.md
```

## Hasil pemeriksaan notebook asli

- Input model: gambar RGB **224 × 224**.
- Urutan label: `Abrasion`, `Aphtous Stomatitis`, `Healthy Mouth`, `Oral Cancer`, `Periodontitis`.
- Notebook memakai `MobileNetV3Small` dan `preprocess_input`. Model tersimpan memiliki layer `Rescaling`; karena itu halaman mengirim piksel RGB 0–255 langsung, tanpa pembagian 255 kedua kali.

## Menjalankan di Windows + XAMPP

1. Ekstrak folder `deployment-intraoral` ke `C:\xampp\htdocs\`.
2. Mulai **Apache** dari XAMPP Control Panel.
3. Buka halaman ini di browser:

   ```text
   http://localhost/deployment-intraoral/
   ```
4. Pilih gambar, lalu klik **Klasifikasikan gambar**.

Tidak ada Python, Flask, atau Command Prompt yang perlu dijalankan. Semua inferensi terjadi di browser.

## Perlindungan file model

Model TensorFlow.js harus diunduh browser agar dapat melakukan prediksi; ini normal untuk aplikasi client-side dan bobot model tidak dapat dirahasiakan dari pengguna aplikasi. Pastikan konfigurasi Apache mengizinkan `.htaccess` (`AllowOverride All`, pengaturan XAMPP standar).

## Catatan kompatibilitas

TensorFlow.js dimuat melalui CDN saat halaman dibuka; komputer perlu koneksi internet untuk pemuatan pertama. Untuk penggunaan tanpa internet, unduh `tf.min.js` dari rilis TensorFlow.js dan ubah tag `<script>` pada `index.html` menjadi jalur lokal.
