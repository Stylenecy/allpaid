# Workflow: Allpaid

Diperbarui 1 Des 2026. Perintah di bawah sama dengan tabel di `AGENTS.md` bagian 3. Semua perintah dijalankan dari akar repo.

## 1. Prasyarat

| Alat | Versi | Sumber |
|---|---|---|
| Node.js | 22 atau lebih baru | `engines` di `package.json`; diuji dengan Node 24.21.0 pada 1 Des 2026 |
| npm | bawaan Node | `package-lock.json` dipakai oleh `npm ci` |
| Git | terbaru | untuk clone dan cek riwayat |
| gitleaks | terbaru | untuk cek rahasia sebelum push (bagian 7) |

Akun atau akses yang dibutuhkan: tidak ada untuk jalan lokal, tes, dan build. Untuk deploy produksi: akses ke proyek Vercel `allpaid` (milik pemilik). Untuk uji mainnet atau chipnet nyata: sedikit BCH (mainnet) atau koin uji dari faucet (chipnet), keduanya dipegang pemilik.

## 2. Setup dari nol

```bash
git clone https://github.com/Stylenexy/allpaid.git
cd allpaid
npm ci
```

Tidak ada berkas contoh env: aplikasi tidak membaca env var (docs/ARSITEKTUR.md bagian 5). Kontrak dikompilasi otomatis oleh `dev`, `build`, dan `test`; hasilnya `src/contract/allpaid.artifact.ts` tercatat di git.

## 3. Jalankan lokal

```bash
npm run dev
```

Hasil yang diharapkan: Vite menjawab di `http://localhost:5173/`; `/`, `/try`, `/new` terbuka. Demo otomatis: `http://localhost:5173/?demo`. Jar mainnet atau chipnet memerlukan internet (server Electrum publik); `/try` jalan tanpa jaringan.

Keeper dari klon:

```bash
npm run keeper -- "https://allpaid.vercel.app/jar#<kode jar>"
```

## 4. Uji

| Lapis | Perintah atau langkah | Status uji |
|---|---|---|
| Pasang dari nol | `git clone` ke folder baru lalu `npm ci` | teruji 1 Des 2026 di klon bersih (122 paket, 4 detik, 0 kerentanan; lalu `npm test` 87 dari 87 dan `npm run build` hijau di klon itu) |
| Cek tipe | `npm run typecheck` | teruji 1 Des 2026 (hijau) |
| Unit dan integrasi dalam memori | `npm test` (kompilasi kontrak lalu 87 tes di 10 berkas) | teruji 1 Des 2026 (87 dari 87 lolos, 1,5 detik) |
| Build produksi | `npm run build` | teruji 1 Des 2026 (hijau, 0,7 detik; keluaran di `dist/`) |
| Build keeper | `npm run build:keeper` | teruji 1 Des 2026 (hijau, `dist-keeper/cli.js` 40,72 kB) |
| Keeper (bantuan) | `npm run keeper -- --help` | teruji 1 Des 2026 (mencetak penggunaan) |
| Bukti mainnet, simulasi | `npm run mainnet -- --dry` | teruji 1 Des 2026 (curang baris 32 dan 39 ditolak, dua txid pembagian, "dry run passed") |
| Bukti chipnet, simulasi | `npm run chipnet -- run --dry` | teruji 1 Des 2026 ("dry run passed: nothing written") |
| Bukti mainnet, nyata | `npm run mainnet -- "<tautan jar mainnet>"` | belum dijalankan (butuh BCH nyata, lihat SPK-02) |
| Bukti chipnet, nyata | `npm run chipnet -- address`, danai alamatnya, lalu `npm run chipnet -- run` | belum dijalankan (butuh koin faucet, lihat ITM-11) |
| Server dev | `npm run dev` | teruji 1 Des 2026 (`/` dan `/try` menjawab 200 di port uji; server dimatikan lagi) |
| E2E manual | Buka `/try`, tekan "Pay 0.001 BCH into the jar", lalu "Now try to cheat it" dan pilih curang; harapan: tujuh dompet menyala dan penolakan menampilkan baris 32 atau 39 | uji browser terakhir tercatat 18 Nov 2026 (catatan kerja); belum diulang 1 Des 2026 |

