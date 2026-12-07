# Chess Analysis Arrow v1.4.2

Ekstensi browser Chromium (Manifest V3) untuk menampilkan analisis posisi dan
panah rekomendasi langkah di **Chess.com**, menggunakan engine catur
**Stockfish 19** yang berjalan sepenuhnya secara lokal di dalam ekstensi.

> Nama yang terdaftar di `manifest.json` adalah **`[Patch] Chess Analysis Arrow`**.
> Proyek ini tidak berafiliasi dengan Chess.com, Stockfish, atau Stockfish.js.
> Chess.com adalah merek dagang pemiliknya masing-masing.

## Deskripsi

Chess Analysis Arrow membaca posisi papan Chess.com, menyusun FEN, mengirimkannya
ke engine Stockfish lokal melalui protokol UCI, lalu menggambar panah langkah
terbaik langsung di atas papan. Engine berjalan di offscreen document/Web Worker
di dalam paket ekstensi; tidak ada server analisis dan tidak ada FEN yang dikirim
ke pihak ketiga.

Ekstensi berjalan di seluruh halaman `https://www.chess.com/*`. Mode panah
"otomatis" membedakan halaman permainan dari halaman analisis/review, dan
menyediakan pilihan giliran manual bila diperlukan.

> **Peringatan penggunaan:** fitur analisis engine dapat memberikan keuntungan
> tidak wajar dalam permainan online. Gunakan hanya untuk analisis pribadi,
> review, atau latihan. Penggunaan saat bermain dapat melanggar aturan
> *fair play* Chess.com dan ketentuan layanan mereka.

## Fitur utama

- **Analisis lokal dengan Stockfish 19** melalui WebAssembly, tanpa server.
- **Panah langkah terbaik** di atas papan Chess.com, termasuk multi-PV 1–5.
- **Evaluasi posisi** dan tampilan skor engine.
- **Analisis otomatis** saat posisi berubah.
- **Kedalaman analisis 5–30** (default 15).
- **Mode giliran panah**: otomatis, giliran saya saja, atau kedua pihak.
- **Override giliran**: otomatis, putih, atau hitam.
- **Kustomisasi panah**: warna, mode warna RGB, ketebalan 8–40, outline, dan
  warna outline.
- **Widget mengambang** yang dapat dipindahkan; pengaturan disimpan di
  `chrome.storage.local`.
- **Privacy Blur** untuk menyamarkan nama pemain di halaman Chess.com.
- **Watermark overlay** bawaan pada area papan (teks `@gweh.jir`).

### Pengaturan bawaan

| Pengaturan | Nilai bawaan |
| --- | --- |
| Engine | `lite-single` (Stockfish 19 Lite, single-thread) |
| Depth | `15` (opsi: 5, 10, 15, 20, 25, 30) |
| Multi-PV | `1` (rentang 1–5) |
| Panah terlihat | aktif |
| Warna panah | `#3fb950` |
| Ketebalan panah | `20` (rentang 8–40) |
| Warna panah RGB | nonaktif |
| Outline panah | aktif, warna `#000000` |
| Mode giliran | `auto` |
| Tampilkan evaluasi | aktif |
| Analisis otomatis | aktif |
| Override giliran | `auto` |
| Privacy Blur | aktif |

## Teknologi yang digunakan

- **Chrome Extensions Manifest V3**
- **JavaScript ES modules** (vanilla, tanpa framework)
- **HTML dan CSS**
- **WebAssembly** dan **Web Worker**
- **Chrome Offscreen Documents API** untuk host engine
- **`chrome.storage.local`** untuk pengaturan
- **MutationObserver** untuk mengikuti perubahan DOM/papan Chess.com
- **Stockfish.js 19.0.1** dengan protokol **UCI**

Tidak ada bundler, proses build, framework UI, atau dependensi runtime
pihak ketiga selain engine Stockfish yang sudah dipaketkan.

## Struktur direktori

