# Product Requirement Document (PRD)
## Dino Story Lab: Storyboard Generator

| Metadata | Detail |
| :--- | :--- |
| **Product Name** | Dino Story Lab - Storyboard Generator |
| **Document Version** | v1.0.0 |
| **Author** | Antigravity AI |
| **Status** | Approved |
| **Date** | June 14, 2026 |

---

## 1. Pendahuluan & Ringkasan Eksekutif

**Dino Story Lab - Storyboard Generator** adalah aplikasi berbasis kecerdasan buatan (AI) yang dirancang untuk memfasilitasi pembuatan storyboard video promosi dan edukasi untuk produk anak-anak. Aplikasi ini menggabungkan database karakter dinosaurus fiktif yang konsisten (*Dino Story Lab Universe*) dan opsi environment kartun bergaya *Pixar 3D* dengan teknologi kecerdasan buatan *vision* dan *language model*.

Dengan memasukkan gambar produk dan detail cerita minimal, AI secara otomatis menganalisis karakteristik produk, menyusun konflik cerita yang ramah anak, menetapkan pelajaran moral, serta merangkai storyboard video 10 adegan berdurasi 30-60 detik. Pemasukan produk dilakukan secara alami sebagai *Story Support Object* (Soft-Selling) guna memikat target audiens anak-anak serta orang tua mereka secara etis.

---

## 2. Latar Belakang & Masalah Yang Diselesaikan

1. **Inkonsistensi Karakter pada AI Image Generator**:
   Saat membuat ilustrasi cerita menggunakan generator gambar AI seperti Midjourney atau Flux, penggambaran karakter seringkali berubah-ubah di tiap adegan. Dino Story Lab memecahkan ini dengan mendefinisikan profil karakter secara ketat (*Size Lock*, detail wajah, warna iris mata, proporsi tubuh balita) di dalam prompt visual yang dihasilkan untuk menjaga konsistensi.
2. **Iklan Produk Anak yang Terlalu Hard-Selling**:
   Iklan yang terlalu agresif kurang disukai oleh orang tua dan tidak menarik bagi anak-anak. Produk perlu diintegrasikan secara organik sebagai bagian dari solusi masalah (conflict solver) atau alat bantu belajar di dalam kartun.
3. **Proses Kreatif Penulisan Skrip yang Lama**:
   Menulis cerita anak yang menghibur sekaligus mengandung nilai moral membutuhkan waktu. Dengan otomasi berbasis LLM (Gemini 2.5 Flash), proses dari konsep produk hingga storyboard visual siap-pakai dapat diselesaikan dalam hitungan detik.

---

## 3. Target Pengguna (User Personas)

* **Brand Pemilik Produk Anak**: Penjual mainan edukasi (Montessori, busy books), pakaian anak, perlengkapan belajar, dan nutrisi anak.
* **Kreator Konten Animasi & UGC**: Kreator video pendek (TikTok, Instagram Reels, YouTube Shorts) yang memproduksi konten animasi bertema anak-anak.
* **Agensi Iklan / Pemasaran Digital**: Tim kreatif yang membutuhkan visualisasi storyboard cepat untuk mempresentasikan konsep video kepada klien.

---

## 4. Alur Kerja Aplikasi (User Flow)

```mermaid
graph TD
    A[Upload Foto Produk & Input Nama] --> B[AI Vision Menganalisis Produk]
    B --> C[Formulir Terisi Otomatis]
    C --> D[Pilih Karakter Utama & Pendukung]
    D --> E[Pilih Konflik & Nilai Moral Cerita]
    E --> F[Pilih Gaya Integrasi Produk & Latar Tempat]
    F --> G[Pilih Durasi Video & Klik Generate]
    G --> H[AI Merangkai Cerita & Prompt Gambar]
    H --> I[Hasil Render: Storyboard, Prompt Visual, Suno Music Spec, JSON]
```

---

