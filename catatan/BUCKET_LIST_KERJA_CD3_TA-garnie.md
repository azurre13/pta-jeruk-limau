# Bucket List Pekerjaan Anggota 3 (`Qarnie`) — Menuju `CD-3`, `SemPro`, & `TA`

**Disusun oleh:** Muhammad Al Qarnie (`101032330043` — Software, Jaringan IoT, Basis Data, Olah Data, & Dashboard UI)  
**Tanggal:** 29 November 2026  
**Acuan Solusi *Fix*:** **Alternatif 1 (*Precision Surface Drip / FDI*)** pada `Kebun Kecil` (`1 Zona = 4 Pohon Sampel` `P1–P4` + `4` pohon kontrol `K1–K4`) — [README_ALTERNATIF_SOLUSI_DAN_SCORING_CD3.md](README_ALTERNATIF_SOLUSI_DAN_SCORING_CD3.md) · [Pembagian_Jobdesk_Tim_CD3_Kebun_Kecil.pdf](Pembagian_Jobdesk_Tim_CD3_Kebun_Kecil.pdf)

> [!IMPORTANT]
> **Jadwal Kritis Terdekat:**  
> - **Target Naskah Siap TTD Basah Pembimbing 1:** `3–4 Desember 2026` *(syarat wajib rubrik `CLO3`: tanpa tanda tangan basah PBB 1 = nilai `0`)*  
> - **Tenggat Pengumpulan `CD-3` (`CLO3 - CD3-1`):** `Kamis, 10 Desember 2026`  
> - **Tenggat `CD1–3 Gabungan` (`CLO4 - CD3-2`):** `Kamis, 7 Januari 2027` · **SemPro:** `11–16 Januari 2027`  
> - **Implementasi Fisik, *Coding*, & Uji Lapangan:** `Januari – Mei 2027`

---

## Priority 1 — Rapikan & Sinkronkan Aset Software (`29–30 Nov 2026`)

Menutup celah ketidaksinkronan antar-berkas rancangan Anda sebelum disalin ke naskah final `CD-3`:

- [x] **Putuskan & Terapkan Skema `Auto End-Flush VF` di ERD (`Pilihan A` Selesai):** `irrigation_events.tree_id` dibuat `NULL`-able (`|o`), ditambahkan `event_type ENUM('IRRIGATION','END_FLUSH')`, `UQ1(event_type, started_at)`, serta perapian penulisan `ENUM` pada [SPESIFIKASI_SOFTWARE_DFD_ERD_UI_CD3.md](SPESIFIKASI_SOFTWARE_DFD_ERD_UI_CD3.md), [6_erd_database_kebun_kecil.drawio](editable_drawio/6_erd_database_kebun_kecil.drawio), [erd_database_kebun_kecil.svg](erd_database_kebun_kecil.svg), & [erd_database_kebun_kecil.png](erd_database_kebun_kecil.png).
- [x] **Sinkronkan [RENCANA_ARSITEKTUR_IOT_DAN_DASHBOARD-garnie.md](RENCANA_ARSITEKTUR_IOT_DAN_DASHBOARD-garnie.md) dengan [SPESIFIKASI_SOFTWARE_DFD_ERD_UI_CD3.md](SPESIFIKASI_SOFTWARE_DFD_ERD_UI_CD3.md):**
  - [x] Ubah penyebutan **`6` tabel → `7` tabel `3NF`** (tambahkan tabel `users`).
  - [x] Samakan nama kunci JSON pada Kontrak MQTT (Bagian 3) dengan nama kolom resmi di ERD (`recorded_at`, `soil_temp_c`, `delivered_vol_l`, `trigger_mode`, `vwc_dry_pct`, `vwc_fc_pct`, `flush_duration_s`, `dose_min_l`/`dose_max_l`, `calib_a`/`calib_b`).
