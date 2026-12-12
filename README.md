# Deadline Pelajar

Aplikasi lokal sederhana untuk mencatat tugas dan tenggat sekolah.

## Fitur
- Tambah tugas dengan mata pelajaran, tanggal tenggat, dan prioritas.
- Filter semua, belum selesai, dan selesai.
- Tandai tugas selesai atau hapus tugas.
- Tenggat hari ini dan yang sudah lewat diberi penanda.
- Unduh cadangan data JSON.

## Menjalankan
Buka `index.html` di browser modern. Tidak perlu akun, server, atau instalasi. Data disimpan hanya pada browser/perangkat saat ini melalui `localStorage`; unduh cadangan secara berkala.

## Batasan
Aplikasi tidak mengirim notifikasi dan tidak menyinkronkan data. Tanggal hanya mencatat hari tenggat, bukan jam. Menghapus data situs/browser dapat menghilangkan seluruh daftar.

## Teknologi
HTML, CSS, JavaScript murni; tanpa dependensi eksternal.