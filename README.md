<p align="center">
  <img src="public/banner.png" alt="Banner CodeChrome, startpage browser keyboard-first dengan chevron putih dan aksen ungu neon" width="100%" />
</p>

<h1 align="center">CodeChrome</h1>

<p align="center">
  <strong>Startpage browser keyboard-first yang tersembunyi di balik layar minimal.</strong><br>
  <em>Mulai mengetik untuk mencari, tahan Shift untuk membuka laci 24 pintasan aplikasi, dan buka asisten AI tanpa meninggalkan halaman awal.</em>
</p>

<p align="center">
  <a href="https://code-chrome.vercel.app/"><strong>Buka Live Demo</strong></a> •
  <a href="#fitur-utama">Fitur</a> •
  <a href="#cara-memakai">Cara Memakai</a> •
  <a href="#menjalankan-lokal">Menjalankan Lokal</a> •
  <a href="#status-dan-batasan">Status dan Batasan</a>
</p>

## Tentang

CodeChrome adalah halaman awal browser pribadi berbasis React dan TypeScript. Layar idle-nya hanya menampilkan chevron besar dan jam, tetapi di baliknya ada mesin perintah dengan prefix pencarian, laci aplikasi tiga halaman, efek suara ketik mekanik yang disintesis Web Audio API, tema visual, dan panel asisten AI.

