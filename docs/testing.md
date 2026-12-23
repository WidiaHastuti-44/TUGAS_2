# Dokumentasi Pengujian Form SIKA

## 1. Tujuan Pengujian
Pengujian dilakukan untuk memastikan validasi HTML5 pada Form Data Mahasiswa berjalan sesuai dengan ketentuan.

## 2. Hasil Pengujian

| No. | Skenario Pengujian | Hasil yang Diharapkan | Hasil Pengujian |
|---|---|---|---|
| 1 | Kolom wajib dikosongkan | Browser menampilkan pesan bahwa kolom harus diisi | Berhasil |
| 2 | Memasukkan email dengan format salah | Browser menolak format email yang tidak valid | Berhasil |
| 3 | Memasukkan nama kurang dari 3 karakter | Browser menolak nama yang tidak memenuhi batas minimal | Berhasil |
| 4 | Memasukkan angkatan 2035 | Browser menolak angka yang melebihi batas maksimal 2030 | Berhasil |

## 3. Kesimpulan
Berdasarkan hasil pengujian, validasi HTML5 pada Form Data Mahasiswa berhasil berjalan sesuai dengan atribut yang diterapkan. Validasi tersebut membantu pengguna memasukkan data sesuai ketentuan sebelum formulir dikirim.