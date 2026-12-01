# Logbook P07 SIA: Sequence Diagram (NIM 2406096)

## 1. Berkas
| Berkas | Isi |
|---|---|
| P07_2406096_SIA_sequence_v01 (.drawio, .png) | Tugas wajib: SIA-UC08 Input Nilai Mata Kuliah sampai SIA-UC09 Lihat KHS |
| tambahan_use_case_lain/ | Sequence use case SIA lain: UC01, UC02, UC03, UC04, UC05, UC07, UC10, UC11, UC12, UC13 (satu diagram satu use case) |

## 2. Peserta diagram utama (Tabel 7.3)
Dosen, :Sistem Hasil Studi (antarmuka), :Nilai Mata Kuliah (domain; inputNilai(), publikasikan()), Admin Akademik, Mahasiswa. KHS tidak digambar sebagai lifeline; tampil sebagai pesan hasil kepada Mahasiswa (pesan 18).

## 3. Pemetaan langkah ke pesan (diagram utama)
| Sumber | Pesan |
|---|---|
| UC08 langkah 1-2 (buka fungsi, daftar mata kuliah yang diampu) | 1, 2 |
| UC08 langkah 1-3 (pilih mata kuliah dan mahasiswa, formulir, isi nilai) | 3, 4, 5 |
| UC08 langkah 4 (periksa rentang nilai) | 6 + balasan |
| UC08 langkah 5-6 dan alt langkah 9-10 (nilai di luar rentang) | fragmen alt: 7-8 / 9 |
| Activity P06 (periksa dan sahkan nilai, publikasi, pemberitahuan) | 10, 11 + balasan, 12 |
| UC09 langkah 1-4 | 13, 14 + balasan, 15, 16, 17 + balasan, 18 |
| UC09 alt langkah 5-6 (belum ada semester dipublikasikan) | fragmen alt: 15-18 / 19 |

## 4. Pemeriksaan checklist C.4 (diagram utama)
- [x] Satu diagram, judul memuat ID dan nama use case sumber
- [x] Urutan pesan mengikuti urutan langkah skenario dan activity; cabang alt tepat pada langkah cabangnya
- [x] Lifeline objek ditulis sama dengan nama class, dengan tanda titik dua
- [x] Aktor sama dengan baris Aktor tabel skenario (Dosen, Admin Akademik, Mahasiswa)
- [x] Method berparameter kurung hanya inputNilai() dan publikasikan(), keduanya ada pada class Nilai Mata Kuliah
- [x] Fragmen alt memiliki dua operand dengan guard; satu operand berjalan per keadaan
- [x] Pesan balasan putus-putus berpanah terbuka; activation bar menempel pada lifeline
- [x] Label menyebut status secara eksplisit (Belum Dipublikasikan, Dipublikasikan)
- [x] KHS bukan lifeline
- [ ] Catat setelah mencocokkan dengan P07_2406096_SIA_class_v01.drawio (tidak ikut terkirim saat pembuatan)

## 5. Diagram tambahan: usulan kandidat class (cocokkan dengan class diagram sendiri)
Jobsheet hanya menyebut class Nilai Mata Kuliah. Untuk use case lain, objek berikut diusulkan dari kata benda pada tabel skenario. Bila class diagram Anda memakai nama lain, ganti nama lifeline dan method agar sama persis.

| Antarmuka | Domain | Method berkurung yang dipakai |
|---|---|---|
| :Sistem Jadwal Kuliah | :Jadwal Kuliah | simpanJadwal() |
| :Sistem KRS | :KRS | ajukan(), prosesKeputusan() |
| :Sistem Kalender Akademik | :Kalender Akademik | (tidak ada, hanya baca) |
| :Sistem Data Mahasiswa | :Data Mahasiswa | tambahMahasiswa(), ubahMahasiswa(), hapusMahasiswa() |

Catatan relasi: UC03 memuat fragmen ref "Validasi KRS (SIA-UC06)" untuk include dan fragmen opt untuk extend Unduh Bukti Pengajuan KRS (SIA-UC02). Nomor UC06 untuk Validasi KRS adalah asumsi dari celah penomoran UC01-UC13.