## 5. Kebutuhan Fungsional (Functional Requirements)

### 5.1. Formulir Wizard Parameter Cerita (9 Langkah)

Aplikasi menggunakan pendekatan langkah-demi-langkah (Wizard) untuk meminimalisasi kompleksitas input:

| Langkah | Nama Modul | Deskripsi Input | Fungsionalitas Sistem |
| :--- | :--- | :--- | :--- |
| **01** | **Upload Product** | Upload Gambar Produk (PNG/JPG/WEBP) & input Nama Produk. | Memicu AI Vision untuk menganalisis gambar dan mengisi otomatis kategori produk, manfaat belajar, dan tema cerita. |
| **02** | **Main Character** | Memilih 1 Karakter Utama dinosaurus. | Membaca database karakter internal (Luma, Tara, Tobi, Miko, Bibi, Zippy, Neo, Rexo) beserta aset visualnya. |
| **03** | **Supporting Characters** | Memilih 1 atau beberapa Karakter Pendukung. | Membaca relasi persahabatan antar dinosaurus untuk menyusun dinamika interaksi cerita secara otomatis. |
| **04** | **Conflict Engine** | Memilih tipe konflik cerita (Kehilangan Barang, Berebut Mainan, Lupa Tanggung Jawab, Salah Paham, dll.) atau input Kustom. | Menjadi dasar ketegangan naratif di awal video (detik ke 0-3). |
| **05** | **Moral Engine** | Memilih pelajaran moral (Tanggung Jawab, Kejujuran, Kerja Sama, Disiplin, Empati, dll.) atau input Kustom. | Menjadi dasar klimaks dan resolusi edukatif cerita. |
| **06** | **Product Style** | Menentukan cara integrasi produk (Problem Solver, Learning Tool, Background Object, dll.). | Memandu AI dalam memposisikan produk di adegan klimaks secara halus. |
| **07** | **Environment Mode** | Memilih Mode Latar Latar Tempat (AI Auto Selection vs Manual). | Jika manual, pengguna memilih latar tetap (Home Bedroom, Modern Preschool, Playroom, Dino City Park, Dino School Entrance, Family Living Room). |
| **08** | **Duration** | Memilih durasi video (30s, 45s, 60s). | Menentukan pembagian durasi per adegan (10 adegan beruntun). |
| **09** | **Review & Generate** | Ringkasan semua input pilihan sebelum diproses. | Tombol untuk memulai proses generasi storyboard. |

### 5.2. Mesin Analisis Produk (Vision Analysis)
* **API Endpoint**: `/api/analyze-product`
* **Input**: Gambar produk dalam format Base64.
* **Output AI**: Objek JSON berisi analisis detail produk.
* **Tujuan**: Mencegah pengguna mengetik secara manual; memotong proses dari 9 formulir panjang menjadi proses semi-otomatis sekali klik.

### 5.3. Mesin Pembuat Storyboard (Story & Prompt Assembly)
* **API Endpoint**: `/v1/chat/completions` (Proxy ke Gemini 2.5 Flash)
* **Prompt Engineering Multi-Layer**:
  * **Karakter Layer**: Melampirkan profil fisik detail agar AI menyertakan panduan visual yang seragam di prompt gambar.
  * **Environment Layer**: Melampirkan panduan gaya Pixar 3D Cinematic dengan pencahayaan volumetrik.
  * **Relationship Layer**: Mengambil dinamika hubungan karakter terpilih agar dialog terasa alami.
  * **Output Layer**: Memaksa AI mengembalikan data dalam format JSON murni agar dapat di-render langsung oleh antarmuka pengguna (UI).

