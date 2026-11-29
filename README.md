# PTA Kebun Jeruk Limau

**Tanggal Pembaruan:** 29 November 2026  
Repositori dokumentasi proyek capstone S1 Teknik Komputer Universitas Telkom untuk kebun jeruk limau di Ciberes, Kabupaten Subang, Jawa Barat. Fokus awal proyek pada **`Kebun Besar`** (`CD-1` & `CD-2`) kemudian disesuaikan pasca-survei menjadi fokus prototipe pada **`Kebun Kecil` (`1 Zona = 4 Pohon Sampel`)** sambil mempertahankan seluruh arsip data `Kebun Besar` sebagai jejak perubahan.

**Pemilik repositori:** azurre13  
**Status Saat Ini (`29 Nov 2026`):** **`CD-1` (26 hlm) & `CD-2` (26 hlm) Final ACC** disimpan utuh di [`dokumen/cd1/`](dokumen/cd1/) dan [`dokumen/cd2/`](dokumen/cd2/). Seluruh perancangan teknis **`CD-3` berbasis `Kebun Kecil`** sudah selaras dan terkunci lintas tim (`Daffa, Ariq, Qarnie`): **`3` Alternatif Solusi tervalidasi (`FDI: 4,65` vs `Micro-Bubbler + ETc: 4,35` vs `SDI: 4,15`)**, paket **Hardware** (Sumur Bor 2 Jalur, `SSR-25DA`, `SELV 12V`, `.kicad_sch`, Draw.io `1..4`, RAB `Paket A/B <= Rp5 jt`, dan **Simulasi Excel 6 Sheet**), paket **Software Non-OOP** (`DFD 0/1` seimbang, `ERD 3NF 7 Tabel`, `Wireframe UI Web/HP`, Draw.io `5..7`, & rencana MQTT/PWA), serta **`>20` referensi terverifikasi**. Langkah berikutnya: pengukuran kedalaman sumur bor aktual, perakitan naskah final **`CD-3` (`tenggat Kamis, 10 Des 2026` + tanda tangan basah Pembimbing 1)**, lalu penggabungan **`CD1–3 Final`** untuk **SemPro (`7 Jan 2027`)**.

## Membuka di Antigravity atau AI lain

Buka folder proyek (`C:/Users/daffa/Documents/pta-jeruk-limau` atau `D:/UserData/Documents/pta-jeruk-limau`). `AGENTS.md` menyimpan aturan dan konteks induk; `GEMINI.md` menjadi pintu masuk Antigravity/Gemini. **Baik Daffa, Ariq, maupun Qarnie** cukup membuka [panduan chat baru (`MULAI_CHAT_BARU.md`)](konteks-ai/MULAI_CHAT_BARU.md) dan menyalin *prompt* siap pakai sesuai bagian masing-masing.

## Berkas utama

- **Dokumen Akademik & Transisi:**
  - [CD-1 Final ACC (PDF, 26 halaman)](dokumen/cd1/CD%201%20-%20ANALISIS%20PERMASALAHAN%20PENYIRAMAN%20MANUAL%20PADA%20KEBUN%20JERUK%20LIMAU%20DI%20CIBERES%20SUBANG.pdf)
  - [CD-2 Final ACC (PDF, 26 halaman)](dokumen/cd2/CD%202%20-%20ANALISIS%20PERMASALAHAN%20PENYIRAMAN%20MANUAL%20PADA%20KEBUN%20JERUK%20LIMAU%20DI%20CIBERES%20SUBANG.pdf)
  - [Draft Awal CD-3 Kebun Kecil — Versi 1 (25 Nov, belum memuat audit 26–29 Nov) (PDF)](dokumen/draf/cd3_kebun_kecil/CD3_Draft_Kebun_Kecil.pdf) · ([DOCX](dokumen/draf/cd3_kebun_kecil/CD3_Draft_Kebun_Kecil.docx))
  - [README Transisi & Perbandingan Kebun Besar vs Kebun Kecil](catatan/README_TRANSISI_KEBUN_BESAR_KE_KEBUN_KECIL_CD2_CD3.md)
  - [Pembagian Jobdesk Tetap Tim CD-3 (PDF)](catatan/Pembagian_Jobdesk_Tim_CD3_Kebun_Kecil.pdf)
