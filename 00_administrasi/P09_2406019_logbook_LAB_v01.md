# P09 — Component Diagram LAB

Nama: Wildan Sonhajul Mukarom | NIM: 2406019 | Kelas: Informatika A

## Acuan dan keputusan pengelompokan

- P05: skenario LAB-UC03, UC04, UC06, UC11, UC12.
- P07: sequence ajukan peminjaman, proses keputusan dan catat pengembalian.
- P08: class diagram dan package LabAlat.
- P10: Tabel 10.1–10.2 menetapkan tiga nama komponen LAB yang dijadikan acuan untuk melengkapi P09.

| Komponen | Sumber | Tanggung jawab |
|---|---|---|
| Antarmuka Peminjaman | Objek antarmuka pada P07 | Titik masuk pemakai untuk pengajuan serta interaksi dengan layanan peminjaman. |
| Pengelola Peminjaman | Peminjaman, Pengembalian, StatusPeminjaman (P08) | Mengajukan, memproses keputusan, mencatat pengembalian. |
| Pengelola Peralatan | Peralatan, KondisiPeralatan (P08) | Mengelola data alat dan memeriksa ketersediaan serta kondisi. |

## Interface dan dependensi

| Interface | Required | Provided | Operasi P08 |
|---|---|---|---|
| Layanan Peminjaman | Antarmuka Peminjaman | Pengelola Peminjaman | ajukan(): void; prosesKeputusan(): void; catatPengembalian(): void |
| Layanan Peralatan | Pengelola Peminjaman | Pengelola Peralatan | tambah(): void; ubah(): void; hapus(): void; periksaKetersediaan(): boolean; periksaKondisi(): KondisiPeralatan |

Antarmuka menggunakan Layanan Peminjaman. Pengelola Peminjaman membutuhkan Layanan Peralatan untuk pemeriksaan ketersediaan pada UC04 dan kondisi alat pada UC12. Dependency berarah dari pemakai ke penyedia. Bola provided interface dan soket required interface dipasangkan, dengan port pada komponen penyedia.

## Pemeriksaan

- Tiga komponen memakai stereotype dan ikon; operasi ditelusuri ke class P08.
- Nama interface konsisten dengan Tabel 10.1 jobsheet P10.
- Bukti Pengajuan dan Laporan Peminjaman adalah keluaran, bukan komponen; tidak menambah artifact maupun infrastruktur pada P09.
- Diagram SIA P09 yang telah ada tetap dipertahankan.
- Jobsheet lengkap P09 dan pembanding terpisah tidak tersedia pada lampiran saat ini; pengecekan LAB menggunakan P05, P07, P08, dan rujukan P10, bukan klaim telah membandingkan dengan lampiran yang tidak tersedia.

Berkas: [Draw.io](../04_model_analisis/P09/LAB/P09_2406019_LAB_component_v01.drawio) dan [PNG](../04_model_analisis/P09/LAB/P09_2406019_LAB_component_v01.png).
