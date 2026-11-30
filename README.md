<div align="center">

# 🖐️ HoloGesture-3D
### **Real-Time Hand Landmark Detection & Gesture Tracking with OpenCV and MediaPipe**

[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org)
[![OpenCV](https://img.shields.io/badge/OpenCV-Computer_Vision-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org)
[![MediaPipe](https://img.shields.io/badge/Google-MediaPipe-0097A7?style=for-the-badge&logo=google&logoColor=white)](https://developers.google.com/mediapipe)

<p align="center">
  Aplikasi Computer Vision berbasis Python untuk mendeteksi 21 titik landmark tangan secara real-time melalui kamera webcam standar sebagai fondasi sistem navigasi antarmuka 3D bebas sentuh (touchless interaction).
</p>

</div>

---

## 📌 Studi Kasus Rekayasa (Case Study)

### 1. Masalah (The Problem)
Antarmuka komputasi modern semakin bergerak ke arah interaksi spasial 3D dan teknologi nirsentuh (*touchless interfaces*). Namun, tantangan utama dalam implementasinya meliputi:
- **Ketergantungan Perangkat Keras Khusus**: Banyak sistem gesture tracking komersial membutuhkan sensor kedalaman (*depth camera*) atau kamera inframerah mahal (seperti Leap Motion atau LiDAR).
- **Latensi & Beban Komputasi**: Algoritma deep learning konvensional sering kali memerlukan GPU berkekuatan tinggi untuk memproses frame video secara real-time.
- **Kestabilan Titik Landmark**: Pergerakan tangan yang cepat kerap menghasilkan *jitter* atau hilangnya deteksi pada kondisi pencahayaan yang kurang ideal.

---

### 2. Solusi Rekayasa (The Solution)
**HoloGesture-3D** memanfaatkan pipeline machine learning teroptimasi tinggi dari **Google MediaPipe Hands** yang dipadukan dengan **OpenCV**:

1. **21-Point 3D Hand Landmark Tracking**:
   - Memetakan 21 titik sendi tangan (*knuckles*, *fingertips*, *palm center*) secara simultan dalam koordinat 3D.
2. **Ambience-Robust Detection**:
   - Dikonfigurasi dengan parameter `min_detection_confidence=0.7` dan `min_tracking_confidence=0.7` guna memastikan tracking yang stabil dan meminimalisir *false positives*.
3. **Optimasi Pemrosesan Frame Video**:
   - Konversi ruang warna cepat dari BGR ke RGB serta penguncian buffer (`writeable = False`) untuk memaksimalkan efisiensi pemrosesan memori CPU.
   - Fitur *horizontal flip* (`cv2.flip(image, 1)`) untuk memberikan umpan balik cermin (*mirror feed*) alami bagi pengguna.
4. **Multi-Hand Support**:
   - Mampu mendeteksi dan merender koneksi skelet tangan untuk kedua tangan sekaligus secara simultan.

---

### 3. Hasil & Dampak (Results & Impact)
- ⚡ **Real-Time Performance**: Menghasilkan pemrosesan lancar pada 30+ FPS pada resolusi 720p/1080p menggunakan CPU standar laptop.
- 🎯 **Presisi Tinggi**: Deteksi titik ujung jari (*fingertip landmarks*) yang akurat untuk pemetaan gestur navigasi ke depan (seperti pinch-to-zoom, swipe, rotasi objek 3D).
- 💰 **Zero Hardware Cost**: Bekerja langsung menggunakan kamera webcam bawaan laptop tanpa hardware tambahan.

---

## 🛠️ Arsitektur & Teknologi

| Komponen | Teknologi | Keterangan |
| :--- | :--- | :--- |
| **Bahasa Pemrograman** | Python 3.9+ | Inti logika komputasi |
| **Computer Vision Engine** | OpenCV (`cv2`) | Akuisisi video stream webcam, visualisasi canvas, rendering skeleton |
| **ML Landmark Tracking** | Google MediaPipe Hands | Estimasi pose tangan dan topologi sendi 21-titik |

---

## 💻 Panduan Instalasi & Cara Menjalankan

### Prasyarat
- Python >= 3.9
- Webcam yang terhubung ke komputer/laptop

### Langkah-langkah

1. **Clone Repositori**:
   ```bash
   git clone https://github.com/nuguaaa/HoloGesture-3D.git
   cd HoloGesture-3D
   ```

2. **Buat dan Aktifkan Virtual Environment**:
   ```bash
   python3 -m venv venv
   source venv/bin/activate    # Linux / macOS
   # atau venv\Scripts\activate pada Windows
   ```

3. **Install Dependensi**:
   ```bash
   pip install opencv-python mediapipe
   ```

4. **Jalankan Aplikasi**:
   ```bash
   python coba_kamera.py
   ```

5. **Instruksi Penggunaan**:
   - Arahkan tangan Anda ke depan kamera webcam.
   - Titik landmark dan garis skeleton tangan akan muncul secara real-time di layar.
   - Tekan tombol **`q`** pada keyboard untuk menghentikan program dan menutup jendela kamera.

---

## 🔒 Keamanan & Kebijakan Data

- **Local Video Processing**: Seluruh pemrosesan video dilakukan secara lokal pada memori perangkat Anda. Tidak ada frame gambar atau data webcam yang dikirim ke server luar.
- **Zero API Secrets**: Tidak ada kunci API atau kredensial rahasia yang disimpan dalam repositori.

---

## 👨‍💻 Kontributor & Lisensi

- Dikembangkan oleh **[Nugua](https://github.com/nuguaaa)**.
- Mahasiswa D3 Rekayasa Perangkat Lunak Aplikasi (RPLA), **Telkom University**.
- Lisensi: [MIT License](LICENSE).