### 5.4. Panel Hasil Visual (Visual Renderer)
Setelah cerita berhasil dihasilkan, panel kanan menampilkan tab hasil:
1. **🎬 Tab Storyboard**: Judul, Hook Video, Pelajaran Moral, Call to Action (CTA), serta daftar 10 adegan kartun lengkap dengan skrip pengisi suara (VO/Narration), sudut kamera (Camera Angle), dan emosi karakter.
2. **🖼️ Tab Image Prompts**: Kumpulan prompt siap-salin yang dioptimalkan untuk Midjourney/Flux (Contoh: *"Vibrant cinematic Pixar-style 3D, Luma the green little dinosaur looking excited on the playground holding the Montessori Busy Book, 9:16 vertical..."*).
3. **🎵 Tab Music Prompt**: Prompt deskripsi musik siap-pakai untuk AI musik seperti Suno atau FlowMusic.
4. **⚙️ Tab JSON Export**: Menyediakan data JSON mentah untuk diekspor ke sistem lain.

---

## 6. Database Karakter & Lingkungan (Static Dataset)

### 6.1. Karakter (Character Canon V2)

#### Main Family
* **Luma** (Protagonist):
  * **Sifat**: Penasaran, baik hati, pembelajar yang berani.
  * **Visual Lock**: Dinosaurus balita berwarna hijau lime terang (lime green), memiliki mata cokelat besar, perut warna krem, duri punggung menyala hijau muda, pipi bulat, gigi kecil, tanpa pakaian secara default, ekspresi polos dan penasaran.
* **Tara** (Mother):
  * **Sifat**: Sabar, bijaksana, protektif.
  * **Visual Lock**: Dinosaurus berleher panjang (long-neck) berwarna biru muda lembut (soft/light blue), perut putih, senyum lembut, mata ekspresif besar, bentuk tubuh lembut dan maternal, tanpa kacamata, proporsi dinosaurus Pixar yang realistis, bukan hijau, bukan 3x ukuran Luma secara mutlak.

#### Friends
* **Tobi** (Best Friend):
  * **Sifat**: Lucu, ceroboh, ceria (comic relief, foodie).
  * **Visual Lock**: Dinosaurus orange bertubuh gemuk (chubby), perut warna krem, gigi depan menonjol (buck teeth), senyum lebar, mata orange, ekspresi konyol.
* **Miko** (Smart Friend):
  * **Sifat**: Logis, observatif (intellectual archetype).
  * **Visual Lock**: Dinosaurus biru muda cyan, memakai kacamata bulat transparan berukuran besar (MANDATORY), mata biru kehijauan (turquoise), tubuh ramping.
* **Bibi** (Creative Friend):
  * **Sifat**: Artistik, ekspresif.
  * **Visual Lock**: Dinosaurus berwarna lavender pastel, aksesoris bunga berwarna pink di kepala bagian kiri (MANDATORY), pola bintang kecil di tubuh, mata ungu besar.
* **Zippy** (Fast Friend):
  * **Sifat**: Aktif, kompetitif, berenergi tinggi.
  * **Visual Lock**: Dinosaurus raptor kuning, tubuh atletis/ramping, pola petir (lightning markings) di pinggul, mata kuning-hijau, alis tebal.

#### Special Characters
* **Neo** (Future Dino):
  * **Sifat**: Penemu, futuristik (genius inventor).
  * **Visual Lock**: Dinosaurus cyber berwarna ungu, pola sirkuit neon menyala di kulitnya, mata biru menyala neon.
* **Rexo** (Guardian):
  * **Sifat**: Kuat, protektif (protector archetype).
  * **Visual Lock**: T-Rex merah gelap bertema lava/magma, retakan magma bercahaya di kulitnya, tubuh kekar dan berotot, mata amber/kuning-oranye, penampilan intimidatif namun berwajah hangat.

