# Laporan Pertemuan 7: Sequence Diagram - Interaksi Objek Berdasarkan Skenario dan Kandidat Class

## A. Tujuan Pembelajaran

Setelah mengikuti praktikum, mahasiswa mampu:

1. Menentukan aktor, objek, dan *lifeline* *sequence diagram* dari baris Aktor tabel skenario dan dari kandidat *class* Pertemuan 7, dengan nama objek ditulis persis sama dengan nama *class*, misalnya `:Peralatan`, `:Peminjaman`, dan `:Pengembalian`.
2. Menyusun pesan secara berurutan dari atas ke bawah mengikuti urutan langkah pada tabel skenario, dengan satu langkah *Kegiatan* menjadi pesan dari pengirimnya dan satu langkah *Respon sistem* menjadi pesan ke objek yang bertanggung jawab atau pesan balasan.
3. Menggambarkan relasi *include* sebagai fragmen `ref` yang merujuk *sequence* *use case* yang disertakan, relasi *alternative* sebagai fragmen `alt` dengan dua operand ber-*guard*, dan relasi *extend* sebagai fragmen `opt` yang memuat *condition* dan *extension point*.
4. Menggambarkan *activation bar* yang menempel pada *lifeline* dan pesan balasan berpanah terbuka dengan garis putus-putus pada titik pengembalian hasil yang tepat.
5. Memeriksa konsistensi setiap pesan dengan kandidat *class*, yaitu *method* yang dipanggil pada label pesan benar-benar ada pada kompartemen *method* *class* tujuannya, misalnya `periksaKetersediaan()` dan `periksaKondisi()` pada `Peralatan`, `ajukan()` dan `prosesKeputusan()` pada `Peminjaman`, serta `catatPengembalian()` pada `Pengembalian`.
6. Menggambar *sequence diagram* `LAB-UC06` secara mandiri, membandingkannya dengan berkas pembanding, dan mencatat perbedaan serta perbaikannya pada *logbook*.

## B. Teori atau Prinsip Dasar Praktikum

*Sequence diagram* adalah diagram interaksi UML yang memodelkan urutan pertukaran pesan antarpeserta (aktor dan objek) dari atas ke bawah untuk satu *use case*. Diagram ini menjabarkan interaksi objek dari *collaboration* yang telah diidentifikasi sebelumnya, sehingga terlihat jelas objek mana yang bertanggung jawab mengerjakan setiap langkah skenario.

Setiap objek domain diambil dari kandidat *class* dengan penulisan diawali tanda titik dua (contoh: `:Peminjaman`), sementara objek antarmuka menyalurkan interaksi aktor ke objek domain dan dokumen keluaran (seperti bukti pengajuan, KHS, atau laporan) ditampilkan sebagai pesan hasil, bukan sebagai *lifeline*. Urutan pesan dilengkapi dengan *activation bar*, pesan sinkron, pesan balasan bergaris putus-putus berpanah terbuka, pesan ke diri sendiri (*self-message*), serta fragmen `ref` untuk *include*, `alt` untuk percabangan alternatif ber-*guard*, dan `opt` untuk *extend*.

Unsur *sequence diagram* menurut OMG UML 2.5.1 diringkas pada lembar notasi berikut yang menjadi rujukan kosakata gambar pada pertemuan ini.
**![Notasi Sequence DIagram 1](notasi-sequence-1.png)**
**![Notasi Sequence DIagram 2](notasi-sequence-2.png)**


## C. Hasil Praktikum

### 1. Studi Kasus Laboratorium (LAB)

Pada studi kasus utama, pemodelan tiga *sequence diagram* sistem peminjaman dan pengembalian peralatan laboratorium telah dilakukan dengan menurunkan urutan pesan dari tabel skenario Pertemuan 5 serta objek dan *method* dari kandidat *class* Pertemuan 7.

Rincian pemodelan ketiga diagram tersebut adalah sebagai berikut:

