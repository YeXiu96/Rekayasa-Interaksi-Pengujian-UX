# Analisa Hasil Kuesioner Pengujian UX
**Proyek:** Penanganan Perubahan & Bentrok Jadwal Kuliah — Portal Akademik UMM  
**Penyusun:** Raditya Zeliq Amanta (Rekayasa Interaksi B)  
**Periode Pengumpulan Data:** 17–18 Desember 2026  
**Sumber Data Mentah:** [`Kuesioner Pengujian UX — Portal Akademik UMM (PRD Only vs PRD + UX Skill) (Jawaban) - Jawaban Formulir 1.pdf`](./Kuesioner%20Pengujian%20UX%20%E2%80%94%20Portal%20Akademik%20UMM%20(PRD%20Only%20vs%20PRD%20+%20UX%20Skill)%20(Jawaban)%20-%20Jawaban%20Formulir%201.pdf)

---

## 1. Profil Responden (N = 5)

| Kode | Nama / Inisial | Program Studi & Semester | Perangkat Pengujian | Waktu Pengisian |
|---|---|---|---|---|
| **U1** | Ray | Informatika Semester 7 | Smartphone (Android / iOS) | 17/12/2026 13:40:59 |
| **U2** | Zaky | Informatika Semester 7 | Laptop / PC Desktop | 17/12/2026 13:44:31 |
| **U3** | Dava | Informatika Semester 7 | Smartphone (Android / iOS) | 17/12/2026 13:51:09 |
| **U4** | WFT | Informatika / Semester 7 | Laptop / PC Desktop | 17/12/2026 13:52:28 |
| **U5** | Suryo | Informatika Semester 7 | Smartphone (Android / iOS) | 18/12/2026 10:19:46 |

- **Distribusi Perangkat:** 3 responden (60%) menggunakan **Smartphone**, 2 responden (40%) menggunakan **Laptop / PC Desktop** — mencerminkan skenario pengujian lintas perangkat (*responsive testing*).

---

## 2. Tingkat Keberhasilan Penyelesaian Tugas (*Task Completion*)

| Status Penyelesaian Tugas | Versi A (PRD Only) | Versi B (PRD + UX Skill) |
|---|---|---|
| **Ya, berhasil tanpa kendala** | 3 / 5 (60%) | **5 / 5 (100%)** |
| **Ya, berhasil tetapi sempat bingung/salah klik** | 2 / 5 (40%) — *U4 (WFT), U5 (Suryo)* | **0 / 5 (0%)** |
| **Tidak berhasil** | 0 / 5 (0%) | **0 / 5 (0%)** |

**Temuan:** Pada **Versi A (PRD Only)**, 40% responden mengalami kebingungan/salah klik karena tidak adanya dialog konfirmasi dan tidak adanya umpan balik berhasil yang jelas saat memindahkan sesi. Pada **Versi B (PRD + UX Skill)**, **100% responden berhasil menyelesaikan seluruh tugas tanpa kendala**.

---

## 3. Rekapitulasi Skor Skala Likert (1–5) per Responden

### A. Versi A (PRD Only — `http://portal-prd-only.infinityfreeapp.com`)
| Responden | Q1 (Paham Perubahan) | Q2 (Sadar Bentrok) | Q3 (Mudah Pilih Sesi) | Q4 (Aman Salah Klik & Presensi) | Q5 (Tampilan Visual) | Rata-rata Responden |
|---|---|---|---|---|---|---|
| **U1 (Ray)** | 5 | 4 | 4 | 5 | 3 | **4.20** |
| **U2 (Zaky)** | 4 | 3 | 3 | 4 | 3 | **3.40** |
| **U3 (Dava)** | 5 | 3 | 2 | 3 | 2 | **3.00** |
| **U4 (WFT)** | 4 | 4 | 2 | 2 | 3 | **3.00** |
| **U5 (Suryo)** | 3 | 2 | 2 | 2 | 3 | **2.40** |
| **Rata-rata** | **4.20** | **3.20** | **2.60** | **3.20** | **2.80** | **3.20 / 5.00** |

