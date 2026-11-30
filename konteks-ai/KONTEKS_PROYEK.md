# Konteks Lengkap Proyek PTA Kebun Jeruk Limau

**Diperbarui: 30 November 2026.** Baca [`MULAI_CHAT_BARU.md`](MULAI_CHAT_BARU.md) untuk memilih jalur bacaan sesuai peran (`Tim Bersama`, `Hardware Daffa/Ariq`, atau `Software/IoT Qarnie`). Kronik revisi lama Oktober–awal November dipindahkan ke [`catatan/arsip/README.md`](../catatan/arsip/README.md).

---

## 1. Tujuan, Identitas, dan Jadwal Akademik

- **Tujuan Mitra:** Awalnya menggantikan penyiraman manual agar biaya turun dan air lebih terjamin (`10–15 L/pohon`). Setelah ACC pindah ke **`Kebun Kecil`**, mitra menginginkan kebun ini menjadi **kebun acuan/percontohan** yang bukan hanya menuntaskan irigasi (`Alkon` + `2 pekerja × Rp100 rb / 3–4 hari`), melainkan juga **memaksimalkan pertumbuhan pohon dan produktivitas buah** (judul proyek berpeluang diperbarui pada tahap `CD1–3 Final`).
- **Tahap Aktif (`29 November 2026`):** `CD-1` (`26 hlm`) dan `CD-2` (`26 hlm`) sudah dikumpulkan dan **dibiarkan utuh dulu**. Pembimbing 1, Pembimbing 2, Dosen Pengampu Kelas, dan Mitra sudah **ACC memindahkan target ke `Kebun Kecil` (`1 Zona = 4 Pohon Sampel`)**. Seluruh perancangan teknis (`3` alternatif, hardware sumur 2 jalur, Excel simulasi, software Non-OOP DFD/ERD/UI, dan >20 pustaka) sudah terkunci untuk dirakit menjadi naskah final **`CD-3` (`tenggat 10 Des 2026`)** disertai catatan transisi agar nyambung ke `CD-2`, lalu digabung-rombak total menjadi **`CD1–3 Final` untuk SemPro PTA (`7 Jan 2027`)**.

| Identitas / Jadwal | Data Resmi Terverifikasi |
|---|---|
| Tim & Pembagian Peran Tetap ([PDF Jobdesk](../catatan/Pembagian_Jobdesk_Tim_CD3_Kebun_Kecil.pdf)) | • **Anggota 1 — Maheswara Ariq Athallah (`101032300050`):** Hardware Elektrikal, Sistem Sensor, Kalibrasi, *Testing*, & *Raw Data* Lapangan<br>• **Anggota 2 — Daffa Hermansyah (`101032330090`):** Perancangan Hardware (Skematik/PCB/Panel IP65, Mekanik Pipa) & Konstruksi Hardware Luaran<br>• **Anggota 3 — Muhammad Al Qarnie (`101032330043`):** Software (`ESP32` Non-OOP), Jaringan IoT (`4G/MQTT/MicroSD`), Database (`3NF`), Olah Data, & Web Dashboard |
| Institusi & Pembimbing | S1 Teknik Komputer, FTE Universitas Telkom<br>• **Pembimbing 1:** Dr. Agung Nugroho Jati, S.T., M.T. *(wajib tanda tangan basah sebelum `10 Des 2026`)*<br>• **Pembimbing 2:** Fussy Mentari Dirgantara, S.T., M.T. (`NIDN: 0415039501`, Kode: `FUY`) |
| Lokasi Tapak Proyek | `JH7H+222`, Desa Ciberes, Kec. Patokbeusi, Kab. Subang, Jawa Barat *(nama usaha/pengelola belum tercantum)* |
| Pemilik Repo & Visibilitas | `azurre13/pta-jeruk-limau` (`public` saat dicek 9 Okt 2026; verifikasi ulang via Git sebelum menyatakan status) |
| Tenggat Resmi `CD-3` | `CLO3 - CD3-1`: **Kamis, 10 Desember 2026** · `CLO4 - CD3-2` (`CD1-3 Gabungan`): **Kamis, 7 Januari 2027** · `SemPro`: **11–16 Januari 2027** |

---

## 2. Sistem Eksisting dan Pemisahan Badan Air (`Histori Kebun Besar`)

