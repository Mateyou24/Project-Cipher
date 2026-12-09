# PROJECT CIPHER — Mail of Mischief

Project Cipher adalah website demonstrasi sederhana untuk mengirim email melalui akun Gmail pengguna sendiri. Antarmuka terinspirasi dari Cipher (Honkai: Star Rail).

## Fitur

- Login menggunakan Google Identity Services.
- Meminta izin pengiriman email saja melalui scope Gmail `gmail.send`.
- Menulis alamat penerima, subjek, dan isi pesan.
- Mengirim email melalui Gmail API.
- Tidak meminta atau menyimpan password Gmail pengguna.

## Teknologi

- HTML, CSS, dan JavaScript.
- Tailwind CSS melalui CDN.
- Google Identity Services (OAuth 2.0).
- Gmail API.

## Konfigurasi Google Cloud

Sebelum tombol login dapat digunakan, siapkan OAuth Client ID milik pemilik proyek.

1. Buka [Google Cloud Console](https://console.cloud.google.com/).
2. Buat atau pilih sebuah project.
3. Pada **APIs & Services → Library**, cari dan aktifkan **Gmail API**.
4. Buka **Google Auth Platform** dan konfigurasi OAuth consent screen. Untuk demo terbatas, pilih tipe pengguna External dan tambahkan akun Gmail yang akan dipakai untuk pengujian sebagai Test user.
5. Pada **Clients**, buat OAuth Client ID dengan application type **Web application**.
6. Tambahkan origin GitHub Pages pada **Authorized JavaScript origins**:
   `https://mateyou24.github.io`
7. Simpan dan salin OAuth Client ID. Untuk alur JavaScript popup ini, masukkan origin saja; tidak perlu menambahkan path repository sebagai origin.
8. Buka `index.html` dan ganti nilai berikut:

   ```js
   const GOOGLE_CLIENT_ID = "PASTE_YOUR_GOOGLE_CLIENT_ID_HERE";
   ```

   menjadi Client ID milikmu, misalnya `123456789-example.apps.googleusercontent.com`.

**Penting:** Client ID bukan rahasia dan memang digunakan di browser. Jangan pernah menaruh OAuth Client Secret, refresh token, atau kredensial privat di repository frontend.

## Aktifkan GitHub Pages

1. Buka repository **Settings → Pages**.
2. Pada **Build and deployment**, pilih **Deploy from a branch**.
3. Pilih branch `main` dan folder `/(root)`, lalu tekan **Save**.
4. Tunggu proses deployment selesai. Alamat project biasanya:
   `https://mateyou24.github.io/Project-Cipher/`

Jika repository memakai domain Pages yang berbeda, gunakan domain aktual tersebut pada konfigurasi OAuth **Authorized JavaScript origins**.

## Cara menggunakan

1. Buka website GitHub Pages melalui HTTPS.
2. Tekan **Connect with Google**.
3. Pilih akun Google dan setujui izin pengiriman email.
4. Isi alamat Gmail penerima, subjek, dan pesan.
5. Tekan **Send message**. Periksa folder **Sent** di Gmail untuk memastikan pesan terkirim.

## Catatan keamanan dan batasan

- Access token dikelola sementara di memori halaman; website tidak menyimpannya ke localStorage atau database.
- Tombol Sign out memutus sesi halaman dan meminta Google mencabut access token.
- Jika token kedaluwarsa, pengguna perlu menghubungkan akun kembali.
- Gmail API mengirim pesan atas nama akun yang sedang login. Email yang dikirim dapat dilihat di folder Sent Gmail.
- OAuth consent screen dalam mode Testing hanya dapat digunakan oleh test users yang ditambahkan di Google Cloud. Untuk penggunaan publik yang lebih luas, pemilik aplikasi perlu menyelesaikan persyaratan verifikasi Google yang berlaku untuk scope Gmail.
- Website statis GitHub Pages tidak memiliki server backend. Jangan menambahkan rahasia OAuth atau token jangka panjang ke kode frontend.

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

File `vault.html` lama masih tersimpan di repository sebagai arsip dari versi sebelumnya dan tidak lagi digunakan oleh halaman utama.
