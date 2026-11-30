# Penjelasan & Alur Lengkap Bagian *Software* End-to-End (`CD-3 Kebun Kecil`)

**Disusun untuk:** Muhammad Al Qarnie (`Anggota 3` — Software, IoT, Basis Data, & Dashboard UI)  
**Tanggal:** 29 November 2026  
**Tujuan Berkas:** Pegangan mudah dipahami untuk mengingat dan menguasai alur utuh bagian *software* sistem irigasi jeruk limau **`Kebun Kecil` (`4` Pohon Sampel `P1–P4` + `4` Kontrol `K1–K4`)** — mulai dari sensor di tanah, logika di `ESP32`, antrean `MicroSD` & jalur `4G/MQTT`, penyimpanan database `3NF`, sampai ke layar Web/HP pengguna (dan sebaliknya).

**Dokumen Acuan Terkait:**
- [`SPESIFIKASI_SOFTWARE_DFD_ERD_UI_CD3.md`](SPESIFIKASI_SOFTWARE_DFD_ERD_UI_CD3.md) · [`RENCANA_ARSITEKTUR_IOT_DAN_DASHBOARD-garnie.md`](RENCANA_ARSITEKTUR_IOT_DAN_DASHBOARD-garnie.md)
- [`DRAF_SUBBAB_1_3_4_DAN_1_3_5_CD3-garnie.md`](DRAF_SUBBAB_1_3_4_DAN_1_3_5_CD3-garnie.md) · [`SPESIFIKASI_WIRING_PINOUT_DAN_SUMUR_BOR.md`](SPESIFIKASI_WIRING_PINOUT_DAN_SUMUR_BOR.md)

---

## 1. Gambaran Besar dalam 1 Gambar Sederhana

Inti sistem *software* Anda dibagi menjadi **2 wilayah kerja** agar kebun tetap aman walau sinyal internet 4G mati:

```text
[ WILAYAH 1: DI KEBUN (EDGE / OFFLINE-READY) ]
  Sensor Tanah, Suhu, Air, Tekanan, RTC, Tombol S-13
          │
          ▼  (dibaca & dihitung secara prosedural / Non-OOP)
    Otak: ESP32 (FSM S0–S9 + Fuzzy + Pulse Drip + Proteksi)
          ├──► Menggerakkan: SSR Pompa AC + Katup V1–V4 & VF + LED
          └──► Mencatat dulu ke: MicroSD (Antrean Aman Offline)
                    │
                    ▼  (kirim via Wi-Fi lokal ke Router/MiFi 4G)
════════════════════╪══════════════════════════════════════════════
                    ▼  (menembus internet seluler 4G via MQTT QoS 1)
[ WILAYAH 2: SERVER & PENGGUNA (CLOUD / WEB & HP) ]
    MQTT Broker + Backend Worker (Validasi & Anti-Duplikat UQ1)
          │
          ▼
    Database Terpusat (7 Tabel 3NF: trees, sensor_logs,
    irrigation_events, fault_alerts, growth_records, system_config, users)
          │
          ▼  (REST API / WebSocket)
    Web Dashboard Responsif:
      • HP Mitra (E3): Pantau singkat, Siram Manual, STOP DARURAT, Alarm
      • Web Pengamat (E4): Grafik tren, Input Tumbuh P1–P4 & K1–K4, Remote Tuning
```

**Prinsip Emas yang Wajib Diingat:**
1. **`ESP32` bekerja mandiri (*Edge-First*):** Keputusan menyiram, menakar liter air, mematikan pompa saat pipa mampet/kering, atau berhenti saat tombol fisik `S-13` ditekan **semua terjadi langsung di `ESP32`**. Server/Web tidak pernah mengontrol katup detik-per-detik dari jauh—server hanya mengirim perintah awal (seperti *"Mulai siram"* atau *"STOP"* atau *"Ini parameter baru"*).
2. **`MicroSD` ditulis lebih dulu daripada `MQTT`:** Setiap data selalu aman di kartu memori dulu, baru dikirim ke server saat internet ada.
3. **Alur kembali (*Web → Kebun*) wajib lewat `3.0 Bridge MQTT`:** Saat pengguna mengubah pengaturan atau menekan tombol di Web/HP, perintah masuk ke *Backend/Database* → dikirim ke topik `MQTT` → diterima `ESP32`.