### B. Versi B (PRD + UX Skill — `https://portalakademik.vercel.app/`)
| Responden | Q1 (KPI & Banner) | Q2 (Penanda Bentrok) | Q3 (Sesi ≤ 3 Langkah) | Q4 (Konfirmasi & Presensi) | Q5 (Visual UMM Maroon) | Rata-rata Responden |
|---|---|---|---|---|---|---|
| **U1 (Ray)** | 5 | 5 | 5 | 5 | 5 | **5.00** |
| **U2 (Zaky)** | 5 | 5 | 5 | 5 | 5 | **5.00** |
| **U3 (Dava)** | 5 | 5 | 4 | 4 | 5 | **4.60** |
| **U4 (WFT)** | 5 | 5 | 4 | 5 | 5 | **4.80** |
| **U5 (Suryo)** | 5 | 5 | 5 | 5 | 5 | **5.00** |
| **Rata-rata** | **5.00** | **5.00** | **4.60** | **4.80** | **5.00** | **4.88 / 5.00** |

---

## 4. Perbandingan Langsung Versi A vs Versi B per Indikator

| No | Dimensi Penilaian | Versi A (PRD Only) | Versi B (PRD + UX Skill) | Peningkatan ($\Delta$) |
|---|---|---|---|---|
| 1 | Kejelasan Pemberitahuan Perubahan Jadwal | 4.20 (84%) | **5.00 (100%)** | **+0.80** (+16%) |
| 2 | Kejelasan Penanda Bentrok Visual & Teks | 3.20 (64%) | **5.00 (100%)** | **+1.80** (+36%) |
| 3 | Kemudahan Memilih Sesi Pengganti | 2.60 (52%) | **4.60 (92%)** | **+2.00** (+40%) |
| 4 | Pencegahan Salah Klik & Kepastian Presensi | 3.20 (64%) | **4.80 (96%)** | **+1.60** (+32%) |
| 5 | Kenyamanan & Kualitas Tampilan Visual | 2.80 (56%) | **5.00 (100%)** | **+2.20** (+44%) |
| — | **Rata-rata Keseluruhan** | **3.20 / 5.00 (64.0%)** | **4.88 / 5.00 (97.6%)** | **+1.68 (+33.6% poin)** |

---

## 5. Preferensi Keseluruhan Responden

| Pilihan Versi Terbaik | Jumlah Responden | Persentase | Responden |
|---|---|---|---|
| **Versi B (PRD + UX Skill)** | **4 orang** | **80%** | Ray, Dava, WFT, Suryo |
| **Versi A (PRD Only)** | 1 orang | 20% | Zaky |

- **Catatan menarik pada U2 (Zaky):** Meskipun Zaky memilih Versi A karena terkesan *"lebih simpel saat digunakan"*, pada penilaian detail skala Likert Zaky tetap memberikan skor sempurna **5.00 / 5.00** untuk seluruh indikator Versi B (dibandingkan **3.40 / 5.00** untuk Versi A).

---

## 6. Sintesis Masukan & Saran Responden

Dari jawaban terbuka (*open-ended*) responden U4 (WFT) dan U5 (Suryo), diperoleh 3 tema masukan utama untuk pengembangan lanjutan:
1. **Menampilkan nama dosen dan sisa kuota kelas** pada setiap opsi sesi pengganti agar mahasiswa 100% yakin kelas paralel tersebut benar-benar diampu dosen yang sama dan masih memiliki kursi kosong *(diusulkan oleh U4 & U5)*.
2. **Menambahkan tombol Batal / Undo** setelah perpindahan sesi dilakukan *(diusulkan oleh U4)*.
3. **Kewajiban dialog konfirmasi & notifikasi berhasil pada Versi A** agar pengguna tidak menekan tombol Pindah berulang kali yang menyebabkan riwayat ganda *(diusulkan oleh U4 & U5)*.

---

## 7. Kesimpulan Analisa Kuesioner
Hasil pengujian kuantitatif menunjukkan bahwa penerapan **PRD + UX Skill (Versi B)** menghasilkan peningkatan skor kepuasan dan kegunaan secara signifikan dari **3.20/5.00 (64.0%)** menjadi **4.88/5.00 (97.6%)**, menghilangkan kebingungan/salah klik (*error rate* turun dari **40% menjadi 0%**), dan dipilih sebagai versi terbaik oleh **80% responden**.
