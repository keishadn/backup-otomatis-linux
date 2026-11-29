# PORTOFOLIO INDIVIDU

## Identitas
- Nama: Keisha Andiani
- NIM: 2510512186
- Program Studi: S1 Sistem Informasi
- Mata Kuliah: Sistem Operasi
- Kelompok: 3
- Proyek: Sistem Otomasi Backup dan Pemulihan Data Linux

## Kontribusi dalam Proyek
Saya berkontribusi pada pengembangan fitur verifikasi integritas backup menggunakan SHA-256.

### Tanggung Jawab
1. Mengembangkan dan memperbaiki script `scripts/verify.sh`.
2. Membuat fungsi generate checksum untuk menghasilkan nilai SHA-256 arsip backup.
3. Membuat fungsi verifikasi checksum untuk membandingkan nilai checksum arsip dengan checksum yang tersimpan.
4. Melakukan pengujian positif dan negatif pada proses verifikasi integritas.
5. Mendokumentasikan hasil pengujian dan bukti implementasi.

## Pengujian yang Dilakukan
- Generate checksum pada arsip backup.
- Verifikasi arsip asli dengan hasil VALID.
- Pengujian arsip yang telah dimodifikasi dengan hasil TIDAK VALID.
- Pengujian format checksum yang tidak valid.

## Bukti dan Repository
Repository: https://github.com/keishadn/backup-otomatis-linux
File utama yang dikerjakan: `scripts/verify.sh`

## Hasil Pembelajaran
Melalui proyek ini, saya memahami penerapan SHA-256 untuk memeriksa integritas file backup, penggunaan Bash Shell Script, serta pentingnya pengujian untuk memastikan data backup tidak mengalami perubahan.
