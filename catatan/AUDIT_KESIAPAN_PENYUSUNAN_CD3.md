# Audit Kesiapan Menyeluruh Penyusunan Dokumen `CD-3` (`Kebun Kecil` — `1 Zona = 4 Pohon`)

**Tanggal Audit:** 29 November 2026  
**Cakupan Audit:** Seluruh **507 berkas** pada repositori `pta-jeruk-limau` (konteks induk, panduan & rubrik resmi, template `FTE-CD-3`, `CD-1/CD-2 Final ACC`, draf `CD-3` v1, simulasi Excel `417` rumus, skematik KiCad, `11` gambar `PNG/SVG`, `7` berkas `.drawio`, RAB, serta pustaka jurnal & dokumentasi survei).

---

## Ringkasan Eksekutif (*Executive Verdict*)

> **STATUS: SIAP MENYUSUN NASKAH FINAL `CD-3` (~95% siap secara teknis; Langkah 1 beres `29 Nov 2026`).**  
> Seluruh pondasi akademik, desain *hardware*, simulasi matematis, pemodelan *software* Non-OOP, draf siap tempel `Subbab 1.3.4–1.3.7` (`-garnie.md`), pembagian tugas 3 anggota, serta >25 pustaka *full-text* terverifikasi sudah matang dan **seluruh 3 perbaikan teknis wajib + perapian minor di repo telah selesai**.  
> Sisa pekerjaan menuju pengumpulan **`Kamis, 10 Desember 2026`** (target siap tanda tangan **`3–4 Desember 2026`**): rakit/selaraskan `CD3_Draft_Kebun_Kecil.docx` menjadi naskah final, simpan ulang Excel di aplikasi Excel/WPS untuk isi cache `<v>`, dan lengkapi **2 kewajiban administratif** (Logbook Bimbingan terbaru + Tanda Tangan Basah Pembimbing 1).

| Pilar Kesiapan | Status | Catatan Ringkas |
|---|---|---|
| **1. Tata Kelola, Panduan, & Rubrik `CLO3/CLO4`** | **Siap (95%)** | Alur, 3 alternatif, *matrix scoring*, & aturan Non-OOP sudah patuh penuh; tinggal perjelas pengelompokan 3 subsistem anggota di `1.3.1`. |
| **2. Data Lapangan & Transisi `Kebun Besar → Kebun Kecil`** | **Siap (90%)** | Data `P1–P4` (`46/100/250/210 cm`), denah drone `~471 m²`, & jarak sumur `16,20 m` lengkap. Kedalaman air sumur bor & uji sinyal 4G masih terbuka *(wajar dimodelkan via sensitivitas Excel untuk tahap `CD-3`)*. |
| **3. Alternatif Solusi & *Design Matrix Scoring*** | **Siap (100%)** | `Alt. 1 FDI (4,65)` vs `Alt. 3 Micro-Bubbler + ETc (4,35)` vs `Alt. 2 SDI (4,15)` terkunci dengan rubrik skor `1–5` objektif & dasar ilmiah jelas. |
| **4. *Hardware*, Hidrolika, Skematik, Excel, & RAB** | **Siap (98%)** | **Selesai diperbaiki (`29 Nov`):** `simulasi_awal_cd3_kebun_kecil.png` selaras kurva dosis `3–15 L`, `ADS1115` wajib di RAB Paket A (`Rp3,59 jt`), & label `Relay Ch-1..Ch-5` di wiring sudah konsisten. Tinggal buka+`Ctrl+S` Excel di Microsoft Excel/WPS jika butuh cache nilai terisi. |
| **5. *Software* Non-OOP, IoT, Basis Data `3NF`, & UI** | **Siap (98%)** | DFD 0/1 seimbang, Flowchart, FSM `S0–S9`, Pseudocode, `7` tabel `3NF` + ERD Crow's Foot, kontrak MQTT JSON, & Wireframe hitam-putih polos siap salin-tempel. |
| **6. Referensi & Daftar Pustaka (`Target > 15`)** | **Siap Tambah (90%)** | `25` pustaka IEEE sudah tersedia (`[1]–[25]`), tinggal tambah `7` pustaka kunci untuk `Alt. 3`, `FDI vs SDI`, serta pemisahan `PUIL` & `IEC 60529` (total `~33` sumber). |
| **7. Administrasi, Pengesahan, & Logbook** | **Belum Selesai (40%)** | Pengesahan masih kosong untuk **Pembimbing 2 (`FUY`)** & **TTD basah Pembimbing 1** *(penggugur nilai = 0)*; Logbook baru ada sampai `CD-1` (`12 Okt 2026`). |

---

## 1. Audit Kepatuhan terhadap Panduan, Template `FTE-CD-3`, Rubrik, & Arahan Dosen

