# Skenario kumulatif P04 LAB — Wildan 2406019

<!-- DESKRIPSI SKENARIO -->

Skenario berikut merupakan bahan latihan yang ditetapkan untuk
jobsheet, bukan hasil pengumpulan kebutuhan laboratorium nyata.
Skenario ini melanjutkan potongan model Pertemuan 3.
Selain mahasiswa, dosen juga meminjam peralatan laboratorium untuk
kegiatan praktikum dan penelitian. Mahasiswa dan dosen sama-sama
dapat melihat ketersediaan peralatan dan mengajukan peminjaman.
Petugas laboratorium mengelola data peralatan: menambah peralatan
baru, mengubah data peralatan, dan menghapus data peralatan yang
tidak lagi dipakai. Setelah peminjaman disetujui dan alat diambil, petugas
mencatat pengembalian peralatan. Pada saat mencatat pengembalian,
petugas memeriksa dan mencatat kondisi peralatan. Dua use case utama
pada potongan model ini, Ajukan Peminjaman dan Catat Pengembalian
Peralatan, ditunjukkan realisasinya oleh collaboration yang bersesuaian.
Seluruh fungsi Pertemuan 3 tetap berlaku dan tetap digambar:
pemeriksaan ketersediaan di dalam pengajuan, pencetakan bukti
pengajuan oleh mahasiswa, proses keputusan peminjaman oleh petugas,
dan laporan peminjaman untuk kepala laboratorium. Diagram Pertemuan
4 adalah diagram Pertemuan 3 yang ditambah, bukan diagram baru yang
menggantikannya.


| ID | Nama | Aktor/peran | Sumber | Deskripsi |
|---|---|---|---|---|
| LAB-UC01 | Lihat Ketersediaan Peralatan | Peminjam | LAB-R01 dan LAB-R07 | Menampilkan daftar alat dan status ketersediaannya. |
| LAB-UC02 | Kelola Data Peralatan | Petugas Laboratorium | LAB-R02 | Mengelola data peralatan. |
| LAB-UC03 | Ajukan Peminjaman | Peminjam | LAB-R03 dan LAB-R07 | Memilih alat, menjalankan UC04, mengisi data dan menyimpan pengajuan jika valid. |
| LAB-UC04 | Periksa Ketersediaan | Internal UC03 | LAB-R03 | Memeriksa jumlah dan jadwal alat; hasil tidak tersedia menghentikan pengajuan. |
| LAB-UC05 | Cetak Bukti Pengajuan | Mahasiswa | LAB-R04 | Mencetak bukti pengajuan jika dipilih setelah pengajuan tersimpan. |
| LAB-UC06 | Proses Keputusan Peminjaman | Petugas Laboratorium | LAB-R05 | Memproses keputusan persetujuan atau penolakan. |
| LAB-UC07 | Lihat Laporan Peminjaman | Kepala Laboratorium | LAB-R06 | Menampilkan laporan periode pilihan; bila kosong tampilkan pesan. |
| LAB-UC08 | Tambah Data Peralatan | Petugas Laboratorium | LAB-R08 | Menyimpan data baru yang valid. |
| LAB-UC09 | Ubah Data Peralatan | Petugas Laboratorium | LAB-R08 | Memperbarui data alat yang ditemukan. |
| LAB-UC10 | Hapus Data Peralatan | Petugas Laboratorium | LAB-R08 | Menghapus alat jika tidak sedang dipinjam dan tidak memiliki pengajuan aktif. |
| LAB-UC11 | Catat Pengembalian Peralatan | Petugas Laboratorium | LAB-R09 | Memastikan status Dipinjam, menjalankan UC12, mencatat tanggal kembali, mengubah status menjadi Selesai. |
| LAB-UC12 | Periksa Kondisi Peralatan | Internal UC11 | LAB-R10 | Memilih kondisi Baik, Rusak Ringan atau Rusak Berat; isian wajib. |

- LAB-UC03 «include» LAB-UC04: pemeriksaan wajib.
- LAB-UC05 «extend» LAB-UC03: [mahasiswa memilih cetak], extension point Bukti pengajuan tersedia.
- Mahasiswa dan Dosen adalah spesialisasi Peminjam.
- UC08, UC09, UC10 adalah spesialisasi UC02.
- UC11 «include» UC12.
- LAB-CO01 merealisasikan UC03, LAB-CO02 merealisasikan UC11 (LAB-R11).
- Kepala Laboratorium hanya berasosiasi dengan UC07.