```text
Saluran irigasi besar / "sungai" di luar kebun (garis citra 20,54 m; paralel koridor 117,52 m)
          │
          ▼
Pompa mesin bensin Alkon 2 inci — PERTALITE AKTIF
(uji coba modifikasi LPG 3 kg pada masa lalu DIHENTIKAN permanen karena overheating & merusak seher/ring)
          │
          ▼
3 parit galian tanah dalam kebun (±100 m memanjang + penghubung melintang "+")
          │
          ▼
4 pekerja menimba dengan ember hitam kecil -> mengguyur manual tiap pohon
```

- **Beda fungsi air:** Saluran irigasi luar adalah **sumber air eksternal**; 3 parit tanah adalah **penampung dekat pohon** (bukan sumber air mandiri atau sistem otomatis).
- **Tanpa PLN:** Jarak rumah berlistrik pada foto lokasi lain tidak membuktikan kebun jeruk besar tersambung PLN.

---

## 3. Fakta Mitra, Batas Kepastian, dan Skenario Hitungan (`Kebun Besar`)

| Informasi | Status & Batas Penggunaan |
|---|---|
| `±500–600 pohon`, tinggi banyak pohon `±1 m` | Keterangan lisan mitra/tim; **belum sensus riil** keseluruhan (`Kebun Besar 1` tercatat `160` pohon sensus pada survei `15 Nov 2026`). |
| `3 parit ±100 m` + penghubung melintang `+`, lebar kebun (`~6 m` lisan vs `~25–30 m` di CD-2), garis citra `117,52 m` & `20,54 m` | Garis peta hanya jarak horizontal `2D`, **bukan beda tinggi vertikal (`Δz` / head pompa)**, bukan luas lahan terukur, dan bukan lebar jalur bebas robot. |
| Penyiraman `~3 hari sekali`, `4 pekerja × Rp100.000 = Rp400.000/kegiatan` | Skenario upah tetap (`(365/3) × Rp400 rb ≈ Rp48,7 juta/tahun`; `10 kegiatan/30 hr = Rp4 jt`) **bukan pengeluaran tercatat**, belum memperhitungkan hujan, bensin Pertalite, maupun servis Alkon. |
| Acuan minimal `15 L/pohon` (`7,5–9 m³` nominal/kegiatan) | Berasal dari keterangan mitra; **bukan volume ember aktual** (kapasitas ember & tumpahan belum diukur) dan **bukan dosis agronomis tervalidasi**. |
| Air parit cepat habis setelah pompa berhenti | Laporan mitra; besar rembesan vs pengambilan ember vs penguapan belum diukur. |
| Biaya kumulatif `~Rp90 juta` & pemupukan `2×/tahun` (`"1 kuintal lebih"`) + pestisida mingguan | Penuturan mitra sejak buka lahan / umum; rincian cakupan, jenis, dan kesuburan tanah jeruk belum diuji lab. |

**Aturan Sumber Audio & Pemisahan Lokasi (Wajib):**
- **Audio 1** adalah sumber utama tapak jeruk (`00:04–00:15` pekerja panen **jangan** dipakai untuk penyiraman; `05:15–06:08` rujukan kebun lain berlistrik **jangan** dipindahkan ke tapak `Kebun Besar`).
- **Audio 2** hanya tambahan setelah memisahkan kondisi **kebun belakang rumah** (`00:58–01:43` bekas sampah/empang/urukan; `03:29–04:04` kotak resapan).
- **Wawancara sayuran** (terong/kembang kol `±500 m–1 km` di persawahan: panen `15/17 ton`, urea `3/5 kuintal/ha`, `100–200 bata`, keluhan pH labil) **dilarang keras** dipindahkan sebagai kondisi tanah atau pupuk kebun jeruk.
- Yang dibaca tim AI adalah **transkrip & reproduksi teks** ([DATA_MITRA_LENGKAP.md](../catatan/DATA_MITRA_LENGKAP.md)), bukan audio mentah langsung.

---

## 4. Batasan Mengikat dari `CD-1` & `CD-2` Final ACC

