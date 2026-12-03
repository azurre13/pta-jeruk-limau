# Catatan Presentasi Lengkap Dokumen CD-3 (Kebun Kecil)

**Sumber Acuan:** [`CD3_Full_Kebun_Kecil.docx`](../dokumen/draf/cd3_kebun_kecil/CD3_Full_Kebun_Kecil.docx) (`50 halaman`, `33` rujukan IEEE)  
**Judul Proyek:** *Analisis Permasalahan Penyiraman Manual pada Kebun Jeruk Limau di Ciberes Subang* (`FTE-CD-3`)  
**Tim:** Muhammad Al Qarnie (`101032330043` / Anggota 3), Maheswara Ariq Athallah (`101032300050` / Anggota 1), Daffa Hermansyah (`101032330090` / Anggota 2)  
**Pembimbing:** Dr. Agung Nugroho Jati, S.T., M.T. (PBB 1) & Fussy Mentari Dirgantara, S.T., M.T. (PBB 2)

> **Cara pakai catatan ini:** Setiap subbab diringkas menjadi **poin inti untuk diucapkan saat presentasi** + **angka/fakta kunci** yang wajib keluar bila ditanya dosen.

---

## Ringkasan 30 Detik (Pembuka Presentasi)

- **Masalah:** Penyiraman kebun jeruk limau di Ciberes masih manual memakai pompa bensin Alkon + tenaga kerja harian (`Rp200.000/kegiatan` tiap `3–4 hari` di Kebun Kecil; tidak terukur, boros biaya, dan berisiko pada pertumbuhan pohon yang tidak merata).
- **Solusi Terpilih (Skor `4,65 / 93,0%`):** **Irigasi Tetes Permukaan (*Surface Drip*) dengan Kendali *Fuzzy Pulse Drip*** berbasis **4 sensor lengas tanah terkalibrasi non-linear**, pompa **Semi-Jet AC 220 V 250 W** terisolasi `SSR-25DA`, zona kebun **100% SELV 12 V/5 V DC**, **5 lapis anti-mampet**, dan **IoT 4G MQTT + *buffer* MicroSD**.
- **Skala Uji & Biaya:** Purwarupa **1 Zona = 4 Pohon Sampel (`P1–P4`) + 4 Kontrol (`K1–K4`)**, modal **Paket A `Rp3,90 juta`** / **Paket B `Rp4,51 juta`** (`<= Rp5 juta`), proyeksi penuh **73 pohon `Rp8,88 juta`** (`<= Rp18 juta`), perkiraan **balik modal `7,4 bulan`**.

---

## 1.1. Alternatif Usulan Solusi

### 1.1.1. Penyesuaian Lokasi Implementasi dari Kebun Besar ke Kebun Kecil
**Inti yang disampaikan:** *Kenapa pindah lokasi dari CD-1/CD-2 ke CD-3?*
- **Arsip lama tetap utuh:** Data `Kebun Besar` (`±500–600` pohon keseluruhan / `160` pohon petak 1, `Alkon 2"` + `3` parit + `4` pekerja `Rp400.000/kegiatan`) tetap disimpan di `CD-1` & `CD-2` sebagai dasar masalah awal; jembatan transisi dijelaskan di `CD-3` sebelum digabung ke `CD1–3`.
- **5 kendala fatal bila purwarupa dipasang di `Kebun Besar 1` (hasil survei `15 & 22 Nov 2026`):**
  1. Beda tinggi tebing irigasi `Δz = 4–5 m` pada jarak `10 m` (melampaui batas hisap pompa kecil).
  2. Arus saluran irigasi sangat deras saat hujan (pipa hisap berisiko hanyut).
  3. Saluran irigasi berstatus fasilitas umum (izin dudukan pompa permanen sulit).
  4. Lahan terbuka tanpa pagar & jauh dari rumah warga (rawan pencurian PLTS/baterai/sensor).
  5. Tanpa PLN → butuh PLTS mandiri (`~Rp2,02 juta` sendiri), sehingga modal 1 petak membengkak `Rp4,85–6,44 juta`.
- **Lokasi baru yang disetujui (ACC PBB 1, Dosen Pengampu, & Mitra pada `22 Nov 2026`):**
  - **Kebun Kecil (`~471 m²`, `19,3 m × 24,6 m`)** berisi **72–73 pohon** jeruk limau (*Citrus amblycarpa*), **berpagar aman**, ada **PLN resmi**, dan ada **sumur bor baru PVC 2" kedalaman bor `12 m`** berair jernih (*muka air statis desain `9,0 m`*; toren `75×75 cm` tidak dipakai).
  - Kondisi eksisting di Kebun Kecil tetap manual: **Alkon + 2 pekerja × `Rp100.000` (`Rp200.000/kegiatan`) tiap `3–4 hari`** (`~Rp18,2–24,3 juta/tahun` di luar bensin/servis), takaran `10–15 L/pohon`.
- **Data Zona Uji 1 (`4` Pohon Sampel umur `16 bulan` di tanah liat merah urugan eks-empang/sampah) + `4` Kontrol (`K1–K4`):**
  - Disparitas tinggi **5,43×**: `P1 = 46 cm` (kerdil, belum berbuah), `P2 = 100 cm` (berbuah kecil banyak), `P3 = 250 cm` (berbuah lebat), `P4 = 210 cm` (berbuah normal).
  - Keliling zona `10,30 m` (`300/210/290/230 cm`); jarak pipa siku dari sumur ke acuan `P2` = **`16,20 m`** (lurus `12,27 m`).
