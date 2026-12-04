# Laporan Pertemuan 8: Class Diagram Desain - Dari Kebutuhan dan Skenario ke Model Desain

## A. Tujuan Pembelajaran

Setelah mengikuti praktikum, mahasiswa mampu:

1. Menentukan *class*, atribut, *method*, dan *visibility* dari kebutuhan dan tabel skenario (Pertemuan 3–5) serta *sequence diagram* Pertemuan 7, dengan atribut ditulis *private* (`-`) dan *method* ditulis *public* (`+`).
2. Menentukan relasi *association* dan *composition* beserta multiplisitasnya, dengan alasan tertulis untuk setiap keputusan relasi dan multiplisitas.
3. Membedakan *association*, *aggregation*, dan *composition* dengan uji ketergantungan daur hidup, serta menjelaskan mengapa tidak ada contoh *aggregation* pada kasus LAB.
4. Menjelaskan mengapa tidak ada *generalization class* pada kasus LAB, serta mengapa *generalization* aktor dan *generalization use case* Pertemuan 4 tidak disalin menjadi *generalization class*.
5. Mengelompokkan *class* ke dalam *package* dan menulis satu baris *responsibility* untuk setiap *class*.
6. Merevisi *class diagram* LAB secara mandiri berdasarkan *checklist* Bagian C.4 dan *review*, lalu mencatat setiap perubahan pada *logbook*.

## B. Teori atau Prinsip Dasar Praktikum

*Class diagram* desain adalah diagram UML yang melengkapi *class* domain dari kebutuhan dan tabel skenario dengan unsur desain lengkap: *visibility* pada setiap atribut (`-` untuk *private*) dan *method* (`+` untuk *public*), tipe data atribut (`nama: Tipe`) dan *method* (`nama(parameter: Tipe): TipeKembali`), jenis relasi (*association*, *aggregation*, *composition*, *generalization*, *realization*, dan *dependency*), multiplisitas pada tiap ujung relasi (`1`, `0..1`, `0..*`, `1..*`), *package* sebagai pengelompokan *class*, serta *responsibility* tertulis untuk setiap *class*. Berbeda dengan diagram interaksi, *class diagram* desain digambar untuk satu sistem secara utuh karena *class* dipakai bersama oleh banyak *use case*.

Penulisan tipe data menggunakan konvensi gaya Java (`String`, `int`, `boolean`, `Date`, `void`), sedangkan himpunan nilai tertutup yang telah ditetapkan dokumen dimodelkan sebagai `<<enumeration>>` (`StatusPeminjaman`, `KondisiPeralatan`, dan `StatusPublikasi`). Pemilihan jenis relasi ditentukan melalui uji ketergantungan daur hidup antarobjek, bukan sekadar kebiasaan, sehingga *aggregation* maupun *generalization* tidak dipaksakan apabila memang tidak ada dalam domain sistem.

Unsur *class diagram* menurut OMG UML 2.5.1 diringkas pada lembar notasi berikut yang menjadi rujukan kosakata gambar pada pertemuan ini.
![Notasi Diagram Class](<Screenshot 2026-12-04 100929.png>)

## C. Hasil Praktikum

### 1. Studi Kasus Laboratorium (LAB)

Pada studi kasus utama, penyusunan *class diagram* desain sistem peminjaman dan pengembalian peralatan laboratorium dilakukan secara bertahap (Tahap 1 hingga Tahap 3/Final) dengan menurunkan *class*, atribut, dan *method* dari Tabel 7.2, Tabel 7.3, dan *sequence diagram* Pertemuan 7, serta melengkapinya dengan atribut `nomorPengajuan` dari Tabel 5.1 langkah 6 dan daftar nilai status dari *state machine* Pertemuan 10.

Rincian pemodelan *class diagram* LAB adalah sebagai berikut:

- **Struktur Tiga *Class* dan *Enumeration*:**
  - **`Peralatan`:** Memuat atribut *private* `- ketersediaan: boolean`, `- kondisi: KondisiPeralatan` (*enumeration*: `Baik`, `Rusak Ringan`, `Rusak Berat`), dan `- keadaan: boolean`; serta *method public* `+ tambah(): void`, `+ ubah(): void`, `+ hapus(): void`, `+ periksaKetersediaan(): boolean`, dan `+ periksaKondisi(): KondisiPeralatan`.
  - **`Peminjaman`:** Memuat atribut *private* `- nomorPengajuan: String` (penambahan tahap desain) dan `- status: StatusPeminjaman` (*enumeration*: `Menunggu Keputusan`, `Ditolak`, `Dipinjam`, `Selesai`); serta *method public* `+ ajukan(): void` dan `+ prosesKeputusan(): void`, dilengkapi aturan bahwa pengembalian hanya berlaku saat status `Dipinjam` dan berakhir menjadi `Selesai`.
  - **`Pengembalian`:** Memuat atribut *private* `- tanggalKembali: Date` dan `- kondisiSaatKembali: KondisiPeralatan`; serta *method public* `+ catatPengembalian(): void`.
