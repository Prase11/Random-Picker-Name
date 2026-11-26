# Random Picker Pemenang

Aplikasi undian pemenang acara berbasis browser. Cukup buka `index.html` di Chrome atau Edge. Tidak perlu instalasi dan bisa dipakai tanpa internet.

## Fitur
- **Import peserta dari Excel** (.xlsx / .xls / .csv): kolom Nama dan Nopeg terdeteksi otomatis, bisa dipilih manual, dan ada pratinjau sebelum dipakai. Tersedia tombol unduh template.
- **Atur kecepatan**: jumlah nama per detik, berhenti otomatis (dengan durasi) atau manual, serta efek melambat sebelum pemenang tampil.
- **Background**: pilihan gradasi, warna polos, atau gambar sendiri (bisa dihapus), dan pengaturan tingkat gelap.
- **Tampilan**: judul acara, sub judul, nama hadiah, dan warna aksen bisa diubah.
- **Daftar pemenang**: export ke Excel, dan kemenangan bisa dibatalkan bila pemenang tidak hadir.
- Opsi agar pemenang tidak ikut diundi lagi. Konfeti dan suara bisa dimatikan.
- Semua data tersimpan otomatis di browser.

## Tombol keyboard
| Tombol | Fungsi |
|---|---|
| `Spasi` / `Enter` | Mulai / berhenti |
| `F` | Layar penuh |
| `S` | Pengaturan |
| `Esc` | Tutup panel |

## Catatan
Folder `lib/` berisi [SheetJS](https://sheetjs.com) untuk membaca dan menulis file Excel. Folder ini harus berada di samping `index.html`.
