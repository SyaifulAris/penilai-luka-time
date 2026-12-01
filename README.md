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

## Cara menilai luka

**Tiada kunci API diperlukan.** Analisis gambar dan penilaian manual berfungsi offline dan percuma.

| Mod | Internet? | Kunci API? | Cara |
|---|---|---|---|
| **Analisis gambar (warna, dalam peranti)** | Tidak | Tidak | Ambil gambar, lukis sempadan luka dengan jari. App mengira peratus granulasi, slough, nekrotik dan epitelium daripada warna piksel, dan menunjukkan peta tisu. Eksudat, kulit sekitar dan pinggir luka dinilai di sisi katil. |
| **Penilaian manual** | Tidak | Tidak | Isi sendiri peratus tisu, eksudat, kulit sekitar dan pinggir luka. |
| **AI Claude (pilihan)** | Ya | Ya | Jika kunci API disimpan dan ada internet, Claude menilai gambar bersama butiran pesakit. |

Analisis warna adalah **anggaran**, bukan diagnosis. Cahaya, bayang, darah, ubat sapuan (contohnya povidone iodine) dan kulit gelap di dalam garisan boleh mengelirukan. Sentiasa sahkan dengan mata, dan guna **Ubah dapatan & kira semula** untuk membetulkan peratus.

### AI Claude (pilihan)

Untuk analisis yang lebih terperinci, kunci API Anthropic boleh ditambah:

1. Daftar di https://platform.claude.com, beli kredit, kemudian Settings → API keys → Create key (kunci bermula `sk-ant-`).
2. Dalam app, buka **AI Claude (pilihan, perlu kunci API)**, tampal kunci, tekan **Simpan**.
3. Kos setiap analisis dikenakan pada akaun API tersebut. Tanpa internet, app kembali kepada analisis warna secara automatik.

Kunci disimpan dalam pelayar telefon itu sahaja dan dihantar terus ke Anthropic. Jika app dibuka dalam Claude (claude.ai), AI Claude menggunakan akaun Claude pengguna tanpa kunci API.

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
- Analisis warna dibuat sepenuhnya dalam telefon. Gambar hanya dihantar ke Anthropic bila AI Claude digunakan.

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
