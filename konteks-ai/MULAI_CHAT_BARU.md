# Melanjutkan Proyek Ini di Chat Baru / AI Lain (Untuk Seluruh Tim)

**Diperbarui: 29 November 2026.** Cukup buka folder proyek (`C:/Users/daffa/Documents/pta-jeruk-limau` atau `D:/UserData/Documents/pta-jeruk-limau`), lalu pilih **jalur bacaan** atau **prompt siap pakai** sesuai peran kamu (`Daffa`, `Ariq`, `Qarnie`, atau `Tim Bersama`). AI tidak perlu diberi penjelasan ulang dari awal.

---

## 1. Urutan Baca Wajib (Hemat Konteks, Sesuai Peran)

### A. Inti Bersama (Wajib Dibaca di Semua Chat Baru — `6` Berkas)
1. [`AGENTS.md`](../AGENTS.md) *(aturan kerja, pembimbing 1 & 2, pembagian jobdesk, dan ringkasan `29 Nov`)*
2. [`konteks-ai/KONTEKS_PROYEK.md`](KONTEKS_PROYEK.md) *(data 2 kebun, batasan `CD-1/CD-2`, keputusan teknis `26–29 Nov`, & batas uji 4 pohon)*
3. [`konteks-ai/STATUS_DAN_TINDAK_LANJUT.md`](STATUS_DAN_TINDAK_LANJUT.md) *(status aset selesai & sisa pekerjaan per anggota menuju `10 Des 2026`)*
4. [`catatan/README_TRANSISI_KEBUN_BESAR_KE_KEBUN_KECIL_CD2_CD3.md`](../catatan/README_TRANSISI_KEBUN_BESAR_KE_KEBUN_KECIL_CD2_CD3.md) *(alasan pindah lokasi & matriks jembatan `CD-2 → CD-3`)*
5. [`catatan/README_ALTERNATIF_SOLUSI_DAN_SCORING_CD3.md`](../catatan/README_ALTERNATIF_SOLUSI_DAN_SCORING_CD3.md) *(sumber kebenaran `3` alternatif metode berbeda: `FDI 4,65` vs `Micro-Bubbler+ETc 4,35` vs `SDI 4,15`)*
6. [`catatan/Pembagian_Jobdesk_Tim_CD3_Kebun_Kecil.pdf`](../catatan/Pembagian_Jobdesk_Tim_CD3_Kebun_Kecil.pdf) *(batas tugas tetap `Ariq`, `Daffa`, dan `Qarnie`)*

### B. Bacaan Tambahan Khusus Porsi *Hardware* (`Daffa` & `Ariq`)
- [`catatan/DATA_KEBUN_KECIL_DAN_ZONA_4_POHON.md`](../catatan/DATA_KEBUN_KECIL_DAN_ZONA_4_POHON.md) & [`catatan/denah_kebun_kecil_2d.png`](../catatan/denah_kebun_kecil_2d.png) *(ukuran lapangan `P1–P4` & jarak sumur `16,20 m`)*
- [`catatan/SPESIFIKASI_WIRING_PINOUT_DAN_SUMUR_BOR.md`](../catatan/SPESIFIKASI_WIRING_PINOUT_DAN_SUMUR_BOR.md) *(netlist pin `ESP32`, cabang sumur bor 2 jalur `SK-A/B+CV+BP`, `SSR-25DA`, cara edit KiCad & Draw.io)*
- [`catatan/DAFTAR_ALAT_DAN_RAB_CD3_KEBUN_KECIL.md`](../catatan/DAFTAR_ALAT_DAN_RAB_CD3_KEBUN_KECIL.md) *(RAB 2 fase Paket A/B + proyeksi zonasi `73` pohon)*
- [`catatan/Simulasi_Hardware_CD3_Kebun_Kecil.xlsx`](../catatan/Simulasi_Hardware_CD3_Kebun_Kecil.xlsx) *(Excel 6 sheet berumus aktif: Hazen-Williams, sensitivitas sumur `3–20 m`, daya PSU, *voltage drop*, komparasi 3 alternatif, matriks scoring, & RAB)*