Acuan resmi: [Buku Panduan Capstone 2024](../sumber/panduan/bukupanduancapstone_2024signed.pdf) (`hlm. 14, 19–21`), [Template FTE-CD-3](../sumber/template/FTE-CD-3%20-edited_PBD.pdf), [Jadwal & Rubrik PTA 2627](../sumber/rubrik-jadwal/Jadwal_PTA%20--%20Rubrik%20PTA%20--%202627%20%281%29.pdf), dan [Transkrip Kuliah CD-3](../sumber/panduan/transkrip_lengkap_mata_kuliah_capstone_design_cd3.md).

| Ketentuan Resmi | Syarat Nilai Maksimal (Level 4) | Status Rancangan Tim Saat Ini (`29 Nov 2026`) |
|---|---|---|
| **Alternatif Solusi (`1.1`) & `CLO3` (`100%`)** | Minimal 3 alternatif (template) / 2 (rubrik) yang nyambung ke spesifikasi `CD-2` (`C-01..C-05`, `S-01..S-14`), membandingkan metode inti (*core method*). | **Patuh:** 3 alternatif setara dengan metode inti berbeda ([README Alternatif](README_ALTERNATIF_SOLUSI_DAN_SCORING_CD3.md)): `FDI + Fuzzy VWC` vs `SDI + Fuzzy VWC` vs `Low-Head Micro-Bubbler + Model ETc FAO-56`. Jembatan perubahan dari `CD-2` tercatat di [README Transisi](README_TRANSISI_KEBUN_BESAR_KE_KEBUN_KECIL_CD2_CD3.md). |
| **Matriks *Scoring* (`1.2`) & Simulasi Awal** | Bobot berasal dari parameter Panduan (`hlm. 20`), skor `1–5` berubrik objektif (dilarang kira-kira / "rata kanan"), dan didukung simulasi/eksperimen awal. | **Patuh:** 6 kriteria (`K1–K6`) berdasar Panduan & `S-01..S-14`, skor tidak rata kanan (`4,65` vs `4,35` vs `4,15`), dan dibuktikan lewat [Simulasi_Hardware_CD3_Kebun_Kecil.xlsx](Simulasi_Hardware_CD3_Kebun_Kecil.xlsx) (`417` rumus). |
| **Urutan `1.3`: Arsitektur Global → 3 Subsistem** | Wajib paparkan *blueprint* arsitektur utama + cara kerja umum dulu, baru uraikan subsistem masing-masing anggota (*Hardware*, *Software*, *Jaringan*). | **Sebagian Patuh:** Urutan `1.3.1–1.3.4` pada draf `25 Nov` sudah benar, tetapi saat perakitan final perlu ditegaskan pemetaan tugas `Ariq`, `Daffa`, & `Qarnie` di `1.3.1`. |
| **Larangan UML pada *Firmware* Non-OOP** | Dilarang keras memakai UML (*Class, Sequence, Activity*) bila *code* `ESP32` prosedural; wajib pakai DFD & Flowchart. | **Patuh 100%:** Seluruh rancangan memakai **DFD Level 0 & 1**, **Flowchart ISO 5807**, **FSM `S0–S9`**, dan **Pseudocode** (nol UML). |
| **Aturan Desain Database (`1.3.4`)** | Wajib tampilkan **tabel spesifikasi atribut lengkap** (*Nama Field, Tipe, Panjang, Kunci, Keterangan*) sebelum gambar ERD relasi. | **Patuh 100% (di paket baru):** [`DRAF_SUBBAB_1_3_4_DAN_1_3_5_CD3-garnie.md`](DRAF_SUBBAB_1_3_4_DAN_1_3_5_CD3-garnie.md) sudah memuat `7` tabel `3NF` (`Tabel 1.C–1.I`) sebelum gambar ERD Crow's Foot. |
| **Aturan Desain UI (`1.3.4`)** | Tahap `CD-3` masih berupa sketsa tata letak hitam-putih polos (*low-fidelity*), belum tampilan akhir berwarna. | **Patuh 100% (di paket baru):** [wireframe_ui_dashboard_kebun_kecil.png](wireframe_ui_dashboard_kebun_kecil.png) tampil hitam-putih polos untuk Web `E4` & HP `E3`. |
| **Desain *Hardware* & PCB (`1.3.2`–`1.3.3`)** | Wajib memuat gambar teknis lengkap, blok diagram, modul sistem, serta desain PCB. | **Patuh (di paket baru):** Tersedia [panel_irigasi_kebun_kecil.kicad_sch](editable_cad/panel_irigasi_kebun_kecil.kicad_sch), [skematik_wiring_panel_ip65.png](skematik_wiring_panel_ip65.png), [layout_panel_ip65_dan_pcb.png](layout_panel_ip65_dan_pcb.png), dan [skema_pipa_zona_4_pohon_teknis.png](skema_pipa_zona_4_pohon_teknis.png). |
| **Jadwal, Jobdesk, & RAB 2 Fase (`1.4`)** | Jadwal `<= 6` bulan + target luaran tiap tahap, jobdesk tetap hingga TA, serta RAB Fase 1 (pengembangan) & Fase 2 (uji) berjustifikasi. | **Patuh:** Jadwal `Des 2026–Mei 2027` (`6` bulan), jobdesk tetap terkunci di [Pembagian_Jobdesk_Tim_CD3_Kebun_Kecil.pdf](Pembagian_Jobdesk_Tim_CD3_Kebun_Kecil.pdf), & RAB 2 Fase tersedia di [DAFTAR_ALAT_DAN_RAB_CD3_KEBUN_KECIL.md](DAFTAR_ALAT_DAN_RAB_CD3_KEBUN_KECIL.md). |
| **Daftar Pustaka & Format** | Format **IEEE**, persamaan matematika bernomor, dan **`> 15` pustaka** untuk Level-4. | **Siap ditingkatkan:** Draf `25 Nov` baru `14` pustaka; tambahan paket baru membawa ke `25–33` pustaka terverifikasi. |
| **Syarat Penggugur Nilai (`Nilai = 0`) & Bimbingan** | **Tanda tangan basah Pembimbing 1** sebelum tenggat `10 Des 2026` *(disarankan ~1 minggu sebelum hari-H)* + lampiran **Logbook Bimbingan** (`>= 5×` menuju SemPro, berimbang PBB 1 & 2). | **Tindakan Wajib:** Isi identitas Pembimbing 2 (**Fussy Mentari Dirgantara, S.T., M.T.**, `NIDN: 0415039501`, Kode: `FUY`), susun logbook `CD-1/2/3`, dan kejar TTD basah **Dr. Agung Nugroho Jati, S.T., M.T.** sekitar `3–4 Desember 2026`. |