Demo publik berjalan di [code-chrome.vercel.app](https://code-chrome.vercel.app/).

## Visualisasi

Urutan visualnya mengikuti alur memakai CodeChrome: dashboard halaman pertama sebagai hero, saran pencarian, halaman kedua laci aplikasi, panel AI Assistant, editor Macro Applications, lalu Themes & FX.

![Dashboard CodeChrome halaman pertama dengan tile pintasan](docs/readme/01-dashboard-page1.svg)

Laci aplikasi halaman pertama sesudah Toggle Menu dibuka.

![Saran pencarian GitHub pada CodeChrome](docs/readme/02-search-git.svg)

Omni input memberi saran brand saat mengetik.

![Dashboard CodeChrome halaman kedua](docs/readme/03-dashboard-page2.svg)

Halaman kedua laci aplikasi dengan pintasan sosial, kerja, dan AI.

![Panel asisten AI CodeChrome dalam keadaan kosong](docs/readme/04-ai-assistant.svg)

Panel AI siap menerima prompt.

![Editor Macro Applications CodeChrome](docs/readme/05-macro-applications.svg)

Editor Macro Applications menampilkan nama, URL publik, trigger, dan warna pintasan.

![Pengaturan Themes & FX CodeChrome](docs/readme/06-themes-fx.svg)

Tema, efek latar, dan suara ketik diatur dari sini.

## Fitur Utama

### 1. Omni Input dan Mesin Perintah

- Cukup mulai mengetik dari layar mana pun, kolom pencarian muncul dan fokus otomatis.
- Prefix pencarian, misalnya `g` untuk Google, `yt` untuk YouTube, dan `gh` untuk GitHub.
- Trigger singkat langsung menuju aplikasi tujuan, misalnya `wa`, `drive`, `ig`, dan `sp`.
- Tombol Tab mengautokomplit awalan menjadi nama brand yang cocok.
- Chevron di tengah layar bertransformasi mengikuti konteks pencarian.

### 2. Laci 24 Pintasan Aplikasi

- Dua puluh empat makro bawaan terhitung dari `src/config.ts`, tersusun tiga halaman berisi delapan tile.
- Halaman pertama berisi aplikasi inti dan akademik, termasuk portal SIMARI dan CBT ULM yang dibuka apa adanya tanpa query tambahan.
- Halaman kedua berisi sosial, kerja, dan AI. Halaman ketiga berisi media, game, dan belanja.
- Navigasi halaman dengan panah di layar, dot indicator, atau tombol ArrowLeft dan ArrowRight saat laci terbuka.
- Satu makro bawaan menunjuk layanan lokal pemiliknya. Pengguna lain sebaiknya mengganti atau menghapus makro itu dari Settings sebelum memakai CodeChrome sebagai halaman awal.

### 3. Asisten AI

- Panel chat melayang dibuka dari tombol robot, perintah `/ai`, atau Space dua kali.
- Route server `api/chat.ts` meneruskan permintaan ke Google Gemini dengan model `gemini-3.5-flash` dan streaming respons.
- Kunci API dapat diatur dari Settings dan disimpan lokal di browser, atau disediakan server lewat environment variable.
- Jawaban AI bergantung pada kunci yang valid dan koneksi ke layanan Google. Tanpa kunci, panel tetap terbuka tetapi jawaban tidak dihasilkan.

### 4. Suara Ketik Mekanik

- Dua profil suara, Mechanical Blue dan Mechanical Brown, disintesis murni dengan Web Audio API tanpa file audio eksternal.
- Volume dan nyala mati diatur dari Settings.

### 5. Tema dan Efek Visual

- Ambient Glow mengikuti warna brand aplikasi yang sedang disorot.
- Efek latar Matrix Rain dan Retro CRT dapat dipilih dari Themes & FX.

### 6. Settings Studio

- General: judul tab, mesin pencari bawaan, kolom dan baris grid, format jam, dan detik.
- Macro Applications: tambah, ubah nama, URL, trigger, warna, dan hapus pintasan.
- Themes & FX: efek latar, profil suara, dan volume.
- AI Assistant: pengaturan kunci API lokal.

## Cara Memakai

1. Buka [code-chrome.vercel.app](https://code-chrome.vercel.app/).
2. Mulai mengetik untuk mencari, atau ketik trigger seperti `gh` lalu kata kunci.
3. Tahan Shift atau klik kanan untuk membuka laci aplikasi dan jam.
4. Pindah halaman laci dengan tombol panah, lalu klik tile tujuan.
5. Tekan Space dua kali atau ketik `/ai` untuk membuka asisten AI.
6. Tekan Escape untuk membersihkan input dan menutup panel.

### Pintasan Keyboard

| Shortcut | Aksi |
|---|---|
| Ketik langsung | Membuka pencarian |
| Tab | Autokomplit kata kunci |
| Shift ditahan | Membuka laci aplikasi |
| Klik kanan | Toggle laci aplikasi |
| ArrowLeft dan ArrowRight | Berpindah halaman laci |
| Space dua kali atau `/ai` | Membuka asisten AI |
| Escape | Membersihkan input dan menutup panel |
| Enter | Menjalankan pencarian atau pintasan |

## Teknologi

| Bagian | Teknologi | Kegunaan |
|---|---|---|
| Antarmuka | React 19 dan React DOM 19 | Komponen dan interaksi |
| Bahasa | TypeScript 6 | Tipe data dan pemeriksaan statis |
| Build | Vite 8 | Development server dan build production |
| Animasi | Framer Motion 13 | Transisi chevron, laci, dan panel |
| Suara | Web Audio API | Sintesis suara ketik mekanik |
| AI | Route server ke Google Gemini | Streaming jawaban asisten |
| Deployment | Vercel | Hosting demo dan route API |

Versi mengikuti rentang pada `package.json` audit 26 Desember 2026, bukan versi terkunci hasil install.

## Arsitektur

```text
Pengguna mengetik atau membuka laci
  -> src/App.tsx mengatur layar idle, pencarian, laci, settings, dan panel AI
  -> src/config.ts menyimpan 24 makro dan preset brand pencarian
  -> src/fx.ts menangani efek visual dan suara
  -> api/chat.ts meneruskan prompt ke Google Gemini secara streaming
  -> Pengaturan dan makro kustom disimpan lokal di browser
```

## Struktur Direktori

```text
CodeChrome/
├── api/
│   └── chat.ts        # Route server asisten AI
├── public/            # Banner, favicon, ikon, manifest
├── src/
│   ├── App.tsx        # Aplikasi utama
│   ├── config.ts      # Makro aplikasi dan preset brand
│   ├── fx.ts          # Efek visual dan suara
│   ├── assets/        # Aset ikon
│   └── main.tsx       # Titik masuk React
├── index.html
├── package.json
├── vite.config.ts
└── README.md
```

## Menjalankan Lokal

### Prasyarat

- Node.js dan npm.
- Kunci API Google Gemini bila ingin memakai asisten AI.

### Instalasi

```bash
git clone https://github.com/RahmannCH/CodeChrome.git
cd CodeChrome
npm install
npm run dev
```

### Konfigurasi

Untuk asisten AI lewat server lokal atau deployment, sediakan environment variable berikut tanpa membagikan nilainya:

```env
GEMINI_API_KEY=<redacted>
```

Alternatifnya, isi kunci API dari Settings di browser. Kunci itu tersimpan lokal pada browser pengguna.

### Build dan Lint

```bash
npm run build
npm run lint
npm run preview
```

Belum ada script test pada `package.json` yang diaudit.

## Status dan Batasan

- Demo publik berjalan di Vercel pada domain code-chrome.vercel.app.
- Asisten AI membutuhkan kunci Gemini yang valid. Klaim multi-provider pada README lama tidak dipertahankan karena route server yang diaudit hanya membuktikan Google Gemini.
- Makro bawaan mencerminkan kebutuhan pemiliknya, termasuk portal kampus dan satu layanan lokal. Sesuaikan daftar makro sebelum menjadikannya halaman awal pribadi.
- Logo dan nama aplikasi pihak ketiga pada tile adalah merek pemiliknya masing masing, dipakai sebagai pintasan navigasi.
- Tujuan tile, pengiriman pencarian, jawaban AI, dan penyimpanan makro belum diuji ulang satu per satu pada audit README ini.

## Lisensi

CodeChrome dirilis dengan [Lisensi MIT](LICENSE). Nama, logo, dan ikon aplikasi pihak ketiga tidak tercakup lisensi tersebut.

## Penutup

Dibuat oleh [Rahman CH](https://github.com/RahmannCH).
