# 🇮🇩 Tugas Modifikasi Desain Web Disperkim - Edisi HUT RI ke-81

Selamat datang di repositori web **Dinas Perumahan dan Kawasan Permukiman Kota Samarinda**.

Repositori ini ditujukan sebagai **Tugas Praktik Kerja Lapangan (PKL)** untuk memodifikasi dan memperbarui tampilan antarmuka (UI) web beranda agar bernuansa peringatan **Hari Ulang Tahun Republik Indonesia ke-81 (HUT RI ke-81)**.

> 📅 **Batas Waktu Pengumpulan (Deadline)**: **14 Agustus 2026**

---

## 🎯 Tujuan Tugas

Memodifikasi tampilan beranda pada file [`index.html`](index.html) serta stylesheet CSS terkait bertema **HUT RI ke-81**, di mana kalian memikirkan sendiri ide kreasinya serta menentukan komponen apa saja yang perlu dimodifikasi.

<br>

<p align="center">
  <img src="images/logo.png" alt="Logo HUT RI 81" width="120">
</p>

---

## 💻 Prasyarat (Aplikasi yang Harus Diinstal)

Sebelum melakukan clone repositori, pastikan aplikasi berikut sudah terinstal di komputer lokal kalian:

1. **[Git](https://git-scm.com/)**: Diperlukan untuk melakukan clone repositori, memantau perubahan file, serta menjalankan perintah `git commit` dan `git push`.
2. **Code Editor** (Rekomendasi: **[Visual Studio Code](https://code.visualstudio.com/)** / Sublime Text / Notepad++): Digunakan untuk membaca dan mengedit file [`index.html`](index.html) serta file CSS.
3. **Web Browser Modern** (Google Chrome / Microsoft Edge / Mozilla Firefox): Untuk membuka, menguji, dan melihat tampilan halaman web.
4. *(Opsional)* **Web Server Lokal**:
   - **[WAMP Server](https://www.wampserver.com/)**: Folder web root berada di `C:\wamp64\www\`
   - **[XAMPP](https://www.apachefriends.org/)**: Folder web root berada di `C:\xampp\htdocs\`
   - **[Laragon](https://laragon.org/)**: Folder web root berada di `C:\laragon\www\`
   - Atau ekstensi **Live Server** di VS Code.

---

## 🚀 Cara Memulai pada Komputer Lokal

1. **Clone Repositori**:
   Buka terminal / Git Bash / Command Prompt, lalu jalankan perintah berikut untuk mengunduh repositori ke folder web server lokal kalian:

   - **Jika menggunakan WAMP Server**:
     ```bash
     cd C:/wamp64/www
     git clone https://github.com/lyntom/perkim_17an.git
     ```

   - **Jika menggunakan XAMPP**:
     ```bash
     cd C:/xampp/htdocs
     git clone https://github.com/lyntom/perkim_17an.git
     ```

   - **Jika menggunakan Laragon**:
     ```bash
     cd C:/laragon/www
     git clone https://github.com/lyntom/perkim_17an.git
     ```

2. **Masuk ke Directory Proyek**:
   ```bash
   cd perkim_17an
   ```

3. **Membuka & Mengakses File [`index.html`](index.html)**:
   - **Metode Langsung (Tanpa Server)**: Buka folder proyek lokal, lalu klik ganda file [`index.html`](index.html) untuk membukanya di web browser.
   - **Metode WAMP Server**: Jalankan WAMP Server, buka browser dan akses URL:
     `http://localhost/perkim_17an/index.html`
   - **Metode XAMPP**: Jalankan Apache pada XAMPP Control Panel, buka browser dan akses URL:
     `http://localhost/perkim_17an/index.html`
   - **Metode Laragon**: Jalankan Laragon (*Start All*), buka browser dan akses URL:
     `http://localhost/perkim_17an/index.html` atau `http://perkim_17an.test/index.html`

4. **Menyimpan & Mengirim Perubahan (Commit & Push)**:
   Setelah selesai melakukan modifikasi kode dan aset, ikuti langkah-langkah berikut untuk menyimpan dan mengirim (*push*) hasil pekerjaan ke repositori GitHub:

   - **Cek status file yang diubah**:
     ```bash
     git status
     ```

   - **Menambahkan file perubahan ke staging area**:
     ```bash
     git add .
     ```

   - **Membuat commit pesan perubahan**:
     ```bash
     git commit -m "Modifikasi desain beranda bertema HUT RI ke-81 oleh [Nama kalian]-[Apa yang kalian modifikasi]"
     ```

   - **Mengirim (push) perubahan ke repositori GitHub**:
     ```bash
     git push origin master
     ```

---

## 📋 Spesifikasi & Ketentuan Pengerjaan

### 1. **Tema Utama (HUT RI ke-81)**
- **Tema**: **Hari Ulang Tahun Republik Indonesia ke-81 (HUT RI ke-81)**.
- **Kreativitas Desain**: Kalian dipersilakan memikirkan dan merancang sendiri penerapan konsep visualnya (misalnya pemilihan kombinasi warna Merah Putih & Emas, gaya dekorasi 17an, slogan kemerdekaan, serta efek visual lainnya).

### 2. **File CSS yang Dimodifikasi**
Target utama modifikasi CSS terletak pada file yang ditandai dengan komentar berikut di dalam [`index.html`](index.html):
```html
<!-- Modifikasi File CSS ini -->
<link rel="stylesheet" href="css/global.css">
<link rel="stylesheet" href="css/beranda.css">
```
File CSS yang perlu dimodifikasi:
- **[`css/global.css`](css/global.css)**
- **[`css/beranda.css`](css/beranda.css)**

### 3. **Analisis Komponen**
Kalian dipersilakan menganalisis dan menentukan sendiri elemen/komponen mana saja yang perlu dimodifikasi pada halaman beranda (misalnya Navbar, Hero Slideshow, Card Berita, Card Pejabat, Footer, dll.) agar hasilnya menarik dan bernuansa kemerdekaan.

### 4. **Penggunaan Logo & Aset Gambar**
- Wajib menggunakan logo **[`images/logo.png`](images/logo.png)**:
  <br>
  <img src="images/logo.png" alt="Logo HUT RI 81" width="80">

- Diperbolehkan menambahkan, memodifikasi, atau mengganti aset gambar bawaan pada web beranda dan dapat ditaru pada folder **[`images/`](images/)** agar sesuai dengan rancangan tema HUT RI ke-81.

### 5. **Penggunaan Custom JavaScript (JS)**
- Jika diperlukan logika interaktif, fungsi khusus, atau animasi JavaScript kustom tambahan, kalian diperbolehkan membuat file JavaScript kustom.
- File JavaScript tersebut wajib diletakkan di dalam folder **`js/`** (misalnya `js/animasi17an.js` atau `js/interaktif.js`) dan dihubungkan pada file [`index.html`](index.html) menggunakan tag `<\script src="js/..."></>`.

### 6. **Batas Waktu Pengumpulan (Deadline)**
- **Deadline**: **14 Agustus 2026**
- Seluruh perubahan kode, komit (*commit*), dan pengiriman (*push*) ke repositori GitHub wajib diselesaikan paling lambat pada **14 Agustus 2026**.

---

## 🛠️ Persyaratan Teknis
- Memanfaatkan **HTML5**, **CSS3**, **JavaScript (JS)**, **Bootstrap 5**, dan **Font Awesome**.
- Memastikan tampilan web tetap **responsif** (terlihat rapi di layar Desktop maupun Mobile/HP).
- Menjaga keterbacaan kode (*clean code*) dan penulisan struktur CSS & JS yang rapi.