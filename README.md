# Sistem Pakar Diagnosis Kerusakan Komputer

Prototipe aplikasi sistem pakar berbasis web untuk mendiagnosis kerusakan perangkat keras dan perangkat lunak komputer menggunakan metode **Forward Chaining** dan **Certainty Factor (CF)**. Aplikasi ini dibuat sebagai Proyek UAS mata kuliah Kecerdasan Buatan.

## Identitas Mahasiswa
* **Nama:** Rudianto Usfinit
* **NIM:** 241011402328
* **Kelas:** 04TPLP012
* **Program Studi:** Teknik Informatika — Universitas Pamulang

---

## Cara Menjalankan Aplikasi
Aplikasi ini dibangun menggunakan HTML, CSS, dan JavaScript murni (*vanilla*) tanpa memerlukan instalasi server atau *library* tambahan.
1. Unduh atau simpan file `index.html` ke komputer.
2. Klik dua kali file `index.html` atau buka melalui browser (Google Chrome, Microsoft Edge, Mozilla Firefox, dll.).
3. Centang minimal dua gejala yang dialami komputer, pilih persentase keyakinan (50%–100%), lalu klik tombol **Proses Diagnosis**.

---

## Metode yang Digunakan
1. **Forward Chaining (Runut Maju):** Mencocokkan fakta gejala yang dipilih pengguna dengan aturan produksi (`IF–THEN`) di dalam basis pengetahuan. Aturan yang seluruh syarat gejalanya terpenuhi akan dianggap aktif.
2. **Certainty Factor (CF):** Menghitung tingkat kepastian diagnosis berdasarkan kombinasi nilai keyakinan pengguna dan bobot pakar pada tiap aturan:
   * Nilai CF tiap aturan dihitung dengan mengambil nilai keyakinan input terkecil (`MIN`) dikalikan bobot pakar.
   * Jika terdapat lebih dari satu aturan aktif untuk diagnosis yang sama, nilai CF digabungkan dengan rumus: `CF_gabungan = CF_lama + CF_baru * (1 - CF_lama)`.

---

## Basis Pengetahuan

### Daftar Gejala
| Kode | Deskripsi Gejala |
| :--- | :--- |
| **G01** | Komputer tidak mau menyala sama sekali |
| **G02** | Komputer menyala lalu mati sendiri |
| **G03** | Komputer terasa sangat panas |
| **G04** | Kipas komputer berputar sangat kencang/berisik |
| **G05** | Komputer sering mengalami blue screen |
| **G06** | Terdengar bunyi beep berulang saat dinyalakan |
| **G07** | Proses booting atau membuka file sangat lambat |
| **G08** | Hard disk mengeluarkan bunyi klik tidak normal |
| **G09** | Aplikasi sering macet atau not responding |
| **G10** | Sering muncul iklan/pop-up mencurigakan |

### Daftar Kerusakan (Diagnosis)
| Kode | Jenis Kerusakan |
| :--- | :--- |
| **K01** | Gangguan catu daya atau kelistrikan |
| **K02** | Overheating (sistem pendingin bermasalah) |
| **K03** | Gangguan RAM atau memori |
| **K04** | Gangguan hard disk/penyimpanan |
| **K05** | Gangguan sistem operasi atau perangkat lunak |

### Aturan Produksi (Rules)
| ID | Aturan (`IF ... THEN ...`) | Bobot Pakar | Keterangan |
| :--- | :--- | :---: | :--- |
| **R01** | `IF G01 AND G02 THEN K01` | 0.85 (85%) | Tidak menyala stabil dan mati kembali mengarah ke gangguan daya. |
| **R02** | `IF G01 AND G06 THEN K01` | 0.75 (75%) | Gagal menyala disertai bunyi indikator berkaitan dengan pasokan daya. |
| **R03** | `IF G03 AND G04 THEN K02` | 0.90 (90%) | Suhu tinggi dan kipas bising menunjukkan pendinginan bekerja berat. |
| **R04** | `IF G02 AND G03 THEN K02` | 0.80 (80%) | Mati sendiri saat suhu tinggi disebabkan perlindungan panas. |
| **R05** | `IF G05 AND G06 THEN K03` | 0.90 (90%) | Blue screen dan bunyi beep mengindikasikan masalah memori. |
| **R06** | `IF G05 AND G09 THEN K03` | 0.75 (75%) | Blue screen disertai aplikasi tidak stabil berkaitan dengan RAM. |
| **R07** | `IF G07 AND G08 THEN K04` | 0.95 (95%) | Akses lambat dan bunyi klik merupakan indikasi kuat masalah hard disk. |
| **R08** | `IF G07 AND G09 THEN K04` | 0.70 (70%) | Penyimpanan lambat menyebabkan aplikasi merespons lambat. |
| **R09** | `IF G09 AND G10 THEN K05` | 0.90 (90%) | Aplikasi macet dan pop-up mencurigakan menunjukkan gangguan perangkat lunak. |
| **R10** | `IF G05 AND G10 THEN K05` | 0.70 (70%) | Gangguan sistem dan pop-up berkaitan dengan sistem operasi/perangkat lunak. |

---

## Skenario Pengujian Sistem
| No | Input Gejala & Keyakinan | Aturan Aktif | Hasil Diagnosis Utama | Tingkat Keyakinan | Status |
| :--- | :--- | :--- | :--- | :---: | :---: |
| 1 | G03 (80%) + G04 (80%) | R03 | Overheating (sistem pendingin bermasalah) | 72.0% | Sesuai |
| 2 | G07 (90%) + G08 (100%) | R07 | Gangguan hard disk/penyimpanan | 85.5% | Sesuai |
| 3 | G05 (80%) + G06 (80%) + G09 (80%) | R05, R06 | Gangguan RAM atau memori | 88.8% | Sesuai |
| 4 | Hanya memilih G01 (80%) | - | Menampilkan pesan kombinasi aturan belum terpenuhi | - | Sesuai |
