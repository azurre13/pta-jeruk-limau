# Draf Siap Tempel Porsi Anggota 3 (`Qarnie`) untuk Naskah Final `CD-3` (`Subbab 1.3.4` s.d. `1.4.3` + Pustaka)

**Disusun oleh:** Muhammad Al Qarnie (`101032330043` — Anggota 3)  
**Tanggal:** 29 November 2026  
**Tujuan Berkas:** Paket teks, tabel, *pseudocode*, daftar software, protokol uji, pembaruan jobdesk/RAB, referensi gambar, dan daftar pustaka IEEE (`[15]..[25]`) **siap salin-tempel** ke dalam naskah final `CD-3` (`dokumen/draf/cd3_kebun_kecil/CD3_Draft_Kebun_Kecil.docx`) untuk menggantikan bagian software v1 (`25 Nov`) yang masih usang. *(Disimpan dengan akhiran `-garnie.md` agar tidak menimpa berkas kerja rekan tim sebelum sesi perakitan bersama.)*

> [!IMPORTANT]
> **Catatan Penyelarasan ke Naskah `CD-3`:**  
> 1. **Pinout `Tabel 1.10`** dan **Simulasi `Tabel 1.7`** di bawah juga menggantikan tabel lama pada draf `25 Nov` agar 100% selaras dengan skematik KiCad (`SSR-25DA` di `GPIO 26`, `ADS1115` via `I2C`) dan simulasi Excel (`39,5 L`, `37,61 menit`).  
> 2. **Pendekatan 100% Non-OOP:** Mematuhi arahan dosen pengampu *Capstone Design 3* ([transkrip kuliah](../sumber/panduan/transkrip_lengkap_mata_kuliah_capstone_design_cd3.md)), seluruh perancangan perangkat lunak prosedural `ESP32` disajikan menggunakan **DFD Level 0 & 1**, **Flowchart ISO 5807**, **FSM 10-State**, **Pseudocode**, **Tabel Spesifikasi `7` Tabel `3NF` + ERD Crow's Foot**, dan **Wireframe UI Low-Fidelity Hitam-Putih** (tanpa diagram UML/OOP).

---

## Pembaruan Acuan Silang yang Wajib Diganti di Draf `CD-3` (`Sebelum Subbab 1.3.4`)

Agar tidak bertabrakan dengan isi `Subbab 1.3.4` dan `1.3.5`, pastikan dua tabel berikut di bagian sebelumnya pada `CD3_Draft_Kebun_Kecil.docx` ikut diperbarui:

### A. Pembaruan `Tabel 1.7` — Hasil Simulasi Dosis Adaptif Logika Fuzzy & Durasi Siklus (`4` Pohon Sampel, Skenario Kering)
*(Menggantikan angka lama `51,25 L / 3,72 jam` dengan acuan terkunci [`Simulasi_Hardware_CD3_Kebun_Kecil.xlsx`](Simulasi_Hardware_CD3_Kebun_Kecil.xlsx) pada debit `Q = 1,80 L/mnt` per pohon, `2` penetes permukaan/pohon, `Pulse maks 5,0 L/putaran`, jeda serap `15,0 menit`, dan `Auto End-Flush VF` `40 detik` @ `6,0 L/mnt`)*:

| Pohon Sampel (`16 Bln`) | Rentang Dosis Aman | Target Simulasi `V_target` | Jumlah *Pulse* (`Maks 5 L`) | Durasi Alir Aktif (`@ 1,8 L/mnt`) | Keterangan Kendali Fuzzy |
|---|---|---:|---:|---:|---|
| **P1 (`46 cm`, kerdil)** | `3,00–4,00 L` | `3,50 L` | `1` putaran | `1,94 mnt` | Pembatasan ketat cegah *waterlogging* & *Phytophthora* |
| **P2 (`100 cm`, buah kecil)** | `8,00–10,00 L` | `9,00 L` | `2` putaran | `5,00 mnt` | Dosis menengah dukung pembesaran buah |
| **P3 (`250 cm`, lebat)** | `12,00–15,00 L` | `14,00 L` | `3` putaran | `7,78 mnt` | Kebutuhan penuh tajuk dewasa produktif |
| **P4 (`210 cm`, berbuah)** | `12,00–15,00 L` | `13,00 L` | `3` putaran | `7,22 mnt` | Kebutuhan penuh tajuk besar produktif |
| **Bilas Ujung (`VF`)** | `30–45 dtk` | `4,00 L` | — | `0,67 mnt` (`40 dtk`) | Debit `6,0 L/mnt` → kecepatan `v = 0,69 m/s >= 0,60 m/s` |
| **TOTAL SIKLUS** | — | **`39,50 L` siram (`+4,00 L` bilas)** | — | **`37,61 mnt` (`0,63 jam`)** *(termasuk jeda serap `15 mnt`)* | **Lolos telak `S-03 (<= 4,0 jam)`** |

### B. Pembaruan `Tabel 1.10` — Pemetaan Pin GPIO `ESP32 DevKit V1 (38-Pin)` (Selaras KiCad `panel_irigasi_kebun_kecil.kicad_sch`)
*(Menggantikan pemetaan pin lama pada draf `25 Nov`)*:

| Pin `ESP32` | Antarmuka | Modul / Sensor / Aktuator | Fungsi & Catatan Proteksi Rangkaian |
|---|---|---|---|
| `GPIO 21 (SDA), 22 (SCL)` | `I2C` | `ADS1115 (0x48)` [`4×` Lengas `S1–S4`], `RTC DS3231 (0x68)`, Header `PCF8574` | Pembacaan `4` sensor lengas kapasitif `16-bit` (`A0–A3`, `+ 4× R_pd 1 MΩ`), penjadwal waktu `RTC`, & slot ekspansi `Zona 2..N` |
| `GPIO 4` | `1-Wire Digital` | `4× Sensor Suhu Tanah DS18B20 Waterproof` | Koneksi paralel pada 1 bus `1-Wire` dengan resistor *pull-up* `4,7 kΩ` ke `3,3 V` |
| `GPIO 27` | `External Interrupt` | `1× Flow Sensor Induk (YF-B1 / YF-S201)` | Menghitung pulsa *Hall-effect* (`>= 1,0 L/mnt`) lewat pembagi tegangan `R1=10 kΩ / R2=20 kΩ` (`5 V → 3,3 V`) |
| `GPIO 36 (VP)` | `ADC1_CH0` | `1× Sensor Tekanan Air (0–5 bar)` | Output `0,5–4,5 V` diturunkan via pembagi tegangan `10 kΩ / 20 kΩ` (`0,33–3,0 V <= 3,3 V`) |
| `GPIO 5, 18, 19, 23` | `SPI` | `Modul MicroSD Card (16 GB)` | Penyimpanan lokal *store-and-forward* log telemetri & alarm saat koneksi 4G terputus |
| `GPIO 26` | `Digital Output` | **`SSR-25DA Zero-Crossing` → Pompa `AC 220 V (125 W)`** | Saklar isolasi optik khusus pompa AC (terpisah dari relay katup; diproteksi `MCB 6A` + `ELCB 16A`) |
| `GPIO 13, 14, 25, 32` | `Digital Output` | `Relay Ch-1..4` → `Katup Cabang V1–V4` (`12 V DC SELV`) | Kendali katup cabang sekuensial per pohon (`4×` dioda *flyback* `1N4007`) |
| `GPIO 33` | `Digital Output` | `Relay Ch-5` → `Katup Bilas Auto End-Flush VF` (`12 V DC SELV`) | Kendali katup buang ujung pipa (`1×` dioda *flyback* `1N4007`) |
| `GPIO 16` | `Digital Input` | `Tombol Fisik S-13 / Emergency STOP` | *Active-Low* (`INPUT_PULLUP` + `C 100 nF` *debounce*) di pintu panel `IP65` |
| `GPIO 17, 2` | `Digital Output` | `LED_RUN (Hijau)` & `LED_ALM (Merah)` | Indikator status operasi/Wi-Fi dan alarm gangguan (`2× R 220 Ω` seri) |
| *(Internal `Wi-Fi 2,4 GHz`)* | `WLAN ↔ MQTT` | `Router / MiFi 4G LTE` di dalam panel | Penghubung lokal nirkabel `ESP32` ke broker MQTT internet tanpa menghabiskan pin UART |

---

## Teks Siap Tempel — Subbab `1.3.4.` & `1.3.5.`

---

### 1.3.4. Desain Perangkat Lunak Non-OOP, Jaringan IoT, Basis Data `3NF`, dan Antarmuka Pengguna