```text
.
├── manifest.json                         # Manifest ekstensi (MV3)
├── background.js                         # Service worker, pengelola offscreen/port
├── README.md                             # Dokumen ini
├── assets/
│   ├── icon16.png
│   ├── icon48.png
│   └── icon128.png
├── content/
│   ├── content.js                        # Entry point content script
│   ├── main.js                           # Orkestrasi widget dan analisis
│   ├── analysis.js                       # Kontrol analisis dan format evaluasi
│   ├── arrows.js                         # Render panah di papan
│   ├── board.js                          # Deteksi papan dan pembacaan bidak
│   ├── bridge.js                         # Jembatan ke background/offscreen
│   ├── config.js                         # Selector dan konstanta DOM
│   ├── coordinates.js                    # Konversi koordinat papan
│   ├── fen.js                            # Penyusunan dan validasi FEN
│   ├── floating.js                       # Widget mengambang
│   ├── gameover.js                       # Deteksi teks akhir permainan
│   ├── privacy.js                        # Privacy Blur
│   ├── visibility.js                     # Logika visibilitas panah
│   └── watermark.js                      # Watermark overlay
├── engine/
│   ├── engine.js                         # Wrapper engine UCI dan lifecycle worker
│   ├── uci.js                            # Parser protokol UCI
│   └── stockfish/
│       ├── package.json                  # Penanda CommonJS lokal (bukan upstream)
│       ├── stockfish-19-lite-single.js   # Engine Stockfish.js 19.0.1
│       └── stockfish-19-lite-single.wasm # Binary WebAssembly engine
├── offscreen/
│   ├── offscreen.html                    # Dokumen offscreen
│   └── offscreen.js                      # Host engine di offscreen document
├── popup/
│   ├── popup.html
│   ├── popup.css
│   └── popup.js
├── shared/
│   ├── engines.js                        # Daftar engine dan fallback
│   └── settings.js                       # Default, sanitasi, dan penyimpanan setelan
└── styles/
    ├── floating.css
    └── privacy.css
```

## Instalasi extension secara manual

Ekstensi ini dimuat sebagai **unpacked extension**. Tidak ada langkah
`npm install` atau build.

### Persyaratan

- Chrome/Chromium versi **116 atau lebih baru**
  (`minimum_chrome_version` di manifest).
- Ekstensi membutuhkan permission `storage` dan `offscreen`, serta akses ke
  `https://www.chess.com/*`.

### Langkah-langkah

1. Unduh repositori ini sebagai ZIP, atau clone ke komputer.
2. Ekstrak ZIP jika perlu. Pastikan `manifest.json` berada **tepat di folder
   yang akan dipilih**, bukan di subfolder hasil ekstraksi.
3. Buka `chrome://extensions`.
4. Aktifkan **Developer mode**.
5. Klik **Load unpacked**.
6. Pilih folder root proyek (folder yang berisi `manifest.json`).
7. Pastikan ekstensi muncul tanpa error.
8. Buka atau muat ulang halaman `https://www.chess.com/`.
9. Klik ikon ekstensi di toolbar, lalu klik **Tampilkan widget**.

Jika file diubah, kembali ke `chrome://extensions` dan klik **Reload** pada
kartu ekstensi, kemudian muat ulang tab Chess.com.

## Penggunaan

1. Buka halaman Chess.com (analysis, review, game, play, atau halaman lain).
2. Tampilkan widget dari popup ekstensi.
3. Pilih engine, depth, dan jumlah multi-PV.
4. Atur warna, ketebalan, RGB, dan outline panah sesuai kebutuhan.
5. Atur mode giliran:
   - **Otomatis**: mengikuti konteks halaman/permainan.
   - **Giliran saya saja**: panah hanya untuk sisi pemain.
   - **Kedua pihak**: panah untuk kedua sisi.
6. Aktifkan atau nonaktifkan analisis otomatis, evaluasi, dan Privacy Blur.
7. Gunakan override giliran bila deteksi giliran otomatis tidak sesuai.

Pengaturan disimpan otomatis dan dipakai lagi saat halaman dimuat.

## Informasi penggunaan Stockfish 19

### Engine yang disertakan

Paket ini hanya menyertakan satu varian engine:

| Item | Nilai |
| --- | --- |
| Nama | Stockfish.js 19.0.1 Lite (single-thread) |
| File | `stockfish-19-lite-single.js` + `.wasm` |
| Ukuran total | 1.874.201 byte (sekitar 1,87 MB) |
| Lisensi | GPL-3.0 |
| Lokasi | `engine/stockfish/` |

Engine dimuat dari file `.wasm` di dalam paket ekstensi dan dijalankan di
offscreen document/Web Worker. Tidak ada unduhan engine dari internet saat
runtime.

