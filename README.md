# Generator Dokumen Pengadaan Langsung — versi offline

Aplikasi untuk membuat 17 dokumen pengadaan langsung dalam format Word (.docx), dari
KAK sampai BA Pembayaran, ditambah kuitansi (.xlsx) untuk dicetak di blanko kuitansi, sesuai template Disbudpar Prov. Jawa Timur — UPT. PLS dan Ekraf Wilwatikta. Bisa diinstal ke
layar utama dan dipakai tanpa internet.

## Isi
- Input data pekerjaan, anggaran, pejabat, dan penyedia.
- RAB dua jenis: satuan digabung (1 paket/EO) atau satuan per poin. Hasilnya RAB 1 (uraian saja) dan RAB 2 (uraian + nominal).
- Jadwal dan nomor surat dengan format nomor otomatis, misal `000.3.2 / [NOMOR] / 118.7.101 / [TAHUN]`.
- Kuitansi: terbilang otomatis, posisi cetak mengikuti format Excel kuitansi.
- Unduh per dokumen atau semua sekaligus (.zip).

## Cara pakai
1. Buka alamat GitHub Pages repo ini di Chrome atau Edge (laptop / tablet / HP).
2. Klik **Instal aplikasi** di kanan atas, atau menu ⋮ → **Instal aplikasi** / **Tambahkan ke layar utama**.
3. Setiap kontrak tersimpan otomatis di tab **Daftar Kontrak** (bisa dibuka, diduplikat, dihapus).
   Data hanya ada **di perangkat itu**, jadi buat cadangan rutin: **Daftar Kontrak → Cadangkan semua (.json)**.
4. Untuk memindahkan data dari versi online (Claude), simpan kontrak (.json) di sana lalu
   **Pulihkan dari cadangan** di sini, dan sebaliknya.

Fitur AI (isi latar belakang/maksud tujuan dengan AI, baca PDF jadwal hasil scan) hanya ada
di versi online di Claude. Di versi ini tersedia **Isi otomatis (template)**, dan PDF jadwal yang
teksnya bisa diblok tetap terbaca.

Repo ini hanya berisi kode aplikasi. Tidak ada data pengadaan yang disimpan di GitHub.

Design by: yb_wiguna