- **Penyesuaian spesifikasi `CD-2` ke `CD-3` (Tabel 1.1):** `C-01/S-06` PLTS → PLN AC untuk pompa (kebun tetap SELV 12 V/5 V DC); `C-03` 15–20 pohon → `4` sampel + `4` kontrol (ekspansi zonasi ke `73` pohon); `S-01` dosis adaptif (`P1: 3–4 L`, `P2: 8–10 L`, `P3/P4: 12–15 L`); tolak ukur kelulusan TA adalah **kinerja teknis irigasi** (akurasi volume, `% VWC`, OPEX, anti-mampet, IoT), sedangkan tinggi/buah adalah **data diagnostik untuk mitra**.

### 1.1.2. Arsitektur Dasar Bersama pada Ketiga Alternatif Solusi
**Inti yang disampaikan:** *Supaya perbandingan 3 alternatif adil (tidak bias kualitas pompa/listrik), ketiganya memakai 4 fondasi perangkat keras yang sama:*
1. **Sumur Bor 2 Jalur + *Bypass*:** `Tee PVC 2"` membagi **Jalur 1 Alkon (`SK-A 2"`)** untuk menyiram `68–69` pohon lain dan **Jalur 2 Sistem Otomatis (`Reducer 2"→1"` → `SK-B 1"` → `Check Valve CV` → Pompa Semi-Jet AC 220 V `250 W` non-besi cor → *Bypass* `BP`)**. Fungsi `BP`: cegah *deadhead* saat hanya 1 katup terbuka & jaga debit terbaca `YF-B1` (`> 1,0 L/menit`).
2. **Pemisahan Daya AC 220 V & Zona Kebun SELV 12 V/5 V DC:** Pompa pakai AC 220 V (via `MCB 6 A`, `ELCB 16 A`, isolasi optik `SSR-25DA`, kabel `NYYHY 2×1,5 mm²`) karena pompa DC 12 V jarak `20 m` jatuh tegangannya parah (`81%`). Area kebun **100% SELV 12 V / 5 V DC** sesuai `IEC 60364-7-705:2006`, `PUIL 2011`, dan boks `IP65` (`IEC 60529`).
3. **Kendali `ESP32`, IoT 4G, & Tombol Lokal:** `ESP32 DevKit V1 (38 pin)` → Wi-Fi ke Router 4G → `MQTT QoS 1` (tembus CGNAT tanpa IP publik) + *backup* **`MicroSD 16 GB`** + **`RTC DS3231`**, tombol darurat **`S-13`** (`GPIO 16`), dan pembagi tegangan `10 kΩ / 20 kΩ` (`<= 3,33 V`).
4. **Anti-Mampet 5 Lapis:** (1) Pompa non-besi cor + *disc filter* `120–150 mesh` (`100–130 µm`), (2) katup elektrik di hilir filter, (3) deteksi *real-time* sensor tekanan `[P_min, P_maks]` + pulsa `YF-B1` (hentikan pompa jika *dry-run* `> 10 dtk` / `P < P_min`; *skip* pohon jika cabang mampet `P > P_maks`), (4) katup bilas ujung **`VF`** (`30–45 dtk`, `>= 0,60 m/s`), (5) proteksi vakum/penghalang akar (khusus jika tanam bawah tanah).

### 1.1.3. Alternatif 1: Irigasi Tetes Permukaan (*Surface Drip*) + Fuzzy Sensor Lengas Tanah
**Inti yang disampaikan:** *Penetes di permukaan tanah + kendali closed-loop dari sensor kelembapan tanah.*
- **Alasan & Fisik:** Cincin pipa PE `16 mm` di permukaan dengan **2 penetes *adjustable*/pohon** (debit total `1,80 L/menit`, `0%` percikan ke daun), mudah dicek visual tanpa menggali akar.
- **Sensor & Kendali:** **4 sensor kapasitif v1.2** (dilapisi epoksi + `4× R_pd 1 MΩ`) + **4 `DS18B20`** dibaca lewat **ADC 16-bit `ADS1115`** (karena `ADC2` ESP32 bentrok Wi-Fi & `ADC1` kurang). Kalibrasi hiperbolik tanah merah $y = 1/(a + b \cdot x)$ (`Duarte et al., 2021`, `R² = 0,96`).
- **Logika & Operasi:** Jadwal `06.30` & `16.30` cek lengas; jika `< 35% VWC`, **Fuzzy *Pulse Drip*** (maks `5,0 L/putaran`, jeda serap `15 menit`, batas dosis `P1: 3–4 L`, `P2: 8–10 L`, `P3/P4: 12–15 L`). Tanpa sensor hujan tambahan karena langsung cek VWC. Literatur: hemat `28,8%` dibanding FAO-56 (`Abdelmoneim et al., 2025`).

### 1.1.4. Alternatif 2: Irigasi Tetes Bawah Permukaan (*Subsurface Drip* / SDI) + Fuzzy Sensor Lengas
**Inti yang disampaikan:** *Sama-sama closed-loop fuzzy seperti Alt. 1, bedanya selang ditanam `15–20 cm` di bawah tanah.*
- **Alasan:** Menekan penguapan akibat terik siang Subang (`32–36 °C`) dan menekan gulma/salinitas permukaan. Literatur (`Farag et al., 2025`; `Meshram et al., 2025`): hemat air `31,58%`, WUE naik `58,87%`, hasil panen naik `8,70%`.
- **Konsekuensi Desain:** Pipa berpenghalang akar (`1,50 L/menit`) ditanam `15–20 cm` + wajib **`air-vacuum relief valve`** di titik tertinggi manifold agar lumpur tanah liat tidak tersedot balik ke lubang emiter saat pompa mati (*soil suction clogging*).
- **Kelemahan di Kebun Kecil:** Pohon sudah berumur `16 bulan` (80% akar serabut jeruk ada di `0–30 cm` menurut UF/IFAS) → menggali parit berisiko memotong akar & menyulitkan deteksi mampet.

