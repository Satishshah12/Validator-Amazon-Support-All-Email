# 📧 AMAZON VALIDATOR v2.0 (DEDSEC EDITION)

**AMAZON VALIDATOR v2.0** adalah skrip validator email berbasis Node.js yang canggih, dirancang untuk memverifikasi daftar alamat email secara massal terhadap formulir login Amazon. Program ini mendukung semua jenis email dan hadir dengan animasi startup bergaya Dedsec yang futuristik.
 
---

## 🚀 Fitur Utama

- **Validasi Amazon (Multi-Email Support):** Memeriksa daftar email dalam jumlah besar dengan akurasi tinggi.  
- **Startup Sequence DEDSEC:** Menampilkan ASCII Art dan animasi loading bar unik di konsol.  
- **Keandalan Tinggi:** Menggunakan request POST yang mensimulasikan login Amazon untuk validasi Live/Dead.  
- **Mode Rekursif:** Memicu diri sendiri otomatis jika captcha atau respons tidak terduga terdeteksi, meningkatkan peluang validasi.  
- **Pengelompokan Hasil Otomatis:** Hasil disimpan ke tiga file terpisah: `live.txt`, `die.txt`, dan `unknown.txt`.  
- **Asynchronous & Ratio Control:** Memproses list email dengan penundaan (ratio) yang bisa disesuaikan untuk menghindari rate-limiting.

---

## 🛠️ Instalasi

Pastikan Node.js versi 14 ke atas sudah terinstal di sistem Anda.

### 1. Instal Dependensi

```bash
npm install axios jsdom chalk
⚙️ Konfigurasi (Wajib)
1. File Input (list.txt)
Buat file list.txt di direktori utama skrip, isi dengan daftar email satu per baris:


emailpertama@domain.com
emailkedua@contoh.net
emailketiga@test.org
...
2. Pengaturan Rasio (Opsional)
Jika terjadi rate-limiting, sesuaikan variabel ratio di awal skrip (baris ~90):

javascript
Copy code
const listFile = "list.txt";
const ratio = 50; // Jeda 50ms per request. Tingkatkan jika banyak error.
💻 Cara Menjalankan
Jalankan skrip menggunakan Node.js:

bash
Copy code
node index.js
Startup Sequence:

ASCII Art logo AMAZON VALIDATOR v2.0.

Animasi Loading Bar untuk menampilkan progress.

Konsol bersih sebelum proses utama dimulai.

Output Konsol Real-Time:

sql
Copy code
Email : user@domain.com - [ VALID ] - 1/100 | ...   (Hijau)
Email : user@domain.com - [ DEAD ] - 2/100 | ...    (Merah)
Email : user@domain.com - [ UNKNOWN ] - 3/100 | ... (Kuning)
📝 Hasil Output
File Output	Status	Keterangan
live.txt	[ VALID ]	Email terdaftar di Amazon.
die.txt	[ DEAD ]	Email tidak terdaftar di Amazon.
unknown.txt	[ UNKNOWN ]	Email tidak dapat divalidasi (timeout, rate-limit, error).

⚠️ Peringatan
Token Hardcode: Skrip menggunakan token/cookie dari sesi Amazon saat dibuat. Token atau struktur halaman Amazon bisa berubah, sehingga skrip mungkin perlu diperbarui.

Penggunaan Bertanggung Jawab: Semua penggunaan sepenuhnya tanggung jawab pengguna. Developer tidak bertanggung jawab atas penyalahgunaan atau konsekuensinya.
