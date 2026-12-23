# Sowbox — Parfum Vending Machine

Model 3D interaktif + cetak biru (blueprint) mesin penjual parfum semprot.

## Demo

https://arbasyaa.github.io/sowbox/

- Tab **3D** — model live preview (Three.js), orbit drag, klik tabung untuk semprot
- Tab **Cetak biru** — lembar gambar kerja A3 (tampak depan/samping/atas, potongan A-A, detail nozzle, BOM, catatan umum, title block)

## Berkas

| File | Isi |
|---|---|
| `index.html` | versi compact (skala 3/4, 4 nozzle, wall-hung) — dipakai di Pages |
| `index-full.html` | versi penuh skala 1:1 (5 botol, 8 tabung, berdiri di lantai) |
| `SPEC.md` | tabel spesifikasi ukuran & material |

## Menjalankan lokal

```sh
python3 -m http.server 8731
# http://localhost:8731/index.html
```

Butuh internet untuk memuat Three.js dari CDN.