### 1.1.5. Alternatif 3: Irigasi *Micro-Bubbler* Tekanan Rendah + Model Neraca Air (`ETc`)
**Inti yang disampaikan:** *Pembanding sejati dengan metode salur dan metode kendali yang sama sekali berbeda.*
- **Hidraulik:** *Micro-bubbler* orifis lebar **`1,5–3,0 mm`** (`2,50 L/menit` pada `0,40 bar`) mengalir lembut ke piringan tanah (*micro-basin*) bertanggul pelindung batang (anti busuk akar *Phytophthora*). Sangat tahan mampet & `0%` percikan daun (`Waller & Yitayew, 2016`).
- **Kendali:** **Tanpa 4 sensor tanah, tanpa `ADS1115`, tanpa `DS18B20`**. Diganti **1 sensor udara `SHT31`** + `RTC DS3231` memakai rumus **Hargreaves / `FAO-56` (`ETc = Kc × ET0`)** dan tetap ditakar **`YF-B1`**.
- **Kelemahan di Kebun Kecil:** Tidak membaca kelembapan tanah nyata per pohon (kurang cocok untuk investigasi kenapa `P1` kerdil), boros air jika rembesan tanah berbeda (`28,8%` lebih boros dari sensor tanah), dan piringan basah memicu gulma/butuh perawatan tanggul.

### 1.1.6. Perbandingan Teknis Ketiga Alternatif Solusi (Tabel 1.2)
**Poin ringkas perbandingan:**
- **Alt. 1 (Surface Drip + Fuzzy):** Efisiensi tinggi (`~88%`), mudah dicek visual, aman untuk akar 16 bulan, cocok untuk riset `P1–P4`, modal Paket A tengah **`Rp3,90 juta`**.
- **Alt. 2 (SDI + Fuzzy):** Efisiensi tertinggi (`~94%`), minim gulma, tetapi perlu gali akar `15–20 cm`, rawan mampet tersembunyi, modal `Rp3,5–4,9 juta` (proyeksi `73` pohon tertinggi `Rp12,38 juta`).
- **Alt. 3 (Micro-Bubbler + ETc):** Paling tahan mampet & termurah (`Rp2,6–3,9 juta`), nol rawat probe tanah, tetapi efisiensi lebih rendah (`>= 75%`), tidak ukur lengas akar nyata, perlu jaga tanggul piringan.

---

## 1.2. Analisis dan Pemilihan Solusi

### 1.2.1. Parameter Pemilihan Solusi dan Skala Penilaian
**Inti yang disampaikan:** *Penilaian mengikuti Buku Panduan Capstone Design FTE halaman 20 (tidak boleh subjektif):*
- **6 Kriteria & Bobot (Tabel 1.3):**
  - `K1` (**20%**): Efisiensi air & ketepatan dosis adaptif `3–15 L` (`S-01..S-03`)
  - `K2` (**20%**): Ketahanan sumbatan & kemudahan rawat (`S-05, S-14`)
  - `K3` (**15%**): Kemudahan pasang di tanah urugan berakar 16 bulan (`S-04, S-09`)
  - `K4` (**15%**): Pencegahan jamur daun/akar, gulma, salinitas, & proteksi pipa (`S-07, S-11`)
  - `K5` (**15%**): Kedalaman rekayasa Teknik Komputer & keadilan pembagian 3 anggota (`S-06, S-10, S-12, S-13`)
  - `K6` (**15%**): Keterjangkauan modal purwarupa (`<= Rp5 jt`) & kelayakan ekspansi 73 pohon (`S-08`)
- **Skala Objektif `1–5` (Tabel 1.4):** `5` = sangat baik didukung literatur/simulasi tanpa kendala besar, `4` = baik dengan 1 keterbatasan ringan, `3` = cukup dengan risiko teknis/agronomi, `2` = kurang/biaya tinggi/berisiko merusak tanaman, `1` = melanggar batasan kritis `CD-2`.

### 1.2.2. Pemodelan Matematis dan Hasil Simulasi Awal
**Inti yang disampaikan:** *Sebelum belanja/rakit, seluruh angka diuji di `Simulasi_Hardware_CD3_Kebun_Kecil.xlsx` (`6` sheet, `417` rumus aktif) memakai 5 persamaan utama:*
1. **Persamaan (1) — Hazen-Williams (`C = 140`) & Kecepatan Aliran:** Hitung rugi gesek pipa induk (`D_in = 16,0 mm`, `L = 16,20 m`) & lateral (`D_in = 13,6 mm`, `L = 6,50 m`) serta syarat bilas `v >= 0,60 m/s`.
   - *Hasil (Tabel 1.5):* **Alt. 1** (`Q = 1,80 L/mnt` → `TDH = 23,78 m`, sisa head `16,22 m` dari `H_max = 40 m`). **Mode Bilas `VF`** (`Q = 6,00 L/mnt` → **`v_lateral = 0,69 m/s >= 0,60 m/s`**, `TDH = 14,25 m`). Semua debit `>= 1,0 L/mnt` sehingga terbaca `YF-B1`.