---

## 2. Cerita Langkah demi Langkah: Dari Tanah Kebun Sampai ke Layar HP/Web

Bayangkan jam **`06:30:00` pagi** di Ciberes, Subang. Mari ikuti perjalanan data dan perintah dari awal hingga akhir (sesuai **FSM `S0–S9`** dan **`DFD Level 1`**):

### Tahap 1 — Bangun & Membaca Kondisi Kebun (`State S0 → S1 → S2` | `DFD Proses 1.0`)
1. **Saat alat baru dinyalakan (`S0: INIT`):**
   - `ESP32` menyalakan jalur komunikasi ke semua komponen: `I2C` (`ADS1115` & `RTC DS3231`), `1-Wire` (`DS18B20`), `SPI` (`MicroSD`), serta membaca setelan terakhir yang tersimpan di memori internal `NVS` `ESP32` (ambang kering, koefisien kalibrasi `a, b`, batas tekanan, jadwal jam siram).
   - `ESP32` lalu mencoba menyambung ke `Wi-Fi` milik `Router / MiFi 4G` di dalam boks panel `IP65` (*tanpa memblokir* proses lain kalau sinyal belum dapat).
2. **Siaga menunggu waktu (`S1: IDLE`):**
   - `ESP32` rutin mengecek: *"Apakah tombol fisik `S-13` (`GPIO 16`) ditekan? Apakah ada perintah dari HP via `MQTT`? Apakah jam di `RTC DS3231` sudah masuk jadwal pagi (`06:30`) / sore (`16:30`) atau jadwal log periodik `10 menit`?"*
   - Setiap beberapa saat (misal 30–60 dtk), `ESP32` mengirim pesan *heartbeat* ke `limau/z1/status/heartbeat` agar di atas layar Web/HP muncul tulisan **`[4G: ONLINE] [MQTT: OK]`**. Jika listrik kebun mati atau modem putus, *Broker MQTT* otomatis mengirim status **`offline`** (*Last Will and Testament / LWT*).
3. **Sensor membaca lingkungan (`S2: READ_CALIB`):**
   - **Kelembapan tanah (`4× Capacitive v1.2`):** Sinyal analog dari keempat sensor (yang ditanam sedalam `15–20 cm` di dekat akar `P1–P4`) tidak langsung masuk ke pin analog `ESP32`, melainkan masuk ke modul **`ADS1115` (`I2C`, kanal `A0–A3`)** supaya akurat `16-bit` dan tidak bentrok dengan `Wi-Fi`. `ESP32` membaca masing-masing sensor sebanyak `10 kali` lalu dirata-rata (*moving average* `10×`) untuk membuang angka lonjakan sesaat.
   - **Kalibrasi ke `% VWC`:** Angka mentah `raw_adc` tadi diubah oleh rumus di `ESP32` menjadi persen kadar air tanah nyata (`vwc_pct`) memakai model hiperbolik tanah merah Ciberes:
     $$\text{VWC} = \frac{1}{a_i + b_i \cdot \overline{\text{ADC}}(i)}$$
     Nilai konstanta `a_i` dan `b_i` milik masing-masing pohon `P1–P4` berasal dari uji tanah gravimetri.
   - **Suhu tanah (`4× DS18B20`):** `ESP32` membaca suhu akar ke-4 pohon melalui satu jalur kabel paralel (`GPIO 4`, `1-Wire`).

---

