# PROJECT CIPHER — Mail of Mischief

Project Cipher adalah website statis sederhana untuk menyiapkan email melalui Gmail. Antarmuka terinspirasi dari Cipher (Honkai: Star Rail).

## Cara kerja

1. Pengguna mengisi alamat Gmail penerima, subjek, dan isi pesan di Project Cipher.
2. Website membuka halaman Compose Gmail dengan data tersebut sudah terisi.
3. Pengguna memeriksa isi email lalu menekan **Send** di Gmail.

**Penting:** Project Cipher tidak mengirim email secara otomatis. Pengiriman final dilakukan oleh pengguna di Gmail.

## Fitur

- Form sederhana untuk penerima, subjek, dan isi pesan.
- Membuka Gmail Compose dengan isian otomatis.
- Bisa digunakan dengan akun Gmail pengguna sendiri yang sudah login di browser.
- Tidak memerlukan Google Cloud Console, OAuth Client ID, API key, database, atau backend.
- Tidak meminta password maupun izin akses akun Google.

## Teknologi

- HTML, CSS, dan JavaScript.
- Tailwind CSS melalui CDN.
- Gmail Compose URL.

## Menjalankan secara lokal

1. Download atau clone repository ini.
2. Buka folder proyek.
3. Buka `index.html` di browser.
4. Isi form lalu tekan **Open Gmail**.
5. Jika diminta, login ke Gmail di browser. Periksa email yang sudah disiapkan, kemudian tekan **Send**.

Koneksi internet diperlukan untuk memuat Tailwind CSS, font, gambar eksternal yang digunakan, dan Gmail.

## Deploy menggunakan GitHub Pages

1. Buka repository **Settings → Pages**.
2. Pada bagian **Build and deployment**, pilih **Deploy from a branch**.
3. Pilih branch `main` dan folder `/(root)`, lalu tekan **Save**.
4. Tunggu proses deployment selesai.
5. Website dapat diakses melalui:

   `https://mateyou24.github.io/Project-Cipher/`

## Batasan

- Website hanya menyiapkan email dan membuka Gmail; pengguna tetap harus menekan tombol **Send** di Gmail.
- Jika browser belum login ke Gmail, pengguna perlu login terlebih dahulu.
- Gmail Compose URL merupakan mekanisme praktis berbasis URL, bukan Gmail API. Perilakunya dapat bergantung pada browser dan akun Google.
- Website tidak menyimpan data form ke server. Data penerima, subjek, dan isi pesan diteruskan ke URL Gmail untuk mengisi draft.
- Jika tab baru diblokir, izinkan popup untuk website ini atau buka Gmail secara manual.

## Struktur proyek

```text
Project-Cipher/
├── index.html
├── README.md
└── assets/
    └── images/
        ├── cipher-art.png
        └── cipher-emot.png
```

File `vault.html` lama masih tersimpan di repository sebagai arsip versi sebelumnya dan tidak digunakan oleh halaman utama.

## Credits

Fan-made academic project. Honkai: Star Rail and Cipher belong to their respective rights holders.
