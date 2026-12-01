# Penilai Luka TIME

App telefon untuk menilai luka mengikut kerangka **TIME** (Tissue, Infection/Inflammation, Moisture, Edge) dan mencadangkan balutan daripada stok wad. App ini boleh dipasang di skrin utama telefon dan **penilaian manual berfungsi tanpa internet**.

**Pautan app:** https://syaifularis.github.io/penilai-luka-time/

> Alat sokongan keputusan sahaja, bukan pengganti penilaian klinikal. Ikut protokol penjagaan luka hospital dan rujuk doktor atau pasukan luka bila ada tanda bahaya.

## Apa yang app ini buat

- **Butiran pesakit:** umur, jantina, diagnosis / penyakit, punca luka, dan faktor pesakit (diabetes, PVD, terlantar, malnutrisi, merokok, steroid / antikoagulan, imunosupresi, alahan klorheksidin).
- **Butiran luka:** jenis, lokasi, saiz, tempoh, dan tanda di sisi katil (bau, nanah, demam dan lain-lain).
- **Penilaian TIME:** dapatan dan tindakan untuk Tisu, Jangkitan / Radang, Lembapan dan Pinggir luka, dengan bar komposisi tisu (granulasi, slough, nekrotik, epitelium).
- **Rawat punca luka:** contohnya ubah posisi untuk kecederaan tekanan, offloading dan kawalan gula untuk kaki diabetik, semakan tetanus untuk luka trauma.
- **Cadangan balutan:** cuci, balutan primer, balutan sekunder dan kekerapan. Hanya produk yang ditanda dalam *Stok balutan wad* dicadangkan. Stok asal: Normal Saline, alginate, Bactigras, kasa. Kekerapan asal: EOD.
- **Catatan klinikal** sedia untuk disalin ke nota jururawat.

## Dua mod penilaian

| Mod | Perlu internet? | Cara |
|---|---|---|
| **Penilaian manual** | Tidak (berfungsi offline) | Isi peratus tisu, eksudat, kulit sekitar dan pinggir luka. App mengira cadangan mengikut peraturan TIME. |
| **Analisis gambar (AI)** | Ya | Ambil atau pilih gambar luka. Claude (Anthropic) menilai gambar bersama butiran pesakit. |

### Menyediakan analisis gambar AI di telefon

Analisis gambar memerlukan **kunci API Anthropic** sendiri:

1. Daftar di https://console.anthropic.com, tambah kredit, dan cipta kunci API (bermula `sk-ant-`).
2. Dalam app, buka **Tetapan AI (kunci API)**, tampal kunci, pilih model, tekan **Simpan**.
3. Kos setiap analisis dikenakan pada akaun API tersebut.

Kunci disimpan dalam pelayar telefon itu sahaja dan dihantar terus ke Anthropic. Jangan simpan kunci pada telefon yang dikongsi.

Jika app dibuka dalam Claude (claude.ai), analisis gambar menggunakan akaun Claude pengguna dan tidak memerlukan kunci API.

## Cara pasang di telefon

**Android (Chrome)**
1. Buka pautan app dalam Chrome.
2. Tekan butang **Pasang app** di bahagian atas, atau menu ⋮ → **Pasang aplikasi** / **Tambah ke skrin utama**.

**iPhone (Safari)**
1. Buka pautan app dalam Safari.
2. Tekan butang **Kongsi** → **Tambah ke Skrin Utama**.

Buka app sekali semasa ada internet. Selepas itu app akan dibuka walaupun tanpa internet.

## Privasi

- Jangan masukkan nama, nombor IC atau muka pesakit.
- Penilaian dan butiran pesakit **tidak disimpan**. Senarai *Penilaian sesi ini* hilang bila app ditutup.
- Hanya senarai stok balutan, kekerapan wad, model dan kunci API disimpan dalam peranti.
- Gambar hanya dihantar ke Anthropic bila anda tekan **Analisis luka**.

## Untuk pembangun

App ini fail statik (tiada server):

```
index.html            app (HTML, CSS, JavaScript dalam satu fail)
manifest.webmanifest  maklumat pemasangan app
sw.js                 service worker untuk mod offline
icons/                ikon app
fonts/                fon Atkinson Hyperlegible dan Instrument Sans (lesen SIL OFL)
```

Untuk keluarkan versi baharu: ubah fail, tukar `VERSION` dalam `sw.js` (contoh `penilai-luka-v2.1`), kemudian push ke cawangan `main`. Telefon akan mengambil versi baharu pada kali kedua app dibuka.

Hosting: GitHub Pages (Settings → Pages → Deploy from a branch → `main` / `/ (root)`).