---

## 2. Audit Arah Sistem, Data Lapangan, & Batas Klaim

### A. Arah Teknis Terkunci (`26–29 November 2026`)
1. **Lokasi & Target Uji:** `Kebun Kecil` (`~471 m²`, `72–73` pohon, berpagar aman, listrik PLN tersedia), fokus purwarupa **`1 Zona = 4 Pohon Sampel` (`P1–P4`, umur `16 bln`: `46 / 100 / 250 / 210 cm`, keliling `10,30 m`)** + `4` pohon kontrol manual (`K1–K4`) sebagai pembanding uji TA.
2. **Hidrolika & Sumur Bor 2 Jalur:** `Tee PVC 2"` membagi **Jalur 1 Alkon mitra (`SK-A 2"`)** dan **Jalur 2 Sistem Kita (`SK-B 1" → Check Valve CV → Pompa Semi-Jet AC 220V 250W Non-Cast Iron → Bypass BP`)** melewati pipa induk siku `16,20 m` (jarak miring `12,27 m`) pada sumur bor `12 m` berair jernih (tetap pakai *disc filter* `120–150 mesh`). Tiap pohon memakai **`2` penetes *adjustable* permukaan (`1,5–2,0 L/mnt`)** agar selalu di atas ambang baca minimum `YF-B1` (`1,0 L/mnt`).
3. **Kelistrikan Aman (`IEC 60364-7-705:2006`):** Pompa `AC 220V` terisolasi penuh lewat **`SSR-25DA` (`GPIO 26`) + `MCB 6A / ELCB 16A`**; seluruh area kebun bekerja pada **`SELV 12V / 5V DC`** (`PSU 12V 5A`, `Relay 6-Ch + 5× 1N4007`, pembagi tegangan `10k/20k Ω` untuk `YF-B1` & tekanan `0–5 bar`, serta `ADS1115 16-bit` + `4× R_pd 1 MΩ` untuk `4×` sensor lengas tanah).
4. **Kendali Cerdas, Anti-Mampet, & IoT:** Kalibrasi hiperbolik tanah merah $y = 1/(a+bx)$ (*Duarte et al., 2021*) dengan *moving average* `10×` → Fuzzy *Pulse Drip* (`maks 5 L/putaran`, dosis adaptif **`P1: 3–4 L`, `P2: 8–10 L`, `P3/P4: 12–15 L`**) → `5` lapis anti-mampet (`Disc Filter 120–150 mesh`, `[P_min, P_max]`, `Auto End-Flush VF >= 0,6 m/s`) → *store-and-forward* `MicroSD` + `Wi-Fi → Router 4G` MQTT `QoS 1` + Web Dashboard Responsif (`E3` HP Mitra & `E4` Pengamat).