Perancangan perangkat lunak sistem irigasi presisi `Kebun Kecil` menerapkan **pendekatan pemodelan terstruktur (Non-OOP)** sesuai sifat pemrograman prosedural `C/C++` pada mikrokontroler `ESP32`. Seluruh rancangan mencakup pemodelan aliran data (*Data Flow Diagram* Level 0 dan Level 1), diagram alir kontrol (*Flowchart ISO 5807* dan *Finite State Machine*), aturan inferensi Logika Fuzzy, arsitektur komunikasi `Wi-Fi → Router 4G` berbasis `MQTT` dan penyangga `MicroSD`, perancangan skema tabel dan *Entity Relationship Diagram* (`3NF`), serta sketsa antarmuka *low-fidelity* hitam-putih.

#### A. *Data Flow Diagram* (DFD Level 0 & DFD Level 1)

Untuk memetakan aliran data dari perangkat lapangan hingga antarmuka mitra tanpa mencampuradukkan notasi berorientasi objek, sistem dimodelkan melalui **Diagram Konteks (DFD Level 0)** pada **Gambar 1.X** (`dfd_level0_sistem_kebun_kecil.png`) dan diuraikan menjadi **DFD Level 1** pada **Gambar 1.Y** (`dfd_level1_sistem_kebun_kecil.png`).

* **[Sisipkan Gambar: [`dfd_level0_sistem_kebun_kecil.png`](dfd_level0_sistem_kebun_kecil.png)]** — *Gambar 1.X. Diagram Konteks (DFD Level 0) Sistem Irigasi Presisi dan Pemantauan Kebun Kecil.*
* **[Sisipkan Gambar: [`dfd_level1_sistem_kebun_kecil.png`](dfd_level1_sistem_kebun_kecil.png)]** — *Gambar 1.Y. DFD Level 1 Terstruktur dan Seimbang dengan Gerbang Sinkronisasi MQTT (Proses 3.0).*

Seluruh `4` entitas eksternal dan `8` aliran data pada DFD Level 0 dipertahankan seimbang (*balanced*) pada DFD Level 1 (Tabel 1.A), dengan gerbang komunikasi **`3.0 Buffer MicroSD & Sinkronisasi Bridge MQTT`** sebagai pemisah tegas antara ranah *edge* lokal `ESP32` (`D1: MicroSD Buffer`) dan ranah *server* (`D2: DB Operasional`, `D3: DB Konfigurasi`, `D4: DB Pertumbuhan`). Pada implementasi basis data fisik (`7` tabel `3NF`), **`D2`** mencakup `sensor_logs`, `irrigation_events`, dan `fault_alerts`; **`D3`** mencakup `system_config`, `trees`, dan `users`; sedangkan **`D4`** mencakup `growth_records` untuk seluruh pohon sampel (`P1–P4`) maupun kontrol pembanding (`K1–K4`). Setiap perintah manual/`STOP` dan perubahan parameter *remote tuning* dari `5.0 Dashboard Web/HP` maupun `D3` wajib melewati `3.0` sebelum diturunkan menjadi koefisien kalibrasi `a, b` ke `1.0` dan aturan kendali/STOP ke `2.0`.

**Tabel 1.A. Matriks Keseimbangan (*Balancing*) Aliran Data DFD Level 0 ↔ Level 1**

| Entitas Eksternal | Aliran Data di DFD Level 0 | Proses Terkait di DFD Level 1 | Aliran Masuk/Keluar Seimbang di DFD Level 1 |
|---|---|---|---|
| **E1. Sensor Lapangan & RTC** | `E1 → 0`: Data Lengas & Suhu Tanah<br>`E1 → 0`: Data Debit `YF-B1`, Tekanan, & RTC | `1.0 Akuisisi & Kalibrasi Non-Linear`<br>`2.0 Kendali Fuzzy, Pulse, & Proteksi` | `E1 → 1.0`: Data Lengas & Suhu<br>`E1 → 2.0`: Data Debit `YF-B1`, Tekanan, & RTC |
| **E2. Tombol S-13/STOP & Aktuator** | `E2 → 0`: Sinyal Tombol `S-13 / STOP`<br>`0 → E2`: Perintah Pompa AC (`SSR`), `V1–V4`, `VF`, `LED` | `2.0 Kendali Fuzzy, Pulse, & Proteksi` | `E2 → 2.0`: Tombol `S-13/STOP`<br>`2.0 → E2`: `SSR` Pompa, `V1–V4`, `VF`, `LED` |
| **E3. Mitra & Pekerja** | `E3 → 0`: Perintah Siram/STOP & Tuning<br>`0 → E3`: Status Kebun, Grafik, & Alarm | `5.0 Dashboard Web/HP & Konfigurasi` | `E3 → 5.0`: Perintah Siram/STOP & Tuning<br>`5.0 → E3`: Status Kebun, Grafik, & Alarm |
| **E4. Tim Pengamat & Kalibrasi** | `E4 → 0`: Data Kalibrasi & Tumbuh `P1–P4`<br>`0 → E4`: Rekap Uji Air, Lengas, & Evaluasi | `4.0 Olah Data Uji & Evaluasi P1–P4` | `E4 → 4.0`: Data Kalibrasi & Tumbuh `P1–P4`<br>`4.0 → E4`: Rekap Uji Air & Evaluasi |

#### B. *Flowchart* Sistem, *Finite State Machine* (FSM 10-State), & Logika Fuzzy Adaptif

Alur kerja *firmware* prosedural `ESP32` dirancang sebagai mesin status deterministik (**FSM `S0–S9`**) sebagaimana ditunjukkan pada **Gambar 1.5** (`flowchart_sistem_kebun_kecil.png`) dan dirinci pada **Tabel 1.12**. Sistem menerapkan prinsip keselamatan *edge-first* (berjalan penuh di `ESP32` tanpa bergantung pada koneksi internet):

1. **Penentuan Dosis Tanpa Sensor Hujan:** Pada jadwal `RTC DS3231` pagi (`06:30`) dan sore (`16:30`) — dipilih untuk menekan kehilangan penguapan siang hari di Subang — `ESP32` membaca `4×` sensor lengas via `ADS1115` (*moving average* `10×` sampel) dan mengonversinya memakai parameter kalibrasi hiperbolik lokal $y = 1/(a+bx)$. Jika hujan turun sehingga kadar air tanah melampaui ambang batas kering (`>= 35%`), siklus siram otomatis dilewati.
2. **Dosis Adaptif Pohon Timpang & *Pulse Drip*:** Mengacu pada **Tabel 1.13**, Logika Fuzzy menghitung target volume berdasarkan `% VWC` dan suhu zona akar (`DS18B20`), lalu menskalakannya ke rentang aman masing-masing pohon (**`P1 (46 cm)`: `3–4 L`**, **`P2 (100 cm)`: `8–10 L`**, **`P3/P4 (210–250 cm)`: `12–15 L`**) untuk mencegah genangan dan busuk akar *Phytophthora* pada pohon kerdil `P1`. Eksekusi berjalan sekuensial satu katup pada satu waktu (`1,5–2,0 L/mnt`, di atas batas baca minimum `YF-B1` `1,0 L/mnt`) dengan kuota maksimal **`5,0 L/putaran` (*Pulse Drip*)** dan jeda serap `15 menit` hanya apabila antrean tersisa `1` pohon.
3. **Urutan Anti-*Water Hammer* & Proteksi `[P_min, P_max]`:** Katup cabang `Vi` wajib dibuka penuh sebelum `SSR-25DA` menyalakan pompa AC, dan pompa wajib dimatikan sebelum katup ditutup. Karena hanya terpasang `1` sensor tekanan di hilir filter, deteksi gangguan membandingkan pembacaan tekanan `P` terhadap batas normal kalibrasi **`[p_min_bar, p_max_bar]`** serta debit `YF-B1`:
   - ***Dry-Run* / Filter Hulu Mampet (`q_lpm <= 0,05 > 10 dtk` atau `P < p_min_bar`):** Matikan pompa → tutup katup → catat alarm **`DRY_RUN` / `P_LOW`** → hentikan seluruh siklus agar pompa tidak terbakar.
   - **Mampet Cabang `Pi` (`P > p_max_bar`):** Matikan pompa → tutup katup `Vi` → catat alarm **`BRANCH_CLOG` / `P_HIGH`** untuk pohon `Pi` → **lewati pohon tersebut dan lanjutkan antrean ke `Pi+1`**.
   - **Tombol Fisik `S-13 / Emergency STOP` (`GPIO 16`):** Menekan tombol saat *idle* memicu siklus manual aman; menekannya saat pompa menyala langsung memutus `SSR-25DA`, menutup seluruh katup, dan mencatat kejadian **`ESTOP`**.