- **CD-1 (`dokumen/cd1/`, `26 hlm`, ACC):** Kompleksitas yang didukung analisis adalah kriteria **1, 2, dan 7**; kriteria **3** diajukan lewat pemodelan hubungan air–waktu–energi–pekerjaan–biaya tahun ke-1; kriteria **6 belum terpenuhi**.
- **CD-2 (`dokumen/cd2/`, `26 hlm`, ACC ttd Pembimbing 1 `4/11/2026`):** Menetapkan **`C-01..C-05`** dan **`S-01..S-14`**:
  - `C-01` & `S-06`: 100% *off-grid* (`Kebun Besar`) / pada `Kebun Kecil` disesuaikan memakai PLN (`README Transisi`).
  - `C-02` & `S-05`: air keruh, saringan **`>= 120 mesh` (`<= 130 µm`)**.
  - `C-03`: purwarupa awal `1 lajur 15–20 pohon` → pada `Kebun Kecil` disesuaikan menjadi **`1 Zona = 4 Pohon Sampel`** modular ke `72–73 pohon`.
  - `C-04` & `S-07`: keselamatan **`SELV <= 48 V DC`** dan selungkup **`IP65` (`20–55 °C`)**.
  - `C-05`: *solution-agnostic* sampai evaluasi pembandingan di `CD-3`.
  - `S-01`: dosis **`10–15 L ± 5% / pohon`** (pada `Kebun Kecil` disesuaikan adaptif ukuran pohon `P1: 3–4 L`, `P2: 8–10 L`, `P3/P4: 12–15 L`) | `S-02`: `CU >= 85%` | `S-03`: siklus penuh **`<= 4,0 jam`** | `S-04`: radius `0,5–0,8 m`, tanpa genangan `> 30 mnt`.
  - `S-08`: CAPEX purwarupa **`<= Rp5.000.000`**, proyeksi penuh **`<= Rp18.000.000`** | `S-09`: `OPEX <= Rp50.000/siklus` | `S-10`: `PP <= 12–18 bulan`.
  - `S-11`: `eta_a >= 80%` | `S-12`: `0 g/kWh` emisi lokal kebun | `S-13`: **Tombol Tunggal (`ajar <= 30 mnt`)** + *Emergency STOP* | `S-14`: rawat saringan `<= 20 mnt/bln`.

---

## 5. Kesepakatan Pindah ke `Kebun Kecil` & Data Lapangan (`15 & 22 Nov 2026`)

Rincian lengkap tersedia pada [`README_TRANSISI_KEBUN_BESAR_KE_KEBUN_KECIL_CD2_CD3.md`](../catatan/README_TRANSISI_KEBUN_BESAR_KE_KEBUN_KECIL_CD2_CD3.md), [`DATA_KEBUN_KECIL_DAN_ZONA_4_POHON.md`](../catatan/DATA_KEBUN_KECIL_DAN_ZONA_4_POHON.md), [`denah_kebun_kecil_2d.png`](../catatan/denah_kebun_kecil_2d.png), [`transkrip_survey_limau.md`](../sumber/dokumentasi/kebon%20kecil/Record%20survey%2022%20Nov/transkrip_survey_limau.md), dan [`HASIL_SURVEI_CIBERES_15_NOV_2026.md`](../catatan/HASIL_SURVEI_CIBERES_15_NOV_2026.md):
1. **Alasan Resmi Pindah dari `Kebun Besar`:** `Kebun Besar 1` berjarak `10 m` dari saluran irigasi curam `Δz = 4–5 m`, arus deras saat hujan, saluran bukan milik mitra (sulit izin), tanpa pagar/jauh permukiman (rawan maling), dan tanpa PLN sehingga kebutuhan PLTS+pompa besar melampaui pagu purwarupa.
2. **Keputusan ACC `Kebun Kecil` (`1 Zona = 4 Pohon Sampel`):** `72–73` pohon (`~471 m²`, drone `~65,87 px/m ±5–7%`), berpagar aman, listrik PLN tersedia. Toren `75×75 cm` tidak dipakai; sumber air memakai **sumur bor baru (`pipa PVC ~2"`, kedalaman bor `12 m`, air jernih + tetap pakai *disc filter* `120–150 mesh`, `H_statis` desain `9,0 m`)** yang saat ini masih disedot **Alkon bensin + `2` pekerja × `Rp100.000` tiap `3–4 hari`** jika tak hujan (`~Rp18,2–24,3 jt/thn` hitungan skenario tanpa hujan), air `10–15 L/pohon`.
3. **Data Terukur Zona Uji 1 (`4 Pohon`, Umur Serentak `16 Bulan` di Tanah Merah Urugan Eks-Empang/Sampah):**
   - `P1 = 46 cm` *(kerdil/cacat, tidak berbuah)* · `P2 = 100 cm` *(banyak buah kecil; acuan baju merah)* · `P3 = 250 cm` *(berbuah lebat — sudah dipanen; `5,43×` P1)* · `P4 = 210 cm` *(berbuah — sudah dipanen)*.
   - Jarak keliling: `P1–P2 = 300 cm`, `P2–P3 = 210 cm`, `P3–P4 = 290 cm`, `P4–P1 = 230 cm` (`keliling 10,30 m`; diagonal `P2–P4 ≈ 4,05 m`, `P1–P3 ≈ 3,27 m`). Target panen dewasa `> 2,5 tahun`: `10–15 kg/pohon`.
   - Jarak acuan `P2` ke sumur bor: `11,2 m` & `5,0 m` (`Pythagoras 12,27 m`; **jalur pipa siku `16,20 m`**).