### C. Bacaan Tambahan Khusus Porsi *Software, IoT, DB, & UI* (`Qarnie`)
- [`catatan/RENCANA_ARSITEKTUR_IOT_DAN_DASHBOARD-garnie.md`](../catatan/RENCANA_ARSITEKTUR_IOT_DAN_DASHBOARD-garnie.md) *(arsitektur 4 lapis, MQTT `QoS 1`, `MicroSD`, Web PWA, & sinkronisasi FSM)*
- [`catatan/SPESIFIKASI_SOFTWARE_DFD_ERD_UI_CD3.md`](../catatan/SPESIFIKASI_SOFTWARE_DFD_ERD_UI_CD3.md) *(DFD 0/1 seimbang `5.0/D3 → 3.0 → 1.0/2.0`, spesifikasi 7 tabel `3NF + ERD`, & ringkasan Wireframe UI)*
- [`catatan/Review_dan_Saran_CD3_Kebun_Kecil-garnie.md`](../catatan/Review_dan_Saran_CD3_Kebun_Kecil-garnie.md) & [`sumber/referensi jurnal/draf/referensi_garnie_cd3/Kumpulan_Referensi_Terverifikasi_CD3_Kebun_Kecil-garnie.md`](../sumber/referensi%20jurnal/draf/referensi_garnie_cd3/Kumpulan_Referensi_Terverifikasi_CD3_Kebun_Kecil-garnie.md)

### D. Bacaan Pendamping (Hanya Jika Diperlukan)
- Jika menyusun naskah DOCX final `CD-3` / `CD1–3`: [`CD-2 Final ACC`](../dokumen/cd2/CD%202%20-%20ANALISIS%20PERMASALAHAN%20PENYIRAMAN%20MANUAL%20PADA%20KEBUN%20JERUK%20LIMAU%20DI%20CIBERES%20SUBANG.pdf), [`Buku Panduan Capstone 2024`](../sumber/panduan/bukupanduancapstone_2024signed.pdf), [`Transkrip Kuliah CD-3`](../sumber/panduan/transkrip_lengkap_mata_kuliah_capstone_design_cd3.md), template di `sumber/template/`, & [`Jadwal_PTA`](../sumber/rubrik-jadwal/Jadwal_PTA%20--%20Rubrik%20PTA%20--%202627%20%281%29.pdf).
- Jika butuh transkrip wawancara mitra atau kajian lama pompa: [`catatan/DATA_MITRA_LENGKAP.md`](../catatan/DATA_MITRA_LENGKAP.md) & [`catatan/KAJIAN_SUMBER_AIR_IRIGASI_DAN_POMPA.md`](../catatan/KAJIAN_SUMBER_AIR_IRIGASI_DAN_POMPA.md).

---

## 2. Prompt Siap Copy-Paste untuk Memulai Chat Baru

### Prompt A — Tim Bersama: Merakit & Menyelaraskan Naskah Final `CD-3` (`10 Des 2026`)
> Baca konteks proyek `29 Nov 2026` di `AGENTS.md`, `konteks-ai/KONTEKS_PROYEK.md`, `konteks-ai/STATUS_DAN_TINDAK_LANJUT.md`, `catatan/README_TRANSISI_KEBUN_BESAR_KE_KEBUN_KECIL_CD2_CD3.md`, `catatan/README_ALTERNATIF_SOLUSI_DAN_SCORING_CD3.md`, dan `catatan/Pembagian_Jobdesk_Tim_CD3_Kebun_Kecil.pdf`. Sekarang kita masuk penyusunan/penyelarasan naskah final **`CD-3` (`tenggat 10 Des 2026`)** berbasis `Kebun Kecil` (`1 Zona = 4 Pohon Sampel`). Gunakan arsitektur terkini (`Alt. 1 FDI 4,65` vs `Alt. 3 Micro-Bubbler+ETc 4,35` vs `Alt. 2 SDI 4,15`, Pembimbing 2 `Fussy Mentari Dirgantara, S.T., M.T.`, simulasi Excel, paket hardware, dan paket software Non-OOP), patuhi urutan dosen (*Alternatif + Simulasi → Arsitektur Global → 3 Subsistem Anggota*), dan pakai template resmi `FTE-CD-3` di `sumber/template/`.

