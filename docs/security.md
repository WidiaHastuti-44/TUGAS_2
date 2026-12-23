# UI Security Checklist SIKA

## 1. Tujuan
Dokumen ini digunakan untuk memeriksa keamanan data pada antarmuka Sistem Informasi Akademik (SIKA).

## 2. Checklist Keamanan

| No. | Pemeriksaan | Status |
|---|---|---|
| 1 | Menggunakan data dummy pada halaman SIKA | Ya |
| 2 | Tidak mencantumkan password pada file HTML | Ya |
| 3 | Tidak mencantumkan API key atau token | Ya |
| 4 | Tidak menyimpan informasi rahasia pada komentar HTML | Ya |
| 5 | Tidak menganggap hidden input sebagai tempat penyimpanan rahasia | Ya |
| 6 | Menggunakan validasi HTML5 pada formulir | Ya |
| 7 | Memahami bahwa validasi HTML5 bukan keamanan final | Ya |

## 3. Potensi Paparan Data Client-Side

1. Informasi yang ditulis pada kode HTML dapat dilihat melalui browser.
2. Data yang disimpan pada hidden input dapat dilihat dan diubah oleh pengguna.

## 4. Kesimpulan
Antarmuka SIKA menggunakan data dummy dan tidak mencantumkan informasi rahasia pada file HTML. Validasi HTML5 digunakan untuk membantu memeriksa input pengguna, tetapi keamanan akhir tetap memerlukan validasi pada sisi server.