2. **Persamaan (2) — Total Dynamic Head (`TDH`) & Sensitivitas Sumur Bor (Tabel 1.6):**
   - `H_statis` desain `9,0 m` + `drawdown 1,5 m` = **`10,5 m` total hisap** (masih aman `<= 11 m` batas hisap **Pompa Semi-Jet 250 W**). Jika suatu saat muka air statis turun `>= 10,0 m`, harus pindah ke *jet pump*/*submersible*.
3. **Persamaan (3) — Jatuh Tegangan Kabel (`PUIL <= 5%`) & Pembagi Tegangan (Tabel 1.7):**
   - **Pompa AC 220 V `250 W`** (`1,34 A`, kabel `20 m`, `1,5 mm²`): **drop `0,28%`** (sangat aman). Pembanding pompa DC 12 V `250 W` (`20,83 A`): **anjlok `81,0%`** (ditolak!).
   - **Beban PSU 12 V 5 A:** Siaga `8,8%`; Siram Paket A **`21,2%`** (`1,06 A`); Paket B **`14,8%`** (`0,74 A`) → aman jauh di bawah `70%`.
   - **Pembagi tegangan `10 kΩ / 20 kΩ`:** sinyal `YF-B1` (`5,0 V → 3,33 V`) & tekanan (`4,5 V → 3,00 V`) aman untuk pin ESP32 (`<= 3,60 V`).
4. **Persamaan (4) — Kalibrasi Hiperbolik & Fuzzy *Pulse Drip* (Tabel 1.8):**
   - $\theta_v = 1 / (a_i + b_i \cdot ADC_{avg})$ dan target volume adaptif.
   - Simulasi 1 siklus `4` pohon + bilas: **`39,50 L`** siram (`P1: 3,5 L`, `P2: 9,0 L`, `P3: 14,0 L`, `P4: 13,0 L`) + `4,0 L` bilas (`9` putaran), waktu alir `22,61 menit` + jeda serap `15 menit` = **`37,61 menit` (`0,63 jam <= 4 jam S-03`)**.
5. **Persamaan (5) — Proyeksi Ekonomi 73 Pohon & Balik Modal (Tabel 1.9):**
   - Ekspansi `73` pohon pakai **skema zonasi (`1` blok uji + `6` blok tambahan @ `11–12` pohon, `1` YF-B1 induk, total `10` katup via `PCF8574`, `1` sensor tanah perwakilan/blok)**:
     - **Manual eksisting:** `OPEX Rp15,43 juta/tahun`.
     - **Alt. 1 (Surface Drip):** Hemat air **`34,2%`**, modal `4` pohon **`Rp3,90 juta`**, modal `73` pohon **`Rp8,88 juta`**, OPEX **`Rp967 ribu/thn`**, hemat tahun ke-1 `Rp5,58 juta`, **balik modal `7,4 bulan`**.
     - **Alt. 2 (SDI):** Hemat air `40,2%`, modal `73` pohon `Rp12,38 juta`, **balik modal `10,4 bulan`**.
     - **Alt. 3 (Micro-Bubbler):** Hemat air `21,7%`, modal `73` pohon `Rp7,93 juta`, **balik modal `6,6 bulan`**.

### 1.2.3. Penilaian Design Matrix Scoring (Tabel 1.10 & 1.11)
**Hasil akhir terbobot (Skor Maksimal `5,00 / 100%`):**
- **Peringkat 1 (TERPILIH) — Alternatif 1 (*Surface Drip* + Fuzzy): `4,65` (`93,0%`)**
  - Rincian: `K1=4 (0,80)`, `K2=5 (1,00)`, `K3=5 (0,75)`, `K4=4 (0,60)`, `K5=5 (0,75)`, `K6=5 (0,75)`.
- **Peringkat 2 — Alternatif 3 (*Micro-Bubbler* + ETc): `4,35` (`87,0%`)**
  - Rincian: `K1=4 (0,80)`, `K2=5 (1,00)`, `K3=5 (0,75)`, `K4=3 (0,45)`, `K5=4 (0,60)`, `K6=5 (0,75)`.
- **Peringkat 3 — Alternatif 2 (*Subsurface Drip* + Fuzzy): `4,15` (`83,0%`)**
  - Rincian: `K1=5 (1,00)`, `K2=3 (0,60)`, `K3=3 (0,45)`, `K4=5 (0,75)`, `K5=5 (0,75)`, `K6=4 (0,60)`.

### 1.2.4. Pembahasan Pemilihan Solusi Terpilih
**Inti yang disampaikan:** *Kenapa bukan Alt. 2 atau Alt. 3 yang dipilih?*
- **Alasan menolak Alt. 2 (SDI):** 80% akar serabut jeruk berada di kedalaman `0–30 cm` (`UF/IFAS`) → menggali parit `15–20 cm` pada pohon 16 bulan yang sudah berbuah berisiko memutus akar (*root pruning shock*) & merontokkan buah; emiter tertanam sulit dirawat pekerja di tanah berpuing; penguapan permukaan pada Alt. 1 sudah bisa ditekan lewat jadwal pagi (`06.30`) & sore (`16.30`). (SDI hanya cocok untuk lahan tanam baru sebelum bibit ditanam).
- **Alasan menolak Alt. 3 (Micro-Bubbler + ETc):** Walau paling murah (`Rp7,93 juta`, balik modal `6,6 bulan`), kendali cuaca `FAO-56` lebih boros air `28,8%` dibanding sensor tanah (`Abdelmoneim et al., 2025`), tidak menghasilkan data lengas/suhu akar aktual untuk menjawab kasus pertumbuhan `P1–P4`, dan piringan genangan rawan gulma/busuk pangkal batang *Phytophthora* bila tanggul rusak.
- **Kesimpulan:** **Alternatif 1** paling seimbang secara hidraulika, agronomi akar dangkal, kedalaman rekayasa Teknik Komputer, dan keekonomian (`4,65 / 93,0%`).

---

## 1.3. Desain Solusi Terpilih

### 1.3.1. Arsitektur Sistem Global dan Pembagian Subsistem
**Inti yang disampaikan:** *Gambaran besar 4 blok sistem (Gambar 1.3) sebelum dipecah ke 3 anggota:*
- **4 Blok Arsitektur Global:**
  1. **Catu Daya Hibrida:** PLN AC 220 V (khusus pompa via `SSR-25DA`) + `SELV 12 V / 5 V DC` (panel & seluruh kebun).
  2. **Input Sensor & Waktu Nyata:** `4×` sensor lengas (`ADS1115`), `4×` `DS18B20`, `YF-B1`, sensor tekanan, `RTC DS3231`, dan tombol `S-13`.
  3. **Pemroses & Penyimpanan Lokal:** `ESP32 DevKit V1` (kalibrasi hiperbolik + *fuzzy pulse drip* + proteksi tekanan) + penyangga `MicroSD 16 GB`.
  4. **Aktuator Hidraulika & IoT 4G:** `4` katup cabang (`V1–V4`), `1` katup bilas (`VF`), pompa AC, dan Router 4G (`MQTT QoS 1` ke DB & Dashboard Web/HP).
- **Pembagian 3 Subsistem Tetap:** Anggota 2 (Hardware/Mekanik/PCB/Panel), Anggota 1 (Kelistrikan/Sensor/Kalibrasi/Testing), Anggota 3 (Software Non-OOP/IoT/DB/UI).

### 1.3.2. Subsistem Perancangan Perangkat Keras, Mekanik Aliran Air, dan Tata Letak Panel (Anggota 2 — Daffa Hermansyah)
**Inti yang disampaikan:**
1. **Mekanik Sumur Bor 2 Jalur & Pemipaan (Gambar 1.4):**
   - Kepala sumur bor `2"` → `Tee 2"` → **Jalur 1 `SK-A 2"`** (Alkon mitra) & **Jalur 2** (`Reducer 2"→1"`, `SK-B 1"`, `Check Valve CV 1"`, Pompa Semi-Jet `250 W` non-besi cor, jalur *bypass* `BP` agar tidak *deadhead* & debit `> 1,0 L/mnt`).
   - Pipa induk `PE/HDPE` (`D_in 16,0 mm`, `16,20 m`) → masuk Zona Uji 1 lewat **`disc filter 120–150 mesh`** → `YF-B1` → sensor tekanan → pipa lateral `16 mm` ke katup `V1–V4` → cincin pipa dengan `2` penetes *adjustable*/pohon (`1,80 L/mnt`) → ujung ada katup bilas **`VF`** & keran ekspansi `SK`.
