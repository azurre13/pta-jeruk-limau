# Status Terkini dan Tindak Lanjut (`30 November 2026`)

**Diperbarui: 30 November 2026.** Ringkasan status dokumen resmi, seluruh hasil perancangan *hardware*, *software*, simulasi, serta peta sisa pekerjaan per anggota menuju **`CD-3` (`Kamis, 10 Desember 2026`)** dan **`CD1–3 Final` SemPro (`7 Januari 2027`)**. *(Catatan historis lama tetap tersimpan di [`catatan/arsip/README.md`](../catatan/arsip/README.md).)*

---

## 1. Status Berkas Akademik & Roadmap Penyelarasan

| Dokumen / Folder | Status Sekarang (`30 Nov 2026`) | Aturan Kerja |
|---|---|---|
| [`dokumen/cd1/`](../dokumen/cd1/CD%201%20-%20ANALISIS%20PERMASALAHAN%20PENYIRAMAN%20MANUAL%20PADA%20KEBUN%20JERUK%20LIMAU%20DI%20CIBERES%20SUBANG.pdf) | **Final ACC (`26 hlm`, ttd `13/10/2026`)** — Sudah Dikumpulkan | **Tidak direvisi sekarang.** Data lama `Kebun Besar` tetap dipertahankan utuh sampai perombakan **`CD1–3 Final`**. |
| [`dokumen/cd2/`](../dokumen/cd2/CD%202%20-%20ANALISIS%20PERMASALAHAN%20PENYIRAMAN%20MANUAL%20PADA%20KEBUN%20JERUK%20LIMAU%20DI%20CIBERES%20SUBANG.pdf) | **Final ACC (`26 hlm`, ttd `4/11/2026`, `C-01..C-05`, `S-01..S-14`)** — Sudah Dikumpulkan | **Tidak direvisi sekarang.** Jembatan perubahan menuju `CD-3` dicatat di [`README_TRANSISI_KEBUN_BESAR_KE_KEBUN_KECIL_CD2_CD3.md`](../catatan/README_TRANSISI_KEBUN_BESAR_KE_KEBUN_KECIL_CD2_CD3.md). |
| `dokumen/cd3/`, `dokumen/draf/cd3 garnie kebun lama/`, & `cd3_daffa/` | **Draf Lama Tidak Terpakai** (era `Kebun Besar`) | Jangan dipakai/dilanjutkan; dibiarkan sebagai arsip pasif saja. |
| [`dokumen/draf/cd3_kebun_kecil/`](../dokumen/draf/cd3_kebun_kecil/CD3_Draft_Kebun_Kecil.pdf) | **Draf Awal v1 (`25 Nov 2026`, `27 hlm`)** — Perlu Penyelarasan | Sudah berbasis `Kebun Kecil` & template `FTE-CD-3`, namun **belum memuat pembaruan `26–29 Nov`** (Pembimbing 2 `FUY`, Alt. 3 `Micro-Bubbler + ETc`, sumur 2 jalur, `SSR-25DA`, DFD/ERD/UI baru, & simulasi Excel). Selaraskan saat perakitan naskah final `CD-3` (`10 Des 2026`). |
| [`CD3-1_Kebun_Kecil_Final_Draft.pdf`](../dokumen/draf/cd3_kebun_kecil/CD3-1_Kebun_Kecil_Final_Draft.pdf) · ([DOCX](../dokumen/draf/cd3_kebun_kecil/CD3-1_Kebun_Kecil_Final_Draft.docx)) | **Draf Bagian Awal (`30 Nov 2026`, `25 hlm`) — Sampul s.d. Subbab `1.2` + Daftar Pustaka (`28` rujukan IEEE)** | Identik template `FTE-CD-3` & gaya bahasa mahasiswa `CD-2 Final ACC` (`12 pt` spasi `1,5`, tabel/rumus polos, tanpa garis subbab, footer utuh), selaras sumur bor `12 m` (air jernih + filter), **Pompa Semi-Jet `250 W`**, & simulasi Excel `417` rumus. Siap disambung ke **`1.3`** & **`1.4`**. |
| [`CD3_Full_Kebun_Kecil.pdf`](../dokumen/draf/cd3_kebun_kecil/CD3_Full_Kebun_Kecil.pdf) · ([DOCX](../dokumen/draf/cd3_kebun_kecil/CD3_Full_Kebun_Kecil.docx)) | **Draf Lengkap `CD-3` (`30 Nov 2026`, `51 hlm`) — Sampul s.d. Subbab `1.4` + `33` Rujukan IEEE** | Dibangun bersih tanpa menimpa draf `25 hlm`; selaras sumur bor `12 m` (air jernih + filter) & **Pompa Semi-Jet `250 W`**, Non-OOP `DFD/Flowchart/FSM/Pseudocode/7 Tabel 3NF + ERD/Wireframe B&W`, jadwal 6 bln, jobdesk tetap, & RAB 2 fase. Menunggu TTD basah PBB 1 & logbook sebelum `10 Des 2026`. |
| [`CD1_Revisi_Kebun_Kecil.pdf`](../dokumen/draf/revisi_cd1_cd2_kebun_kecil/CD1_Revisi_Kebun_Kecil.pdf) · ([DOCX](../dokumen/draf/revisi_cd1_cd2_kebun_kecil/CD1_Revisi_Kebun_Kecil.docx)) | **Draf Revisi `CD-1` (`30 Nov 2026`, `18 hlm`, Rev `03`) — Selaras `Kebun Kecil` + Arsip `Kebun Besar` + `27` Rujukan IEEE** | Disimpan di folder baru (`dokumen/draf/revisi_cd1_cd2_kebun_kecil/`) agar Final ACC tetap utuh; memuat data historis `Kebun Besar` (`160` pohon sensus, `4` pekerja `Rp400 rb`), `5` alasan pindah ke `Kebun Kecil` (`±471 m²`, `72–73` pohon, `Zona Uji 1` `46/100/250/210 cm`), analisis ekonomi ganda, `Tabel Kompleksitas`, solusi eksisting + `SWOT`, netral solusi. |
| [`CD2_Revisi_Kebun_Kecil.pdf`](../dokumen/draf/revisi_cd1_cd2_kebun_kecil/CD2_Revisi_Kebun_Kecil.pdf) · ([DOCX](../dokumen/draf/revisi_cd1_cd2_kebun_kecil/CD2_Revisi_Kebun_Kecil.docx)) | **Draf Revisi `CD-2` (`30 Nov 2026`, `18 hlm`, Rev `01`) — Selaras `CD-3 Full` (`C-01..C-05`, `S-01..S-16`) + `28` Rujukan IEEE** | Disimpan di folder baru (`dokumen/draf/revisi_cd1_cd2_kebun_kecil/`) tanpa menimpa Final ACC; tetap *solution-agnostic*, memperbarui `C-01..C-03` (PLN hibrida, sumur bor 2 inci dua jalur, `Zona Uji 1` + `4` kontrol), `S-01..S-14`, `S-15 (KAL)`, `S-16 (IoT)`, protokol verifikasi, serta Lampiran Audio 1/2 dan Survei `15 & 22 Nov 2026`. |