### Tahap 2 — Mikrokontroler Mengambil Keputusan (`State S3` | `DFD Proses 2.0`)
4. **Cek apakah kebun perlu disiram (`S3: FUZZY_PLAN`):**
   - Sistem **tidak memakai sensor hujan**. Sebagai gantinya, `ESP32` melihat hasil `% VWC`:
     - Jika malamnya hujan deras sehingga tanah lembap (**`VWC >= 35%`**), aturan Fuzzy `R5` memberi target `0,0 L` → penyiraman **dibatalkan otomatis** (`S3 → S9`), lalu log tetap dicatat bahwa tanah masih cukup air.
     - Jika ada pohon yang kering (**`VWC < 21%`** atau rentang sedang `< 35%`), **Logika Fuzzy** menghitung berapa liter air yang dibutuhkan berdasarkan seberapa kering tanah dan seberapa panas suhu akar (`DS18B20`).
   - **Pembatasan Dosis Aman Per Pohon (karena pohon timpang `46–250 cm`):**
     - **`P1` (`46 cm`, kerdil):** dibatasi ketat **`3–4 L/siklus`** (simulasi `3,5 L`) supaya akarnya tidak tergenang/busuk *Phytophthora*.
     - **`P2` (`100 cm`, berbuah kecil):** **`8–10 L/siklus`** (simulasi `9,0 L`).
     - **`P3` (`250 cm`) & `P4` (`210 cm`):** **`12–15 L/siklus`** (simulasi `14,0 L` & `13,0 L`).
   - **Pembagian *Pulse Drip* (`maks 5 L/putaran`):** Misalnya `P3` butuh `14 L`. Supaya tanah merah tidak meluber, `ESP32` membaginya menjadi **`3` putaran** (`5 L + 5 L + 4 L`) dan menyiram pohon `P1 → P2 → P3 → P4` **bergantian satu per satu**.

---

### Tahap 3 — Memberi Perintah ke Pompa & Katup dengan Aman (`State S4 → S5 → S6 → S7 / S8`)
5. **Urutan buka katup sebelum menyalakan pompa (`S4: ACTUATE_SEQ`):**
   - Kenapa **hanya 1 katup** dibuka dalam satu waktu? Karena kita hanya punya **1 buah *flow sensor* (`YF-B1`)** di pipa induk. Dengan menyiram bergantian, `ESP32` tahu persis liter air yang terbaca di `YF-B1` itu masuk ke pohon mana!
   - `ESP32` memastikan katup lain tertutup, lalu membuka katup pohon target (misal `V1` di `GPIO 13` melalui *Relay 6-Ch*), **menunggu `1 detik`** sampai katup terbuka penuh, baru memberi sinyal `HIGH` ke **`SSR-25DA` (`GPIO 26`)** untuk menyalakan **pompa air `AC 220V`**. *(Ini mencegah lonjakan tekanan / water hammer).*
6. **Mengawasi air mengalir & mendeteksi gangguan secara *real-time* (`S5: MONITOR`):**
   - Sambil air menetes lewat `2` penetes permukaan (`1,5–2,0 L/mnt`), `ESP32` terus menghitung pulsa dari **`YF-B1` (`GPIO 27` *interrupt*)** menjadi liter terkirim, membaca **sensor tekanan (`GPIO 36`)**, dan mengecek **tombol `STOP` (`GPIO 16`)**:
     - **Kasus Normal:** Begitu liter terukur mencapai kuota *pulse* (`<= 5 L`) atau target pohon, `ESP32` masuk ke `S6: STOP_SOAK` → **matikan pompa `SSR-25DA` dulu (`tunda 0,5 detik`), baru tutup katup `Vi`**. Jika masih ada pohon lain yang mengantre, langsung lanjut ke pohon berikutnya (jeda serap `15 menit` hanya dipakai jika pohon yang tersisa tinggal `1` pohon dan masih butuh putaran lanjutan).
     - **Kasus Tombol Darurat Ditekan (`S-13` / Tombol Merah di HP):** Seketika `ESP32` masuk `S8: FAULT_SAFE` → matikan pompa, tutup katup, nyalakan LED Merah (`GPIO 2`), catat kode **`ESTOP`**.
     - **Kasus Sumur Kering / Filter Mampet Total (`Flow = 0` selama `> 10 detik` atau `Tekanan < p_min_bar`):** Masuk `S8` → matikan pompa, tutup katup, catat kode **`DRY_RUN` / `P_LOW`**, **hentikan seluruh siklus** supaya pompa tidak terbakar.
     - **Kasus Cabang Pohon `Pi` Mampet (`Tekanan > p_max_bar`):** Masuk `S8` → matikan pompa, tutup katup `Vi`, catat kode **`BRANCH_CLOG` / `P_HIGH`**, lalu **lewati pohon itu dan tetap lanjut menyiram pohon berikutnya (`Pi+1`)**.
