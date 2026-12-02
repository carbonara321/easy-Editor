# Python Photo Editor

Aplikasi **Python Photo Editor** merupakan aplikasi pengeditan foto berbasis desktop yang dikembangkan menggunakan bahasa pemrograman **Python** dan framework **PyQt5** sebagai antarmuka grafis (GUI).

Aplikasi ini dirancang untuk memberikan pengalaman pengeditan foto yang sederhana, praktis, dan mudah digunakan. Pengguna dapat membuka gambar, melakukan berbagai manipulasi dan penyesuaian foto, serta menyimpan hasil pengeditan melalui antarmuka yang interaktif dan user-friendly.

## Features

Aplikasi ini menyediakan beberapa fitur pengeditan gambar, antara lain:

- **Open Image** – Membuka dan menampilkan gambar dari penyimpanan lokal.
- **Mirror Image** – Membalik gambar secara horizontal.
- **Turn Left** – Memutar gambar 90 derajat ke kiri (counterclockwise).
- **Turn Right** – Memutar gambar 90 derajat ke kanan (clockwise).
- **Sharpen Image** – Meningkatkan ketajaman gambar agar detail terlihat lebih jelas.
- **Black & White (B/W)** – Mengubah gambar berwarna menjadi hitam putih (grayscale).
- **User-Friendly Interface** – Menyediakan antarmuka grafis yang sederhana, intuitif, dan mudah digunakan.

## Technologies Used

Proyek ini dikembangkan menggunakan teknologi berikut:

- **Python** – Bahasa pemrograman utama yang digunakan untuk mengembangkan aplikasi.
- **PyQt5** – Framework Python untuk membangun antarmuka grafis (GUI).
- **Pillow (PIL)** – Library untuk pemrosesan, manipulasi, dan pengeditan gambar.

## Installation

Ikuti langkah-langkah berikut untuk menjalankan aplikasi di komputer lokal.

### 1. Clone Repository

Clone repository dari GitHub menggunakan perintah:

```bash
git clone https://github.com/username/repository-name.git
```

### 2. Navigate to Project Directory

Masuk ke direktori proyek:

```bash
cd repository-name
```

### 3. Install Dependencies

Install library yang dibutuhkan menggunakan pip:

```bash
pip install PyQt5 Pillow
```

### 4. Run the Application

Jalankan aplikasi menggunakan perintah:

```bash
python main.py
```

## How to Use

1. Jalankan aplikasi Photo Editor.
2. Klik tombol **Open Image** untuk memilih gambar dari komputer.
3. Gunakan fitur editing yang tersedia:
   - Mirror untuk membalik gambar secara horizontal.
   - Turn Left untuk memutar gambar ke kiri.
   - Turn Right untuk memutar gambar ke kanan.
   - Sharpen untuk meningkatkan ketajaman gambar.
   - B/W untuk mengubah gambar menjadi hitam putih.
4. Setelah selesai mengedit, klik tombol **Save Image** untuk menyimpan hasilnya.

## Project Structure

Struktur direktori proyek dapat disesuaikan dengan file yang digunakan:

```text
Python-Photo-Editor/
│
├── main.py
├── README.md
└── requirements.txt
```

## Requirements

- Python 3.x
- PyQt5
- Pillow

## Project Purpose

Proyek ini dibuat sebagai sarana pembelajaran dan penerapan pemrograman Python, khususnya dalam pengembangan aplikasi desktop menggunakan PyQt5 dan pengolahan gambar menggunakan Pillow.

Melalui proyek ini, diharapkan dapat meningkatkan pemahaman mengenai pembuatan GUI, pemrosesan gambar, implementasi fungsi editing, serta pengembangan aplikasi desktop sederhana.

## Future Improvements

Beberapa fitur yang berpotensi ditambahkan pada pengembangan selanjutnya:

- Brightness Adjustment
- Contrast Adjustment
- Image Cropping
- Resize Image
- Color Filters
- Undo and Redo

## License

This project is intended for educational and development purposes.