4. **Pembilasan Pipa Otomatis (*Auto End-Flush `VF`*):** Secara berkala pasca-siklus (atau pemicu manual UI), katup ujung `VF` (`GPIO 33`) dibuka selama `30–45 detik` pada debit desain `6,0 L/mnt` (`v = 0,69 m/s >= 0,6 m/s`) untuk menyapu endapan lanau keluar ujung pipa.

* **[Sisipkan Gambar: [`flowchart_sistem_kebun_kecil.png`](flowchart_sistem_kebun_kecil.png)]** — *Gambar 1.5. Flowchart Cara Kerja Sistem Irigasi Presisi Berbasis Standar ISO 5807.*

**Tabel 1.12. Spesifikasi State dan Transisi *Finite State Machine* (FSM `S0–S9`) *Firmware* `ESP32`**

| State FSM | Kondisi Masuk / Pemicu | Aksi Utama Mikrokontroler (Prosedural Non-Blocking) | Transisi Berikutnya |
|---|---|---|---|
| `S0: INIT` | *Power-on* / *reset* sistem. | Inisialisasi GPIO, `I2C` (`ADS1115`, `RTC DS3231`), `1-Wire` (`DS18B20`), `SPI` (`MicroSD`), muat konfigurasi NVS, & sambung `Wi-Fi → Router 4G`. | `-> S1: IDLE` |
| `S1: IDLE` | Sistem siaga antar-siklus. | Pantau non-blocking tombol `S-13` (`GPIO 16`), pesan perintah `MQTT`, jadwal `RTC` pagi/sore, serta kirim *heartbeat* periodik. | Manual `-> S4`; Bilas `-> S7`; Jadwal `-> S2` |
| `S2: READ_CALIB` | Jadwal cek `RTC` tiba. | Baca `4` kanal `ADS1115` (`10× moving average`) + `4× DS18B20`, konversi ke `% VWC` via $y = 1/(a+bx)$, & terapkan pembaruan konfigurasi `MQTT` bila ada. | `-> S3: FUZZY_PLAN` |
| `S3: FUZZY_PLAN` | Data `% VWC` & suhu valid. | Hitung target liter adaptif `V_target(i)` via Logika Fuzzy (`P1: 3–4 L`, `P2: 8–10 L`, `P3/P4: 12–15 L`), susun antrean pohon kering & kuota *Pulse* (`<= 5 L`). | Ada pohon kering `-> S4`; Semua cukup `-> S9` |
| `S4: ACTUATE_SEQ` | Ada antrean pohon / manual. | Tutup katup lain, buka `1` katup cabang `Vi` terlebih dahulu, tunda `1.000 ms`, lalu nyalakan pompa AC lewat `SSR-25DA` (`GPIO 26`). | `-> S5: MONITOR` |
| `S5: MONITOR` | Pompa & katup `Vi` aktif. | Akumulasi liter dari interupsi `YF-B1` (`GPIO 27`), pantau tekanan `GPIO 36` terhadap `[p_min_bar, p_max_bar]`, & cek tombol `STOP` secara terus-menerus. | `DRY_RUN`/`P_LOW`/`ESTOP` `-> S8`; `P_HIGH` `-> S8 (Skip)`; Kuota/Target tercapai `-> S6` |
| `S6: STOP_SOAK` | Kuota *pulse* / target pohon tercapai. | Matikan `SSR-25DA` lebih dulu (`delay 500 ms`), tutup `Vi`, perbarui total liter `Pi`, & jalankan jeda serap `15 mnt` hanya bila antrean tersisa `1` pohon. | Antrean masih ada `-> S4`; Semua selesai & waktunya bilas `-> S7`; Tidak bilas `-> S9` |
| `S7: END_FLUSH` | Siklus selesai sesuai interval bilas / manual `VF`. | Buka katup ujung `VF` (`GPIO 33`) → nyalakan `SSR-25DA` selama `30–45 dtk` (`v >= 0,6 m/s`, `~4 L`) → matikan pompa dulu → tutup `VF`. | `-> S9: LOG_SYNC` |
| `S8: FAULT_SAFE` | `Flow=0 > 10 dtk`, `P < p_min`, `P > p_max`, atau `ESTOP`. | Matikan pompa segera, tutup katup aktif, nyalakan `LED_ALM` (`GPIO 2`), & catat log gangguan (`DRY_RUN`/`BRANCH_CLOG`/`P_LOW`/`P_HIGH`/`ESTOP`). | `BRANCH_CLOG`/`P_HIGH` & masih ada antrean `-> S4`; Selain itu `-> S9` |
| `S9: LOG_SYNC` | Siklus normal / gangguan selesai. | Tulis baris JSON ber-timestamp `RTC` ke `MicroSD` terlebih dulu; jika `Wi-Fi/MQTT` aktif, kirim antrean FIFO secara bertahap dan tandai sinkron saat `PUBACK`. | `-> S1: IDLE` |

**Tabel 1.13. Basis Aturan (*Rule Base*) Logika Fuzzy Penentuan Target Volume Dasar (Dikalikan Skala Adaptif `P1–P4`)**

| Aturan | Kelembapan Tanah (`VWC`) | Suhu Zona Akar (`DS18B20`) | Keluaran Dasar Dewasa ($z_r$) | Penerapan Rentang Dosis Adaptif (`P1–P4`) |
|---|---|---|---|---|
| `R1` | Kering (`< 21%`) | Panas (`> 31 °C`) | `15,0 L` | Puncak kemarau: `P1` dibatasi `3,5–4,0 L`, `P2` `9,5–10,0 L`, `P3/P4` `14,0–15,0 L` |
| `R2` | Kering (`< 21%`) | Sejuk (`<= 31 °C`) | `13,0 L` | Kebutuhan tinggi tanpa stres panas: `P1` `3,0–3,5 L`, `P2` `8,5–9,0 L`, `P3/P4` `12,5–13,5 L` |
| `R3` | Sedang (`21–30%`) | Panas (`> 31 °C`) | `11,5 L` | Pemeliharaan siang terik: `P1` `2,5–3,0 L`, `P2` `7,5–8,5 L`, `P3/P4` `11,0–12,0 L` |
| `R4` | Sedang (`21–30%`) | Sejuk (`<= 31 °C`) | `10,0 L` | Pemeliharaan standar: `P1` `2,0–2,5 L`, `P2` `6,5–7,5 L`, `P3/P4` `10,0–11,0 L` |
| `R5` | Lembap (`>= 35%` / Hujan) | Semua Suhu | `0,0 L` (*Stop*) | Penyiraman dibatalkan/dihentikan untuk mencegah *over-watering* pada tanah liat merah |

```c
// Pseudocode Prosedural (Non-OOP) Kendali Sekuensial Aman & Proteksi [P_min, P_max] (ESP32)
PROCEDURE RunPulseForTree(tree_idx, quota_L, event_started_at):
    CloseAllValves()
    OpenValve(tree_idx)                     // 1. Buka katup cabang Vi (GPIO 13/14/25/32) lebih dulu
    DelayMs(1000)                           //    Pastikan katup terbuka penuh (cegah pressure spike)
    ResetFlowCounter()
    StartPumpSSR()                          // 2. Nyalakan pompa AC via SSR-25DA (GPIO 26)
    t_zero_flow <- 0

    WHILE DeliveredLiters() < quota_L:
        IF CheckEmergencyStopBtn() OR MqttStopFlag():
            StopPumpSSR()                   // 3a. Failsafe ESTOP: matikan pompa dulu
            DelayMs(500)
            CloseValve(tree_idx)
            AppendSdFault("ESTOP", tree_idx, event_started_at, ReadFlowLPM(), ReadPressureBar(), "MANUAL_STOP")
            RETURN FAULT_ABORT_ALL

        q_lpm <- ReadFlowLPM()              // Interrupt YF-B1 (GPIO 27)
        p_bar <- ReadPressureBar()          // ADC1 GPIO 36 (0-5 bar via divider 10k/20k)

        IF q_lpm <= 0.05 THEN t_zero_flow <- t_zero_flow + 1 ELSE t_zero_flow <- 0

        IF t_zero_flow > 10 OR p_bar < cfg.p_min_bar THEN
            StopPumpSSR()                   // 3b. Failsafe Dry-Run / P_LOW: hentikan seluruh siklus
            DelayMs(500)
            CloseValve(tree_idx)
            code <- IF (t_zero_flow > 10) THEN "DRY_RUN" ELSE "P_LOW"
            AppendSdFault(code, tree_idx, event_started_at, q_lpm, p_bar, "STOP_ALL_CYCLE")
            RETURN FAULT_ABORT_ALL

        IF p_bar > cfg.p_max_bar THEN
            StopPumpSSR()                   // 3c. Failsafe Branch Clog / P_HIGH: skip pohon i, lanjut i+1
            DelayMs(500)
            CloseValve(tree_idx)
            AppendSdFault("BRANCH_CLOG", tree_idx, event_started_at, q_lpm, p_bar, "SKIP_TREE")
            RETURN FAULT_SKIP_TREE

        DelayMs(1000)

    StopPumpSSR()                           // 3d. Normal stop: matikan pompa dulu sebelum tutup katup
    DelayMs(500)
    CloseValve(tree_idx)
    UpdateTreeDeliveredTotal(tree_idx, DeliveredLiters())
    RETURN OK
```

