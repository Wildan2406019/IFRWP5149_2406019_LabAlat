# Skenario P03 LAB — Wildan 2406019

Mahasiswa mengajukan peminjaman peralatan dengan memilih alat,
jumlah, dan rentang waktu. Sistem memeriksa ketersediaan. Jika
tersedia dan data lengkap, sistem menyimpan pengajuan berstatus
menunggu keputusan. Pada tampilan konfirmasi, mahasiswa dapat
memilih mencetak bukti pengajuan. Petugas mengelola data peralatan
serta menyetujui atau menolak pengajuan. Kepala laboratorium melihat
laporan peminjaman.


| ID | Nama | Aktor/peran | Sumber | Deskripsi |
|---|---|---|---|---|
| LAB-UC01 | Lihat Ketersediaan Peralatan | Mahasiswa | LAB-R01 | Menampilkan daftar alat dan status ketersediaannya. |
| LAB-UC02 | Kelola Data Peralatan | Petugas Laboratorium | LAB-R02 | Mengelola data peralatan. |
| LAB-UC03 | Ajukan Peminjaman | Mahasiswa | LAB-R03 | Memilih alat, menjalankan UC04, mengisi data dan menyimpan pengajuan jika valid. |
| LAB-UC04 | Periksa Ketersediaan | Internal UC03 | LAB-R03 | Memeriksa jumlah dan jadwal alat; hasil tidak tersedia menghentikan pengajuan. |
| LAB-UC05 | Cetak Bukti Pengajuan | Mahasiswa | LAB-R04 | Mencetak bukti pengajuan jika dipilih setelah pengajuan tersimpan. |
| LAB-UC06 | Proses Keputusan Peminjaman | Petugas Laboratorium | LAB-R05 | Memproses keputusan persetujuan atau penolakan. |
| LAB-UC07 | Lihat Laporan Peminjaman | Kepala Laboratorium | LAB-R06 | Menampilkan laporan periode pilihan; bila kosong tampilkan pesan. |

- LAB-UC03 «include» LAB-UC04: pemeriksaan wajib.
- LAB-UC05 «extend» LAB-UC03: [mahasiswa memilih cetak], extension point Bukti pengajuan tersedia.