- **Alternatif Solusi, Data Kebun Kecil, & Simulasi Hardware:**
  - [README Alternatif Solusi, Anti-Mampet, & Design Matrix Scoring CD-3 (Terkunci)](catatan/README_ALTERNATIF_SOLUSI_DAN_SCORING_CD3.md)
  - [Simulasi Excel Interaktif Hardware, Hidrolika, Daya, Komparasi, & RAB (XLSX)](catatan/Simulasi_Hardware_CD3_Kebun_Kecil.xlsx)
  - [Data Kebun Kecil & Zona Uji 1 (4 Pohon Sampel) + Skala Drone](catatan/DATA_KEBUN_KECIL_DAN_ZONA_4_POHON.md) · [Denah 2D (PNG)](catatan/denah_kebun_kecil_2d.png)
  - [Skema Pemipaan 2 Jalur Sumur Bor & Ekspansi (PNG)](catatan/skema_pipa_zona_4_pohon_teknis.png) · [Skematik Wiring Panel IP65 (PNG)](catatan/skematik_wiring_panel_ip65.png) · [Layout Panel & PCB (PNG)](catatan/layout_panel_ip65_dan_pcb.png)
  - [Spesifikasi Pinout ESP32, Sumur Bor, & Cara Edit Draw.io/KiCad](catatan/SPESIFIKASI_WIRING_PINOUT_DAN_SUMUR_BOR.md) · [File Skematik KiCad](catatan/editable_cad/panel_irigasi_kebun_kecil.kicad_sch)
  - [Daftar Alat, Bahan, & RAB 2 Fase + Proyeksi 73 Pohon](catatan/DAFTAR_ALAT_DAN_RAB_CD3_KEBUN_KECIL.md)
- **Perancangan Software, IoT, Basis Data, & UI (Non-OOP):**
  - [Rencana Arsitektur IoT & Dashboard (`-garnie`)](catatan/RENCANA_ARSITEKTUR_IOT_DAN_DASHBOARD-garnie.md) · [Review & Saran CD-3 (`-garnie`)](catatan/Review_dan_Saran_CD3_Kebun_Kecil-garnie.md)
  - [Spesifikasi Lengkap DFD 0/1, 7 Tabel ERD 3NF, & Wireframe UI](catatan/SPESIFIKASI_SOFTWARE_DFD_ERD_UI_CD3.md)
  - [Diagram Blok (PNG)](catatan/diagram_blok_sistem_kebun_kecil.png) · [Flowchart (PNG)](catatan/flowchart_sistem_kebun_kecil.png) · [DFD Level 0 (PNG)](catatan/dfd_level0_sistem_kebun_kecil.png) · [DFD Level 1 (PNG)](catatan/dfd_level1_sistem_kebun_kecil.png) · [ERD 3NF (PNG)](catatan/erd_database_kebun_kecil.png) · [Wireframe UI (PNG)](catatan/wireframe_ui_dashboard_kebun_kecil.png)
  - [Folder Berkas Editable Draw.io (`1..7`)](catatan/editable_drawio/)
- **Konteks AI, Pustaka, & Arsip Data Mitra:**
  - [Panduan Chat Baru & Prompt Per Anggota](konteks-ai/MULAI_CHAT_BARU.md) · [Konteks Proyek Lengkap](konteks-ai/KONTEKS_PROYEK.md) · [Status & Tindak Lanjut](konteks-ai/STATUS_DAN_TINDAK_LANJUT.md)
  - [Daftar Referensi Terverifikasi (`-garnie`)](sumber/referensi%20jurnal/draf/referensi_garnie_cd3/Kumpulan_Referensi_Terverifikasi_CD3_Kebun_Kecil-garnie.md) · [Data Mitra Lengkap & Transkrip Utuh](catatan/DATA_MITRA_LENGKAP.md) · [Indeks Sumber](sumber/README.md)

## Tim & Pembimbing

| Peran / Anggota | Identitas | Akun / Fokus Pekerjaan |
|---|---|---|
| **Pembimbing 1** | **Dr. Agung Nugroho Jati, S.T., M.T.** | Pembimbing utama (wajib tanda tangan basah sebelum `10 Des 2026`) |
| **Pembimbing 2** | **Fussy Mentari Dirgantara, S.T., M.T.** | `NIDN: 0415039501` · Kode: `FUY` |
| **Anggota 1** | **Maheswara Ariq Athallah** (`101032300050`) | [@Riq-Z](https://github.com/Riq-Z) — Hardware elektrikal, sistem sensor, kalibrasi, *testing*, & data mentah |
| **Anggota 2** | **Daffa Hermansyah** (`101032330090`) | [@azurre13](https://github.com/azurre13) — Desain PCB/panel/pipa & konstruksi *hardware* luaran |
| **Anggota 3** | **Muhammad Al Qarnie** (`101032330043`) | [@Garnie104](https://github.com/Garnie104) — *Firmware* ESP32, jaringan IoT 4G/MQTT, database 3NF, olah data, & dashboard |

Lokasi mitra: **JH7H+222, Ciberes, Kabupaten Subang, Jawa Barat**.

## Melanjutkan pekerjaan

Baca [MULAI_CHAT_BARU.md](konteks-ai/MULAI_CHAT_BARU.md) sesuai bagian masing-masing. Sumber asli (`sumber/`) dan berkas rekan (`*-garnie.*`) dipertahankan apa adanya. Setelah mengedit DOCX, ekspor ulang PDF dan periksa halaman yang berubah. Tanda tangan dosen diperoleh secara basah langsung dari dosen; kolom pengesahan tidak pernah dibuat oleh AI.