2. **Kotak Panel Outdoor `IP65` (`300 × 200 × 150 mm`) & PCB Utama (Gambar 1.5):**
   - Dipasang di tiang `~1,2 m` tepat di pintu Zona Uji 1 (memangkas kabel sensor/katup menjadi `1,5–3,5 m`).
   - **Sekat isolator PVC 2 kompartemen:** **Ruang Kiri (AC 220 V)** berisi `MCB 6 A`, `ELCB 16 A`, `SSR-25DA + heatsink`, adaptor `12 V 5 A`; **Ruang Kanan (DC SELV 12 V/5 V)** berisi *buck converter* `5 V`, modul relay 6-ch, Router 4G, PCB utama. Pintu panel ada tombol `S-13` + 2 LED; semua kabel keluar lewat *cable gland* di sisi bawah.
   - **PCB 2-layer FR4 (`100 × 80 mm`, desain KiCad):** memakai *female pin header* (mudah ganti modul) untuk `ESP32`, `ADS1115`, `DS3231`, `MicroSD`, plus *divider* `10k/20k Ω`, *pull-up* `4,7 kΩ`, `4× R_pd 1 MΩ`, kapasitor `470 µF + 100 nF`, dan `5×` dioda *flyback* `1N4007`.

### 1.3.3. Subsistem Kelistrikan, Sistem Sensor, dan Kalibrasi (Anggota 1 — Maheswara Ariq Athallah)
**Inti yang disampaikan:**
1. **Pengkabelan Aman & Pemetaan Pin ESP32 (Gambar 1.6 & Tabel 1.12):**
   - Jalur AC lewat `MCB 6 A` + `ELCB 16 A (300 mA)`, pompa dikendalikan optis via `SSR-25DA` (`GPIO 26`, *zero-crossing*), terpisah dari relay 6-ch (`GPIO 13, 14, 25, 32, 33`) yang hanya menggerakkan katup 12 V DC (`5× 1N4007`) → cegah reset ESP32 akibat lonjakan induktif.
   - **Kenapa pakai `ADS1115` (`I2C 0x48`, `GPIO 21/22`)?** `ADC2` ESP32 bentrok saat Wi-Fi aktif & pin `ADC1` tidak cukup untuk `4` sensor lengas + `1` tekanan (`GPIO 36` dipakai tekanan).
   - `DS18B20` paralel via 1-Wire (`GPIO 4` + `4,7 kΩ`), `YF-B1` interupsi (`GPIO 27` via *divider* `10k/20k`), `MicroSD` SPI (`GPIO 18, 19, 23, 5`), tombol `S-13` (`GPIO 16`), LED (`GPIO 17, 2`).
2. **Prosedur Kalibrasi & Uji Keseragaman:**
   - **Pelapisan sensor kapasitif v1.2:** Tepi PCB & komponen atas dilapisi resin epoksi kedap air + `4× R_pd 1 MΩ`.
   - **Kalibrasi gravimetri tanah Ciberes:** Keringkan sampel tanah merah di oven `105 °C`, tambah air bertahap, cocokkan rerata 10 sampel `ADS1115` ke regresi hiperbolik (target `R² >= 0,90`, galat `< 2% VWC`).
   - **Tera `YF-B1` & Tekanan:** Gelas ukur/wadah tera `10–15 L` pada debit `1,80` & `6,0 L/mnt`; tekanan dikalibrasi terhadap manometer mekanis untuk menetapkan `[P_min, P_maks]`.
   - **Uji Keseragaman `CU` (Persamaan 6):** Ukur tampungan 8 penetes sekaligus → syarat **`CU >= 85%`** (`S-02`) dan deviasi volume `<= ±5%` (`S-01`).