- **Sequence Ajukan Peminjaman (`LAB-UC03` / `LAB-CO01`):** Melibatkan empat *lifeline*, yaitu `Peminjam`, `:Sistem Peminjaman`, `:Peminjaman`, dan `:Peralatan`. Diagram ini mencakup fragmen `ref` *Periksa Ketersediaan (LAB-UC04)* yang memanggil `periksaKetersediaan()`, dua fragmen `alt` untuk validasi ketersediaan peralatan dan kelengkapan isian, pesan ke diri sendiri pada `:Sistem Peminjaman` untuk memeriksa kelengkapan isian, pemanggilan `ajukan()` untuk menyimpan pengajuan berstatus `Menunggu Keputusan`, pesan balasan nomor pengajuan, serta fragmen `opt` untuk *extend* `LAB-UC05` (*Cetak Bukti Pengajuan*) dengan *condition* `[mahasiswa memilih cetak]` dan *extension point* `Bukti pengajuan tersedia`.
- **Sequence Catat Pengembalian Peralatan (`LAB-UC11` / `LAB-CO02`):** Melibatkan lima *lifeline*, yaitu `Petugas Laboratorium`, `:Sistem Peminjaman`, `:Pengembalian`, `:Peminjaman`, dan `:Peralatan`. Diagram ini mencakup fragmen `ref` *Periksa Kondisi Peralatan (LAB-UC12)* yang memanggil `periksaKondisi()` pada `:Peralatan`, fragmen `alt` untuk status peminjaman bukan `Dipinjam`, fragmen `alt` untuk kondisi `Rusak Ringan` atau `Rusak Berat` yang menandai kerusakan pada data peralatan dan tetap mencatat pengembalian tanpa denda, pemanggilan `catatPengembalian()` pada `:Pengembalian`, serta perubahan status peminjaman menjadi `Selesai`.
- **Sequence Proses Keputusan Peminjaman (`LAB-UC06`):** Dikerjakan secara mandiri dengan melibatkan tiga *lifeline*, yaitu `Petugas Laboratorium`, `:Sistem Peminjaman`, dan `:Peminjaman`. Diagram ini memodelkan pengambilan daftar pengajuan berstatus `Menunggu Keputusan`, fragmen `alt` untuk pengajuan yang tidak ditemukan atau statusnya sudah berubah, serta fragmen `alt` keputusan dengan operand `[petugas menyetujui]` yang memanggil `prosesKeputusan()` untuk mengubah status menjadi `Disetujui` dan operand `[petugas menolak]` untuk mengubah status menjadi `Ditolak`. Setelah selesai, diagram dibandingkan dengan berkas pembanding dan setiap perbedaan beserta perbaikannya dicatat pada *logbook*.

### 2. Studi Kasus Sistem Informasi Akademik (SIA)

Sebagai tugas mandiri yang dievaluasi, satu *sequence diagram* komprehensif untuk proses akademik dari Input Nilai Mata Kuliah sampai Lihat KHS telah disusun berdasarkan skenario `SIA-UC08` dan `SIA-UC09` Pertemuan 5, *activity diagram* SIA Pertemuan 6, serta kandidat *class* SIA Pertemuan 7.

Implementasi diagram ini mencakup kriteria wajib berikut:

- **Penggunaan Lima Peserta (*Lifeline*):** Interaksi dimodelkan melintasi peserta `Dosen`, `:Sistem Hasil Studi`, `:Nilai Mata Kuliah`, `Admin Akademik`, dan `Mahasiswa`. KHS tidak digambar sebagai *lifeline* karena merupakan dokumen keluaran hasil baca atas data nilai, bukan *class* domain.
- **Alur Input Nilai dan Fragmen Alt Rentang Nilai (`SIA-UC08`):** `Dosen` membuka fungsi input nilai untuk mata kuliah yang diampunya, memilih mata kuliah dan mahasiswa, lalu mengisi nilai. Sistem memeriksa rentang nilai ke `:Nilai Mata Kuliah` dengan fragmen `alt` untuk menangani nilai di luar rentang yang sah; apabila valid, nilai disimpan melalui *method* `inputNilai()` dengan status `belum terpublikasi`.
- **Pengesahan dan Publikasi Nilai:** Mengikuti alur *activity diagram* SIA Pertemuan 6, `Admin Akademik` memeriksa dan mengesahkan nilai yang telah tersimpan. Selanjutnya `:Sistem Hasil Studi` memanggil *method* `publikasikan()` pada `:Nilai Mata Kuliah` dan mengirim pemberitahuan hasil studi kepada `Mahasiswa`.
- **Alur Lihat KHS dan Fragmen Alt Status Publikasi (`SIA-UC09`):** `Mahasiswa` membuka fungsi Lihat KHS dan memilih semester. Terdapat fragmen `alt` untuk menangani semester yang nilainya belum dipublikasikan; untuk semester yang sudah dipublikasikan, sistem mengambil data dari `:Nilai Mata Kuliah` dan menampilkan KHS berisi daftar mata kuliah, nilai, dan indeks prestasi semester.

## D. Kesimpulan

Melalui praktikum ini, tabel skenario dan kandidat *class* berhasil dipetakan menjadi *sequence diagram* yang konsisten dan sesuai dengan standar OMG UML 2.5.1. Pemisahan peran antara aktor, objek antarmuka, dan objek domain memperjelas tanggung jawab serta pemanggilan *method* di setiap langkah interaksi. Selain itu, penerapan fragmen `ref`, `alt`, dan `opt` serta pemeriksaan silang terhadap berkas pembanding dan *checklist* memastikan alur normal, relasi *include/extend*, dan kondisi alternatif tergambarkan secara akurat pada studi kasus LAB maupun SIA.