### B. Data Lapangan Terbuka & Batas Klaim
* **Data lapangan yang sudah terkonfirmasi & tersisa (`30 Nov 2026`):**
  1. **Sumur bor baru `Kebun Kecil`** terkonfirmasi memiliki **kedalaman total pengeboran `12 m`** dan **air jernih** (tetap memakai *disc filter* `120–150 mesh`); Excel Sheet `2` dikunci ke `H_statis = 9,0 m` (`TDH = 23,78 m`) dan pompa **Semi-Jet `250 W` (`H_max = 40 m`)**. Verifikasi akhir di Bulan 1 tinggal memastikan muka air dinamis.
  2. **Uji kuat sinyal 4G (`RSSI/RSRP/SINR`)** berbagai operator di panel `Kebun Kecil`.
  3. **Keputusan belanja final `Paket A` (`Solenoid 12V`) vs `Paket B` (`Motorized Ball Valve Full-Bore 12V`)**.
* **Batas klaim yang harus dijaga di naskah `CD-3`:** `10–15 L/pohon` & `10–15 kg/pohon (> 2,5 thn)` adalah patokan mitra; angka `TDH 23,78 m`, durasi `37,61 mnt`, penghematan tahunan, & *payback* `7,4 bln` adalah hasil simulasi/perhitungan skenario (belum uji lapangan); data `Kebun Besar` (`CD-1/CD-2`) & wawancara sayuran tidak dicampur ke `Kebun Kecil`.

---

## 3. Audit Detail Seluruh Resource Teknis (`Gambar`, `Skematik`, `Excel`, & `RAB`)

### A. Status 11 Gambar PNG/SVG + 7 Draw.io + KiCad + Excel

| Berkas Resource | Resolusi / Isi | Status Kesiapan | Catatan Audit |
|---|---|---|---|
| [denah_kebun_kecil_2d.png](denah_kebun_kecil_2d.png) | `2400×1530` | **Siap Pakai** | Skala drone (`~65,9 px/m`, `~471 m²`), posisi `P1–P4`, sumur, & jarak `16,20 m` / `12,27 m` akurat. |
| [diagram_blok_sistem_kebun_kecil.png](diagram_blok_sistem_kebun_kecil.png) + [`.drawio`](editable_drawio/1_diagram_blok_sistem_kebun_kecil.drawio) | `2310×1410` | **Siap Pakai** | Sudah memisah `SSR-25DA` pompa AC vs `Relay 6-Ch`, pakai $y = 1/(a+bx)$, & `ADS1115` tanpa label opsional. |
| [skema_pipa_zona_4_pohon_teknis.png](skema_pipa_zona_4_pohon_teknis.png) + [`.drawio`](editable_drawio/3_skema_pipa_2_jalur_sumur_bor.drawio) | `2430×1380` | **Siap Pakai** | Memuat sumur bor 2 jalur (`SK-A/B + CV + BP`), `2 penetes/pohon`, `Auto End-Flush VF`, & ekspansi `72–73` pohon. |
| [layout_panel_ip65_dan_pcb.png](layout_panel_ip65_dan_pcb.png) + [`.drawio`](editable_drawio/4_skematik_wiring_dan_layout_panel_ip65.drawio) | `2400×1530` | **Siap Pakai** | Tata letak ruang `AC 220V` terisolasi vs `SELV 12V/5V` + konsep PCB `100×80 mm` rapi & konsisten (`Relay Ch-1..Ch-5`). |
| [dfd_level0_sistem_kebun_kecil.png](dfd_level0_sistem_kebun_kecil.png) & [dfd_level1_sistem_kebun_kecil.png](dfd_level1_sistem_kebun_kecil.png) + [`.drawio`](editable_drawio/5_dfd_level0_dan_level1_kebun_kecil.drawio) | `2250×1230` & `2490×1590` | **Siap Pakai** | Seimbang 100% (`4` entitas, `8` aliran) dengan gerbang `5.0 / D3 → 3.0 → 1.0 / 2.0`. |
| [erd_database_kebun_kecil.png](erd_database_kebun_kecil.png) + [`.drawio`](editable_drawio/6_erd_database_kebun_kecil.drawio) | `2460×1599` | **Siap Pakai** | `7` tabel `3NF` Crow's Foot baku (`Coronel & Morris`), *Pilihan A `END_FLUSH`*, `UQ1` anti-duplikasi. |
| [flowchart_sistem_kebun_kecil.png](flowchart_sistem_kebun_kecil.png) + [`.drawio`](editable_drawio/2_flowchart_sistem_kebun_kecil.drawio) | `2310×1823` | **PNG Siap / `.drawio` Minor** | Di `.png`/`.svg` sudah benar `(3–15 L)` & `[P_min, P_max]`, tetapi di sumber `.drawio` masih tertulis `(5–15 L)` — **wajib samakan sebelum ekspor ulang**. |
| [wireframe_ui_dashboard_kebun_kecil.png](wireframe_ui_dashboard_kebun_kecil.png) + [`.drawio`](editable_drawio/7_wireframe_ui_dashboard_kebun_kecil.drawio) | `2430×1470` | **Siap (Minor Opsional)** | Sudah hitam-putih *low-fidelity*, ambang `[21,0%]`, dosis `P1–P4` benar; hanya contoh log tertulis `36,5 L` / `0,68 m/s` *(boleh disamakan ke `39,5 L` / `0,69 m/s`)*. |
| [skematik_wiring_panel_ip65.png](skematik_wiring_panel_ip65.png) + [`.drawio`](editable_drawio/4_skematik_wiring_dan_layout_panel_ip65.drawio) | `2520×1680` | **Perlu Perbaikan Kecil** | **Ada typo label di sisi kanan blok `ESP32`:** tertulis `Relay Ch-2..Ch-6` untuk `GPIO 13, 14, 25, 32, 33`, padahal kotak `MODUL RELAY 6-CH` di sebelahnya menulis `Ch-1..Ch-5` (`Ch-6: Cadangan`). |
| [simulasi_awal_cd3_kebun_kecil.png](simulasi_awal_cd3_kebun_kecil.png) | `2190×930` | **Siap Pakai (Dirender Ulang `29 Nov`)** | Sudah diperbarui ke kurva Fuzzy baru (`P1: 3–4 L`, `P2: 8–10 L`, `P3: 12–15 L`), kecepatan bilas `0,69 m/s`, *font* `Times New Roman` gaya akademik polos tanpa kode internal `[Z-16]`, dan sinkron dengan `Simulasi_Hardware_CD3_Kebun_Kecil.xlsx`. |
| [panel_irigasi_kebun_kecil.kicad_sch](editable_cad/panel_irigasi_kebun_kecil.kicad_sch) | Skematik KiCad A3 | **Siap Pakai** | Netlist, label global, pin GPIO, & komponen proteksi (`4× 1MΩ`, `2× 10k/20k Ω`, `5× 1N4007`, `470µF/100nF`) sinkron 100%. |
| [Simulasi_Hardware_CD3_Kebun_Kecil.xlsx](Simulasi_Hardware_CD3_Kebun_Kecil.xlsx) | `6` sheet, `417` rumus, `5` grafik | **Siap Pakai (Diperbarui `30 Nov`)** | Hasil verifikasi akurat untuk sumur `12 m` (`H_statis 9,0 m`) & Semi-Jet `250 W` (`TDH 23,78 m`, `v_flush 0,69 m/s`, durasi `37,61 mnt`, PSU `21,2%/14,8%`, drop AC `0,28%` vs DC `81,0%`, Paket A Tengah `Rp3,90 jt` dgn `ADS1115` wajib, ekspansi `73` pohon `Rp8,88 jt`, PP `7,4 bln`). Cache `<v>` tersimpan dari Excel. |

