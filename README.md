# SIMPEL - Sistem Pelaporan Kerusakan Fasilitas

Aplikasi web sederhana untuk melaporkan dan memantau kerusakan fasilitas di **SMKN 8 Padjajaran**. Cara kerjanya mirip sistem tiket perbaikan: guru melapor, Admin TU menugaskan, petugas sarpras memperbaiki, dan kepala sekolah memantau rekapnya.

**Demo:**  https://nifsyarlla.github.io/simpel-pelaporan-sekolah/

> Ganti `USERNAME` dan `NAMA-REPOSITORY` dengan milikmu.

## Fitur

- **Buat laporan** dengan judul, jurusan/area, jenis fasilitas, lokasi, tingkat urgensi, keterangan, dan foto (opsional).
- **Alur status:** Menunggu, Diproses, Selesai, atau Dibatalkan.
- **Penugasan petugas** oleh Admin TU, lengkap dengan prioritas.
- **Riwayat penanganan** (log) di setiap laporan.
- **Notifikasi** untuk pelapor, admin, dan petugas.
- **Cari dan filter** laporan berdasarkan status, judul, lokasi, atau jurusan.
- **Rekap fasilitas** untuk kepala sekolah: total laporan, rata-rata waktu penyelesaian, grafik per jenis fasilitas, per jurusan, dan lokasi paling sering rusak.
- **Penanda** untuk laporan yang menunggu lebih dari 3 hari.
- **Kelola akses:** tambah akun, ubah peran, ganti kata sandi, aktifkan atau nonaktifkan akun. Tidak ada pendaftaran mandiri.
- **Tampilan responsif** (nyaman di HP), mode terang dan gelap otomatis, serta siap dicetak.
- **Unduh rekap CSV** (hanya berfungsi di lingkungan yang mendukung fitur unduhan, lihat catatan di bawah).

## Peran pengguna

| Peran | Yang bisa dilakukan |
|---|---|
| Guru/Pegawai | Membuat laporan, memantau laporan sendiri, membatalkan laporan yang masih menunggu |
| Admin/TU | Melihat semua laporan, menugaskan petugas, mengelola akun, membatalkan laporan |
| Petugas Sarpras | Melihat tugas, menambah catatan perbaikan, menandai selesai |
| Kepala Sekolah | Melihat semua laporan dan rekap |

## Akun demo

Data awal berisi contoh laporan dan akun berikut.

| Peran | Nama pengguna | Kata sandi |
|---|---|---|
| Guru | `guru` | `guru123` |
| Guru | `heru` | `heru123` |
| Admin/TU | `admin` | `admin123` |
| Petugas Sarpras | `sarpras` | `sarpras123` |
| Petugas Sarpras | `dedi` | `dedi123` |
| Kepala Sekolah | `kepsek` | `kepsek123` |

## Cara menjalankan

Tidak perlu instalasi. Aplikasi ini satu file HTML.

**Di komputer sendiri:** unduh `index.html`, lalu buka dengan browser.

**Lewat GitHub Pages:**
1. Unggah `index.html` ke repository (harus di folder paling luar).
2. Buka **Settings**, lalu **Pages**.
3. Pada **Source** pilih **Deploy from a branch**, pilih branch `main` dan folder `/ (root)`, lalu **Save**.
4. Tunggu 1-3 menit sampai link muncul.

## Catatan penting

- **Data tersimpan di browser** (`localStorage`), bukan di server. Artinya setiap perangkat dan browser punya data sendiri. Laporan yang dibuat di satu HP tidak muncul di HP lain.
- **Kata sandi tidak terenkripsi.** Akun dan kata sandi disimpan apa adanya di browser, jadi jangan pakai kata sandi yang kamu pakai di tempat lain.
- Karena dua hal di atas, versi ini cocok untuk **demo, prototipe, atau latihan**. Untuk dipakai sungguhan oleh seluruh sekolah, butuh backend dan database.
- Tombol **Unduh data (CSV)** hanya muncul jika fitur unduhan tersedia di lingkungan tempat halaman dibuka. Di GitHub Pages biasa, tombol ini bisa tidak muncul.
- Foto laporan diperkecil otomatis (maks. 800 px) agar penyimpanan browser tidak cepat penuh.

## Teknologi

- HTML, CSS, dan JavaScript murni (tanpa framework)
- Font [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) dari Google Fonts
- `localStorage` untuk penyimpanan data

## Lisensi

Tentukan sendiri lisensinya (misalnya MIT), atau hapus bagian ini jika belum perlu.