7. **Membilas pipa induk di akhir siklus (`S7: END_FLUSH`):**
   - Jika jumlah siklus sudah mencapai interval bilas (misal tiap `3` siklus, atau user menekan tombol bilas di Web/HP), `ESP32` membuka katup buang ujung **`VF` (`GPIO 33`)** → menyalakan pompa selama **`30–45 detik`** pada debit **`~6,0 L/mnt`** (`v = 0,69 m/s >= 0,6 m/s`) untuk membuang endapan lumpur → matikan pompa dulu → tutup `VF`.

---

### Tahap 4 — Menyimpan di `MicroSD` & Mengirim Lewat `4G/MQTT` (`State S9` | `DFD Proses 3.0`)
8. **Simpan ke `MicroSD` lebih dulu (`D1: MicroSD Buffer`):**
   - Setiap catatan telemetri sensor (`raw_adc`, `vwc_pct`, `soil_temp_c`, `flow_lpm`, `pressure_bar`, `recorded_at`), catatan siram/bilas (`irrigation_events` — termasuk jenis `'IRRIGATION'` maupun `'END_FLUSH'`), dan catatan gangguan (`fault_alerts`) **ditulis menjadi baris teks JSON ke `MicroSD` (`SPI`)** dengan waktu akurat dari **`RTC DS3231`**.
   - Jika saat itu sinyal 4G mati, tidak ada data yang hilang—`ESP32` langsung kembali siaga ke `S1: IDLE` sambil menumpuk antrean di `MicroSD` (`sd_pending` bertambah).
9. **Kirim ke *Broker MQTT* lewat `Wi-Fi → Router 4G`:**
   - Saat `Router 4G` terhubung internet, `ESP32` mengirim antrean JSON satu per satu (*FIFO batching*) dengan **`QoS 1`** ke topik:
     - `limau/z1/telemetry/sensors` *(data sensor periodik / pasca-siram)*
     - `limau/z1/telemetry/irrigation` *(riwayat siram pohon `'IRRIGATION'` & bilas pipa `'END_FLUSH'`)*
     - `limau/z1/alerts/fault` *(alarm gangguan + `event_started_at`)*
   - Baru setelah server `MQTT Broker` membalas konfirmasi penerimaan (**`PUBACK`**), `ESP32` menandai baris di `MicroSD` tersebut sudah terkirim.

---

### Tahap 5 — Server Menerima, Menyaring Duplikat, & Menyimpan ke Database (`Middleware & Persistence`)
10. **Pekerja *Backend* (*MQTT Ingestion Worker*) memproses pesan:**
    - Di sisi server, ada program *backend* yang selalu berlangganan (*subscribe*) ke semua topik `limau/z1/#`.
    - Saat pesan JSON masuk, *backend* memeriksa formatnya, menerjemahkan `tree_code` (`"P1".."P4"`) menjadi `tree_id` (`1..4`, atau `NULL` bila `event_type = "END_FLUSH"`), dan mencocokkan `event_started_at` pada pesan gangguan untuk mengisi `fault_alerts.event_id`.
    - **Proteksi Anti-Duplikat (`UQ1`):** Bila sinyal sempat putus-nyambung sehingga `ESP32` mengirim ulang paket yang sama dari `MicroSD`, database otomatis menolak duplikatnya berkat kunci unik komposit **`UQ1`**:
      - `sensor_logs`: unik berdasarkan `(tree_id, recorded_at)`
      - `irrigation_events`: unik berdasarkan `(event_type, started_at)`
      - `fault_alerts`: unik berdasarkan `(fault_code, created_at)`