### 1.3.4. Subsistem Perangkat Lunak Non-OOP, Jaringan IoT, Basis Data, dan Antarmuka (Anggota 3 — Muhammad Al Qarnie)
**Inti yang disampaikan:** *Firmware ESP32 ditulis prosedural (C/C++ Non-OOP) sehingga DILARANG memakai diagram UML; diganti DFD, Flowchart ISO 5807, FSM, Pseudocode, 7 Tabel 3NF + ERD Crow's Foot, dan Wireframe B&W.*
1. **DFD Level 0 & Level 1 Seimbang (Gambar 1.7–1.8, Tabel 1.13):**
   - `4` entitas eksternal (`E1` Sensor/RTC, `E2` Tombol/Aktuator, `E3` Mitra/Pekerja, `E4` Tim Pengamat), `8` aliran data seimbang ke `5` proses Level 1 (`1.0` Akuisisi & Kalibrasi, `2.0` Kendali & Proteksi, `3.0` Gerbang Sinkronisasi MQTT/MicroSD, `4.0` Olah Data & Evaluasi, `5.0` Dashboard Web/HP).
   - **Kunci arsitektur:** Perintah `5.0` & konfigurasi `D3` tidak langsung menyentuh mikrokontroler, melainkan lewat **`Proses 3.0`** (*store-and-forward* `D1` MicroSD ↔ `D2/D3/D4` Server).
2. **Flowchart ISO 5807, FSM 10-State (`S0–S9`), Fuzzy, & Pseudocode (Gambar 1.9, Tabel 1.14–1.15):**
   - Bekerja **edge-first** (tetap jalan saat internet putus): `S0 INIT` → `S1 IDLE` → `S2 READ_CALIB` (jam `06.30`/`16.30`, skip bila `VWC >= 35%`) → `S3 FUZZY_PLAN` (5 aturan `R1–R5` berdasarkan VWC & suhu akar, dikalikan batas aman `P1–P4`) → `S4 ACTUATE_SEQ` (**buka katup `Vi` dulu `1.000 ms` sebelum pompa nyala**) → `S5 MONITOR` (cek `YF-B1`, `[P_min, P_maks]`, & `S-13`) → `S6 STOP_SOAK` (**matikan pompa dulu `500 ms` sebelum katup tutup** untuk cegah *water hammer*, jeda serap `15 menit` jika sisa 1 pohon) → `S7 END_FLUSH` (`6 L/mnt`, `0,69 m/s`, `30–45 dtk`) → `S8 FAULT_SAFE` (`DRY_RUN` flow nol `> 10 dtk` / `P_LOW` henti total; `BRANCH_CLOG` `P > P_maks` catat & *skip* pohon) → `S9 LOG_SYNC` (tulis MicroSD dulu, kirim MQTT FIFO).
3. **Jaringan IoT 4G, MicroSD, & Kontrak Topik MQTT (Tabel 1.16):**
   - `ESP32` → Wi-Fi ke Router 4G → koneksi keluar ke Broker MQTT (`QoS 1` + **`LWT`**) agar tembus CGNAT tanpa IP publik.
   - `6` topik JSON terstruktur (`telemetry/sensors`, `telemetry/irrigation`, `alerts/fault`, `status/heartbeat` [retain+LWT], `cmd/control`, `cmd/config` [retain]).
4. **Basis Data Relasional 3NF (7 Tabel) & ERD Crow's Foot (Tabel 1.17–1.23, Gambar 1.10):**
   - `trees` (master `P1–P4` & `K1–K4`, batas dosis, GPIO, koefisien `a, b`), `sensor_logs` (tiap 10 menit), `irrigation_events` (`ENUM IRRIGATION / END_FLUSH`), `fault_alerts`, `growth_records` (tinggi, buah, diameter batang), `system_config` (parameter fuzzy, tekanan, jadwal, flush), `users` (`MITRA / PENGAMAT / ADMIN`).
   - **Anti-duplikasi `UQ1`:** Dipasang di `sensor_logs(tree_id, recorded_at)`, `irrigation_events(event_type, started_at)`, dan `fault_alerts(fault_code, created_at)` agar unggah ulang dari MicroSD tidak menggandakan baris.
5. **Wireframe Hitam-Putih Web & HP (Gambar 1.11):**
   - 4 bagian utama: bilah status (4G/MQTT/RTC/pompa/antrean MicroSD), kartu `P1–P4` (VWC, suhu, target dosis, katup), panel kontrol (siram otomatis, **STOP darurat kontras tinggi**, bilas `VF`), serta grafik tren VWC & pertumbuhan vs kontrol.
   - **Kenapa Web Responsif (PWA), bukan hanya Bot WA/Telegram?** Bot teks tertunda antrean untuk tombol STOP darurat *real-time*, tidak bisa sinkron *buffer* MicroSD/grafik 8 pohon secara terstruktur, dan rawan salah ketik saat mengubah koefisien kalibrasi `a, b`.

### 1.3.5. Alat, Bahan, Mekanisme Pembuatan, Perangkat Lunak, & Rencana Verifikasi
**Inti yang disampaikan:**
- **5 Tahap Pembuatan:** (1) Fabrikasi & solder PCB `100×80 mm` + sekat AC/DC panel IP65, (2) epoksi sensor kapasitif + *bench test* lab (cek tegangan `<= 3,33 V` & isolasi SSR), (3) pasang `Tee` 2 jalur sumur + pompa + *bypass*, (4) pasang pipa induk, tiang panel, filter, sensor, `V1–V4`, penetes, `VF`, (5) kalibrasi gravimetri tanah Ciberes + *upload firmware* & uji terpadu.
- **Tools Software:** `KiCad` (PCB), `Draw.io` (diagram/DFD/ERD/wireframe), `Arduino IDE / PlatformIO` (C/C++ Non-OOP), `Mosquitto/EMQX` (MQTT), `MySQL 8.0 / PostgreSQL` (3NF), PWA Web Responsif, `Excel` & `Python 3` (simulasi & regresi).
- **Rencana Verifikasi (Tabel 1.24):** `16` butir uji (`S-01..S-14` + `KAL` akurasi `R² >= 0,90, RMSE <= 2%` + `IoT` putus 4G `24–72 jam` sinkron `100%` tanpa duplikat). Kolom hasil lapangan sengaja masih kosong hingga Semester 8.