Varian `lite-single` menggunakan build single-thread dan jaringan NNUE kecil.
Varian ini tidak membutuhkan `SharedArrayBuffer`; opsi jumlah thread tidak
berpengaruh. Kekuatannya lebih rendah daripada varian full, tetapi cukup untuk
analisis praktis.

### Varian lain

Kode ekstensi mengenal varian `lite` (multi-thread), `full-single`, dan `asm`.
**File varian tersebut tidak disertakan dalam paket ini.** Opsi tersebut dapat
muncul di popup, tetapi tidak akan berfungsi sampai file dengan nama yang tepat
diletakkan di `engine/stockfish/`:

| Key | File yang dibutuhkan |
| --- | --- |
| `lite` | `stockfish-19-lite.js` + `stockfish-19-lite.wasm` |
| `full-single` | `stockfish-19-single.js` + `stockfish-19-single.wasm` |
| `asm` | `stockfish-19-asm.js` |

Catatan:

- Varian multi-thread membutuhkan `SharedArrayBuffer` dan cross-origin
  isolation; dukungan pada konteks ekstensi tidak dijamin.
- Varian `full-single` berukuran sekitar 94 MB dan tidak dipaketkan.
- Jangan mengganti nama file `lite-single` yang sudah ada. Loader mencari file
  `.wasm` berdasarkan nama file `.js`.
- Jangan menghapus `stockfish-19-lite-single.wasm`; engine tidak dapat berjalan
  tanpa file tersebut.

## Atribusi pihak ketiga

### Stockfish / Stockfish.js

Stockfish/Stockfish.js adalah komponen pihak ketiga, bukan karya pemilik proyek.
Paket ini menggunakan **Stockfish.js 19.0.1**:

```text
Stockfish.js 19 (c) 2026, Chess.com, LLC
https://github.com/nmrugg/stockfish.js
License: GPLv3

Based on Stockfish (c) T. Romstad, M. Costalba, J. Kiiski, G. Linscott
and other contributors.
https://github.com/official-stockfish/Stockfish

Nets by Chris Bao (sscg13)
https://tests.stockfishchess.org/nns?network_name=nn-61e7af4bb97d
```

- Engine upstream: <https://github.com/official-stockfish/Stockfish>
- Port WebAssembly: <https://github.com/nmrugg/stockfish.js>
- Rilis yang digunakan: <https://github.com/nmrugg/stockfish.js/releases/tag/v19.0.1>
- Paket npm: <https://www.npmjs.com/package/stockfish> (`stockfish@19.0.1`)
- Lisensi: **GNU General Public License v3.0 (GPL-3.0)**
- Teks lisensi: <https://www.gnu.org/licenses/gpl-3.0.html>

File engine disertakan tanpa modifikasi. Tidak ada library runtime pihak
ketiga lain selain Stockfish.

## Batasan dan masalah yang diketahui

1. **Hanya `lite-single` yang berfungsi.** Varian `lite`, `full-single`, dan
   `asm` belum disertakan, sehingga memilih opsi tersebut akan gagal memuat
   engine.
2. **Kode ekstensi di-obfuscate.** Source Stockfish tersedia, tetapi kode
   ekstensi tidak tersedia dalam bentuk yang mudah dibaca/diaudit.
3. **Watermark bawaan.** Overlay `@gweh.jir` selalu aktif dan belum memiliki
   tombol nonaktif di UI.
4. **Nama manifest.** Nama yang terdaftar adalah `[Patch] Chess Analysis Arrow`,
   berbeda dari judul README.
5. **Ketergantungan pada DOM Chess.com.** Perubahan struktur halaman oleh
   Chess.com dapat memutus deteksi papan, FEN, atau panah.
6. **Bukan alat resmi.** Tidak ada jaminan akurasi evaluasi, kompatibilitas, atau
   kelayakan penggunaan dalam permainan berating.

## Verifikasi distribusi

Periksa bahwa file wajib ada:

```bash
ls manifest.json background.js
ls engine/stockfish/stockfish-19-lite-single.js
ls engine/stockfish/stockfish-19-lite-single.wasm
```

Verifikasi hash engine:

```bash
sha256sum engine/stockfish/stockfish-19-lite-single.js
sha256sum engine/stockfish/stockfish-19-lite-single.wasm
```
