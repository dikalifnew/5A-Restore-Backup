# Portofolio Individu Project 5A, Sistem Otomasi Backup dan Pemulihan Data Linux

## 1. Identitas Mahasiswa
* **Nama Lengkap:** Andika Alif Rachmanto
* **NIM:** 2510512002
* **Kelas / Kelompok:** Kelas A / Kelompok 1
* **Mata Kuliah:** Sistem Operasi & Praktikum Sistem Operasi
* **Peran dalam Kelompok:** Anggota 3 — Verifikasi Integritas Arsip (`scripts/verifikasi.sh`)
* **Tautan Repository Utama Kelompok:** https://github.com/IhsanFauzanAdziman/5A-Restore-Backup
* **Tautan Repository Fork Pribadi:** https://github.com/dikalifnew/5A-Restore-Backup

-------------------------------------------
## 2. Ringkasan Tugas dan Kontribusi Teknis
Pada proyek **Sistem Otomasi Backup dan Pemulihan Data Linux**, saya sebagai anggota 3 bertanggung jawab merancang, mengimplementasikan, dan menguji modul **verifikasi integritas arsip cadangan** (`scripts/verifikasi.sh`) yang berfungsi sebagai gerbang pengaman antara tahap pengemasan arsip (`buat_arsip.sh`) dan pemulihan data (`restore.sh`).

Rincian kontribusi yang dikerjakan:
1. **Validasi Argumen dan Keberadaan Berkas**, dimana saya merancang agar sistem harus memastikan skrip menerima 2 parameter masukan wajib (`<arsip.tar.gz>` dan `<file.sha256>`) serta memverifikasi keberadaan kedua berkas sebelum perhitungan kriptografis dijalankan.
2. **Pemeriksaan Integritas Berbasis SHA-256**, dimana saya merancang agar sistem menghitung ulang *message digest* aktual dari arsip `.tar.gz` menggunakan `sha256sum` dan membandingkannya secara ketat terhadap nilai referensi yang tersimpan pada berkas `.sha256`.
3. **Pengendalian Alur dengan Kode Keluar (*Exit Status*)**, dimana saya merancang agar sistem mengembalikan `Exit 0` apabila *checksum* cocok (`[SUKSES] Integritas terverifikasi. Arsip asli dan tidak berubah.`) dan `Exit 4` apabila terdeteksi perubahan/korupsi data (`[GAGAL] Peringatan! Checksum berbeda. Arsip telah diubah atau rusak!`) untuk memblokir proses *restore* secara otomatis.
4. **Pencatatan Audit Kronologis**, dimana saya merancang agar sistem merekam setiap hasil pengujian beserta penanda waktu (`[YYYY-MM-DD HH:MM:SS]`) secara berurutan ke dalam berkas `verifikasi.log`.
5. **Dokumentasi dan Laporan**, dimana saya merancang agar sistem harus menyusun dokumentasi pengujian modul integritas (`docs/Pengujian_Integritas_Andika.md`), melampirkan bukti eksekusi terminal (`evidence/Bagian 3_Verifikasi Integritas_Andika.txt`), serta menyusun bagian implementasi dan pengujian integritas pada Laporan Akhir kelompok.

-------------------------------------------
## 3. Penerapan Konsep Sistem Operasi
* **Integritas Sistem Berkas (*File System Integrity*)**, dimana ini menerapkan fungsi *hash* kriptografis satu arah SHA-256 yang memiliki sifat *avalanche effect*, sehingga perubahan sekecil satu bit atau satu karakter pada berkas arsip menghasilkan nilai *hash* 64 karakter heksadesimal yang sepenuhnya berbeda.
* **Manajemen Proses dan *Exit Status***, dimana ini memanfaatkan mekanisme kode keluar proses standar Linux (`0` untuk sukses dan `4` untuk gagal integritas) sebagai sinyal komunikasi antar-proses sehingga skrip orkestrator (`backup.sh`) dan pemulihan (`restore.sh`) dapat mengambil keputusan secara deterministik.
* **Operasi Input/Output (I/O),** dimana ini melakukan pembacaan aliran data biner arsip oleh `sha256sum` serta operasi penambahan baris (*append*) secara terstruktur ke berkas audit `verifikasi.log`.

-------------------------------------------
## 4. Ringkasan Pengujian Modul (`scripts/verifikasi.sh`)
Pengujian dilakukan pada lingkungan **Ubuntu Server 26.04 LTS (3 vCPU, 4 GB RAM)** menggunakan 2 skenario utama berikut:

| ID Skenario | Kondisi Uji | Perintah Eksekusi | Hasil Aktual | Exit Code |
| :--- | :--- | :--- | :--- | :---: |
| **TC-03-POS** | Verifikasi arsip cadangan asli yang utuh (`tests/arsip_dummy.tar.gz`) | `./scripts/verifikasi.sh tests/arsip_dummy.tar.gz tests/arsip_dummy.sha256` | *Checksum* aktual cocok dengan *checksum* tercatat (`543f3b9f...200baff6`). Status `[SUKSES]` tercatat di `verifikasi.log`. | `0` |
| **TC-03-NEG** | Verifikasi arsip yang telah dimodifikasi (`echo "teks penyusup..." >> tests/arsip_rusak.tar.gz`) | `./scripts/verifikasi.sh tests/arsip_rusak.tar.gz tests/arsip_dummy.sha256` | *Checksum* berubah (`dbf8b9ce...3b9fa905`). Peringatan `[GAGAL]` ditampilkan, proses *restore* diblokir, dan tercatat di `verifikasi.log`. | `4` |

-------------------------------------------
## 5. Daftar Artefak Bukti di Repository Utama
* **Kode Sumber Utama:** [`scripts/verifikasi.sh`](scripts/verifikasi.sh)
* **Dokumentasi Pengujian:** [`docs/Pengujian_Integritas_Andika.md`](docs/Pengujian_Integritas_Andika.md)
* **Bukti Output Terminal & Log:** [`evidence/Bagian 3_Verifikasi Integritas_Andika.txt`](evidence/Bagian%203_Verifikasi%20Integritas_Andika.txt)

-------------------------------------------
## 6. Evaluasi dan Pembelajaran
Melalui pengerjaan modul ini, dapat dibuktikan bahwa kompresi arsip saja tidak cukup untuk menjamin keamanan cadangan data tanpa mekanisme verifikasi integritas yang otomatis. Penerapan perbandingan *hash* SHA-256 sebelum tahap ekstraksi mencegah kerusakan data lanjutan saat pemulihan dilakukan, sekaligus memberikan jejak audit yang jelas bagi administrator sistem.
