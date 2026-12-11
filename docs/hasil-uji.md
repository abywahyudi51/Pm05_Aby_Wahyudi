# Hasil pengujian aktual P05

Aby Wahyudi — 240104040190 — TI24B

Tanggal pengujian: 11 Desember 2026 (WITA)  
Perangkat: emulator profil Pixel 7, AVD `P05_Test`, Android 17 (API 37), 1080 × 2400.  
Build: `WargaHubP05\gradlew.bat assembleDebug`, Gradle 8.13, JDK Eclipse Temurin 17.0.19+10.  
Kondisi awal: portrait, skala font 1,0×, mode pesawat mati. T15 memakai landscape, T16 memakai font 1,5× dan keyboard layar, T17 memakai mode pesawat.

T11–T14 memakai Settings → App info → Force stop → OK. Proses aplikasi diperiksa sudah berhenti sebelum setiap buka ulang. Seluruh rangkaian memakai data aplikasi yang sama.

| ID | Skenario | Hasil yang diharapkan | Hasil aktual | Status | Bukti |
|---|---|---|---|---|---|
| T01 | Awal kosong | Pesan kosong, tombol tambah tersedia | Daftar menampilkan “Belum ada laporan. Pilih Tambah Laporan.” Tombol Tambah Laporan membuka formulir. | Lulus | [Daftar kosong](../screenshots/01_awal_kosong.png) |
| T02 | Judul pendek | Field error; tidak ada record baru | Judul `uji` memunculkan “Judul minimal 5 karakter.” Kembali ke daftar memperlihatkan daftar masih kosong. | Lulus | [Error judul](../screenshots/04_error_validasi.png) |
| T03 | Kategori default | Pesan kategori; tidak menulis data | Judul `UJI-P05-001` dengan kategori bawaan memunculkan “Pilih kategori laporan yang valid.” Setelah kembali, daftar masih kosong. | Lulus | Pesan formulir dan pemeriksaan daftar |
| T04 | Deskripsi pendek | Field error; isian lain tetap | Deskripsi `pendek` ditandai error. Judul `UJI-P05-001` dan kategori Jalan rusak tetap terisi. | Lulus | [Error deskripsi](../screenshots/T04_deskripsi_pendek.png) |
| T05 | Tambah valid (UJI-P05-001) | Record baru dengan ID | Sesudah deskripsi diperbaiki, daftar berisi satu laporan `UJI-P05-001`, ID 1. | Lulus | Pembacaan daftar setelah Simpan |
| T06 | Dua record (UJI-P05-002) | Dua ID berbeda | `UJI-P05-002` mendapat ID 2. Daftar menampilkan dua laporan dengan ID 2 dan 1. | Lulus | [Dua record](../screenshots/02_dua_record.png) |
| T07 | Trim | Spasi tepi tidak tersimpan | Pada ID 2, judul dan deskripsi diberi dua spasi di kedua ujung. Setelah simpan dan buka ulang form, terbaca `UJI-P05-002` dan `Simulasi fiktif spasi pada laporan.` tanpa spasi tepi. | Lulus | Nilai kedua field dibandingkan sebelum simpan dan sesudah dibuka |
| T08 | Ubah | ID tetap; jumlah tidak bertambah | Judul berubah menjadi `UJI-P05-002 revisi`, tetap ID 2. Jumlah tetap dua laporan. | Lulus | [Form edit ID 2 sebelum revisi](../screenshots/03_form_edit.png), lalu pembacaan daftar |
| T09 | Batal hapus | Record tetap ada | Memilih Batal di dialog hapus lalu kembali ke daftar memperlihatkan ID 2 dan ID 1. | Lulus | Pembacaan dua baris daftar |
| T10 | Hapus | Record hilang | Memilih Ya, Hapus untuk ID 2 menyisakan satu laporan, ID 1. | Lulus | Pembacaan daftar setelah konfirmasi |
| T11 | Persistensi tambah | Record & ID tetap setelah force stop | `UJI-P05-PERSIST-01` mendapat ID 3. Sesudah Force stop dan buka ulang, ID 3 dan ID 1 tetap tampil. | Lulus | [Daftar setelah buka ulang](../screenshots/05_buka_ulang.png) |
| T12 | Persistensi ubah | Isi baru, ID sama setelah force stop | Judul ID 3 diubah menjadi `UJI-P05-PERSIST-01 revisi`. Setelah Force stop dan buka ulang, judul baru tampil dengan ID 3 dan jumlah tetap dua. | Lulus | Pembacaan judul dan ID setelah buka ulang |
| T13 | Persistensi hapus | ID terhapus tidak kembali | ID 3 dihapus. Setelah Force stop dan buka ulang, daftar hanya menampilkan ID 1. | Lulus | Status satu laporan dan baris ID 1 |
| T14 | Preferensi | Checkbox & urutan tetap setelah buka ulang | Laporan tambahan `UJI-P05-002 urutan` mendapat ID 4 saat dibuat untuk uji preferensi bersama ID 1. Dengan checkbox aktif, urutan ID 4 lalu 1. Setelah centang dilepas, urutan menjadi 1 lalu 4. Setelah Force stop dan buka ulang, centang tetap lepas dan urutan tetap 1 lalu 4. | Lulus | [Preferensi setelah buka ulang](../screenshots/06_preferensi_urutan.png) |
| T15 | Rotasi | Input tidak tertimpa; tidak crash | Draf `UJI-P05-001 rotasi`, kategori Jalan rusak, dan deskripsi tetap terisi saat beralih ke landscape lalu kembali ke portrait. Form tetap terbuka. | Lulus | [Form landscape](../screenshots/T15_rotasi.png) |
| T16 | Keyboard/font | Field & tombol terjangkau | Pada skala font 1,5×, keyboard terbuka saat deskripsi mendapat fokus. Setelah menggulir, Simpan dan Kembali ke Daftar terlihat. Tombol Kembali berhasil dipakai. | Lulus | [Form dengan keyboard dan font besar](../screenshots/T16_keyboard_font.png) |
| T17 | Tanpa jaringan | CRUD tetap jalan | Dalam mode pesawat, laporan `UJI-P05-002 offline` mendapat ID 5, dapat dibuka, diubah menjadi `UJI-P05-002 offline revisi`, lalu dihapus. Daftar kembali berisi ID 1 dan 4. | Lulus | [Daftar saat offline](../screenshots/T17_tanpa_jaringan.png). Android melaporkan `Active default network: none` selama pengujian. |
| T18 | Ketukan cepat | Tidak ada operasi ganda | Dua ketukan beruntun pada Simpan menghasilkan satu `UJI-P05-001 ketuk cepat`, ID 6. Jumlah laporan naik dari dua ke tiga. | Lulus | [Daftar setelah ketukan ganda](../screenshots/T18_ketuk_cepat.png) |
| T19 | TalkBack | Label & aksi dapat dipahami | Dengan TalkBack aktif, navigasi keyboard memindahkan fokus ke laporan. Panel ucapan menampilkan UJI-P05-001, ID 1, kategori Jalan rusak, dan petunjuk “Buka untuk mengubah”. Enter membuka form edit. Saat Simpan mendapat fokus, panel menampilkan “Simpan ke Perangkat. Button”. Ucapan diperiksa melalui fitur Display speech output pada emulator. | Lulus | [Fokus dan ucapan pada daftar](../screenshots/T19_talkback_daftar.png) dan [tombol Simpan](../screenshots/T19_talkback_form.png) |
| T20 | Baca tabel (Inspector) | Jumlah & ID cocok dengan UI | Database Inspector terhubung ke proses `id.antasari.p05.wargahub` pada emulator P05 Test. Tabel `laporan` di `wargahub-p05.db` menampilkan empat baris dengan ID 1, 4, 6, dan 7. Daftar aplikasi juga menampilkan empat laporan dengan ID yang sama. | Lulus | [Database Inspector](../screenshots/T20_database_inspector.png) dan [daftar emulator](../screenshots/T20_daftar.png) |
| T21 | ID tidak ditemukan (-99L) | Pesan tidak ditemukan; kode dipulihkan ke 0L | Dengan `bukaForm(-99L)`, tombol Tambah membuka form berpesan “Laporan tidak ditemukan.” Setelah listener dipulihkan ke `bukaForm(0L)`, APK dibangun dan dipasang ulang. Tambah normal menyimpan `UJI-P05-001 tambah normal` sebagai ID 7, jumlah menjadi empat. | Lulus | [ID tidak ditemukan](../screenshots/T21_id_tidak_ditemukan.png) dan [tambah normal](../screenshots/T21_tambah_normal.png) |

## Temuan dan perbaikan

Sebanyak 21 skenario lulus (T01–T21). Uji T21 memakai perubahan sementara pada listener Tambah. Setelah pemulihan, SHA-256 `MainActivity.kt` sama dengan sebelum pengujian, build debug berhasil, dan penambahan ID 7 berhasil.