`scripts/shot-live.mjs` (tangkapan layar situs live) tidak membuka browser baru: ia menyambung ke Chrome yang sudah berjalan di `http://127.0.0.1:9333` lewat playwright `connectOverCDP`. Jangan mengubahnya menjadi `chromium.launch()` (lihat larangan di `AGENTS.md`). Belum dijalankan pada 1 Des 2026.

## 5. Cabang dan commit

- Cabang utama: `main` (tunggal; tidak ada cabang lain di remote per 1 Des 2026).
- Cabang kerja: `itm-xx-<slug>`, digabung ke `main` sesudah lolos cek bagian 7; jangan menumpuk cabang di atas cabang.
- Judul commit: `ITM-xx: apa yang berubah`; badan: kenapa + bukti (tes, angka, URL).
- Identitas: `Stylenexy <335611836+Stylenexy@users.noreply.github.com>`, tanpa trailer alat AI. Atur per repo: `git config user.name Stylenexy` dan `git config user.email 335611836+Stylenexy@users.noreply.github.com`.
- Jangan `git add -A`; sebut berkas yang diubah satu per satu.

## 6. Rilis dan deploy

- Hosting: Vercel, proyek `allpaid`, situs statis (`vercel.json`: `npm run build`, keluaran `dist`, rewrite SPA, header CSP). URL produksi: https://allpaid.vercel.app.
- Produksi saat ini dibangun dari `main` `4f96964`: berkas JS utama produksi `assets/index-BRpgVnuM.js` sama dengan hasil `npm run build` lokal (dicek 1 Des 2026).
- Cara deploy yang dipakai selama lomba: Vercel CLI dari akar repo (`vercel deploy --prod`), tertaut lewat folder `.vercel/` lokal. Apakah ada integrasi Git otomatis: `? — tanya Dex`.
- Gerbang: deploy produksi hanya sesudah pemilik mengizinkan; preview boleh kapan saja. Deploy pertama sebuah proyek Vercel baru lewat CLI otomatis menjadi produksi; pakai `--target preview` untuk preview.
- Deploy dari folder repo pernah ditolak Vercel ("commit author doesn't have permission", 17 Nov 2026); jalan keluar saat itu: deploy dari salinan folder tanpa `.git`. Belum diuji ulang dengan author Stylenexy (BUG-05).
- Push ke GitHub: tidak dilakukan sendiri. Commit lokal, lalu pemilik mendorong lewat antrean rilis (akun GitHub baru dijaga dari rentetan operasi).
- CI: `.github/workflows/ci.yml` menjalankan `npm ci`, `npm test`, `npm run build`, `npm run build:keeper` pada tiap push. Run terakhir pada `4f96964`: sukses (18 Nov 2026).
- Keeper terjadwal: `.github/workflows/keeper.yml` hanya jalan bila variabel repo `KEEPER_ENABLED` bernilai `true`. Per 1 Des 2026 variabel itu tidak ada dan semua run terjadwal berstatus `skipped`.

## 7. Cek sebelum push

```bash
npm test
npm run build
gitleaks git --redact=100 --no-banner .                              # 0 temuan
git ls-files | grep -E '(^|/)\.env($|\.)' | grep -v '\.example$'      # kosong
git log -5 --format='%an <%ae>%n%B' | grep -iE 'co-authored-by|generated with'   # kosong
git ls-files -z | xargs -0 du -k | awk '$1>51200'                     # kosong (tidak ada berkas > 50 MB)
```

Hasil 1 Des 2026: tes 87 dari 87, build hijau, gitleaks "no leaks found" (44 commit dipindai), berkas `.env*` tercatat git 0, trailer AI 0, berkas besar 0.

