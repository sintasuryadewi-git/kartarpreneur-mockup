# KARTARPRENEUR — Pusat Demo & Dokumen

Satu URL sebagai pintu masuk ke seluruh materi program **KARTARPRENEUR** (Karang Taruna Surabaya): prototipe aplikasi, proposal, deck, dan lampiran rancangan.

## Isi
- `index.html` — halaman utama (landing / pusat navigasi)
- `app.html` — prototipe aplikasi (POS UKM, stok, pembelian, SPJ, dashboard KATAR)
- `proposal.pdf` — proposal program 27 halaman
- `deck.pdf` — deck paparan 14 slide
- Lampiran spreadsheet (anggaran simulatif, rubrik kurasi, timeline, dll.) tertaut ke versi interaktif di Claude dari halaman utama.

## Catatan
- Prototipe berjalan dalam **Mode demo lokal**: data disimpan di `localStorage` browser masing-masing, tersinkron antar-tab di perangkat yang sama. Sinkronisasi live lintas-perangkat dan login akun per-UKM sungguhan hanya aktif di runtime Claude Artifact.
- Tanpa dependensi eksternal — semua file statis.

## Hosting
Cocok untuk GitHub Pages atau Cloudflare Pages (output directory: `/`, tanpa build).