### B. 3 Temuan Teknis Wajib Dibereskan Sebelum Finalisasi `CD-3`
1. **Perbarui Grafik [`simulasi_awal_cd3_kebun_kecil.png`](simulasi_awal_cd3_kebun_kecil.png) *(Selesai `29 Nov 2026`)*:** Semula panel (b) masih menampilkan kurva dosis lama (`P1 ~9,75 L`), tetapi kini sudah dirender ulang bersih mengikuti kurva adaptif `3–15 L`, `v_flush = 0,69 m/s`, dan gaya akademik polos (bebas kode `[Z-16]`) untuk dipakai langsung di `CD-3` bersama grafik dari [`Simulasi_Hardware_CD3_Kebun_Kecil.xlsx`](Simulasi_Hardware_CD3_Kebun_Kecil.xlsx).
2. **Jadikan `ADS1115 (0x48)` Wajib di RAB Paket A ([`DAFTAR_ALAT_DAN_RAB_CD3_KEBUN_KECIL.md`](DAFTAR_ALAT_DAN_RAB_CD3_KEBUN_KECIL.md) & Excel Sheet `6`):** Di skematik KiCad, Wiring, Diagram Blok, & ERD, `ADS1115` sudah dipakai wajib (karena `GPIO 32` & `33` dipakai `V4` & `VF`, sehingga pin `ADC1` internal `ESP32` yang tersisa tidak cukup untuk `4` sensor lengas + `1` tekanan). Namun di RAB Paket A (item `2.5` & Excel baris `15`), `ADS1115` masih `Rp0 (opsional)`. Masukkan `Rp35.000–Rp55.000` (tengah `Rp45.000`) ke Paket A (total tengah Paket A naik tipis dari `Rp3,54 jt` menjadi `~Rp3,59 jt` — tetap lolos nyaman `<= Rp5 jt`).
3. **Samakan Label Channel Relay pada [`skematik_wiring_panel_ip65.png`](skematik_wiring_panel_ip65.png) & [`.drawio`](editable_drawio/4_skematik_wiring_dan_layout_panel_ip65.drawio):** Ubah teks di kanan blok `ESP32` dari `Relay Ch-2..Ch-6` menjadi **`Relay Ch-1..Ch-5`** (`GPIO 13, 14, 25, 32, 33`) agar konsisten dengan isi kotak `MODUL RELAY 6-CH` dan `Tabel 1.10`.