#### C. Arsitektur Jaringan IoT 4G, *Edge Buffering* `MicroSD`, dan Kontrak Komunikasi `MQTT`

Mengacu pada kerangka 4 lapis IoT pertanian (*García et al., 2020*) serta implementasi `ESP32 + 4G LTE + MQTT + MicroSD` (*AgriEngineering 2025*; *Sharma et al., 2026*; *Borankulova et al., 2025*), jaringan dirancang agar tetap dapat dipantau dan dikendalikan jarak jauh (Bandung ↔ Subang) menembus CGNAT seluler:

1. **Topologi `ESP32 (Wi-Fi 2,4 GHz Lokal) → Router / MiFi 4G`:** Di dalam panel `IP65` dipasang satu unit `Router / MiFi 4G`. `ESP32` bertindak sebagai klien `MQTT` yang membuka koneksi *outbound* (`QoS 1`) ke *Broker MQTT*, sehingga tidak memerlukan IP publik statis, menghemat pin GPIO, dan memudahkan penggantian kartu operator seluler tanpa mengubah *firmware*.
2. **Mekanisme *Store-and-Forward* `MicroSD`:** Setiap pembacaan sensor (`10 menit` / per siklus), riwayat siram/bilas, dan alarm gangguan **selalu ditulis lebih dahulu ke `MicroSD` (`SPI`)** disertai stempel waktu `RTC DS3231` sebelum dipublikasikan ke `MQTT`. Bila koneksi 4G terputus, antrean lokal tersimpan aman dan dikirim ulang secara bertahap (*FIFO batching*) ketika koneksi pulih, lalu ditandai selesai setelah *PUBACK* `QoS 1` diterima.
3. **Deteksi Mati Daya / Sinyal (*Last Will and Testament*):** Broker `MQTT` disetel menerbitkan `{"online":false}` pada topik *heartbeat* (`retain=true`) apabila `ESP32` putus koneksi mendadak, sehingga pengguna langsung mengetahui kondisi panel di *header* dashboard.

**Tabel 1.B. Kontrak Topik dan *Payload* JSON Komunikasi `MQTT` (`Zona 1`)**

| Topik `MQTT` | Arah | QoS / Retain | Contoh *Payload* JSON *(Selaras Kolom ERD `3NF`)* | Aksi / Penyimpanan |
|---|---|---|---|---|
| `limau/z1/telemetry/sensors` | `ESP32 → Broker` | `QoS 1`, `retain=false` | `{"seq":1042,"recorded_at":"2026-12-15T06:00:05+07:00","is_offline_sync":0,"flow_lpm":0.00,"pressure_bar":0.00,"readings":[{"tree_code":"P1","raw_adc":2310,"vwc_pct":24.80,"soil_temp_c":26.40}, ...]}` | Simpan ke `sensor_logs` (`D2`) |
| `limau/z1/telemetry/irrigation` | `ESP32 → Broker` | `QoS 1`, `retain=false` | `{"seq":1043,"event_type":"IRRIGATION","tree_code":"P3","config_id":4,"trigger_mode":"AUTO_RTC","triggered_by":null,"started_at":"...","ended_at":"...","target_vol_l":14.00,"delivered_vol_l":13.90,"pulse_count":3,"duration_s":495,"flush_executed":1}` *(untuk bilas `VF`: `event_type="END_FLUSH"`, `tree_code=null`)* | Simpan ke `irrigation_events` (`D2`) |
| `limau/z1/alerts/fault` | `ESP32 → Broker` | `QoS 1`, `retain=false` | `{"seq":1045,"created_at":"...","fault_code":"BRANCH_CLOG","tree_code":"P2","event_started_at":"...","flow_lpm":0.18,"pressure_bar":2.45,"action_taken":"SKIP_TREE"}` | Simpan ke `fault_alerts` (`D2`) + Notifikasi Web |
| `limau/z1/status/heartbeat` | `ESP32 → Broker` | `QoS 1`, `retain=true` *(+ LWT)* | `{"ts":"...","online":true,"fsm":"S1_IDLE","pump_ssr":false,"active_valve":"NONE","rssi_wifi":-58,"sd_pending":0}` | Indikator status panel di *Header* UI |
| `limau/z1/cmd/control` | `Backend → ESP32` | `QoS 1`, `retain=false` | `{"cmd_id":"c-99","triggered_by":2,"action":"MANUAL_WATER" \| "RUN_FLUSH" \| "EMERGENCY_STOP","tree_code":"P2","target_vol_l":5.00}` | Teruskan via `3.0` ke `2.0` (`S4` / `S7` / `S8`) |
| `limau/z1/cmd/config` | `Backend → ESP32` | `QoS 1`, `retain=true` | `{"config_id":4,"updated_by":4,"vwc_dry_pct":21.0,"vwc_fc_pct":35.0,"pulse_max_l":5.00,"p_min_bar":0.60,"p_max_bar":2.20,"rtc_pagi":"06:30:00","rtc_sore":"16:30:00","flush_interval_cycles":3,"flush_duration_s":35,"default_calib":{"a":0.012,"b":0.00004},"trees":{...}}` | Sinkron `D3` → memori NVS `ESP32` via `3.0` |

#### D. Desain Spesifikasi Tabel (`3NF`) & *Entity Relationship Diagram* (ERD)

Memenuhi aturan perancangan basis data relasional (*Coronel & Morris*), struktur penyimpan terpusat (`D2`, `D3`, `D4`) dirancang menjadi **`7` tabel ternormalisasi (`3NF`)** yang mendukung uji banding `4` pohon sampel (`P1–P4`) terhadap `4` pohon kontrol (`K1–K4`), kalibrasi individual tiap sensor, pemisahan hak akses pengguna (`E3` vs `E4`), pencatatan siklus siram maupun bilas pipa `VF` (`event_type` `'IRRIGATION'` vs `'END_FLUSH'`), serta proteksi anti-duplikasi `UQ1` saat unggah ulang *buffer* `MicroSD`. Spesifikasi atribut setiap tabel disajikan pada **Tabel 1.C–1.I**, diikuti skema relasi ERD pada **Gambar 1.Z** (`erd_database_kebun_kecil.png`).

**Tabel 1.C. Spesifikasi Tabel `trees` (Master Pohon Uji `P1–P4` & Kontrol `K1–K4`)**

| Nama Field | Tipe Data | Panjang | Kunci | Null | Keterangan |
|---|---|---:|---|---|---|
| `tree_id` | `INT` | `11` | `PK` | `NOT NULL` | `AUTO_INCREMENT`, ID pohon (`1..4` sampel, `5..8` kontrol) |
| `tree_code` | `VARCHAR` | `10` | `UQ` | `NOT NULL` | Kode pohon (`'P1'..'P4'` sampel sistem, `'K1'..'K4'` kontrol manual) |
| `tree_group` | `ENUM('SAMPLE','CONTROL')` | `—` | — | `NOT NULL` | Kelompok uji banding TA (`'SAMPLE'` utk `P1–P4`, `'CONTROL'` utk `K1–K4`) |
| `initial_height_cm` | `DECIMAL` | `5,1` | — | `NOT NULL` | Tinggi awal survei (`46.0`, `100.0`, `250.0`, `210.0` cm utk sampel & ukur awal kontrol) |
| `dose_min_l` | `DECIMAL` | `4,2` | — | `NULL` | Batas bawah dosis adaptif (`3.00`/`8.00`/`12.00` L; `NULL` utk `'CONTROL'`) |
| `dose_max_l` | `DECIMAL` | `4,2` | — | `NULL` | Batas atas dosis adaptif (`4.00`/`10.00`/`15.00` L; `NULL` utk `'CONTROL'`) |
| `valve_gpio` | `TINYINT` | `3` | — | `NULL` | Pin GPIO Relay katup cabang (`13, 14, 25, 32`; `NULL` utk `'CONTROL'`) |
| `sensor_channel` | `TINYINT` | `2` | — | `NULL` | Kanal ADC `ADS1115` sensor lengas (`0..3` utk `A0..A3`; `NULL` utk `'CONTROL'`) |
| `calib_a` | `DECIMAL` | `10,6` | — | `NULL` | Konstanta `a` kalibrasi individual sensor ke-`i` pada $y=1/(a+bx)$ (`NULL` utk `'CONTROL'`) |
| `calib_b` | `DECIMAL` | `10,6` | — | `NULL` | Konstanta `b` kalibrasi individual sensor ke-`i` pada $y=1/(a+bx)$ (`NULL` utk `'CONTROL'`) |
| `status_health` | `ENUM('BAIK','KERDIL')` | `—` | — | `NOT NULL` | Kondisi awal tanaman (`'BAIK'`, `'KERDIL'`) |