---

## 6. Keputusan Arsitektur, 3 Alternatif Final, Simulasi, & Batas Uji (`26–29 Nov 2026`)

1. **Matriks 3 Alternatif Solusi Terkunci (`CLO3 Level-4`, [`README_ALTERNATIF_SOLUSI_DAN_SCORING_CD3.md`](../catatan/README_ALTERNATIF_SOLUSI_DAN_SCORING_CD3.md)):**
   - **Alt. 1 (`4,65 / 93,0%` — RANK 1 TERPILIH):** *Precision Surface Drip (`FDI`)* (`2` penetes *adjustable* permukaan `1,5–2,0 L/mnt` per pohon) + `4×` sensor tanah merah kalibrasi non-linear (`Duarte et al., 2021`, $y=1/(a+bx)$) + Fuzzy *Pulse Drip* (`maks 5 L/putaran`) + `5` lapis anti-mampet (`Disc Filter 120–150 mesh`, `[P_min, P_max]`, `Auto End-Flush >= 0,6 m/s`) + IoT 4G.
   - **Alt. 3 (`4,35 / 87,0%` — RANK 2):** *Low-Head Micro-Bubbler* piringan (`1,5–3,0 mm`, `2,0–3,5 L/mnt`, `0%` percikan daun) + **metode kendali berbeda**: model neraca air evapotranspirasi cuaca (`FAO-56 / Hargreaves ETc` via `1× SHT31`, tanpa `4` probe tanah) + `YF-B1` + IoT 4G.
   - **Alt. 2 (`4,15 / 83,0%` — RANK 3):** *Precision Subsurface Drip (`SDI`)* tanam `15–20 cm` + *Air-Vacuum Relief Valve* + Fuzzy *Pulse Drip*.
