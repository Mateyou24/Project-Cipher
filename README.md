# PROJECT CIPHER — Secure Communication

Project Cipher adalah prototipe web untuk mengenkripsi dan mendekripsi pesan serta file. Aplikasi dibuat dengan HTML, CSS, dan JavaScript, dengan tampilan bertema Cipher (Honkai: Star Rail).

## Fitur utama

- **Encrypt Message:** mengenkripsi pesan teks menjadi ciphertext yang dapat dibagikan.
- **Encrypt File:** mengenkripsi file dan mengunduhnya dengan ekstensi `.cipher`.
- **Decrypt:** memulihkan pesan atau file menggunakan password yang benar.
- **Integrity Verification:** AES-GCM mengautentikasi ciphertext; SHA-256 digunakan untuk memeriksa isi file setelah dekripsi.
- **Anonymous Sender ID:** membuat ID acak untuk label pengirim di dalam aplikasi, tanpa meminta nama atau alamat email.

## Metode kriptografi

| Kebutuhan | Metode | Keterangan |
|---|---|---|
| Enkripsi/dekripsi | AES-256-GCM | Enkripsi terautentikasi; perubahan ciphertext atau password yang salah menyebabkan proses dekripsi gagal. |
| Derivasi kunci | PBKDF2-HMAC-SHA-256 | Mengubah password menjadi kunci AES dengan salt acak 16 byte dan 310.000 iterasi. |
| Nonce/IV | 12 byte acak | Dibuat baru untuk setiap proses enkripsi. |
| Pemeriksaan integritas file | SHA-256 | Hash file asli dibandingkan dengan hash file setelah dekripsi. |

Implementasi menggunakan **Web Crypto API** bawaan browser. Pesan/file diproses di browser dan tidak diunggah ke server oleh aplikasi ini. Format `.cipher` menyimpan metadata algoritma, salt, IV, dan ciphertext; data pesan/file berada di dalam ciphertext.

## Cara menggunakan

### Mengenkripsi pesan

1. Buka tab **Encrypt Message**.
2. Tulis pesan.
3. Buat password minimal 10 karakter.
4. Tekan **ENCRYPT MESSAGE**.
5. Salin ciphertext atau unduh sebagai file `.cipher`.
6. Bagikan ciphertext kepada penerima. Sampaikan password melalui jalur komunikasi yang berbeda.

### Mengenkripsi file

1. Buka tab **Encrypt File**.
2. Pilih file (untuk demo, disarankan ukuran di bawah 20 MB).
3. Masukkan password minimal 10 karakter.
4. Tekan **ENCRYPT FILE**.
5. File terenkripsi akan diunduh sebagai `nama-file.ext.cipher`.

### Mendekripsi pesan atau file

1. Buka tab **Decrypt**.
2. Tempel ciphertext atau pilih file `.cipher`.
3. Masukkan password yang sama.
4. Tekan **DECRYPT MESSAGE**.
5. Jika autentikasi berhasil, hasil pesan/file akan ditampilkan dan file dapat diunduh kembali.

## Penjelasan persyaratan keamanan proyek

1. **Enkripsi dan dekripsi:** AES-256-GCM mengenkripsi data dan memulihkannya dengan kunci yang diturunkan dari password.
2. **Menjaga isi file:** autentikasi AES-GCM mendeteksi modifikasi ciphertext. Setelah file dipulihkan, SHA-256 dibandingkan dengan hash yang dibuat sebelum enkripsi.
3. **Kerahasiaan pengirim:** aplikasi tidak meminta atau menampilkan nama/alamat email pengguna. Aplikasi membuat Anonymous Sender ID acak untuk demonstrasi.

## Batasan dan catatan keamanan

- Anonymous Sender ID hanya menyamarkan identitas di antarmuka aplikasi. Ini **bukan jaminan anonimitas jaringan**, bukan layanan pengiriman anonim, dan bukan bukti autentik bahwa pesan berasal dari orang tertentu. Browser, jaringan, atau media yang dipakai untuk berbagi masih dapat memiliki informasi teknis.
- Aplikasi ini tidak memiliki inbox, server pengiriman, atau fitur pengiriman pesan otomatis. Ciphertext perlu dibagikan melalui media lain, misalnya email atau aplikasi chat.
- Password tidak disimpan oleh aplikasi. Jika password hilang, data tidak dapat dipulihkan. Jangan mengirim password bersama ciphertext melalui saluran yang sama.
- Gunakan password panjang dan unik. Contoh untuk presentasi sebaiknya bukan password akun pribadi.
- Prototipe ini belum diaudit secara independen dan bukan pengganti perangkat lunak keamanan profesional.
- Batas ukuran file demo adalah 20 MB agar penggunaan memori browser tetap terkendali.
- Gunakan browser modern dan akses melalui HTTPS (GitHub Pages menyediakan HTTPS) agar Web Crypto API tersedia.
- Hash SHA-256 di dalam paket terenkripsi membantu demonstrasi pemeriksaan isi file; autentikasi utama tetap dilakukan oleh AES-GCM.

## Teknologi

- HTML5, CSS, JavaScript.
- Tailwind CSS CDN untuk styling.
- Web Crypto API: AES-GCM, PBKDF2, SHA-256.
- GitHub Pages untuk hosting statis.

## Menjalankan dan deploy

### Lokal

1. Clone atau download repository.
2. Jalankan melalui local development server (misalnya Live Server di VS Code) atau gunakan GitHub Pages.
3. Pastikan browser mendukung Web Crypto API.

### GitHub Pages

1. Buka repository **Settings → Pages**.
2. Pilih **Deploy from a branch**.
3. Pilih branch `main` dan folder `/(root)`, lalu simpan.
4. Tunggu deployment selesai.
5. Website: https://mateyou24.github.io/Project-Cipher/

## Struktur proyek

```text
Project-Cipher/
├── index.html
├── README.md
├── vault.html
└── assets/
    └── images/
        ├── cipher-art.png
        └── cipher-emot.png
```

## Credits

Fan-made academic project. Honkai: Star Rail and Cipher belong to their respective rights holders.