## 8. Cara memverifikasi hasil

| Yang dicek | Perintah | Diharapkan | Hasil terakhir |
|---|---|---|---|
| Situs produksi | `curl -sI https://allpaid.vercel.app \| head -1` | `200` | 200, 1 Des 2026 |
| Halaman coba | `curl -sI https://allpaid.vercel.app/try \| head -1` | `200` | 200, 1 Des 2026 |
| Halaman buat jar | `curl -sI https://allpaid.vercel.app/new \| head -1` | `200` | 200, 1 Des 2026 |
| Demo otomatis | `curl -sI "https://allpaid.vercel.app/?demo" \| head -1` | `200` | 200, 1 Des 2026 |
| Embed dan badge | `curl -sI https://allpaid.vercel.app/embed.js \| head -1` dan `.../badge.svg` | `200` | 200 dan 200, 1 Des 2026 |
| Repo publik | `curl -sI https://github.com/Stylenexy/allpaid \| head -1` | `200` | 200, 1 Des 2026 |
| Slide | `curl -sI "https://docs.google.com/presentation/d/1J7cXGxUmwd15lzGnUIFYjCZ-jcg8NPc7lWkUDAluLS0/edit?usp=sharing" \| head -1` | `200` | 200, 1 Des 2026 |
| Video | `curl -sI https://youtu.be/lKV67L_4M-o \| head -1` | `303` (alihan ke YouTube) | 303, 1 Des 2026 |
| Halaman submisi DoraHacks | buka https://dorahacks.io/build/51410 di browser | halaman Build terbuka | `curl -sI` dan `curl` biasa sama-sama menjawab 405 pada 1 Des 2026 (situs menolak klien non-browser); isi halaman tidak terverifikasi dari terminal |
| Produksi sama dengan repo | `curl -s https://allpaid.vercel.app \| grep -o 'assets/index-[A-Za-z0-9_-]*\.js'` dibandingkan `ls dist/assets \| grep '^index-.*js'` sesudah `npm run build` | nama berkas sama | sama (`index-BRpgVnuM.js`), 1 Des 2026 |
| CI | `gh run list -R Stylenexy/allpaid --workflow ci -L 1` | `success` pada SHA terbaru | success pada `4f96964`, 1 Des 2026 |

## 9. Masalah yang sudah dikenal

| Gejala | Penyebab | Jalan keluar |
|---|---|---|
| `docs/MAINNET-PROOF.md` hanya berisi "Run pending" dan `docs/CHIPNET-PROOF.md` berstatus "waiting for test coins" | belum ada dana untuk menjalankan skrip bukti nyata | SPK-02 dan ITM-11 di `docs/BLUEPRINT.md` |
| `npm run chipnet -- run` berhenti karena saldo tidak ada | koin faucet chipnet butuh CAPTCHA, harus diminta manusia | `npm run chipnet -- address`, minta koin ke alamat itu, ulangi |
| Faucet chipnet pertama error | faucet publik berganti-ganti | catatan kerja menyebut dua faucet: `tbch.googol.cash` (pilih chipnet) dan `faucet.paytaca.com` (jaringan Chipnet); cek keduanya masih hidup |
| Keeper terjadwal tidak melakukan apa pun | `KEEPER_ENABLED` belum diatur dan `keeper/jars.txt` kosong | ITM-10 |
| Deploy Vercel dari folder repo ditolak ("commit author doesn't have permission") | author commit bukan anggota tim Vercel pemilik proyek (tercatat 17 Nov 2026) | deploy dari salinan tanpa `.git`, atau tambahkan akun ke tim; lihat BUG-05 |
| Bagian README yang menyebut baris `wallet.ts` meleset | baris berubah sesudah README ditulis | BUG-01 dan ITM-09 |
| `npm run mainnet` memakai opsi vite `configLoader: 'runner'` | skrip membangun dengan `envDir: false` supaya tidak membaca berkas `.env*` | jangan diubah tanpa alasan |