### Prompt B — Khusus Porsi *Hardware* (`Daffa` / `Ariq`)
> Baca `AGENTS.md`, `konteks-ai/KONTEKS_PROYEK.md`, `catatan/Pembagian_Jobdesk_Tim_CD3_Kebun_Kecil.pdf`, `catatan/SPESIFIKASI_WIRING_PINOUT_DAN_SUMUR_BOR.md`, `catatan/DAFTAR_ALAT_DAN_RAB_CD3_KEBUN_KECIL.md`, dan `catatan/Simulasi_Hardware_CD3_Kebun_Kecil.xlsx`. Saya mengerjakan porsi **Hardware** (*desain mekanik/PCB/panel IP65, kelistrikan SELV, sensor tanah, pompa sumur bor 2 jalur*). Berikut data terbaru / tugas saya: [tulis tugas atau hasil ukur sumur di sini].

### Prompt C — Khusus Porsi *Software, IoT, Database, & Dashboard* (`Qarnie`)
> Baca `AGENTS.md`, `konteks-ai/KONTEKS_PROYEK.md`, `catatan/Pembagian_Jobdesk_Tim_CD3_Kebun_Kecil.pdf`, `catatan/RENCANA_ARSITEKTUR_IOT_DAN_DASHBOARD-garnie.md`, dan `catatan/SPESIFIKASI_SOFTWARE_DFD_ERD_UI_CD3.md`. Saya mengerjakan porsi **Software & IoT** (*firmware ESP32 Non-OOP, MQTT QoS 1 + MicroSD, ERD 7 tabel 3NF, dan Web Dashboard responsif*). Jangan ubah kesepakatan *hardware* yang sudah terkunci. Berikut tugas yang mau saya lanjutkan: [tulis tugas di sini].

---

## 3. Peta Folder & Berkas Aktif

