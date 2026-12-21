# P03 SIA — katalog terkoreksi Wildan 2406019

| ID | Fungsi | Aktor/peran | Sumber |
|---|---|---|---|
| SIA-UC03 | Ajukan KRS | Mahasiswa | SIA-R03 |
| SIA-UC04 | Validasi KRS | Internal UC03 | SIA-R04 |
| SIA-UC05 | Unduh Bukti Pengajuan KRS | Mahasiswa | SIA-R05 |
| SIA-UC06 | Proses Keputusan KRS | Dosen Wali | SIA-R06 |

UC03 include UC04 (validasi wajib); UC05 extend UC03 ketika pengajuan berhasil disimpan dan mahasiswa memilih unduh pada extension point Bukti pengajuan tersedia. Jika validasi gagal, pengajuan tidak tersimpan. Dosen Wali dapat menyetujui atau menolak pengajuan.

Detail skenario awal: [P03 SIA](P03_SIA_skenario_v01.md).