---

## 1.4. Jadwal dan Anggaran

### 1.4.1. Jadwal Pelaksanaan Proyek (6 Bulan: Des 2026 – Mei 2027, Tabel 1.25)
- **Bulan 1 (Des 2026):** TTD basah pengesahan CD-3 (`< 10 Des`), persiapan SemPro, verifikasi muka air dinamis sumur `12 m` & sinyal 4G, pengadaan komponen.
- **Bulan 2 (Jan 2027):** SemPro (`11–16 Jan 2027`), pabrikasi PCB `100×80 mm`, perakitan panel IP65 (uji bangku), pelapisan epoksi 4 sensor tanah.
- **Bulan 3 (Feb 2027):** Kalibrasi gravimetri & tera `YF-B1` di lab; instalasi sumur 2 jalur, pipa, katup, & panel di Kebun Kecil; penulisan firmware ESP32.
- **Bulan 4 (Mar 2027):** Integrasi MQTT 4G, database 7 tabel 3NF, & dashboard; uji siram otomatis, *offline* MicroSD, & simulasi `[P_min, P_maks]`.
- **Bulan 5 (Apr 2027):** Pengambilan data uji banding `30 hari` (`P1–P4` vs `K1–K4`, VWC, debit, pertumbuhan, token listrik).
- **Bulan 6 (Mei 2027):** Olah data & verifikasi `S-01..S-14`, susun `CD-4`, `CD-5`, draf makalah ilmiah, & persiapan Sidang TA.

### 1.4.2. Pembagian Tugas Kelompok dan Batas Kerja Tetap (Tabel 1.26 & 1.27)
- **Anggota 1 — Maheswara Ariq Athallah:** Elektrikal panel (solder PCB, pasang MCB/ELCB/SSR/PSU), instalasi listrik pompa, pelapisan anti-air & tarik kabel sensor, kalibrasi gravimetri & tera `10–15 L`, pimpinan *testing* fisik/kelistrikan, & pengambil *raw data* lapangan.
- **Anggota 2 — Daffa Hermansyah:** Desain skematik/layout PCB `100×80 mm` & sekat panel IP65, desain & konstruksi mekanik jalur air sumur 2 jalur, pasang bodi filter/katup/pipa/penetes/dudukan sensor, cek kesesuaian fisik & perizinan mitra.
- **Anggota 3 — Muhammad Al Qarnie:** *Firmware* prosedural `ESP32` (Non-OOP, `FSM S0–S9`, *fuzzy*), jaringan `4G/MQTT` + `MicroSD`, database `7` tabel `3NF`, regresi hiperbolik `a, b` & pembersihan *raw data*, serta dashboard web/HP.
- **Batas Kerja Bersinggungan (Anggota 1 vs 2):** Daffa mendesain & memasang bodi fisik/dudukan mekanik (pipa, katup, boks, desain PCB); Ariq mengerjakan penyolderan, pengkabelan elektrikal, pelapisan sensor, kelistrikan pompa, & pengujiannya.

### 1.4.3. Rancangan Anggaran Biaya (RAB) Dua Fase dan Justifikasi (Tabel 1.28–1.31)
- **Fase 1 — Modal Purwarupa 1 Zona (`4` Pohon, termasuk `ADS1115` wajib + cadangan `5%`):**
  - **Paket A (Ekonomis — katup solenoid 12 V DC):** `Rp3.187.800 – Rp4.616.850` (**nilai tengah `Rp3.902.325`**, atau `~Rp1,3 jt/mahasiswa`).
  - **Paket B (Tahan sumbatan — *motorized ball valve full-bore*):** `Rp3.765.300 – Rp5.246.850` (**nilai tengah `Rp4.506.075`**, rentang bawah–tengah tetap `<= Rp5.000.000`).
  - *Rincian 4 Blok (nilai tengah/rentang):* Blok 1 Sumur & Pipa Induk (`Rp1,11–1,48 jt` A / `Rp1,21–1,58 jt` B), Blok 2 Panel, Filter & IoT (`Rp1,25–1,85 jt`), Blok 3 Zona 4 Pohon (`Rp582–912 rb` A / `Rp942 rb–1,31 jt` B), Blok 4 Bilas Ujung & Ekspansi (`Rp99–155 rb` A / `Rp189–255 rb` B).
- **Fase 2 — Operasional Pengujian & Kalibrasi (tanpa transport):** **`Rp340.000 – Rp595.000`** (kuota 4G 3–4 bln, kompensasi token PLN, gelas ukur/wadah tera, timbangan digital `0,1 g`, bahan habis pakai; alat bengkel pinjam lab `Rp0`).
- **Justifikasi Ekonomi:** Menghapus PLTS menghemat `~Rp2,02 juta`; komponen hulu (pompa, filter, `YF-B1`, tekanan, panel, `ESP32`, router 4G) cukup beli sekali; ekspansi penuh **73 pohon (`1` zona uji + `6` blok tambahan)** hanya butuh `~Rp800 ribu/blok` sehingga total penuh **`Rp8.882.325`** (`< 50%` pagu `Rp18 juta`) dengan **balik modal `7,4 bulan`** vs biaya Alkon eksisting.

---