**Tabel 1.D. Spesifikasi Tabel `sensor_logs` (Telemetri Periodik Tiap `10 Menit`)**

| Nama Field | Tipe Data | Panjang | Kunci | Null | Keterangan |
|---|---|---:|---|---|---|
| `log_id` | `BIGINT` | `20` | `PK` | `NOT NULL` | `AUTO_INCREMENT`, ID unik rekaman telemetri |
| `tree_id` | `INT` | `11` | `FK, UQ1` | `NOT NULL` | Relasi ke `trees.tree_id` *(bagian kunci komposit anti-duplikasi `UQ1`)* |
| `raw_adc` | `SMALLINT` | `6` | — | `NOT NULL` | Nilai mentah ADC 16-bit `ADS1115` (*moving average* `10×`) |
| `vwc_pct` | `DECIMAL` | `5,2` | — | `NOT NULL` | Kadar air tanah hasil kalibrasi non-linear sensor ke-`i` (`%`) |
| `soil_temp_c` | `DECIMAL` | `4,2` | — | `NOT NULL` | Suhu tanah kedalaman `15–20 cm` dari `DS18B20` (`°C`) |
| `flow_lpm` | `DECIMAL` | `5,2` | — | `NULL` | Debit manifold induk `YF-B1` sesaat saat sampel dibaca (`L/mnt`; `0`/`NULL` saat *idle*) |
| `pressure_bar` | `DECIMAL` | `4,2` | — | `NULL` | Tekanan manifold hilir filter sesaat (`bar`; `0`/`NULL` saat *idle*) |
| `is_offline_sync` | `BOOLEAN` | `1` | — | `NOT NULL` | Penanda `1` jika berasal dari unggah ulang *buffer* `MicroSD` |
| `recorded_at` | `DATETIME` | `—` | `UQ1` | `NOT NULL` | Stempel waktu akurat `RTC DS3231` (`UQ1(tree_id, recorded_at)` cegah duplikasi *backfill*) |

**Tabel 1.E. Spesifikasi Tabel `irrigation_events` (Riwayat Siklus Penyiraman & Bilas `Auto End-Flush VF`)**

| Nama Field | Tipe Data | Panjang | Kunci | Null | Keterangan |
|---|---|---:|---|---|---|
| `event_id` | `BIGINT` | `20` | `PK` | `NOT NULL` | `AUTO_INCREMENT`, ID unik peristiwa penyiraman atau bilas pipa |
| `tree_id` | `INT` | `11` | `FK` | `NULL` | Relasi ke `trees.tree_id` (`1..4` `'SAMPLE'` utk `'IRRIGATION'`; **`NULL` utk bilas pipa induk `'END_FLUSH'`**) |
| `config_id` | `INT` | `11` | `FK` | `NOT NULL` | Relasi ke `system_config.config_id` (versi parameter sistem yang berlaku saat eksekusi) |
| `triggered_by` | `INT` | `11` | `FK` | `NULL` | Relasi ke `users.user_id` (`NULL` utk `AUTO_RTC`/`BTN_S13`; terisi bila `MQTT_APP` termasuk bilas manual `VF`) |
| `event_type` | `ENUM('IRRIGATION','END_FLUSH')` | `—` | `UQ1` | `NOT NULL` | Jenis aksi (`'IRRIGATION'` utk siram pohon `V1–V4`; `'END_FLUSH'` utk bilas pipa induk via `VF`) |
| `trigger_mode` | `ENUM('AUTO_RTC','BTN_S13','MQTT_APP')` | `—` | — | `NOT NULL` | Pemicu siklus (`'AUTO_RTC'`, `'BTN_S13'`, `'MQTT_APP'`) |
| `target_vol_l` | `DECIMAL` | `5,2` | — | `NOT NULL` | Volume target hasil inferensi Fuzzy/manual (`L`), atau target bilas `VF` (`mis. 4,00` L) |
| `delivered_vol_l` | `DECIMAL` | `5,2` | — | `NOT NULL` | Volume aktual terukur oleh `YF-B1` (`L`) baik untuk siram maupun bilas `VF` |
| `pulse_count` | `TINYINT` | `3` | — | `NOT NULL` | Jumlah putaran *Pulse Drip* (`maks 5 L/putaran`; `0` utk `'END_FLUSH'`) |
| `duration_s` | `INT` | `11` | — | `NOT NULL` | Akumulasi durasi katup aktif dalam detik (tidak termasuk jeda serap 15 mnt; `30–45` dtk utk `VF`) |
| `flush_executed` | `BOOLEAN` | `1` | — | `NOT NULL` | Penanda `1` jika siklus `'IRRIGATION'` diikuti bilas `VF` (atau `1` pada baris `'END_FLUSH'`) |
| `started_at` | `DATETIME` | `—` | `UQ1` | `NOT NULL` | Waktu `RTC` katup `Vi`/`VF` mulai dibuka (`UQ1(event_type, started_at)` anti-duplikasi saat `tree_id NULL`) |
| `ended_at` | `DATETIME` | `—` | — | `NULL` | Waktu pompa dimatikan & katup `Vi`/`VF` ditutup |

**Tabel 1.F. Spesifikasi Tabel `fault_alerts` (Log Anomali Hidrolika & *Emergency STOP*)**

| Nama Field | Tipe Data | Panjang | Kunci | Null | Keterangan |
|---|---|---:|---|---|---|
| `alert_id` | `BIGINT` | `20` | `PK` | `NOT NULL` | `AUTO_INCREMENT`, ID unik alarm gangguan |
| `tree_id` | `INT` | `11` | `FK` | `NULL` | Relasi ke `trees.tree_id` (`NULL` utk gangguan hulu `DRY_RUN`/`P_LOW`/`ESTOP`) |
| `event_id` | `BIGINT` | `20` | `FK` | `NULL` | Relasi ke `irrigation_events.event_id` (`NULL` bila gangguan di luar sesi pohon) |
| `resolved_by` | `INT` | `11` | `FK` | `NULL` | Relasi ke `users.user_id` (`NULL` hingga gangguan diverifikasi mitra/tim) |
| `fault_code` | `ENUM('DRY_RUN','BRANCH_CLOG','P_LOW','P_HIGH','ESTOP')` | `—` | `UQ1` | `NOT NULL` | Kode anomali hidrolika & *emergency stop* |
| `pressure_bar` | `DECIMAL` | `4,2` | — | `NOT NULL` | Tekanan sesaat saat gangguan terdeteksi (`bar`) |
| `flow_lpm` | `DECIMAL` | `5,2` | — | `NOT NULL` | Debit sesaat saat gangguan terdeteksi (`L/mnt`) |
| `action_taken` | `VARCHAR` | `64` | — | `NOT NULL` | Aksi *failsafe* aktual (`'STOP_ALL_CYCLE'`, `'SKIP_TREE'`, `'MANUAL_STOP'`) |
| `resolved` | `BOOLEAN` | `1` | — | `NOT NULL` | Status verifikasi/penanganan mitra (`0/1`) |
| `created_at` | `DATETIME` | `—` | `UQ1` | `NOT NULL` | Stempel waktu `RTC` kejadian (`UQ1(fault_code, created_at)` anti-duplikasi *backfill*) |

**Tabel 1.G. Spesifikasi Tabel `growth_records` (Log Pengamatan Agronomi `P1–P4` & Kontrol `K1–K4`)**