11. **Disimpan ke `7` Tabel `3NF` (`D2, D3, D4`):**
    - Data operasional lapangan masuk ke **`D2`** (`sensor_logs`, `irrigation_events`, `fault_alerts`).
    - Pengaturan sistem & master pohon/akun berada di **`D3`** (`system_config`, `trees`, `users`).
    - Data pengamatan manual lapangan (tinggi cm, jumlah & fase buah) yang diinput pengamat untuk **`P1–P4` dan pohon kontrol `K1–K4`** disimpan ke **`D4`** (`growth_records`).

---

### Tahap 6 — Sampai ke Tangan Pengguna (`DFD Proses 5.0` & `4.0`)
12. **Tampil di *Web Dashboard Responsif* (`Mobile-First` / PWA):**
    - Pengguna membuka satu alamat web yang sama, lalu tampilan menyesuaikan hak akses login (`users.role`):
      - **Jika login sebagai Mitra / Pekerja kebun (`role = 'MITRA'`, `E3` di HP):**
        - Melihat status `4G ONLINE/OFFLINE`, status pompa (`IDLE / Menyiram P3`), `% VWC` & suhu tiap pohon `P1–P4`, notifikasi gangguan berbahasa sederhana (mis. *cek sumur/filter* vs *cek penetes cabang P2*) dengan tombol *"Sudah Diperiksa"* (`resolved = 1`), serta tombol cepat **`SIRAM MANUAL`**, **`BILAS VF`**, dan tombol hitam **`STOP DARURAT`**.
      - **Jika login sebagai Tim Pengamat / Anda (`role = 'PENGAMAT' / 'ADMIN'`, `E4` di Laptop):**
        - Melihat seluruh fitur di atas ditambah **grafik garis tren `% VWC` & air**, **grafik batang & form input pertumbuhan `P1–P4` vs kontrol `K1–K4`** (`growth_records`), **halaman *Remote Tuning***, serta tombol **Ekspor `.csv`** untuk olah data python/laporan TA (`DFD Proses 4.0`).

---

## 3. Alur Kebalikan: Dari Tangan Pengguna di Web/HP Kembali ke Kebun

Apa yang terjadi saat Anda atau Mitra menekan tombol di Web/HP?

1. **Saat Mitra Menekan `[SIRAM P2]`, `[JALANKAN AUTO END-FLUSH VF]`, atau `[EMERGENCY STOP]`:**
   - Web/HP mengirim permintaan ke *Backend API* (tercatat siapa `user_id`-nya).
   - *Backend* menerbitkan perintah JSON ke topik **`limau/z1/cmd/control`** (`QoS 1`).
   - `ESP32` yang sedang siaga di `S1: IDLE` (atau sedang menyiram di `S5: MONITOR` untuk kasus `EMERGENCY STOP`) menerima pesan tersebut melalui `Router 4G`, langsung menjalankan `S4` (`MANUAL_WATER`), `S7` (`RUN_FLUSH`), atau `S8` (`EMERGENCY_STOP`), lalu hasil akhirnya dicatat kembali ke `MicroSD` → `MQTT` → `irrigation_events` / `fault_alerts`.
2. **Saat Pengamat Mengubah Parameter (*Remote Tuning*) di Web Laptop:**
   - Misal Anda baru selesai mengolah *raw data* kalibrasi dari Ariq dan mendapat konstanta baru `calib_a`, `calib_b`, atau ingin mengubah ambang kering `vwc_dry_pct`, jadwal `rtc_pagi/sore`, atau batas `[p_min_bar, p_max_bar]`.
   - Web mengirim form ke *Backend* → disimpan sebagai baris versi baru di **`system_config`** (`config_id` bertambah, `updated_by` tercatat) dan/atau diperbarui di **`trees`**.
   - *Backend* menerbitkan paket JSON konfigurasi baru ke topik **`limau/z1/cmd/config`** dengan **`retain = true`**.
   - Karena **`retain = true`**, walau saat itu `ESP32` sedang *offline* atau restart, begitu `ESP32` terhubung lagi ke `MQTT Broker`, pesan konfigurasi terbaru langsung diterima otomatis, disimpan permanen ke memori **NVS `ESP32`**, dan langsung dipakai pada siklus pengecekan berikutnya!