2. **Kunci *Hardware*, Hidrolika, Kelistrikan, & Simulasi Excel ([`Simulasi_Hardware_CD3_Kebun_Kecil.xlsx`](../catatan/Simulasi_Hardware_CD3_Kebun_Kecil.xlsx)):**
   - **Sumur Bor 2 Jalur ([`SPESIFIKASI_WIRING_PINOUT_DAN_SUMUR_BOR.md`](../catatan/SPESIFIKASI_WIRING_PINOUT_DAN_SUMUR_BOR.md)):** `Tee PVC 2"` → **Jalur 1 Alkon (`SK-A 2"`)** & **Jalur 2 Pompa Kita (`SK-B 1" → Check Valve CV → Pompa Semi-Jet AC 220V 250W Non-Cast Iron → Bypass BP`)** untuk sumur bor `12 m` berair jernih (tetap pakai *disc filter* `120–150 mesh`; `H_statis` desain `9,0 m`, total hisap `10,5 m <= 11 m` batas hisap Semi-Jet, `H_max = 40 m`).
   - **Kelistrikan Aman (`IEC 60364-7-705:2006`):** Pompa AC 220V lewat `SSR-25DA` + `MCB 6A / ELCB 16A`; area tanaman `100% SELV 12V/5V DC` (`PSU 12V 5A`, `Relay 6-Ch + 5× 1N4007`, *divider* `10k/20k Ω`, `4× R_pd 1 MΩ` ke `ADS1115`).
   - **Hasil Verifikasi Simulasi (`Desain Bor 12 m / H_statis 9,0 m / Semi-Jet 250 W`):** `TDH FDI = 23,78 m` (`<= 40 m`), `v_flush @ 6 L/mnt = 0,69 m/s` (`>= 0,60 m/s`), total air `4` pohon = `39,5 L` (`P1: 3,5 L`, `P2: 9,0 L`, `P3: 14,0 L`, `P4: 13,0 L`), durasi total = `37,61 mnt` (`<= 4 jam S-03`), beban PSU = `21,2%` (Paket A) / `14,8%` (Paket B), drop kabel pompa AC = `0,28%` (`1,34 A`, vs `DC 12V 250W` anjlok `81,0%`), `CAPEX Paket A Rp3,90 jt` (`Rp3,19–4,62 jt`) / `Paket B Rp4,51 jt` (`Rp3,77–5,25 jt`) dengan `ADS1115` wajib di kedua paket, proyeksi **ekspansi zonasi `73` pohon (`1` flow induk + `6` blok zona + sensor *sentinel`) = `Rp8,88 jt` (`<= Rp18 jt`)**, balik modal **`7,4 bulan`**.
3. **Kunci *Software*, IoT, & Pustaka (Non-OOP — [`SPESIFIKASI_SOFTWARE_DFD_ERD_UI_CD3.md`](../catatan/SPESIFIKASI_SOFTWARE_DFD_ERD_UI_CD3.md) & [`RENCANA_ARSITEKTUR_IOT_DAN_DASHBOARD-garnie.md`](../catatan/RENCANA_ARSITEKTUR_IOT_DAN_DASHBOARD-garnie.md)):**
   - **Non-OOP Wajib (Sesuai Arahan Dosen `CD-3`):** Dilarang UML/OOP pada *firmware* `ESP32`. Paket sudah tersedia: **DFD Level 0 & Level 1** (seimbang `4` entitas, `8` aliran, jalur `5.0/D3 → 3.0 → 1.0/2.0`), **7 Tabel 3NF + ERD** (`trees`, `sensor_logs`, `irrigation_events`, `fault_alerts`, `growth_records`, `system_config`, `users`), **Wireframe UI Low-Fidelity Hitam-Putih** Web/HP, **FSM 10-State**, dan **`>20` referensi terverifikasi** (`sumber/referensi jurnal/draf/referensi_garnie_cd3/`).
4. **Batas Aman Pengujian `4` Pohon Sampel vs `4` Kontrol Manual:**
   - **Inti Kelulusan TA (Teknik Komputer):** Akurasi volume air via *flow meter*, kestabilan `% VWC` terhadap target, penurunan OPEX penyiraman, keandalan proteksi anti-mampet/*dry-run*, dan *store-and-forward* `MicroSD`/MQTT.
   - **Fungsi Evaluasi Tumbuh/Buah (`P1–P4`):** Jika performa tumbuh/buah membaik dibanding kontrol → nilai tambah besar; jika `P1 (46 cm)` tetap kerdil walau air & `% VWC` sudah ideal → log data sistem menjadi bukti ilmiah bahwa faktor penghambat bukan perairan (mis. puing urugan eks-empang/hara/genetik).

---

## 7. Aturan Kerja Lintas Tahap

1. Data `Kebun Besar` tetap disimpan sebagai histori `CD-1/CD-2` — **jangan dihapus** dan **jangan dicampur** dengan `Kebun Kecil`.
2. Di `Kebun Kecil`, toren `75×75 cm` **tidak dipakai**; suplai memakai **sumur baru**, dan **listrik PLN tersedia**.
3. Jangan memindahkan sketsa lama `12 zona` atau kondisi kebun sayuran (`terong/kembang kol`) ke `Kebun Kecil`.
4. `10–15 L/pohon` & `10–15 kg/pohon (> 2,5 thn)` adalah patokan mitra; angka biaya tahunan maupun simulasi Excel adalah **hasil perhitungan skenario**, bukan pengukuran lapangan.
5. **Alur dokumen resmi:** `CD-1` & `CD-2` tidak direvisi sekarang; berkas `dokumen/cd3/`, `dokumen/draf/cd3 garnie kebun lama/`, dan `dokumen/draf/cd3_daffa/` berstatus **draf lama tidak terpakai**. **`CD3_Draft_Kebun_Kecil.docx` (`25 Nov`, `27 hlm`)** perlu diselaraskan ke hasil audit `26–29 Nov` sebelum pengumpulan final **`CD-3` (`10 Des 2026`)**, lalu digabung-rombak menjadi **`CD1–3 Final` (`7 Jan 2027`)**.
6. Jangan pernah menimpa/mengedit berkas `sumber/` maupun berkas rekan berakhiran **`-garnie`**.