*(Plus **4 perapian minor**: ubah `(5–15 L)` → `(3–15 L)` di [`2_flowchart_sistem_kebun_kecil.drawio`](editable_drawio/2_flowchart_sistem_kebun_kecil.drawio); ubah `VWC = m·ADC + c` → $y = 1/(a+bx)$ pada item `T4` di [`DAFTAR_ALAT_DAN_RAB_CD3_KEBUN_KECIL.md`](DAFTAR_ALAT_DAN_RAB_CD3_KEBUN_KECIL.md#L124); simpan ulang [`Simulasi_Hardware_CD3_Kebun_Kecil.xlsx`](Simulasi_Hardware_CD3_Kebun_Kecil.xlsx) di Excel agar cache `<v>` terisi; serta opsional menyamakan `36,5 L` → `39,5 L` di [`7_wireframe_ui_dashboard_kebun_kecil.drawio`](editable_drawio/7_wireframe_ui_dashboard_kebun_kecil.drawio).)*

---

## 4. Audit Referensi & Daftar Pustaka (`Target > 15` Level-4)

Koleksi di [`CATALOG_REFERENSI_SOLUSI_CD3.md`](../sumber/referensi%20jurnal/draf/pustaka_cd3/CATALOG_REFERENSI_SOLUSI_CD3.md) (`28` *full-text*) dan [`Kumpulan_Referensi_Terverifikasi_CD3_Kebun_Kecil-garnie.md`](../sumber/referensi%20jurnal/draf/referensi_garnie_cd3/Kumpulan_Referensi_Terverifikasi_CD3_Kebun_Kecil-garnie.md) (`30` PDF terunduh) sudah terverifikasi dan mencukupi. Namun untuk naskah final `CD-3`:

1. **Pustaka `[1]–[14]` (`CD3_Draft_Kebun_Kecil.docx`) + `[15]–[25]` ([`DRAF_SUBBAB_1_3_4_DAN_1_3_5_CD3-garnie.md`](DRAF_SUBBAB_1_3_4_DAN_1_3_5_CD3-garnie.md)) = `25` pustaka** *(sudah melampaui `> 15` syarat Level-4)*.
2. **Tambahkan `7` pustaka kunci yang dipakai di `Alt. 3`, `FDI vs SDI`, & simulasi agar seluruh sitasi di teks memiliki nomor di Daftar Pustaka:**
   - **Waller & Yitayew (2016)** *(Bab 24 Low-Head Bubbler — dasar `Alt. 3`)*,
   - **Ogidan et al. (2023)** [`Z-08`] *(mikrokontroler + model `FAO-56` — dasar `Alt. 3`)*,
   - **Hartung & Pluschke (2018)** [`Z-21`] *(wajib kontrol meter volume, bukan *timer*)*,
   - **Lamm & Camp (2007)** *(kompleksitas/mitigasi `SDI` di tanah berpuing)*,
   - **Kadyampakeni, Morgan, & Strauss / Dewdney (UF/IFAS `CG094` & `CG009`)** *(akar serabut sitrus `0–30 cm` & busuk akar *Phytophthora*)*,
   - **Bawa et al. (2023)** [`Z-19`] *(ambang tekanan masuk lateral `> 78,45 kPa`)*,
   - **Cabia et al. (2025)** [`A-11`] *(interval log `10 mnt` & kalibrasi per unit sensor `Capacitive v1.2`)*.
3. **Rapikan entri `[13]` draf lama:** Pisahkan menjadi entri resmi **PUIL 2011 (`SNI 0225:2011`)** dan **IEC 60529 (`IP65`)**, melengkapi `[24]` **IEC 60364-7-705:2006**. Total Daftar Pustaka final menjadi **`~33` referensi IEEE terverifikasi**.

---

## 5. Peta Perakitan Naskah Final `CD-3` (Delta dari Draf `25 Nov` ke Final `10 Des`)

Acuan dasar struktur: [`CD3_Draft_Kebun_Kecil.docx`](../dokumen/draf/cd3_kebun_kecil/CD3_Draft_Kebun_Kecil.docx) (`25 Nov`, `27 hlm`) yang sudah dibangun dari template [`FTE-CD-3 -edited_PBD.docx`](../sumber/template/FTE-CD-3%20-edited_PBD.docx).

| Bagian di `CD3_Draft_Kebun_Kecil.docx` | Kondisi `25 Nov` (Lama) | Pengganti / Sumber Bahan Final (`29 Nov`) |
|---|---|---|
| **Sampul, Lembar Pengesahan, & Revisi** | Pembimbing 2 kosong; baris revisi kosong duplikat. | Isi Pembimbing 2 (**Fussy Mentari Dirgantara, S.T., M.T.**, `NIDN: 0415039501`, Kode: `FUY`), hapus baris revisi duplikat, siapkan tanggal & kolom TTD basah PBB 1. |
| **`1.1` Alternatif Solusi & `Tabel 1.1`–`1.2`** | `Alt. 3` masih *Micro-Jet*; `Tabel 1.1` pakai angka RAB lama; teks masih sebut `2–4` penetes. | Perbarui `Alt. 3` ke **`Low-Head Micro-Bubbler + Model ETc (FAO-56 / Hargreaves)`**, kunci `2` penetes/pohon (`1,5–2,0 L/mnt`) + sumur bor 2 jalur, & perbarui `Tabel 1.1` dengan angka RAB baru (`[denah_kebun_kecil_2d.png](denah_kebun_kecil_2d.png)` tetap). |
| **`1.2` Analisis, Simulasi, & `Scoring`** | `Tabel 1.5` (`TDH 19,30 m`), `Tabel 1.7` (`51,25 L / 3,72 jam`), `Gambar 1.2` usang, `Tabel 1.8` (`Alt. 3 = 3,65`). | Ambil langsung dari [`README_ALTERNATIF_SOLUSI_DAN_SCORING_CD3.md`](README_ALTERNATIF_SOLUSI_DAN_SCORING_CD3.md), [`DRAF_SUBBAB_1_3_4_DAN_1_3_5_CD3-garnie.md`](DRAF_SUBBAB_1_3_4_DAN_1_3_5_CD3-garnie.md) (`Tabel 1.7`: `39,50 L / 37,61 mnt`), & [`Simulasi_Hardware_CD3_Kebun_Kecil.xlsx`](Simulasi_Hardware_CD3_Kebun_Kecil.xlsx) (`TDH 20,78 m`, `v_flush 0,69 m/s`, `Scoring 4,65 / 4,35 / 4,15`, serta grafik Excel baru). |
| **`1.3.1` Arsitektur Global** | Sudah ada Blok Diagram & Skema Pipa lama. | Gunakan [`diagram_blok_sistem_kebun_kecil.png`](diagram_blok_sistem_kebun_kecil.png), [`skema_pipa_zona_4_pohon_teknis.png`](skema_pipa_zona_4_pohon_teknis.png), & tegaskan pembagian 3 subsistem anggota (`Ariq`, `Daffa`, `Qarnie`). |
| **`1.3.2`–`1.3.3` Hardware Elektrikal & Mekanik** | Pinout lama (`ADC` internal, pompa di Relay), daya campuran DC/AC, tanpa gambar wiring/PCB. | Gunakan netlist KiCad di [`SPESIFIKASI_WIRING_PINOUT_DAN_SUMUR_BOR.md`](SPESIFIKASI_WIRING_PINOUT_DAN_SUMUR_BOR.md) (`Tabel 1.10` baru + PSU `SELV 12V 5A` `21,2%/14,8%` + drop `AC 0,14% vs DC 40,51%`) + sisipkan [`skematik_wiring_panel_ip65.png`](skematik_wiring_panel_ip65.png) *(setelah perbaikan `Ch-1..Ch-5`)* & [`layout_panel_ip65_dan_pcb.png`](layout_panel_ip65_dan_pcb.png). |
| **`1.3.4`–`1.3.7` Software Non-OOP, Rumus, Uji, & Tools** | Tanpa DFD, ERD, & Wireframe; DB lama `5` tabel; `Pers. (1)` linear; sebut *"Time-Series"*. | **Salin-tempel langsung** dari [`DRAF_SUBBAB_1_3_4_DAN_1_3_5_CD3-garnie.md`](DRAF_SUBBAB_1_3_4_DAN_1_3_5_CD3-garnie.md) lengkap dengan [`dfd_level0_sistem_kebun_kecil.png`](dfd_level0_sistem_kebun_kecil.png), [`dfd_level1_sistem_kebun_kecil.png`](dfd_level1_sistem_kebun_kecil.png), [`flowchart_sistem_kebun_kecil.png`](flowchart_sistem_kebun_kecil.png), [`erd_database_kebun_kecil.png`](erd_database_kebun_kecil.png), & [`wireframe_ui_dashboard_kebun_kecil.png`](wireframe_ui_dashboard_kebun_kecil.png). |
| **`1.4.1`–`1.4.3` Jadwal, Jobdesk, & RAB** | Jobdesk `Qarnie` & item `2.7` masih generik; `Tabel 1.19` RAB versi lama. | Perbarui `1.4.2` & item `2.7` sesuai [`DRAF_SUBBAB_1_3_4_DAN_1_3_5_CD3-garnie.md`](DRAF_SUBBAB_1_3_4_DAN_1_3_5_CD3-garnie.md), serta perbarui `Tabel 1.19` dari [`DAFTAR_ALAT_DAN_RAB_CD3_KEBUN_KECIL.md`](DAFTAR_ALAT_DAN_RAB_CD3_KEBUN_KECIL.md) & Excel Sheet `6` *(plus `ADS1115` wajib di Paket A)*. |
| **Daftar Pustaka & Lampiran Logbook** | `14` pustaka; tanpa lampiran logbook terbaru. | Gabungkan `[1]..[14]` + `[15]..[25]` + `7` pustaka tambahan + pemisahan `PUIL/IEC 60529` (`~33` pustaka), lalu lampirkan **Logbook Bimbingan (`CD-1`, `CD-2`, `CD-3`)**. |

---

## 6. Rencana Eksekusi Praktis Menuju `10 Desember 2026`

- [x] **Langkah 1 — Bereskan 3 Perbaikan Teknis + Perapian Minor (`Selesai 29 Nov 2026`):**
  1. `ADS1115` dijadikan item wajib di [`DAFTAR_ALAT_DAN_RAB_CD3_KEBUN_KECIL.md`](DAFTAR_ALAT_DAN_RAB_CD3_KEBUN_KECIL.md) & Sheet `6` [`Simulasi_Hardware_CD3_Kebun_Kecil.xlsx`](Simulasi_Hardware_CD3_Kebun_Kecil.xlsx) (`Paket A Tengah Rp3,59 jt`, `73` pohon `Rp8,57 jt`, `PP ~7,1 bln`; tinggal buka+`Ctrl+S` di Excel/WPS untuk isi cache `<v>`).
  2. Label `Relay Ch-1..Ch-5` pada [`skematik_wiring_panel_ip65.svg`](skematik_wiring_panel_ip65.svg)/`.png`, `(3–15 L)` pada [`2_flowchart_sistem_kebun_kecil.drawio`](editable_drawio/2_flowchart_sistem_kebun_kecil.drawio), serta `39,5 L` & `0,69 m/s` pada [`wireframe_ui_dashboard_kebun_kecil.png`](wireframe_ui_dashboard_kebun_kecil.png) & `.drawio` sudah diselaraskan.
  3. Grafik [`simulasi_awal_cd3_kebun_kecil.png`](simulasi_awal_cd3_kebun_kecil.png) sudah dirender ulang sesuai kurva adaptif `3–15 L` & `TDH 20,78 m`, dan item `T4` RAB diperbarui ke $y = 1/(a + b \cdot \overline{ADC})$.
- [ ] **Langkah 2 — Rakit & Audit Visual Naskah Final `CD-3` (`2–3 Des 2026`):**
  1. Perbarui [`CD3_Draft_Kebun_Kecil.docx`](../dokumen/draf/cd3_kebun_kecil/CD3_Draft_Kebun_Kecil.docx) mengikuti peta Bagian 5 (atau salin ke versi baru sesuai kesepakatan tim).
  2. Ekspor DOCX → PDF dan periksa tampilan visual setiap halaman (tidak ada tabel terpotong, gambar buram, atau penomoran lompat).
- [ ] **Langkah 3 — Kejar Logbook & Tanda Tangan Basah (`Target 3–4 Des 2026`, Paling Lambat Sebelum `10 Des`):**
  1. Susun & lampirkan rekap **Logbook Bimbingan** Pembimbing 1 & Pembimbing 2 (mulai dari [`LOGBOOK1`](../dokumen/draf/cd1/LOGBOOK1%20Catatan%20Diskusi%20Pembimbing.docx)).
  2. Cetak lembar pengesahan dan dapatkan **tanda tangan basah Pembimbing 1 (`Dr. Agung Nugroho Jati, S.T., M.T.`)** untuk menghindari nilai `0`.
- [ ] **Langkah 4 — Validasi Lapangan Bulan 1 & Kebersihan Git (`Pasca-CD-3` / Menuju `7 Jan 2027`):**
  1. Ukur **kedalaman muka air statis sumur bor** (`H_statis` Excel) dan **kuat sinyal 4G** di `Kebun Kecil`, lalu kunci `Paket A` vs `Paket B`.
  2. Rapikan commit berkas `-garnie.md` dan laporan audit ini di Git atas persetujuan tim.
