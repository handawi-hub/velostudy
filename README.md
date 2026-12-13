# VeloStudy — Behind the Glass Polymath Mentor & Second Brain

**VeloStudy** adalah ruang belajar interaktif berestetika *editorial minimalism* dengan antarmuka kaca buram (*frosted/etched glass*) yang dipadukan dengan kecerdasan multimodal **Google Gemini AI**. 

Dirancang sebagai **Otak Kedua (*Second Brain*)** dan **Mentor Polimatik** lintas disiplin ilmu, VeloStudy mengubah cara Anda menyerap materi—mulai dari dokumen PDF, gambar diagram, rekaman suara, hingga video—menjadi pengalaman *active recall* yang tenang dan terstruktur.

---

## ✨ Fitur Utama

### 1. Estetika Kaca Buram & *Press-to-Reveal* (*Active Recall*)
* **Siluet Sentuhan Real-Time:** Lapisan *HTML5 Canvas* merender bayangan lembut di balik kaca yang merespons pergerakan dan tekanan kursor/sentuhan.
* **Kaca Buram Interaktif:** Poin-poin kunci dan rumus penting ditutup lapisan *frosted glass*. Tahan klik atau sentuhan pada area kaca untuk mengintip jawaban (*Press-to-Reveal*) guna melatih ingatan aktif.

### 2. Ingesti Multimodal Terpadu
Masukkan materi belajar dari berbagai format dalam satu ruang input:
* **Teks & Narasi:** Tempel catatan kuliah, artikel, atau ketik topik baru yang ingin dipelajari dari nol.
* **Dokumen & Visual:** Unggah file **PDF**, **Gambar** (foto halaman buku, diagram, skema papan tulis), **Audio**, maupun **Video** untuk diekstrak dan dibedah otomatis oleh Gemini.
* **Dikte Suara (*Voice Input*):** Rekam penjelasan atau pertanyaan langsung menggunakan mikrofon perangkat.

### 3. Rekomendasi Metode Belajar Adaptif
Setelah menganalisis materi yang Anda masukkan, otak Gemini menawarkan metode belajar yang paling efektif sesuai karakter materi:
* **Ringkasan 3-Pilar (*Etched Notes*):** Intisari konsep, rumus/definisi presisi, dan analogi sehari-hari.
* **Ulasan Lengkap (*First-Principles Deep Dive*):** Bedah mendalam terstruktur lengkap dengan matriks perbandingan dan fitur *Highlight-to-Ask* (blok teks mana saja untuk bertanya langsung ke AI).
* **Feynman Arena (*"Giliranmu Mengajar"*):** Uji pemahaman terbalik di mana Anda menjelaskan kembali materi dengan bahasa sendiri dan mendapatkan evaluasi serta skor dari Mentor AI.

### 4. Penyimpanan Histori Otomatis (*Persistent Second Brain*)
* Seluruh sesi belajar, status kartu kaca buram, skor penguasaan (*Spaced Repetition*), dan riwayat percakapan bersama Mentor AI tersimpan otomatis secara lokal di browser (`IndexedDB` / `localStorage`) serta dapat diekspor ke format **Markdown (`.md`)**.

---

## 🛠️ Arsitektur & Teknologi

* **Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript (Zero-build single-file architecture).
* **Visual & Typography:** *Instrument Serif*, *Plus Jakarta Sans*, *JetBrains Mono*, serta *HTML5 Canvas* untuk efek bayangan kaca buram.
* **AI Engine:** Google Gemini REST API (`gemini-2.5-flash`) dengan dukungan *Multimodal Inline Data* dan *Structured JSON Output*.
* **Hosting & Security:** GitHub Pages dengan pola **BYOK (*Bring Your Own Key*)**—API Key disimpan secara lokal di perangkat pengguna dan tidak pernah dikirim ke repositori publik.

---

## 🚀 Cara Menjalankan & Deploy ke GitHub Pages

### Menjalankan Secara Lokal
1. Kloning repositori ini:
   ```bash
   git clone https://github.com/handawi-hub/VeloStudy.git
   cd VeloStudy
   ```
2. Buka file `index.html` langsung di browser modern (Chrome, Edge, Safari, atau Firefox), atau jalankan menggunakan ekstensi *Live Server*.

### Konfigurasi Gemini API Key
1. Dapatkan API Key gratis melalui [Google AI Studio](https://aistudio.google.com/).
2. Buka aplikasi **VeloStudy**, klik ikon **Kunci (API Key)** di pojok kanan atas.
3. Masukkan API Key Anda dan klik **Simpan**. Kunci akan tersimpan aman di `localStorage` browser Anda.

### Deploy ke GitHub Pages
1. Unggah `index.html` dan `README.md` ke cabang `main` repositori GitHub Anda.
2. Masuk ke **Settings** $\rightarrow$ **Pages**.
3. Pada bagian **Source**, pilih **Deploy from a branch**, lalu pilih cabang `main` dan folder `/ (root)`.
4. Klik **Save** dan akses aplikasi melalui URL GitHub Pages Anda (`https://<username>.github.io/VeloStudy/`).

---

## 📄 Lisensi
Proyek ini bersifat terbuka untuk keperluan pembelajaran dan pengembangan pribadi.
