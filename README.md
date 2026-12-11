# WargaHub P05

Nama: Aby Wahyudi  
NIM: 240104040190  
Kelas: TI24B  
Mata kuliah: Praktikum Pemrograman Mobile  
Dosen: Muhayat, M.IT

## Proyek

Aplikasi WargaHub P05 sesuai Modul Praktikum 05: Kotlin, XML Views, ViewBinding,
RecyclerView, SharedPreferences, SQLite melalui Room 3, Repository, ViewModel,
StateFlow, dan coroutine. Dua layar: MainActivity (daftar) dan FormActivity (tambah/ubah).
Package: `id.antasari.p05.wargahub`. Database dimulai kosong.

Konfigurasi: AGP 8.13.1, Gradle 8.13, Kotlin 2.2.21, KSP 2.3.12, Room 3.0.3
(`androidx.room3`), compileSdk/targetSdk 36, minSdk 26, JVM target 17, JDK 17/21.

## Cara membuka dan menjalankan

1. Android Studio > Open > pilih folder `WargaHubP05`.
2. Pilih Gradle JDK 17 atau 21, tunggu Sync.
3. Jalankan di emulator/HP, atau dari root proyek: `.\gradlew.bat assembleDebug`.

Skema Room versi 1 diekspor ke `app/schemas`.

## Alur data

Activity → ViewModel → Repository → DAO → Room/SQLite (`wargahub-p05.db`, tabel `laporan`).
SharedPreferences menyimpan boolean `urut_terbaru` (commit di Dispatchers.IO).

## Status pengujian

Pengujian dilakukan pada 11 Desember 2026 (WITA) dengan emulator Pixel 7, Android 17 (API 37). Build debug berhasil dengan Gradle 8.13 dan JDK Temurin 17.0.19+10.

**21 lulus, 0 gagal, 0 belum diuji.** TalkBack mengumumkan identitas laporan, aksi ubah, dan tombol Simpan melalui panel ucapan. Database Inspector dan daftar aplikasi sama-sama menampilkan empat laporan dengan ID 1, 4, 6, dan 7 (T20). Setelah pemulihan kode T21, tambah normal menghasilkan ID 7. [Hasil per skenario](docs/hasil-uji.md) · [Daftar screenshot](docs/daftar-screenshot.md)

Uji teman oleh Muhammad Zaini Arsyad (240104040057): lihat [laporan uji teman](docs/uji-teman.md).

## Refleksi

1. **Mengapa pengaturan urutan cocok untuk SharedPreferences, sedangkan daftar laporan memakai Room?**

   Saya menyimpan pilihan urutan di SharedPreferences karena cukup satu nilai boolean, yaitu `urut_terbaru`. Untuk laporan, saya memakai Room agar setiap judul, kategori, dan deskripsi tersimpan dalam satu baris yang dapat dicari, diubah, atau dihapus berdasarkan ID.

2. **Apa perbedaan apply dan commit, serta mengapa commit dijalankan pada Dispatchers.IO?**

   `apply()` langsung memperbarui nilai di memori dan menjadwalkan penulisan ke penyimpanan. `commit()` menunggu penulisan selesai dan mengembalikan hasil berhasil atau gagal. Saya menjalankannya di `Dispatchers.IO` supaya layar tetap merespons selama penyimpanan.

3. **Bagaimana entity, DAO, database, Repository dan ViewModel membagi tanggung jawab?**

   Entity mendefinisikan kolom laporan. DAO menyediakan operasi baca, tambah, ubah, dan hapus. Database menghubungkan DAO ke SQLite. Repository menyediakan akses ke data bagi ViewModel. ViewModel menyiapkan keadaan layar yang diamati Activity.

4. **Mengapa primary key tidak sama dengan posisi baris di RecyclerView?**

   Pada T14, ID 4 berpindah dari baris pertama ke baris kedua ketika saya mengubah urutan. ID-nya tetap 4. Karena posisi dapat berubah, saya memakai primary key untuk menentukan laporan yang dibuka atau diubah.

5. **Apa bukti update tidak membuat record baru?**

   Pada T08, judul `UJI-P05-002` berubah menjadi `UJI-P05-002 revisi`. Setelah disimpan, ID-nya tetap 2 dan daftar tetap berisi dua laporan. Dari kedua hal itu saya dapat memastikan bahwa yang diperbarui adalah baris lama.

6. **Mengapa rotasi berbeda dari force stop dalam menguji persistensi?**

   Saat rotasi, Android dapat membuat ulang Activity sementara proses aplikasi masih berjalan. Karena itu, draf yang tetap terlihat saat rotasi belum membuktikan bahwa draf tersimpan di perangkat. Force stop menghentikan proses. Saat saya membuka aplikasi kembali, laporan dibaca dari Room dan preferensi urutan dibaca dari SharedPreferences.

7. **Apa yang terjadi jika allowBackup, uninstall, atau Clear storage memengaruhi pengujian?**

   Clear storage menghapus data lokal aplikasi. Uninstall juga menghapus data lokal, dan pemasangan ulang dapat memulihkan data jika pencadangan diizinkan dan salinannya tersedia. Pada proyek ini, manifest menetapkan `allowBackup="false"`. Untuk T11–T14 saya memakai Force stop agar tetap menguji data dari instalasi yang sama.

8. **Bagaimana strategi menjaga laporan lama jika entity berubah pada versi berikutnya?**

   Jika struktur entity berubah, saya akan menaikkan versi database dan menulis migrasi dari skema lama. Saya akan menguji pembaruan pada instalasi yang sudah berisi laporan, lalu membandingkan jumlah, ID, dan isi setiap laporan sebelum dan sesudah migrasi.