- [x] **Perbaiki Angka Contoh pada Wireframe ([7_wireframe_ui_dashboard_kebun_kecil.drawio](editable_drawio/7_wireframe_ui_dashboard_kebun_kecil.drawio) → [wireframe_ui_dashboard_kebun_kecil.png](wireframe_ui_dashboard_kebun_kecil.png)):**
  - [x] Ubah angka contoh `Ambang Kering VWC (%): [ 45,0 ]` menjadi `[ 21,0 ]` dan `% VWC` kartu `P1–P4` ke rentang realistis (`~18%–35%`) agar selaras dengan Rule Base Fuzzy (`Kering < 21%`, `Stop/FC >= 35%`).
  - [x] Ekspor ulang file `PNG` dan `SVG` setelah diedit.
- [x] **Selaraskan Teks di Diagram Blok & Flowchart ([1_diagram_blok](editable_drawio/1_diagram_blok_sistem_kebun_kecil.drawio) & [2_flowchart](editable_drawio/2_flowchart_sistem_kebun_kecil.drawio)):**
  - [x] Ganti rumus `VWC = m·ADC + c` menjadi model hiperbolik **`y = 1/(a + bx)`** (*Duarte et al., 2021*) agar konsisten dengan DFD (`Koef. a, b`) dan ERD.
  - [x] Di [diagram_blok_sistem_kebun_kecil.png](diagram_blok_sistem_kebun_kecil.png), pisahkan **`SSR-25DA` (`GPIO 26`) untuk Pompa AC `220V`** dari `Driver Relay 6-Ch` (`V1–V4, VF`) dan hapus label `opsional` pada `ADS1115`.
  - [x] Ekspor ulang file `PNG` dan `SVG` setelah diselaraskan bersama Daffa/Ariq.

---

## Priority 2 — Siapkan Bahan Porsi Anda untuk Naskah Final `CD-3` (`Subbab 1.3.4` & `1.3.5`)

Memenuhi syarat **Level-4 Rubrik `CLO3` & `CLO4`** serta larangan keras UML/OOP dari dosen pengampu ([transkrip_lengkap_mata_kuliah_capstone_design_cd3.md](../sumber/panduan/transkrip_lengkap_mata_kuliah_capstone_design_cd3.md)):