## Daftar Pustaka (Ringkasan Pemetaan Rujukan Utama)
Dokumen `CD-3` memuat **`33` rujukan IEEE terverifikasi** (`[1]–[33]`):
- **Agronomi Jeruk & Irigasi Tetes Tanah Liat:** Farag et al. 2025 `[1]`, Meshram et al. 2025 `[2]`, UF/IFAS Citriculture (`Smajstrla` `[10]`, `Morgan` `[13]`, `Dewdney Phytophthora` `[14]`), Jeruk Limau Indonesia (`Budiarto` `[18]`, `Buih` `[19]`, `Kepmentan` `[20]`).
- **Sensor Lengas, Kalibrasi, & Fuzzy ESP32:** `Abdelmoneim et al. 2025` (`hemat 28,8% vs FAO-56`) `[3]`, `Zakaria et al. 2026` (`R_pd 1 MΩ & epoksi`) `[4]`, `Domínguez-Niño 2019` `[5]`, `INTENSIF 2024` (Fuzzy ESP32) `[9]`, `Duarte et al. 2021` (hiperbolik tanah merah `R²=0,96`) `[16]`, `Dafonte 2024` `[29]`, `Pereira 2023` `[30]`.
- **Hidrolika, Filter, Anti-Mampet, & ETc:** `Meriç 2025` `[6]`, `Zong 2019` `[7]`, `Lavanholi 2018` `[8]`, `Lamm & Camp 2007` (SDI) `[12]`, `Waller & Yitayew 2016` (Bubbler) `[21]`, `FAO-56` `[22]`, `Ogidan 2023` `[23]`, `Hartung 2018` `[24]`.
- **IoT, Kelistrikan, & Panduan:** `García 2020` `[15]`, `Bajenaru 2025` `[25]`, `IEC 60364-7-705` `[26]`, `PUIL 2011` `[27]`, `IEC 60529 IP65` `[28]`, `Sharma 2026` `[31]`, `Borankulova 2025` `[32]`, `Buku Panduan Capstone FTE 2024` `[11]`, `Coronel & Morris` (ERD 3NF) `[33]`.

---

## Antisipasi Pertanyaan Dosen (Q&A Cepat)

1. **Kenapa pindah dari Kebun Besar ke Kebun Kecil?**  
   *Jawab:* Karena di Kebun Besar beda tinggi sungai `4–5 m` (melebihi hisap pompa kecil), arus deras, lahan irigasi fasilitas umum, rawan pencurian tanpa pagar, dan tanpa PLN sehingga perlu PLTS `~Rp2,02 jt`. Di Kebun Kecil ada pagar, PLN, sumur bor `12 m` air jernih, dan sudah disetujui PBB 1, Dosen Kelas, serta Mitra pada `22 Nov 2026`.
2. **Kenapa masih pakai filter 120–150 mesh & bilas ujung kalau air sumur bor 12 m jernih?**  
   *Jawab:* Sebagai pengaman preventif terhadap pasir halus sumur bor dan kerak pipa agar lubang emiter kecil tidak mampet jangka panjang (`Lavanholi, 2018`; `Zong, 2019`), serta diuji dengan kecepatan bilas `0,69 m/s` (`>= 0,60 m/s`).
3. **Kenapa tidak pakai Alt. 2 (SDI) yang efisiensi airnya lebih tinggi (`94%`)?**  
   *Jawab:* Pohon sudah berumur `16 bulan` dan `80%` akar serabut jeruk ada di kedalaman `0–30 cm`; menggali `15–20 cm` berisiko memutus akar aktif, dan mampet di bawah tanah sulit dicek pekerja kebun.
4. **Kenapa tidak pakai Alt. 3 (Micro-Bubbler + ETc) yang lebih murah?**  
   *Jawab:* Kita perlu data lengas tanah nyata per pohon untuk menjawab perbedaan tumbuh `P1 (46 cm)` vs `P3 (250 cm)`, dan literatur (`Abdelmoneim, 2025`) membuktikan sensor tanah `28,8%` lebih hemat air daripada jadwal cuaca `FAO-56`.
5. **Kenapa `P1` tetap diuji kalau sudah kerdil (`46 cm`)? Bagaimana jika tidak tumbuh?**  
   *Jawab:* Kelulusan TA Teknik Komputer diukur dari akurasi liter (`YF-B1`), kestabilan `% VWC`, proteksi mampet/*dry-run*, dan IoT. Jika `% VWC` di `P1` terjaga ideal tetapi tetap kerdil, data telemetri menjadi bukti objektif bahwa masalahnya adalah faktor tanah urugan/hara, bukan kurang air.
6. **Kenapa harus pakai `ADS1115` dan tidak langsung ke pin analog `ESP32`?**  
   *Jawab:* Karena `ADC2` ESP32 bentrok saat Wi-Fi aktif, sedangkan `ADC1` tidak cukup untuk `4` sensor lengas + `1` sensor tekanan (`GPIO 36`).
7. **Kenapa pompa pakai `AC 220 V` bukan `DC 12 V`, aman kah di kebun basah?**  
   *Jawab:* Pompa `DC 12 V 250 W` jarak `20 m` mengalami *voltage drop* `81,0%` (tidak layak). Pompa `AC 220 V` hanya drop `0,28%`, ditempatkan terisolasi di kompartemen kiri panel `IP65` via `MCB 6 A`, `ELCB 16 A`, dan isolasi optik `SSR-25DA`, sedangkan area kebun **100% SELV 12 V/5 V DC** sesuai `IEC 60364-7-705`.
8. **Kenapa tidak ada diagram UML (*Class/Sequence/Activity Diagram*)?**  
   *Jawab:* Karena *firmware* `ESP32` ditulis secara prosedural (**Non-OOP** C/C++), sehingga sesuai arahan dosen `CD-3` dimodelkan dengan **DFD Level 0/1 seimbang, Flowchart ISO 5807, FSM 10-State, Pseudocode, 7 Tabel 3NF + ERD Crow's Foot, dan Wireframe B&W**.
