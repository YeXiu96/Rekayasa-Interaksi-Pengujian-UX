# Worksheet 13 — Usability Testing & Analisa UX
**Topik:** Penanganan Perubahan & Bentrok Jadwal Kuliah — Portal Akademik UMM  
**Metode:** Usability Testing (UT) dengan *Think Aloud Protocol* (5 Pengguna: U1–U5)

---

## Informasi Mahasiswa
- **Nama:** Raditya Zeliq Amanta
- **Tanggal Analisis:** 18 Desember 2026
- **Berkas Bukti Pendukung:**
  - Kuesioner & Link Form: [`1-Kuesioner/KUESIONER-PENGUJIAN-UX.md`](./1-Kuesioner/KUESIONER-PENGUJIAN-UX.md)
  - Foto Bukti Penyebaran (5 foto): [`2-Bukti-Penyebaran/`](./2-Bukti-Penyebaran/)
  - Data Jawaban & Rekap Kuesioner: [`3-Analisa-Kuesioner/ANALISA-KUESIONER.md`](./3-Analisa-Kuesioner/ANALISA-KUESIONER.md)
- **Aplikasi yang Diuji:**
  - **Versi A (PRD Only):** [http://portal-prd-only.infinityfreeapp.com](http://portal-prd-only.infinityfreeapp.com) ([Rekayasa-Interaksi-PRD-Only](https://github.com/YeXiu96/Rekayasa-Interaksi-PRD-Only))
  - **Versi B (PRD + UX Skill):** [https://portalakademik.vercel.app/](https://portalakademik.vercel.app/) ([Rekayasa-Interaksi-PRD-UX-Skill](https://github.com/YeXiu96/Rekayasa-Interaksi-PRD-UX-Skill))

---

## A. Test Scenario & Task
- **Test Scenario:**  
  *"Bayangkan Anda adalah mahasiswa aktif yang sudah mengunci KRS. Mendadak sistem BAA menggeser jadwal kuliah Pemrograman Web, sehingga jadwal Anda berpotensi bertabrakan dengan mata kuliah lain."*
- **Task:**  
  *"Silakan gunakan kedua versi aplikasi Portal Akademik ini untuk mengecek jadwal mana yang berubah, mengidentifikasi mata kuliah yang bentrok, memilih sesi pengganti dari dosen yang sama tanpa menimbulkan bentrok baru, serta memastikan riwayat perubahan dan status presensi Anda aman."*

---

## B. Observation Table (5 Pengguna: U1–U5)

### 1. Observasi pada Versi A (PRD Only — `http://portal-prd-only.infinityfreeapp.com`)
| User | Perangkat | Completed? (Y/N) | Time (s) | Error / Friction | Main Problem Observed |
|---|---|---|---|---|---|
| **U1 (Ray)** | Smartphone | Y | — *(uji mandiri via form)* | 0 | Berhasil menyelesaikan tugas; menilai tampilan visual masih kurang modern (skor 3/5). |
| **U2 (Zaky)** | Laptop / PC | Y | — *(uji mandiri via form)* | 0 | Berhasil tanpa kendala; menilai tampilan simpel tetapi skor kemudahan pilih sesi & penanda bentrok sedang (3/5). |
| **U3 (Dava)** | Smartphone | Y | — *(uji mandiri via form)* | 0 | Berhasil; kesulitan memilih sesi pengganti & tampilan visual kurang nyaman di layar kecil (skor 2/5). |
| **U4 (WFT)** | Laptop / PC | Y | — *(uji mandiri via form)* | 2 | **Sempat klik tombol Pindah berulang kali** karena tidak ada dialog konfirmasi maupun tanda berhasil yang menonjol, menyebabkan entri riwayat dobel; kurang yakin sesi pengganti berasal dari dosen yang sama. |
| **U5 (Suryo)** | Smartphone | Y | — *(uji mandiri via form)* | 1 | **Sempat bingung/salah klik** karena tidak ada konfirmasi atau tanda berhasil saat klik Pindah; penanda bentrok & pemilihan sesi dinilai rendah (skor 2/5). |

### 2. Observasi pada Versi B (PRD + UX Skill — `https://portalakademik.vercel.app/`)
| User | Perangkat | Completed? (Y/N) | Time (s) | Error / Friction | Main Problem Observed |
|---|---|---|---|---|---|
| **U1 (Ray)** | Smartphone | Y | — *(uji mandiri via form)* | 0 | Tidak ada kendala; seluruh 5 indikator mendapat skor 5/5. |
| **U2 (Zaky)** | Laptop / PC | Y | — *(uji mandiri via form)* | 0 | Tidak ada kendala; seluruh 5 indikator mendapat skor 5/5 (meski secara preferensi pribadi menyukai kesederhanaan Versi A). |
| **U3 (Dava)** | Smartphone | Y | — *(uji mandiri via form)* | 0 | Tidak ada kendala; menilai tampilan jauh lebih modern dan mudah digunakan (skor rata-rata 4.6/5). |
| **U4 (WFT)** | Laptop / PC | Y | — *(uji mandiri via form)* | 0 | Tidak ada kendala; dialog konfirmasi dan status bentrok 0 sangat membantu. Memberikan saran minor agar nama dosen & kuota ditampilkan langsung di tiap baris sesi pengganti. |
| **U5 (Suryo)** | Smartphone | Y | — *(uji mandiri via form)* | 0 | Tidak ada kendala; seluruh 5 indikator mendapat skor 5/5. |

---

## C. Think Aloud Notes (Kutipan Langsung Responden)
1. **U1 (Ray):** *"Karena mudah digunakan, dan ada fitur yang membantu saya agar lebih cepat dalam memahami."*
2. **U2 (Zaky):** *"Meskipun tidak seperti Versi B, tetapi Versi A terlihat lebih simpel saat digunakan."*
3. **U3 (Dava):** *"Karena untuk Versi B lebih modern dan mudah digunakan."*
4. **U4 (WFT — tentang Versi A):** *"Info bentroknya jelas, tapi setelah klik Pindah tidak ada konfirmasi atau tanda berhasil, jadi saya sempat klik beberapa kali dan riwayatnya jadi dobel. Nama dosen sesi pengganti juga tidak ditampilkan, jadi kurang yakin itu dosen yang sama."*
5. **U4 (WFT — tentang Versi B):** *"Jauh lebih enak. Ada ringkasan bentrok, penanda merahnya jelas, ada dialog konfirmasi, lalu muncul tanda berhasil dan status bentrok jadi 0. Riwayat perubahannya juga langsung tercatat."*
6. **U5 (Suryo):** *"Di Versi A tidak ada konfirmasi atau tanda berhasil saat klik pindah. Versi B lebih jelas dan mudah digunakan, bentrok terlihat jelas, ada tombol konfirmasi dan banyak penanda."*

---

## D. Usability Problems Prioritization

| Problem | Versi Terdampak | Frequency | Severity (1–5) | Priority |
|---|---|---|---|---|
| Tidak ada dialog konfirmasi & notifikasi berhasil yang menonjol saat klik "Pindah", memicu klik berulang dan riwayat ganda | Versi A (PRD Only) | 2/5 (40%) | 4 (Mayor) | **High** |
| Nama dosen dan sisa kuota kelas belum ditampilkan di setiap item opsi sesi pengganti | Versi A & Versi B | 2/5 (40%) | 2 (Minor) | **Medium** |
| Tampilan tabel polos kurang nyaman di layar smartphone & pemilihan sesi pengganti terasa kurang jelas | Versi A (PRD Only) | 2/5 (40%) | 3 (Sedang) | **Medium** |
| Belum tersedia tombol Batal / Undo setelah perpindahan sesi selesai disimpan | Versi B (PRD + UX Skill) | 1/5 (20%) | 1 (Kosmetik/Enhancement) | **Low** |

**Skala Severity:** 1 = Kosmetik/Enhancement, 2 = Minor, 3 = Sedang, 4 = Mayor, 5 = Kritis.

---

## E. Analisa UX (Kesimpulan & Evaluasi Desain)

### 1. Perbandingan Pengalaman Pengguna (*Moment of Truth*)
- **Efektivitas UX Skill dalam Memenangkan *Moment of Truth*:** Pada **Versi B (PRD + UX Skill)**, 5 dari 5 responden (100%) berhasil menyelesaikan tugas tanpa satu pun *error/friction*, dengan skor rata-rata **4.88 / 5.00** (naik **+1.68 poin** dibandingkan Versi A yang hanya **3.20 / 5.00**).
- **Dampak *Error Prevention* (Dialog Konfirmasi & Toast):** Masalah paling kritis yang ditemukan responden (U4 & U5) pada Versi A — yaitu klik berulang akibat tidak adanya dialog konfirmasi dan umpan balik sukses — **sepenuhnya teratasi pada Versi B** berkat penerapan `ConfirmationModal` dan `Toast` dari spesifikasi `INTERACTION-SPEC.md` & `UX-SPEC.md`.
- **Kejelasan Visual & Model Mental:** Penerapan 3-card *KPI Summary Strip*, strip grup merah `BENTROK JADWAL`, serta warna identitas **UMM Maroon** pada Versi B memperoleh skor sempurna **5.00 / 5.00** untuk kejelasan perubahan jadwal, deteksi bentrok, dan kualitas visual.
- **Catatan Persona Asli (Suryo — U5):** Narasumber wawancara awal (Suryo) sendiri ikut menguji kedua versi dan memberikan skor **2.40 / 5.00** untuk Versi A vs **5.00 / 5.00** untuk Versi B — membuktikan bahwa rancangan berbasis *UX Skill* benar-benar menjawab *pain point* pengguna nyatanya.

### 2. Rekomendasi Perbaikan Iterasi Berikutnya
1. **Prioritas Menengah:** Menampilkan nama dosen dan informasi sisa kuota kursi secara eksplisit di setiap baris opsi sesi pengganti (saran dari U4 & U5).
2. **Prioritas Rendah:** Menyediakan fitur *Undo / Batalkan perpindahan* sesaat setelah berpindah sesi (saran dari U4).