| Nama Field | Tipe Data | Panjang | Kunci | Null | Keterangan |
|---|---|---:|---|---|---|
| `growth_id` | `INT` | `11` | `PK` | `NOT NULL` | `AUTO_INCREMENT`, ID rekaman pengamatan lapangan |
| `tree_id` | `INT` | `11` | `FK` | `NOT NULL` | Relasi ke `trees.tree_id` (`'P1..P4'` sampel & `'K1..K4'` kontrol pembanding) |
| `observer_id` | `INT` | `11` | `FK` | `NOT NULL` | Relasi ke `users.user_id` (petugas pencatat lapangan) |
| `height_cm` | `DECIMAL` | `5,1` | — | `NOT NULL` | Tinggi pohon terukur meteran (`cm`) |
| `fruit_count` | `SMALLINT` | `5` | — | `NOT NULL` | Jumlah buah terhitung per kunjungan |
| `fruit_grade` | `ENUM('NIHIL','KECIL','BESAR','PANEN')` | `—` | — | `NOT NULL` | Fase buah (`'NIHIL'`, `'KECIL'`, `'BESAR'`, `'PANEN'`) |
| `stem_diam_mm` | `DECIMAL` | `5,1` | — | `NULL` | Diameter batang bawah (`mm`, opsional pengamatan) |
| `measured_at` | `DATE` | `—` | — | `NOT NULL` | Tanggal pengukuran lapangan |

**Tabel 1.H. Spesifikasi Tabel `system_config` (Parameter Global *Remote Tuning* & Jadwal Operasi)**

| Nama Field | Tipe Data | Panjang | Kunci | Null | Keterangan |
|---|---|---:|---|---|---|
| `config_id` | `INT` | `11` | `PK` | `NOT NULL` | `AUTO_INCREMENT`, ID versi konfigurasi (`dirujuk oleh irrigation_events.config_id`) |
| `updated_by` | `INT` | `11` | `FK` | `NOT NULL` | Relasi ke `users.user_id` (pengguna pengubah konfigurasi terakhir) |
| `vwc_dry_pct` | `DECIMAL` | `4,1` | — | `NOT NULL` | Ambang batas kering pemicu siram (`% VWC`, default `21.0`) |
| `vwc_fc_pct` | `DECIMAL` | `4,1` | — | `NOT NULL` | Batas atas *Field Capacity* / henti siram (`% VWC`, default `35.0`) |
| `default_calib_a` | `DECIMAL` | `10,6` | — | `NOT NULL` | Konstanta default `a` model hiperbolik $y = 1/(a+bx)$ (*fallback*) |
| `default_calib_b` | `DECIMAL` | `10,6` | — | `NOT NULL` | Konstanta default `b` model hiperbolik $y = 1/(a+bx)$ (*fallback*) |
| `pulse_max_l` | `DECIMAL` | `4,2` | — | `NOT NULL` | Kuota maksimum air per putaran *Pulse Drip* (`5.00` L) |
| `p_min_bar` | `DECIMAL` | `4,2` | — | `NOT NULL` | Ambang tekanan bawah deteksi *dry-run* / filter kotor (`bar`) |
| `p_max_bar` | `DECIMAL` | `4,2` | — | `NOT NULL` | Ambang tekanan atas deteksi cabang mampet (`bar`) |
| `rtc_pagi` | `TIME` | `—` | — | `NOT NULL` | Jadwal cek pagi (hindari penguapan siang, default `06:30:00`) |
| `rtc_sore` | `TIME` | `—` | — | `NOT NULL` | Jadwal cek sore (default `16:30:00`) |
| `flush_interval_cycles` | `TINYINT` | `3` | — | `NOT NULL` | Frekuensi otomatis katup bilas `VF` (mis. tiap `3` siklus) |
| `flush_duration_s` | `TINYINT` | `3` | — | `NOT NULL` | Durasi bukaan katup bilas *Auto End-Flush* `VF` (`30–45` dtk, default `35`) |
| `updated_at` | `DATETIME` | `—` | — | `NOT NULL` | Waktu sinkronisasi terakhir via MQTT |

**Tabel 1.I. Spesifikasi Tabel `users` (Akun Pengguna *Dashboard Web/HP*: `E3` & `E4`)**

| Nama Field | Tipe Data | Panjang | Kunci | Null | Keterangan |
|---|---|---:|---|---|---|
| `user_id` | `INT` | `11` | `PK` | `NOT NULL` | `AUTO_INCREMENT`, ID unik akun pengguna dashboard |
| `username` | `VARCHAR` | `32` | `UQ` | `NOT NULL` | Nama akun login unik (`mitra_ciberes`, `qarnie`, `ariq`, `daffa`) |
| `full_name` | `VARCHAR` | `64` | — | `NOT NULL` | Nama lengkap pengguna atau petugas kebun |
| `password_hash` | `VARCHAR` | `255` | — | `NOT NULL` | Hash kata sandi login terenkripsi (*bcrypt / Argon2*) |
| `role` | `ENUM('MITRA','PENGAMAT','ADMIN')` | `—` | — | `NOT NULL` | Peran akses sesuai DFD (`'MITRA'`, `'PENGAMAT'`, `'ADMIN'`) |
| `is_active` | `BOOLEAN` | `1` | — | `NOT NULL` | Status aktif akun (`1` aktif, `0` nonaktif) |
| `created_at` | `DATETIME` | `—` | — | `NOT NULL` | Stempel waktu pembuatan akun |