- [x] **Susun Paket Lengkap Non-OOP untuk `Subbab 1.3.4` ([DRAF_SUBBAB_1_3_4_DAN_1_3_5_CD3-garnie.md](DRAF_SUBBAB_1_3_4_DAN_1_3_5_CD3-garnie.md) — siap menggantikan bagian usang di [CD3_Draft_Kebun_Kecil.docx](../dokumen/draf/cd3_kebun_kecil/CD3_Draft_Kebun_Kecil.docx)):**
  - [x] Masukkan gambar **[DFD Level 0](dfd_level0_sistem_kebun_kecil.png)** & **[DFD Level 1](dfd_level1_sistem_kebun_kecil.png)** beserta tabel *balancing* (`4` entitas, `8` aliran) dan penjelasan alur `5.0 / D3 → 3.0 Bridge MQTT → 1.0 / 2.0`.
  - [x] Masukkan gambar **[Flowchart ISO 5807](flowchart_sistem_kebun_kecil.png)**, tabel **FSM 10-State (`S0–S9`)**, dan ***Pseudocode*** *(memakai **`[p_min_bar, p_max_bar]`**, menggantikan `Δp >= 70 kPa` / `P_BASE`)*.
  - [x] Masukkan **Tabel Spesifikasi Lengkap `7` Tabel `3NF`** (`Nama Field, Tipe Data, Panjang, Kunci, Null, Keterangan`) **sebelum** gambar **[ERD Crow's Foot](erd_database_kebun_kecil.png)** *(aturan wajib dosen kelas)*.
  - [x] Masukkan gambar **[Wireframe UI Hitam-Putih Low-Fidelity](wireframe_ui_dashboard_kebun_kecil.png)** (Web Desktop & HP Mitra) + penjelasan peran `E3` vs `E4`.
  - [x] Masukkan rancangan **Komunikasi IoT** (`Wi-Fi → Router 4G`, MQTT `QoS 1 + LWT`, & *Store-and-Forward* `MicroSD`).
- [x] **Kunci Konsistensi Angka & Pinout dengan Hardware Terbaru:**
  - [x] Samakan pinout `ESP32` pada naskah dengan [SPESIFIKASI_WIRING_PINOUT_DAN_SUMUR_BOR.md](SPESIFIKASI_WIRING_PINOUT_DAN_SUMUR_BOR.md) & [panel_irigasi_kebun_kecil.kicad_sch](editable_cad/panel_irigasi_kebun_kecil.kicad_sch) (`ADS1115 I2C`, `SSR-25DA GPIO 26`, `V1–V4 GPIO 13, 14, 25, 32`, `VF GPIO 33`, `BTN_S13 GPIO 16`, `LED GPIO 17, 2`).
  - [x] Perbarui **Rule Base / Simulasi Fuzzy** ke dosis adaptif terkunci (`P1: 3–4 L`, `P2: 8–10 L`, `P3/P4: 12–15 L`, total `39,5 L`, durasi `37,61 mnt` sesuai [Simulasi_Hardware_CD3_Kebun_Kecil.xlsx](Simulasi_Hardware_CD3_Kebun_Kecil.xlsx)).
  - [x] Perbarui **`Persamaan (1)` (`Subbab 1.3.5`)** menjadi model non-linear hiperbolik $y = \frac{1}{a+bx}$.
  - [x] Lengkapi paket porsi Anda dengan **pemetaan `D1–D4 ↔ 7 Tabel ERD`**, **`Subbab 1.3.6` (Protokol Uji `S-03, S-05, S-13, KAL, IoT`)**, **`Subbab 1.3.7` (Daftar Software RDBMS + Draw.io)**, **pembaruan Jobdesk/RAB (`1.4.2 & 1.4.3`)**, serta **Daftar Pustaka IEEE (`[15]..[25]`)** di [DRAF_SUBBAB_1_3_4_DAN_1_3_5_CD3-garnie.md](DRAF_SUBBAB_1_3_4_DAN_1_3_5_CD3-garnie.md).

---

## Priority 3 — Koordinasi Tim Menuju Deadline `CD-3` (`10 Desember 2026`)

- [ ] **Integrasi Naskah Final `CD-3` Bersama Daffa & Ariq (sesuai [Template FTE-CD-3](../sumber/template/FTE-CD-3%20-edited_PBD.pdf)):**
  - [ ] Isi **Pembimbing 2** di Lembar Pengesahan: **Fussy Mentari Dirgantara, S.T., M.T.** (`NIDN: 0415039501`, Kode: `FUY`), dan hapus baris kosong duplikat di tabel Daftar Revisi.
  - [ ] Pastikan naskah memuat: `Alt. 3 Low-Head Micro-Bubbler + ETc` (`4,35`), hasil Simulasi Excel (`TDH 20,78 m`, `v_flush 0,69 m/s`), skematik KiCad/layout PCB dari Daffa/Ariq, serta **`> 20` daftar pustaka terverifikasi** dari [Kumpulan_Referensi_Terverifikasi_CD3_Kebun_Kecil-garnie.md](../sumber/referensi%20jurnal/draf/referensi_garnie_cd3/Kumpulan_Referensi_Terverifikasi_CD3_Kebun_Kecil-garnie.md).
  - [ ] Pastikan penulisan jobdesk Anda di `Subbab 1.4.2` mencakup kendali `SSR-25DA`, *remote tuning*, dan olah data uji banding **`P1–P4` vs `K1–K4`**.
  - [ ] Ekspor DOCX final ke PDF dan periksa tampilan visual setiap halaman.
- [ ] **Administrasi Penggugur Nilai & Presentasi:**
  - [ ] Susun & lampirkan **Logbook Bimbingan** (Pembimbing 1 & Pembimbing 2).
  - [ ] Siapkan **Slide Presentasi Mingguan PTA** (porsi Arsitektur 4 Lapis IoT, Non-OOP DFD/ERD/Wireframe, dan batas *edge-first*).
  - [ ] Kejar **Tanda Tangan Basah Pembimbing 1 (`Dr. Agung Nugroho Jati, S.T., M.T.`)** maksimal ~1 minggu sebelum `10 Des 2026`.

---

## Priority 4 — Persiapan Lapangan, `CD1–3 Final` (`7 Jan 2027`), & *Coding* TA (`Jan–Mei 2027`)

- [ ] **Validasi Lapangan Sebelum Belanja Komponen Fase 1:**
  - [ ] Lakukan **uji kuat sinyal 4G (`RSSI/RSRP/SINR`)** berbagai operator di `Kebun Kecil` (berbarengan dengan pengukuran kedalaman muka air sumur bor oleh Ariq) untuk memilih kartu perdana IoT `Router/MiFi 4G`.
  - [ ] Kunci keputusan tim: **Paket A (`Solenoid 12V`) vs Paket B (`Motorized Ball Valve Full-Bore 12V + ADS1115`)** di [DAFTAR_ALAT_DAN_RAB_CD3_KEBUN_KECIL.md](DAFTAR_ALAT_DAN_RAB_CD3_KEBUN_KECIL.md).
- [ ] **Konsolidasi `CD1–3 Final` & Sidang SemPro (`7–16 Jan 2027`):**
  - [ ] Bantu menyelaraskan Bab 1–3 gabungan agar seluruh konteks `Kebun Kecil` (`1 Zona = 4 Pohon`), PLN/SELV, uji banding `P1–P4` vs `K1–K4`, dan IoT 4G konsisten dari awal hingga akhir (termasuk pembaruan judul jika disepakati pembimbing).
  - [ ] Siapkan jawaban pertahanan SemPro (alasan Non-OOP DFD vs UML, alasan `Wi-Fi → Router 4G`, dasar skor `1–5` di matriks scoring, dan skema tabel sebelum ERD).
- [ ] **Implementasi Perangkat Lunak & Uji Bangku (`Jan–Feb 2027`):**
  - [ ] Bangun **SQL DDL `7` tabel `3NF`** lengkap dengan `UQ1` anti-duplikasi + **Broker MQTT (`QoS 1` + LWT)** + **Worker Ingestion Backend**.
  - [ ] Bangun **Firmware `ESP32` Prosedural / Non-OOP** (*non-blocking `millis()`*, `FSM S0–S9`, `ADS1115` *moving average* `10×`, `DS18B20`, `YF-B1` *interrupt*, proteksi `[P_min, P_max]`, urutan keras *valve-before-pump* & *pump-off-before-valve*, serta *edge buffer* `MicroSD .jsonl`).
  - [ ] Bangun **Web Dashboard Responsif (*Mobile-First* / PWA)** untuk peran `MITRA (E3)` dan `PENGAMAT/ADMIN (E4)`.
- [ ] **Kalibrasi Tanah Merah, Uji Lapangan, & Olah Data TA (`Feb–Mei 2027`):**
  - [ ] Terima *raw data* gravimetri (`oven 105 °C`) dari Ariq dan *fitting* koefisien non-linear $y = 1/(a+bx)$ per sensor (`target R² >= 0,90`, `RMSE <= 2%`).
  - [ ] Uji ketahanan *store-and-forward* `MicroSD` (putus sinyal `24–72 jam` → 100% sinkron tanpa duplikat) dan uji total durasi siklus `<= 4,0 jam` (`S-03`).
  - [ ] Bersihkan *raw data* lapangan, hitung efisiensi air/OPEX vs `Alkon + 2 pekerja`, dan susun grafik evaluasi `P1–P4` vs `K1–K4` untuk naskah akhir TA.