---

## 4. Ringkasan Cepat: 3 Hal yang Paling Sering Ditanyakan Saat Presentasi / Sidang

1. **"Bagaimana kalau sinyal 4G di kebun hilang saat sedang menyiram?"**
   → Penyiraman **tetap jalan normal sampai selesai** karena jadwal `RTC`, rumus kalibrasi, Fuzzy, dan proteksi `[p_min_bar, p_max_bar]` semuanya berjalan di dalam `ESP32`. Data dicatat dulu ke `MicroSD`, lalu otomatis dikirim ke database saat sinyal kembali (`store-and-forward`), dan `UQ1` mencegah data dobel.
2. **"Kenapa pakai `Wi-Fi → Router 4G`, bukan Wi-Fi langsung atau modem SIM di ESP32?"**
   → Di kebun tidak ada Wi-Fi rumah yang stabil ke panel, sementara jaringan seluler 4G berada di balik CGNAT. Dengan `Router/MiFi 4G` di dalam panel `IP65`, `ESP32` cukup memakai Wi-Fi lokalnya untuk membuka koneksi *outbound* `MQTT`—menghemat pin GPIO `ESP32`, bebas masalah *level shifter* UART modul SIM, dan gampang ganti kartu operator jika perlu.
3. **"Kenapa rancangannya pakai DFD, Flowchart, FSM, Tabel Spesifikasi + ERD, dan Wireframe Hitam-Putih (bukan UML)?"**
   → Karena kode *firmware* `ESP32` ditulis secara **prosedural / terstruktur (Non-OOP)** sehingga wajib memakai pemodelan terstruktur (`DFD + Flowchart + FSM`), desain database wajib menampilkan rincian kolom sebelum relasi `ERD 3NF`, dan desain UI tahap perancangan (`CD-3`) berupa sketsa *low-fidelity* sebelum implementasi kode aplikasi.

---

## 5. Mengapa Memilih Web Dashboard + MQTT + Database daripada Sekadar Bot WhatsApp?

Pertanyaan ini wajar muncul karena secara kebiasaan, petani atau pekerja kebun memang **jauh lebih akrab dengan WhatsApp** dibanding membuka web dashboard baru. Pemilihan arsitektur `Web Dashboard Responsif + MQTT + Database 3NF` **bukan** sekadar mengikuti referensi jurnal, melainkan didorong oleh **kebutuhan riil di kebun Ciberes, keterbatasan teknis Bot WA, dan syarat kedalaman akademik S1 Teknik Komputer**.

### A. Kebutuhan Kenyamanan Petani Tetap Dijaga (Tanpa Memaksa Buka Web Rumit)
Di sistem Anda, pekerja kebun **tidak wajib** membuka grafik atau laptop setiap hari:
1. **Di kebun tersedia `1` tombol fisik `S-13 / STOP`** pada pintu panel `IP65` (`S-13`: pelatihan `<= 30 menit`), sehingga pekerja kebun cukup menekan satu tombol fisik untuk siram manual atau menghentikan pompa darurat.
2. **Tampilan HP Mitra (`E3`) pada *Wireframe* dibuat super ringkas** (status *online/offline*, 4 kartu pohon, `SIRAM MANUAL`, dan `STOP DARURAT`) dan dapat disematkan ke layar utama HP (*Progressive Web App / PWA*) tanpa perlu instal file APK maupun pembaruan manual.

### B. Empat Alasan Teknis & Lapangan Mengapa "Bot WA Saja" Tidak Cukup