---

## 2. Status Aset Teknis & Rancangan (`22–29 November 2026`)

| No | Item & Berkas Induk | Status (`29 Nov 2026`) | Keterangan Singkat |
|---:|---|---|---|
| 1 | **Transisi `Kebun Besar → Kebun Kecil`** ([`README_TRANSISI...`](../catatan/README_TRANSISI_KEBUN_BESAR_KE_KEBUN_KECIL_CD2_CD3.md)) | **Selesai** | Alasan pindah lokasi, perbandingan 2 kebun, & matriks jembatan `CD-2 → CD-3`. |
| 2 | **Data Terukur `Kebun Kecil` & Denah 2D** ([`DATA_KEBUN_KECIL...`](../catatan/DATA_KEBUN_KECIL_DAN_ZONA_4_POHON.md) · [`denah_kebun_kecil_2d.png`](../catatan/denah_kebun_kecil_2d.png)) | **Selesai (Sumur `12 m`, Air Jernih)** | `4` pohon `16 bln` (`46/100/250/210 cm`), jarak keliling `10,30 m`, jalur siku sumur `16,20 m`, kalibrasi drone `~471 m²`. Sumur bor `12 m`, air jernih + tetap pakai *disc filter* `120–150 mesh` (`H_statis` desain `9,0 m`). |
| 3 | **Pembagian Jobdesk Tetap Tim** ([`Pembagian_Jobdesk_Tim_CD3_Kebun_Kecil.pdf`](../catatan/Pembagian_Jobdesk_Tim_CD3_Kebun_Kecil.pdf)) | **Terkunci** | Pembagian tegas **Anggota 1 (`Ariq` — Elektrikal/Sensor/Testing)**, **Anggota 2 (`Daffa` — Desain Hardware & Konstruksi Luaran)**, dan **Anggota 3 (`Qarnie` — Software Non-OOP/IoT/DB/UI)**. |
| 4 | **3 Alternatif & Matriks Scoring** ([`README_ALTERNATIF_SOLUSI_DAN_SCORING_CD3.md`](../catatan/README_ALTERNATIF_SOLUSI_DAN_SCORING_CD3.md)) | **Terkunci (`29 Nov 2026`)** | **`Alt. 1 (FDI + Fuzzy VWC: 4,65)`** vs **`Alt. 3 (Low-Head Micro-Bubbler + Model ETc Cuaca: 4,35)`** vs **`Alt. 2 (SDI + Fuzzy VWC: 4,15)`**, `5` lapis anti-mampet, dosis adaptif `P1..P4`. |
| 5 | **Paket Hardware Lengkap (`SVG/PNG` + `.kicad_sch` + `.drawio` `1..4`)** ([`SPESIFIKASI_WIRING_PINOUT_DAN_SUMUR_BOR.md`](../catatan/SPESIFIKASI_WIRING_PINOUT_DAN_SUMUR_BOR.md) · [`DAFTAR_ALAT_DAN_RAB_CD3_KEBUN_KECIL.md`](../catatan/DAFTAR_ALAT_DAN_RAB_CD3_KEBUN_KECIL.md)) | **Selesai (`30 Nov 2026`)** | Sumur bor `12 m` 2 jalur (`SK-A/B + CV + BP`), **Pompa Semi-Jet `250 W`**, `SSR-25DA` pompa AC, zona `100% SELV 12V`, *divider* `10k/20k Ω`, `4× R_pd 1 MΩ`, `ADS1115` wajib, RAB `Paket A Rp3,90 jt` / `Paket B Rp4,51 jt`, proyeksi zonasi `73` pohon. |
| 6 | **Simulasi Excel Interaktif 6 Sheet** ([`Simulasi_Hardware_CD3_Kebun_Kecil.xlsx`](../catatan/Simulasi_Hardware_CD3_Kebun_Kecil.xlsx)) | **Selesai (`30 Nov 2026`)** | `417` rumus aktif & `5` grafik: Hazen-Williams (`TDH 23,78 m` @ `H_statis 9,0 m`, `H_max 40 m`), sensitivitas kedalaman `3–20 m`, `v_flush 0,69 m/s`, *power budget* (`21,2%`), *voltage drop* (`AC 0,28%` vs `DC 81,0%`), komparasi `TCO`, *payback* `7,4 bln`, & `Scoring 4,65/4,35/4,15`. |
| 7 | **Paket Software Non-OOP, ERD, UI, & IoT** ([`SPESIFIKASI_SOFTWARE_DFD_ERD_UI_CD3.md`](../catatan/SPESIFIKASI_SOFTWARE_DFD_ERD_UI_CD3.md) · [`RENCANA_ARSITEKTUR_IOT_DAN_DASHBOARD-garnie.md`](../catatan/RENCANA_ARSITEKTUR_IOT_DAN_DASHBOARD-garnie.md)) | **Selesai (`29 Nov 2026`)** | `DFD Level 0 & 1` seimbang (`5.0/D3 → 3.0 → 1.0/2.0`), `7` tabel `3NF + ERD` (`Pilihan A END_FLUSH`), *Wireframe* UI hitam-putih Web/HP, arsitektur `MQTT QoS 1 + MicroSD + PWA`, serta `.drawio` `5..7`. |
| 8 | **Kompilasi Referensi & Agronomi** ([`Kumpulan_Referensi_Terverifikasi...md`](../sumber/referensi%20jurnal/draf/referensi_garnie_cd3/Kumpulan_Referensi_Terverifikasi_CD3_Kebun_Kecil-garnie.md) · [`Review_dan_Saran...-garnie.md`](../catatan/Review_dan_Saran_CD3_Kebun_Kecil-garnie.md)) | **Selesai (`28 Nov 2026`)** | `>20` referensi terverifikasi Crossref/OpenAlex/NCBI, kalibrasi `Duarte 2021`, agronomi *C. amblycarpa*, & identitas resmi Pembimbing 2 (`Fussy Mentari Dirgantara, S.T., M.T.`). |