- **Relasi dan Multiplisitas:**
  - ***Association* (`Peminjaman` ke `Peralatan`):** Diberi label *merujuk peralatan yang dipinjam* dengan multiplisitas `1` di ujung `Peralatan` dan `0..*` di ujung `Peminjaman`. Relasi ini bertipe *association* karena peralatan tetap bermakna dan dapat dikelola secara mandiri tanpa adanya peminjaman, serta satu peralatan dapat dipinjam pada banyak pengajuan sepanjang waktu.
  - ***Composition* (`Peminjaman` ke `Pengembalian`):** Diberi label *mencatat pengembalian dari* dengan multiplisitas `1` di ujung `Peminjaman` dan `0..1` di ujung `Pengembalian`. Relasi ini bertipe *composition* karena `Pengembalian` tidak bermakna tanpa `Peminjaman` yang dikembalikannya, dan satu peminjaman memiliki paling banyak satu kejadian pengembalian.
- **Ketiadaan *Aggregation*, *Generalization*, dan *Class* Dokumen:** Pada kasus LAB tidak terdapat *aggregation* karena tidak ada hubungan keseluruhan-bagian yang longgar, serta tidak terdapat *generalization class* karena pewarisan aktor (`Mahasiswa`/`Dosen` ke `Peminjam`) dan *use case* (`UC08`–`UC10` ke `UC02`) pada Pertemuan 4 tidak disalin menjadi *generalization class*. Dokumen keluaran seperti `Bukti Pengajuan` dan `Laporan Peminjaman` juga tidak digambar sebagai kotak *class*.
- ***Package*, *Responsibility*, dan Revisi Mandiri:** Ketiga *class* dikelompokkan ke dalam *package* `LabAlat` dan masing-masing diberi satu baris catatan *responsibility*. Diagram final (`P08_<NIM>_LAB_class_v01`) kemudian diperiksa dan direvisi mandiri menggunakan *checklist* Bagian C.4, dengan seluruh perubahan beserta alasannya dicatat pada *logbook*.

### 2. Studi Kasus Sistem Informasi Akademik (SIA)

Sebagai tugas mandiri, satu *class diagram* desain Sistem Informasi Akademik (`P08_<NIM>_SIA_class_v01`) disusun berdasarkan tabel skenario `SIA-UC08` (Input Nilai Mata Kuliah), `SIA-UC09` (Lihat KHS), dan `SIA-UC10` sampai `SIA-UC13` (Kelola Data Mahasiswa) dari Tugas Pertemuan 5.

Implementasi diagram ini mencakup kriteria wajib berikut:

- **Penggunaan *Package* `Akademik` dan Dua *Class* Wajib:** Diagram mengelompokkan *class* `Mahasiswa` dan `Nilai Mata Kuliah` ke dalam *package* `Akademik`, dengan satu baris *responsibility* tertulis untuk masing-masing *class*.
- **Atribut, *Method*, dan *Visibility*:** Seluruh atribut ditulis *private* (`-`) dan seluruh *method* ditulis *public* (`+`). `Mahasiswa` memiliki atribut data mahasiswa beserta *method* `+ tambah(): void`, `+ ubah(): void`, dan `+ hapus(): void`. `Nilai Mata Kuliah` memiliki atribut `- nilai: int` dan `- statusPublikasi: StatusPublikasi` (*enumeration*: `Belum Terpublikasi`, `Terpublikasi`), serta *method* `+ inputNilai(nilai: int): void` dan `+ publikasikan(): void` yang konsisten dengan label pesan *sequence diagram* Pertemuan 7.
- **Relasi *Association* dan Multiplisitas:** `Nilai Mata Kuliah` dihubungkan ke `Mahasiswa` menggunakan relasi *association* berlabel *nilai milik mahasiswa* dengan multiplisitas `1` di ujung `Mahasiswa` dan `0..*` di ujung `Nilai Mata Kuliah`, disertai alasan tertulis bahwa satu nilai merupakan milik tepat satu mahasiswa dan satu mahasiswa dapat memiliki banyak nilai dari mata kuliah yang diambilnya.
- **Batasan Desain dan Pemeriksaan:** `KHS` tidak digambar sebagai kotak *class* karena merupakan dokumen keluaran hasil baca atas data `Mahasiswa` dan `Nilai Mata Kuliah`, sementara `Kalender Akademik` tetap dicatat sebagai keputusan terbuka. Hasil akhir diperiksa dengan *checklist* Bagian C.4 dan dicatat pada *logbook*.

## D. Kesimpulan

Melalui praktikum ini, kebutuhan fungsional, tabel skenario, dan *sequence diagram* berhasil diturunkan menjadi *class diagram* desain yang terstruktur dan konsisten dengan standar OMG UML 2.5.1. Penerapan *visibility*, tipe data beserta *enumeration*, pemilihan relasi *association* dan *composition* berdasarkan uji daur hidup, multiplisitas dengan alasan tertulis, serta pengelompokan *package* dan *responsibility* memperjelas arsitektur statis sistem pada studi kasus LAB maupun SIA. Verifikasi menyeluruh menggunakan *checklist* penilaian dan dokumentasi revisi pada *logbook* memastikan seluruh elemen desain tertelusur secara akurat tanpa memaksakan relasi atau *class* yang tidak sesuai dengan dokumen sistem.