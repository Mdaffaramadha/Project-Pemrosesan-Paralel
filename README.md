# PROJECT PEMROSESAN PARALEL
## Mesin Pencari Keyword pada Dataset Besar

### 1. Deskripsi Proyek

Proyek ini merupakan implementasi pemrosesan paralel untuk membangun mesin pencari kata kunci pada dataset artikel Wikipedia Bahasa Indonesia.

Program dikembangkan menggunakan bahasa pemrograman C/C++ dengan membandingkan dua pendekatan, yaitu pemrosesan serial dan pemrosesan paralel menggunakan OpenMP.

### 2. Tujuan Proyek

1. Mengimplementasikan pencarian kata kunci pada dataset Wikipedia.
2. Menganalisis proses pencarian menggunakan program serial.
3. Mengembangkan program paralel menggunakan OpenMP.
4. Membandingkan waktu eksekusi program serial dan paralel.
5. Mengukur speedup dan efisiensi berdasarkan jumlah thread yang digunakan.

### 3. Dataset

Dataset yang digunakan adalah Wikipedia Bahasa Indonesia yang diperoleh melalui TensorFlow Datasets (TFDS).

Dataset berisi artikel Wikipedia dengan atribut utama:
- Title: Judul artikel.
- Text: Isi artikel.

Dataset digunakan sebagai korpus utama dalam proses pencarian kata kunci.

### 4. Teknologi dan Alat

- Bahasa Pemrograman: C/C++
- Parallel Programming: OpenMP
- Compiler: GCC/G++
- Lingkungan Pengujian: Google Colab
- Pengembangan dan dokumentasi: Jupyter Notebook
- Alat bantu: AI Generatif (ChatGPT)

### 5. Struktur Program

**Program Serial**

Program melakukan pencarian kata kunci dengan memeriksa artikel secara berurutan tanpa menggunakan pemrosesan paralel.

**Program Paralel**

Program menggunakan OpenMP untuk membagi proses pemeriksaan artikel ke beberapa thread agar dapat dikerjakan secara bersamaan.

### 6. Pengujian

Pengujian dilakukan dengan membandingkan program serial dan paralel berdasarkan:
- Waktu eksekusi.
- Jumlah thread yang digunakan.
- Speedup.
- Efisiensi paralel.
- Kesesuaian hasil pencarian Top-10.

### 7. Struktur Repository

- `Proposal_Kelompok_1.pdf`: Dokumen proposal proyek.
- `notebooks/Program_Serial.ipynb`: Notebook implementasi program serial.
- `notebooks/Program_Paralel.ipynb`: Notebook implementasi program paralel.
- `README.md`: Dokumentasi proyek.

### 8. Anggota Kelompok

1. M. Rizki Saputra
2. Rifky Chandra
3. M. Daffa Ramadhan
4. Jayyid Zakaria
5. Muhammad Naufal Zaki

### 9. Cara Menjalankan Program

1. Buka file notebook yang tersedia pada folder `notebooks`.
2. Jalankan notebook menggunakan Google Colab.
3. Pastikan dataset yang dibutuhkan tersedia.
4. Jalankan setiap tahapan program secara berurutan.
5. Amati hasil pencarian dan catat waktu eksekusi.

### 10. Penggunaan AI Generatif

AI Generatif digunakan sebagai alat bantu dalam memahami konsep pemrograman, membantu pengembangan kode, melakukan debugging, dan memahami hasil pengujian. Implementasi utama tetap menggunakan C/C++ dan OpenMP.