| Aspek | Keterbatasan Jika Hanya Pakai Bot WA | Keunggulan Arsitektur `Web + MQTT + Database 3NF` |
|---|---|---|
| **1. Keselamatan *Real-Time* & *Status Live*** | Chat WA bersifat *asinkron* (pesan antre/tertumpuk) dan tidak menampilkan status *live* katup `V1–V4`, debit `YF-B1`, maupun indikator `4G OFFLINE (LWT)`. Selain itu, WhatsApp Business API resmi berbayar/butuh verifikasi bisnis, sedangkan bot tidak resmi rawan *logout* sesi atau pemblokiran nomor — berbahaya bila dijadikan satu-satunya jalur **`EMERGENCY STOP`**. | Web terhubung ke `MQTT Broker` / *WebSocket* dengan indikator LWT *real-time*, pembaruan status katup & pompa seketika, serta tombol **`[EMERGENCY STOP]`** satu ketukan yang pasti jalurnya. |
| **2. *Remote Tuning* & Uji Banding `8` Pohon (`P1–P4` vs `K1–K4`)** | Mengubah 10+ parameter (`calib_a`, `calib_b` per pohon, ambang `VWC`, batas `[p_min, p_max]`, jadwal `RTC`) serta menginput data tinggi & buah `8` pohon lewat perintah teks chat (mis. `/set_calib P1 0.012 0.00004`) **sangat rawan salah ketik**. Chat WA juga tidak bisa menampilkan grafik tren `% VWC` multi-minggu. | Menyediakan form terstruktur bervalidasi (`system_config` & `growth_records`), grafik tren `% VWC` ter-*overlay* riwayat penyiraman, serta ekspor langsung ke `.csv` untuk analisis TA. |
| **3. Sinkronisasi *Offline Backfill* `MicroSD`** | Ketika sinyal 4G kebun mati `24–72 jam` lalu hidup kembali, ratusan baris log tertunda dari `MicroSD` akan membanjiri chat WA mitra seperti *spam* dan sulit diolah ulang menjadi tabel. | Data masuk diam-diam ke *Backend Worker*, disaring anti-duplikat oleh kunci komposit **`UQ1`**, dan tersimpan rapi terurut stempel waktu `RTC DS3231` di `7` tabel `3NF`. |
| **4. Bobot Rekayasa S1 Teknik Komputer (`K5 = 15%` & `FTE-CD-3`)** | Template `FTE-CD-3` mewajibkan rancangan basis data (`ERD`) dan antarmuka (`Wireframe`). Sistem yang hanya berupa bot chat notifikasi berisiko dinilai terlalu dangkal pada sidang SemPro/TA. | Memenuhi penuh standar perancangan perangkat lunak terstruktur (`DFD 0/1`, `ERD 3NF`, `Wireframe UI`, protokol `MQTT QoS 1`, & *edge buffering* `MicroSD`). |

### C. Solusi Hibrida Terbaik: Bot WA Sebagai Kanal Notifikasi Tambahan
Anda **tidak harus membuang kelebihan keakraban WhatsApp**: pada rancangan di [`RENCANA_ARSITEKTUR_IOT_DAN_DASHBOARD-garnie.md`](RENCANA_ARSITEKTUR_IOT_DAN_DASHBOARD-garnie.md), *Backend* tetap dapat mengirim **notifikasi alarm satu arah ke WhatsApp/Telegram** setiap kali masuk baris baru di `fault_alerts` (misalnya pesan: *"[PERINGATAN] Cabang P2 terdeteksi mampet, katup V2 dilewati otomatis — mohon cek penetes P2"*). Dengan pola ini:
- **Pekerja Kebun:** Cukup memakai tombol fisik `S-13`, membaca pesan alarm singkat di HP, atau membuka tampilan HP Mitra (`E3`) yang sederhana.
- **Mitra Pemilik & Tim TA (`E3`/`E4`):** Tetap mendapatkan kendali aman, histori utuh `MicroSD`, *remote tuning*, dan data ilmiah uji banding `P1–P4` vs `K1–K4`.
