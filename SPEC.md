# Spesifikasi — Parfum Vending Machine (compact)

Model: `index-compact.html` · skala 0,75 dari model penuh · satuan cm
Semua angka dihitung dari konstanta di file (`W`, `H`, `D`, `SCALE`).

## 1. Dimensi kotak (carcass)

| Bagian | Lebar | Tinggi | Tebal |
|---|---|---|---|
| Carcass utama | 67,5 | 82,5 | 46,5 |
| Plinth (alas) | 71,2 | 3,8 | 50,3 |
| Top cap | 69,8 | 3,4 | 48,8 |

## 2. Posisi dari lantai (wall-hung)

| Titik | Tinggi |
|---|---|
| Bawah box | 120,0 |
| Baris nozzle | 138,7 |
| Layar sentuh (pusat) | 162,0 |
| Rak parfum (pusat) | 187,5 |
| Atas box | 202,5 |
| Top cap | 205,9 |

Referensi: tinggi leher orang Indonesia ≈ 0,845 × tinggi badan → 150 cm = 127 cm, 160 cm = 135 cm, 170 cm = 144 cm.

## 3. Bagian depan

| Komponen | Ukuran | Catatan |
|---|---|---|
| Kaca rak parfum | 55,5 × 22,5 | 4 botol, jarak antar botol 17 cm |
| Botol | Ø6,6 · tinggi 12,8–15,8 | radius 3,3 cm, 4 aroma |
| Layar sentuh | 28,5 × 19,5 | **13,6 inci** diagonal (16:11) |
| Panel bayar (layar) | 13,5 × 6,8 | QRIS / kartu |
| Slot kartu | 11,2 × 1,7 | chrome |
| Scanner | 9,0 × 3,8 | dot indikator Ø1,1 cm |
| Strip LED | 1,7 × 69,3 | kiri & kanan |
| Vent samping | 7 slat | 0,5 × 1,0 cm per slat |

## 4. Nozzle & tabung semprot

**Nozzle** (silinder kerucut, mengarah ke depan):

| Parameter | Nilai |
|---|---|
| Diameter ujung (tip) | 1,7 cm |
| Diameter pangkal | 2,4 cm |
| Panjang | 3,8 cm |

**Tabung semprot** (kapsul vertikal, 1 baris × 4 unit):

| Bagian | Ukuran |
|---|---|
| Kapsul kaca (luar) | radius 3,9 · panjang 9,8 → **Ø9,6 cm** |
| Rim chrome | radius 4,8 · panjang 9,8 · tebal 2,9 |
| Core gelap | radius 3,6 · panjang 9,8 |
| Pitch antar tabung | 13,5 cm |

## 5. Material (parameter three.js)

| Material | Warna | Roughness | Metalness | Catatan |
|---|---|---|---|---|
| Acrylic hitam (cover) | `#04060a` | 0,34 | 0,15 | clearcoat 0,45 · clearcoatRoughness 0,22 · reflectivity 0,6 · envMapIntensity 0,3 |
| Chrome | `#dbe1ea` | 0,14 | 1,0 | nozzle, slot kartu, frame rak |
| Chrome dim | `#8f99a8` | 0,32 | 0,95 | rim tabung |
| Panel | `#222933` | 0,30 | 0,75 | layar & panel bayar |
| Body dark | `#0b0e12` | 0,55 | 0,35 | recess, vent |
| Kaca rak | `#cfe4ff` | 0,03 | 0 | opacity 0,07 · double-side |
| Kaca tabung | `#dfeaff` | 0,06 | 0 | opacity 0,22 · double-side |
| Core tabung | `#0d1116` | 0,80 | 0,20 | |
| LED | emissive `#7cc4ff` | 0,40 | — | intensitas 1,45 ± 0,3 (denyut) |
| Lampu rak | emissive `#fff2dc` | 0,50 | — | intensitas 1,40 |
| Backplate rak | `#161b22` | 0,85 | 0,10 | emissive `#2a2118` |

## 6. Layar & antarmuka

- Kanvas layar: 880 × 560 px → pitch ≈ 0,32 mm/px pada ukuran nyata
- Kanvas panel bayar: 360 × 180 px
- 4 aroma: Amber Oud, Citrus Bloom, Blue Cedar, Violet Musk · Rp 15.000

## 7. Catatan kejujuran model

Ini model visual untuk preview, bukan gambar kerja manufaktur:

- Tidak ada ketebalan dinding, rangka dalam, pompa, atomizer, atau jalur cairan
- Tidak ada dimensi toleransi, radius fillet terdokumentasi, atau material spec (grade acrylic, jenis stainless)
- Tabung semprot hanya berupa kapsul berongga visual; mekanisme semprot tidak dimodelkan
- Kabel & mounting plate hanya penanda posisi, bukan gambar instalasi