* **[Sisipkan Gambar: [`erd_database_kebun_kecil.png`](erd_database_kebun_kecil.png)]** — *Gambar 1.Z. Entity Relationship Diagram (ERD Crow's Foot 3NF, 7 Tabel) Basis Data Sistem Kebun Kecil.*

#### E. Desain Antarmuka Pengguna (*Wireframe* Hitam-Putih Low-Fidelity `Web` & `Mobile HP`)

Sesuai ketentuan perancangan antarmuka tahap `CD-3`, desain UI disajikan dalam bentuk **sketsa *wireframe* hitam-putih *low-fidelity*** (**Gambar 1.W**, `wireframe_ui_dashboard_kebun_kecil.png`) untuk menekankan hierarki navigasi, letak tombol kritis, dan pemisahan peran sebelum pewarnaan dan implementasi kode aplikasi Web responsif (*Mobile-First* / PWA):

* **[Sisipkan Gambar: [`wireframe_ui_dashboard_kebun_kecil.png`](wireframe_ui_dashboard_kebun_kecil.png)]** — *Gambar 1.W. Sketsa Wireframe Antarmuka Pengguna Dashboard Web Desktop (`E4`) dan Mobile HP Mitra (`E3`).*

Antarmuka terdiri atas empat area fungsional utama:
1. **Bilah Status & Keamanan Hulu:** Menampilkan indikator koneksi `4G / MQTT` (berbasis LWT), waktu `RTC DS3231`, status pompa `SSR-25DA`, dan jumlah antrean log *offline* yang masih tertahan di `MicroSD`.
2. **Kartu Pemantauan Per Pohon (`P1–P4`):** Menampilkan `% VWC`, suhu tanah `DS18B20`, target dosis adaptif (`3–4 L`, `8–10 L`, `12–15 L`), status katup `V1–V4`, serta tombol pemicu siram manual per pohon.
3. **Panel Kontrol Aktuator & Hidrolika:** Memuat tombol `[SIRAM OTOMATIS]`, tombol kontras tinggi **`[EMERGENCY STOP]`** yang memutus `SSR` pompa dan menutup semua katup, tombol bilas **`[JALANKAN AUTO END-FLUSH VF]`**, serta indikator debit `YF-B1` (`1,5–2,0 L/mnt`) dan tekanan hilir `[P_min..P_max]`.
4. **Grafik Tren, *Remote Tuning* (`Web E4`), & Tampilan Ringkas (`HP Mitra E3`):** Tampilan desktop menyediakan grafik garis `% VWC`/volume air, grafik batang pertumbuhan `P1–P4` vs kontrol `K1–K4`, form input data pertumbuhan, form *remote tuning* ambang `VWC`/koefisien kalibrasi `a, b`/jadwal RTC/batas tekanan, serta tombol ekspor `.csv`. Tampilan *mobile* disederhanakan khusus pekerja/mitra untuk kendali cepat `SIRAM MANUAL` / `STOP DARURAT`, melihat `% VWC` tiap pohon, dan menerima notifikasi gangguan berbahasa sederhana.

**Justifikasi Pemilihan Web Responsif (`PWA`) dibanding Bot *Chat* (WhatsApp/Telegram) Saja:** Meskipun pekerja kebun akrab dengan aplikasi *chat*, penggunaan bot *chat* tunggal tidak memadai untuk kondisi riil `Kebun Kecil` dan kebutuhan riset TA: (1) kendali **`EMERGENCY STOP`** dan pemantauan status *live* katup/`LWT` menuntut latensi *real-time* yang tidak dijamin oleh antrean pesan *chat* (dan bot WA tidak resmi berisiko *logout*/pemblokiran), (2) *remote tuning* koefisien kalibrasi `a, b` per sensor dan pencatatan pertumbuhan `8` pohon (`P1–P4` & `K1–K4`) rentan kesalahan ketik bila dilakukan via perintah teks *chat*, serta (3) unggah ulang ratusan log *offline* dari `MicroSD` membutuhkan deduplikasi `UQ1` ke basis data `3NF` agar tidak membanjiri ruang *chat* pengguna. Untuk tetap menjaga kemudahan pekerja kebun, pengoperasian lapangan tetap bertumpu pada **tombol fisik tunggal `S-13`** (`<= 30 mnt` pelatihan) serta tampilan *mobile* `E3` yang ringkas, sedangkan pesan *chat* (WA/Telegram) dapat ditambahkan di sisi *backend* sebagai kanal notifikasi alarm pasif dari `fault_alerts`.

---

### 1.3.5. Representasi Model Matematis Sistem

Lima model matematis berikut menjadi dasar pemrograman *firmware* `ESP32`, verifikasi hidrolika pipa, pengujian keseragaman distribusi penetes, dan analisis kelayakan ekonomi proyek:

$$\theta_v(i) = \frac{1}{a_i + b_i \cdot \overline{ADC}(i)}, \quad \text{dengan } \overline{ADC}(i) = \frac{1}{N} \sum_{k=1}^{N} ADC_k(i),\; N = 10,\; i \in \{1, 2, 3, 4\} \tag{1}$$

$$h_f = \frac{10{,}67 \cdot L \cdot Q^{1{,}852}}{C^{1{,}852} \cdot D^{4{,}8704}}, \quad v = \frac{4Q}{\pi D^2} \ge 0{,}6\text{ m/s} \quad (\text{syarat Auto End-Flush}) \tag{2}$$

$$CU = \left[ 1 - \frac{\sum_{j=1}^{n} |q_j - \bar{q}|}{n \cdot \bar{q}} \right] \times 100\% \ge 85\% \quad (\text{keseragaman distribusi penetes, S-02}) \tag{3}$$

$$V_{\text{target}}(i) = \min\!\left(V_{\max,i},\; \max\!\left(V_{\min,i},\; k_{\text{tajuk}}(i) \cdot \frac{\sum_{r} (w_r \cdot z_r)}{\sum_{r} w_r}\right)\right), \quad H_{\text{total}} = H_{\text{statis}} + H_{\text{drawdown}} + \Delta z + h_f + H_{\text{minor}} + h_{\text{emiter}} \tag{4}$$

$$\text{Payback Period (bulan)} = \frac{\text{CAPEX}_{\text{penuh}}}{\text{Biaya\_manual\_bulanan} - \text{OPEX\_listrik\_rawat\_bulanan}} \tag{5}$$

**Keterangan variabel:**
* Pada **(1)** *(Duarte et al., 2021; Dafonte et al., 2024)*: $\theta_v(i)$ adalah kadar air volumetrik terkalibrasi ($\text{m}^3/\text{m}^3$ atau $\%$) pohon ke-$i$; $a_i$ dan $b_i$ adalah konstanta regresi hiperbolik non-linear hasil kalibrasi gravimetri tanah merah Ciberes per unit sensor ke-$i$; serta $\overline{ADC}(i)$ adalah rerata bergerak $N=10$ pembacaan `ADS1115` 16-bit.
* Pada **(2)** *(Lavanholi et al., 2018)*: $h_f$ adalah rugi gesek pipa (m); $L$ panjang pipa (m); $Q$ debit aliran ($\text{m}^3/\text{s}$); $C$ koefisien Hazen-Williams (`140` untuk PE/HDPE); $D$ diameter dalam pipa (m); dan $v$ kecepatan aliran (m/s). Pada desain bilas `VF` ($Q = 6{,}0\text{ L/mnt}$, $D = 13{,}6\text{ mm}$), diperoleh $v = 0{,}69\text{ m/s} \ge 0{,}60\text{ m/s}$.
* Pada **(3)**: $CU$ adalah koefisien keseragaman *Christiansen* ($\%$); $q_j$ debit titik penetes ke-$j$ (L/jam); $\bar{q}$ debit rata-rata; dan $n$ jumlah titik penetes uji (`8` titik di Zona 1).
* Pada **(4)**: $V_{\text{target}}(i)$ adalah target air per pohon (L) yang dibatasi dalam rentang aman $[V_{\min,i}, V_{\max,i}]$ (`3–4 L` untuk `P1`, `8–10 L` untuk `P2`, `12–15 L` untuk `P3/P4`); $w_r$ dan $z_r$ adalah derajat aktivasi serta keluaran crisp aturan Fuzzy ke-$r$; serta $H_{\text{total}}$ adalah kebutuhan *Total Dynamic Head* pompa (m). Pada skenario simulasi dasar sumur bor (`H_statis = 6,0 m`, `H_drawdown = 1,5 m`, `Δz = 0,5 m`, `H_minor = 2,5 m`, `h_emiter = 10,20 m` [1 bar], `h_f ≈ 0,08 m`), diperoleh `TDH = 20,78 m <= 27,0 m` kapasitas pompa `125 W` *(nilai `H_statis` final akan diperbarui sesuai pengukuran sumur bor aktual)*.
* Pada **(5)**: $\text{CAPEX}_{\text{penuh}}$ adalah total biaya investasi sistem penuh `73` pohon (`~Rp8,52 juta` pada simulasi zonasi `1` flow induk + `6` blok zona), dibandingkan terhadap penghematan upah manual `2` pekerja + bensin `Alkon` (`~Rp200 rb + Rp25 rb` per `3–4` hari kering) dikurangi biaya listrik PLN + perawatan bulanan (estimasi simulasi balik modal `~7,0 bulan`).

---

### 1.3.6. Pembaruan Protokol Verifikasi & Pengujian Sistem (`Porsi Software/IoT` & `S-05` pada `Tabel 1.15`)

Untuk menyelaraskan `Tabel 1.15` pada draf `CD-3` (`25 Nov`) dengan arsitektur akhir, baris pengujian yang melibatkan Anggota 3 dan batas bilas `VF` diperbarui menjadi berikut *(kolom `Hasil Ukur` tetap dikosongkan untuk diisi saat pengujian lapangan TA)*:

| Kode | Parameter Uji | Target Lulus | Alat & Mekanisme Pengujian | PIC | Hasil Ukur |
|---|---|---|---|---|---|
| `S-03` | Durasi siklus penuh `4` pohon + bilas `VF` | `<= 4,0 jam` *(simulasi `37,61 mnt`)* | Catat waktu mulai (`started_at`) hingga selesai (`ended_at`) siklus sekuensial `P1–P4` + jeda serap + bilas `VF` melalui stempel waktu `RTC DS3231` di `irrigation_events`. | Anggota 3 | |
| `S-05` | Filtrasi & *Auto End-Flush* (`VF`) | `120–150 mesh`; `v >= 0,6 m/s` (`Q >= 6,0 L/mnt`) | Ukur debit buang katup `VF` memakai ember tera & *stopwatch* (`target >= 6,0 L/mnt → v = 0,69 m/s` pada pipa `PE 16 mm`) serta uji alarm `[p_min_bar, p_max_bar]` pada `fault_alerts`. | Anggota 1 & 2 *(log oleh Anggota 3)* | |
| `S-13` | Kemudahan operasi tombol tunggal & UI HP | Latih pekerja `<= 30 mnt` | Uji coba langsung pengoperasian tombol fisik `S-13 / STOP` (`GPIO 16`) dan kontrol cepat tampilan *mobile* HP Mitra (`E3`). | Anggota 1 & 3 | |
| `KAL` | Akurasi kalibrasi non-linear sensor lengas | $R^2 \ge 0{,}90$; $\text{RMSE} \le 2\%$ | Bandingkan keluaran model hiperbolik $y = 1/(a_i + b_i \cdot \overline{ADC})$ keempat sensor `ADS1115` terhadap uji gravimetri oven `105 °C` tanah merah Ciberes. | Anggota 1 & 3 | |
| `IoT` | Kestabilan jaringan `4G`, *Store-and-Forward* `MicroSD`, & Anti-Duplikasi `UQ1` | Data sinkron `100%`, `0` duplikat, `RSSI/RSRP` terukur | Ukur kuat sinyal seluler (`RSSI/RSRP/SINR`) di panel `IP65`; simulasikan pemutusan koneksi `4G` selama `24–72 jam` dan pastikan antrean `MicroSD` tersinkron penuh ke `7` tabel DB tanpa duplikasi `UQ1`. | Anggota 3 | |

---

### 1.3.7. Pembaruan Daftar Perangkat Lunak Pengembangan (`Subbab 1.3.7` pada `CD-3`)

Menggantikan penyebutan *"Basis Data Time-Series"* pada draf `25 Nov` agar selaras dengan skema relasional `ERD 3NF`:

* **Perancangan Hardware & Diagram Non-OOP:** `KiCad` (*skematik & layout PCB panel IP65*) serta `Draw.io (diagrams.net)` (*Diagram Blok, Flowchart ISO 5807, Skema Pemipaan 2 Jalur, DFD Level 0 & 1, ERD Crow's Foot 3NF, dan Wireframe UI Low-Fidelity*).
* **Pengembangan *Firmware* Terstruktur:** `Arduino IDE / PlatformIO` (`C/C++` Prosedural / Non-OOP pada `ESP32`, pustaka `Adafruit_ADS1X15`, `OneWire / DallasTemperature`, `RTClib`, `SD`, dan `PubSubClient` MQTT).
* **Middleware, Basis Data Relasional, & Web Dashboard:** `Broker MQTT` (`Mosquitto / EMQX` dengan `QoS 1` & *Last Will and Testament*), layanan *Backend Ingestion Worker* (`REST/WebSocket API`), sistem basis data relasional **`RDBMS MySQL 8.0 / PostgreSQL`** (`7` tabel `3NF` dengan `AUTO_INCREMENT` dan kunci unik `UQ1`), serta *Framework Web Responsif (Mobile-First / PWA)* untuk antarmuka `E3` dan `E4`.
* **Analisis & Simulasi Data:** `Microsoft Excel` (simulasi hidrolika, kelistrikan, komparasi, matriks scoring, & RAB) serta `Python 3` (*curve fitting* kalibrasi non-linear $y = 1/(a+bx)$, pembersihan *raw data*, dan visualisasi grafik uji banding `P1–P4` vs `K1–K4`).

---

### Pembaruan Porsi Anggota 3 pada `Subbab 1.4.2` (Jobdesk) & `Subbab 1.4.3` (RAB)

1. **Pembaruan Baris `Anggota 3 (Qarnie)` pada `Tabel 1.18` (`Subbab 1.4.2`):**
   * **Persiapan, Desain & Instalasi:** (1) Koding *firmware* `ESP32` Non-OOP (baca `ADS1115`/`DS18B20`/`YF-B1`/tekanan, jadwal `RTC`, Fuzzy + *Pulse Drip*, kendali terpisah pompa `SSR-25DA` & katup `V1–V4/VF`, tombol `S-13/STOP`, proteksi `[p_min, p_max]`); (2) Hubungkan `ESP32` via `Wi-Fi` lokal → `Router / MiFi 4G` (`MQTT QoS 1 + LWT`) ke database `3NF` (`7` tabel) + *store-and-forward* `MicroSD`; (3) Bangun *Web Dashboard* responsif (`E3` HP Mitra & `E4` Pengamat, termasuk *remote tuning*).
   * **Kalibrasi:** Olah *raw data* gravimetri & gelas ukur dari Anggota 1 menjadi konstanta regresi hiperbolik $y = 1/(a+bx)$ (`calib_a`, `calib_b`) dan faktor konversi Liter di *firmware* `ESP32`.
   * **Uji Coba (*Testing*):** Uji logika siram otomatis/manual, proteksi `[p_min, p_max]`/`ESTOP`, kestabilan sinyal `4G/MQTT`, serta simulasi *offline backfill* `MicroSD` (`100%` sinkron tanpa duplikat `UQ1`).
   * **Pengumpulan & Olah Data:** Terima dan bersihkan *raw data* sensor & lapangan dari Anggota 1, hitung total pemakaian air (`'IRRIGATION'` vs `'END_FLUSH'`), serta susun grafik evaluasi pertumbuhan & buah **`P1–P4` vs kontrol `K1–K4`**.
   * **Laporan `CD-3` / TA:** Tulis bagian perancangan perangkat lunak Non-OOP (`DFD 0/1`, `Flowchart`, `FSM`, `7` Tabel `3NF + ERD`, `Wireframe UI`), jaringan IoT, serta bab pengolahan & analisis data.
2. **Penyelarasan Item `2.7` pada `Tabel 1.19` (`Subbab 1.4.3` RAB Fase 1):**
   * Item `2.7` dikunci menjadi **`Router / MiFi 4G LTE (Wi-Fi Lokal ↔ Seluler 4G) + Antena/Charger`** (`1` unit, `Rp250.000–Rp350.000`) sesuai keputusan topologi jaringan `ESP32 Wi-Fi → Router 4G`.

---

### Daftar Pustaka Tambahan Format IEEE Siap Tempel (`[15]..[25]`)

*(Melengkapi pustaka `[1]..[14]` pada `CD3_Draft_Kebun_Kecil.docx` agar melampaui syarat **Level-4 Rubrik `PTA 2627` (`> 15` pustaka)** dengan referensi yang seluruhnya terverifikasi di folder [`sumber/referensi jurnal/`](../sumber/referensi%20jurnal/))*

* `[15]` L. García, L. Parra, J. M. Jimenez, J. Lloret, and P. Lorenz, “IoT-Based Smart Irrigation Systems: An Overview on the Recent Trends on Sensors and IoT Systems for Irrigation in Precision Agriculture,” *Sensors*, vol. 20, no. 4, p. 1042, 2020, doi: 10.3390/s20041042.
* `[16]` J. Dafonte, M. Á. González, E. Comesaña, M. T. Teijeiro, and J. J. Cancela, “Soil Water Status Monitoring System with Proximal Low-Cost Sensors and LoRa Technology for Smart Water Irrigation in Woody Crops,” *Sensors*, vol. 24, no. 24, art. no. 8104, 2024, doi: 10.3390/s24248104.
* `[17]` G. P. Pereira, M. Z. Chaari, and F. Daroge, “IoT-Enabled Smart Drip Irrigation System Using ESP32,” *IoT*, vol. 4, no. 3, pp. 221–243, Jul. 2023, doi: 10.3390/iot4030012.
* `[18]` V.-D. Bajenaru, S.-E. Istriteanu, and D.-I. Stanciu, “IoT Monitoring System for Soil Aridification Stage Validated Through Data Analysis and Correlation,” *AgriEngineering*, vol. 7, no. 11, art. no. 358, Oct. 2025, doi: 10.3390/agriengineering7110358.
* `[19]` S. Sharma, D. Mishra, A. Yadav, B. Gami, and E. S. Madhan, “A Low-Cost Intelligent Water Quality Monitoring System with On-Device Machine Learning and Cloud Integration,” *Scientific Reports*, 2026, doi: 10.1038/s41598-026-37287-3.
* `[20]` G. Borankulova, G. Altybayev, A. Tungatarova, B. Yeraliyeva, S. Dulatbayeva, A. Murzakhmetov, and S. Bekbolatov, “Development of Real-Time Water-Level Monitoring System for Agriculture,” *Sensors*, vol. 25, no. 17, art. no. 5564, Sep. 2025, doi: 10.3390/s25175564.
* `[21]` S. Ghanghas, N. Sihag, and P. Dhanger, “Smart water management in agriculture: convergence of sensors, imaging, AI, precision irrigation, and robotics systems,” *Frontiers in Water*, vol. 8, art. no. 1973897, Oct. 2026, doi: 10.3389/frwa.2026.1973897.
* `[22]` T. F. Duarte, T. J. Araújo da Silva, E. M. Bonfim-Silva, and M. Koetz, “Using Arduino sensors to monitor vacuum gauge and soil water moisture,” *DYNA*, vol. 88, no. 219, pp. 190–196, Oct.–Dec. 2021, doi: 10.15446/dyna.v88n219.94121.
* `[23]` R. Budiarto, R. Poerwanto, E. Santosa, and D. Efendi, “The Potentials of Limau (*Citrus amblycarpa* Hassk. Ochse) as A Functional Food and Ornamental Mini Tree based on Metabolomic and Morphological Approaches,” *Journal of Tropical Crop Science*, vol. 4, no. 2, pp. 49–57, Jun. 2017, doi: 10.29244/jtcs.4.2.49-57.
* `[24]` International Electrotechnical Commission, *Low-voltage electrical installations — Part 7-705: Requirements for special installations or locations — Agricultural and horticultural premises*, IEC 60364-7-705:2006, Geneva, Switzerland, 2006.
* `[25]` C. Coronel and S. Morris, *Database Systems: Design, Implementation, and Management*, Cengage Learning *(acuan notasi pemodelan ERD Crow's Foot 3NF)*.