---

## 3. Peta Sisa Pekerjaan Menuju `CD-3` (`Kamis, 10 Desember 2026`) Per Anggota

- **Daffa (`Anggota 2` — Desain Hardware & Konstruksi Luaran):**
  - Finalisasi ukuran dimensi dudukan katup/sensor & *bill of cuts* pipa jika diminta saat bimbingan (`catatan/editable_drawio/3..4` & `.kicad_sch`).
  - Bantu merakit bab *Arsitektur Global* + *Subbab Perancangan Hardware (Skematik/PCB, Layout Panel IP65, & Mekanik Aliran Air)* pada naskah `CD-3` final.
- **Ariq (`Anggota 1` — Elektrikal, Sensor, Testing, & Data Mentah):**
  - Verifikasi **muka air dinamis sumur bor `12 m`** saat pemompaan di `Kebun Kecil` (desain sudah dikunci pada **Pompa Semi-Jet `250 W`**, `H_statis = 9,0 m`, *disc filter* `120–150 mesh`).
  - Susun *Subbab Kelistrikan Panel, Sistem Sensor, Rencana Kalibrasi Tanah Merah (`Duarte 2021`), & Prosedur Testing* untuk `CD-3`.
- **Qarnie (`Anggota 3` — Software Non-OOP, IoT, DB, & UI):**
  - Pastikan rancangan `DFD 0/1`, `Flowchart`, `FSM 10-State`, `7 Tabel 3NF + ERD`, dan `Wireframe Low-Fidelity Hitam-Putih` (di `SPESIFIKASI_SOFTWARE_DFD_ERD_UI_CD3.md` & `RENCANA_ARSITEKTUR_IOT_DAN_DASHBOARD-garnie.md`) siap masuk *Subbab Perancangan Software & IoT* `CD-3`.
