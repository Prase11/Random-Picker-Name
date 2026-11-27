# Random Picker Pemenang

Aplikasi undian pemenang acara berbasis browser. Cukup buka `index.html` di Chrome atau Edge. Tidak perlu instalasi dan bisa dipakai tanpa internet.

## Fitur
- **Import peserta dari Excel** (.xlsx / .xls / .csv): kolom Nama dan Nopeg terdeteksi otomatis, bisa dipilih manual, dan ada pratinjau sebelum dipakai. Tersedia tombol unduh template.
- **Daftar hadiah** beserta stoknya (tombol **+ Kelola** atau Pengaturan → Hadiah): tambah, ubah, dan hapus hadiah sendiri, lengkap dengan hitungan jumlahnya. Saat hadiah dipilih, jumlah pemenang per putaran terisi otomatis sesuai sisa stok dan tetap bisa diubah. Bila jumlah yang diketik melebihi stok, stok hadiah dinaikkan otomatis. Stok berkurang otomatis.
- **Grand Prize berdasarkan transaksi**: import Excel terpisah (Nama, Nopeg, Jumlah Transaksi) di Pengaturan → Peserta. Pemenang bisa diacak, atau diambil dari transaksi terbanyak dengan jumlah peserta teratas yang bisa diatur (1 = yang terbanyak langsung menang, lebih dari 1 = diacak di antara mereka). Nilai yang sama di batas range ikut dimasukkan. Jumlah transaksi tidak ditampilkan saat pemenang muncul maupun di daftar Pemenang (bisa dinyalakan lewat centang *Tampilkan jumlah transaksi pemenang di layar*); file hasil unduhan tetap memuatnya.
- **Syarat peserta per hadiah**: centang Agama (Buddha, Catholic, Hindu, Islam, Konghucu, Protestan) dan Employee Status (Permanent / Contract) di tiap hadiah. Tidak ada yang dicentang berarti semua peserta berhak. Data dibaca dari kolom Excel Agama dan Employee Status.
- **Atur kecepatan**: jumlah nama per detik, berhenti otomatis (dengan durasi) atau manual, serta efek melambat sebelum pemenang tampil.
- **Background**: pilihan gradasi, warna polos, atau gambar sendiri (bisa dihapus), dan pengaturan tingkat gelap.
- **Tampilan**: judul acara dan sub judul (teks dan warnanya) serta warna aksen bisa diubah. Semua pilihan warna bisa diisi dengan kode HEX. Kotak undian bisa dibuat gradasi gelap atau warna solid, dengan transparansi, lebar, dan tinggi yang bisa diatur.
- **Daftar pemenang**: export ke Excel, dan kemenangan bisa dibatalkan bila pemenang tidak hadir.
- **Data duplikat tetap disimpan**: Nama dan Nopeg yang muncul berkali-kali di Excel (misalnya per transaksi) memberi peluang lebih besar. Satu orang hanya bisa menang sekali per hadiah, tapi bisa menang lagi di hadiah lain (bisa diubah menjadi sekali untuk semua hadiah).
- Konfeti dan suara bisa dimatikan.
- Semua data tersimpan otomatis di browser.

## Tombol keyboard
Panduan tombol muncul otomatis saat pertama kali dibuka, dan bisa dibuka lagi lewat tombol **?** di kanan atas.

| Tombol | Fungsi |
|---|---|
| `Spasi` / `Enter` | Mulai / berhenti |
| `F` | Layar penuh |
| `S` | Pengaturan |
| `H` | Sembunyikan / tampilkan menu atas (pilihan hadiah, Pemenang, Layar penuh, Pengaturan) dan info peserta di bawah tombol |
| `↓` `↑` / `Page Down` `Page Up` | Gulir daftar pemenang bila lebih dari 40 orang |
| `Esc` | Tutup panel |

## Catatan
Folder `fonts/` berisi font [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) (lisensi OFL, lihat `fonts/OFL.txt`).

Folder `lib/` berisi [SheetJS](https://sheetjs.com) untuk membaca dan menulis file Excel. Folder `lib/` dan `fonts/` harus berada di samping `index.html`.