### 6.2. Lingkungan (Environment Canon V2)
* **Home Bedroom**: Kamar tidur prasekolah modern, lantai kayu, mainan dinosaurus tersebar, cahaya pagi yang hangat.
* **Modern Preschool**: Ruang kelas warna-warni, furnitur modern, mainan edukatif terinspirasi Montessori.
* **Playroom**: Ruang bermain anak luas, dinding warna pastel, rak mainan, matras busa, cahaya matahari masuk jendela.
* **Dino City Park**: Taman kota modern, jalan setapak bersih, bunga-bunga, pepohonan raksasa, taman bermain yang aman.
* **Dino School Entrance**: Bagian depan bangunan prasekolah modern, papan nama warna-warni yang menyambut ramah.
* **Family Living Room**: Interior ruang keluarga modern yang nyaman, pencahayaan hangat, dipenuhi mainan edukatif.

---

## 7. Arsitektur Teknis & Teknologi

* **Frontend**: React (Vite) Single Page Application.
* **Styling**: Vanilla CSS (kustomisasi warna bertema gelap premium, tipografi DM Sans & Outfit, visual semi-transparan Glassmorphism).
* **Backend**: FastAPI (Python 3.10+) yang berfungsi sebagai static server aset gambar `.png` sekaligus mengamankan API key Gemini (mencegah eksploitasi API key dari client-side).
* **Model AI**: `gemini-2.5-flash` untuk pemrosesan vision (analisis gambar produk) dan text generation (pembuat storyboard).
* **Fitur Standalone (ChatGPT Canvas Version)**:
  * Versi khusus berupa satu file HTML/React mandiri ([gpt](file:///c:/Users/artco/Downloads/produk%20digital/storyboard/gpt)) yang menggunakan gambar yang dihosting di GitHub publik. Versi ini menghilangkan ketergantungan pada backend proxy server lokal dengan memindahkan fungsionalitas LLM ke chat ChatGPT (metode copy-paste prompt & kembalian JSON).

---

## 8. Skema Respon JSON Storyboard

Storyboard yang dihasilkan wajib mematuhi skema format JSON berikut agar dapat di-render tanpa galat oleh sistem:

```json
{
  "title": "String (Judul Cerita)",
  "analyzed_product_type": "String (Kategori Produk hasil analisa)",
  "analyzed_learning_value": "String (Manfaat pembelajaran hasil analisa)",
  "analyzed_story_themes": "String (Tema cerita hasil analisa)",
  "hook": "String (Klip hook 3 detik awal)",
  "selected_environment_id": "String (ID environment terpilih)",
  "moral_story": "String (Pesan moral)",
  "cta_soft_selling": "String (Call to Action yang halus)",
  "music_prompt": {
    "mood": "String (Mood musik)",
    "genre": "String (Genre musik)",
    "instruments": "String (Instrumen musik)",
    "energy_curve": "String (Alur energi musik)",
    "description": "String (Prompt Suno/FlowMusic)"
  },
  "scenes": [
    {
      "scene_number": 1,
      "duration": "String (contoh: 4s)",
      "narration": "String (Skrip dialog/VO)",
      "visual_prompt": "String (Prompt Midjourney/Flux terperinci)",
      "camera_angle": "String (Gerakan & sudut kamera)",
      "emotion": "String (Emosi Karakter)"
    }
  ]
}
```

---

## 9. Rencana Verifikasi & Pengujian

1. **Uji Validitas Format JSON**:
   Memastikan response AI selalu berupa JSON yang valid dan bebas dari pembungkus markdown penunjang (seperti ```json ... ```) agar proses parsing di browser tidak gagal.
2. **Uji Konsistensi Deskripsi Visual**:
   Memvalidasi bahwa visual prompt di setiap 10 adegan selalu menyertakan detail fisik karakter (contoh: "Luma, the green little dinosaur with toddler proportions") dan latar tempat yang konsisten dengan pilihan di awal.
3. **Uji Fungsionalitas Vision**:
   Menguji vision model menggunakan beberapa tipe gambar produk anak (busy book, boneka dinosaurus, botol minum anak) untuk memastikan klasifikasi produk yang dikeluarkan akurat dan relevan.