- **Tugas Bersama Menuju Tenggat `10 Desember 2026`:**
  1. Selaraskan dan rakit naskah final **`CD-3` (`CLO3-1`)** sesuai template `FTE-CD-3` dan urutan dosen (*Alternatif Solusi + Simulasi Excel Level-4 → Arsitektur Global → 3 Subsistem Anggota → Jadwal, Jobdesk, & RAB 2 Fase → >15/20 Daftar Pustaka*).
  2. Lampirkan **`Logbook Bimbingan`** (rekam jejak bimbingan Pembimbing 1 & Pembimbing 2, minimal `5×` menuju SemPro).
  3. **Wajib dapatkan tanda tangan basah Pembimbing 1 (`Dr. Agung Nugroho Jati, S.T., M.T.`)** maksimal ~1 minggu sebelum tenggat (`10 Des 2026`) agar nilai `CD-3` tidak `0`.
  4. Siapkan *slide* presentasi PTA mingguan.

---

## 4. Disiplin Kerja

- Edit naskah DOCX hanya saat pengguna memberi arahan masuk penyusunan dokumen; setiap selesai edit DOCX wajib ekspor PDF ulang dan periksa render visual setiap halaman.
- Jangan mengedit `sumber/`, `dokumen/cd1/`, `dokumen/cd2/`, `dokumen/cd3/`, maupun berkas `-garnie`.
- Periksa `git status` sebelum menyatakan kondisi sinkronisasi; `commit`/`push` hanya dilakukan atas permintaan eksplisit pengguna.