| Lokasi dari Root Repo | Fungsi |
|---|---|
| [`dokumen/cd1/`](../dokumen/cd1/) & [`dokumen/cd2/`](../dokumen/cd2/) | **Berkas Final ACC Lama** (`CD-1` 26 hlm & `CD-2` 26 hlm — dibiarkan tetap sampai fase `CD1–3 Final` `7 Jan 2027`). |
| `dokumen/cd3/`, `dokumen/draf/cd3 garnie kebun lama/`, `cd3_daffa/` | **Draf Lama `CD-3` Tidak Terpakai** (era `Kebun Besar`). |
| [`dokumen/draf/cd3_kebun_kecil/`](../dokumen/draf/cd3_kebun_kecil/CD3_Draft_Kebun_Kecil.pdf) | **Draf Awal `CD-3` v1 (`25 Nov 2026`, `27 hlm`)**: basis awal `Kebun Kecil`, perlu diselaraskan ke hasil audit `26–29 Nov` (`PDF` & `DOCX`). |
| [`catatan/README_TRANSISI_KEBUN_BESAR_KE_KEBUN_KECIL_CD2_CD3.md`](../catatan/README_TRANSISI_KEBUN_BESAR_KE_KEBUN_KECIL_CD2_CD3.md) | **Jembatan `CD-2 → CD-3`**: alasan pindah, perbandingan 2 kebun, & matriks penyesuaian spesifikasi. |
| [`catatan/README_ALTERNATIF_SOLUSI_DAN_SCORING_CD3.md`](../catatan/README_ALTERNATIF_SOLUSI_DAN_SCORING_CD3.md) | **Sumber Kebenaran Tunggal Solusi & Scoring (`29 Nov 2026`)**: `Alt. 1 (4,65)` vs `Alt. 3 (4,35)` vs `Alt. 2 (4,15)`, `5` lapis anti-mampet, dosis adaptif, & pustaka. |
| [`catatan/Simulasi_Hardware_CD3_Kebun_Kecil.xlsx`](../catatan/Simulasi_Hardware_CD3_Kebun_Kecil.xlsx) | **Excel Simulasi Interaktif (`6` Sheet, `417` Rumus, `5` Grafik)**: hidrolika, sensitivitas sumur, *power budget*, *voltage drop*, komparasi, scoring, & RAB. |
| [`catatan/SPESIFIKASI_WIRING_PINOUT_DAN_SUMUR_BOR.md`](../catatan/SPESIFIKASI_WIRING_PINOUT_DAN_SUMUR_BOR.md) & [`catatan/DAFTAR_ALAT_DAN_RAB_CD3_KEBUN_KECIL.md`](../catatan/DAFTAR_ALAT_DAN_RAB_CD3_KEBUN_KECIL.md) | **Paket Teknis Hardware**: netlist pin `ESP32`, sumur 2 jalur `SK-A/B+CV+BP`, `SSR-25DA`, RAB Fase 1 (`Paket A/B`), Fase 2, & ekspansi `73` pohon. |
| [`catatan/editable_cad/panel_irigasi_kebun_kecil.kicad_sch`](../catatan/editable_cad/panel_irigasi_kebun_kecil.kicad_sch) | **Skematik KiCad Editable** (`ESP32`, `ADS1115`, `RTC`, `MicroSD`, `SSR-25DA`, `Relay 6-Ch`, komponen proteksi). |
| [`catatan/editable_drawio/`](../catatan/editable_drawio/) | **7 Berkas `.drawio` Siap Edit** (`1` Diagram Blok, `2` Flowchart, `3` Pipa 2 Jalur, `4` Wiring & Layout Panel, `5` DFD 0/1, `6` ERD 3NF, `7` Wireframe UI). |
| [`catatan/SPESIFIKASI_SOFTWARE_DFD_ERD_UI_CD3.md`](../catatan/SPESIFIKASI_SOFTWARE_DFD_ERD_UI_CD3.md) & [`catatan/RENCANA_ARSITEKTUR_IOT_DAN_DASHBOARD-garnie.md`](../catatan/RENCANA_ARSITEKTUR_IOT_DAN_DASHBOARD-garnie.md) | **Paket Teknis Software Non-OOP & IoT**: balancing DFD 0/1, kamus data 7 tabel `3NF + ERD`, Wireframe UI hitam-putih, MQTT `QoS 1`, & Web PWA. |
| [`catatan/DATA_KEBUN_KECIL_DAN_ZONA_4_POHON.md`](../catatan/DATA_KEBUN_KECIL_DAN_ZONA_4_POHON.md) & [`catatan/denah_kebun_kecil_2d.png`](../catatan/denah_kebun_kecil_2d.png) | **Induk Data `Kebun Kecil`**: `4` pohon `16 bln`, keliling `10,30 m`, jalur sumur `16,20 m`, & denah drone `~471 m²`. |
| [`catatan/Pembagian_Jobdesk_Tim_CD3_Kebun_Kecil.pdf`](../catatan/Pembagian_Jobdesk_Tim_CD3_Kebun_Kecil.pdf) | **Jobdesk Tetap Tim** (`Ariq`, `Daffa`, `Qarnie`) & batas kerja komponen yang sama. |
| [`catatan/HASIL_SURVEI_CIBERES_15_NOV_2026.md`](../catatan/HASIL_SURVEI_CIBERES_15_NOV_2026.md) & [`catatan/DATA_MITRA_LENGKAP.md`](../catatan/DATA_MITRA_LENGKAP.md) | Histori survei `15 Nov` & kamus data mitra / transkrip lengkap Audio 1/2 + sayuran *(terpisah dari kebun jeruk)*. |
| `sumber/` & `work/` | Bahan sumber asli + referensi jurnal terverifikasi + skrip/berkas sementara (`work/` diabaikan Git). |

---

## Jika Chat Hanya Menerima Lampiran File
Lampirkan **`AGENTS.md`**, **`konteks-ai/KONTEKS_PROYEK.md`**, **`konteks-ai/STATUS_DAN_TINDAK_LANJUT.md`**, **`catatan/README_ALTERNATIF_SOLUSI_DAN_SCORING_CD3.md`**, dan file spesifikasi sesuai peran kamu (**Hardware:** `SPESIFIKASI_WIRING_PINOUT_DAN_SUMUR_BOR.md` + `Simulasi_Hardware_CD3_Kebun_Kecil.xlsx`; **Software:** `SPESIFIKASI_SOFTWARE_DFD_ERD_UI_CD3.md` + `RENCANA_ARSITEKTUR_IOT_DAN_DASHBOARD-garnie.md`).
