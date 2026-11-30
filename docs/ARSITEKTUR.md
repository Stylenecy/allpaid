# Arsitektur: Allpaid

Diperbarui 1 Des 2026, dari isi repo cabang `main` (`4f96964`).

## 1. Pohon folder

Dari `git ls-files` (294 berkas). Tidak ada `node_modules`, `dist*`, `.vercel`, `.vitest`, atau berkas `.env*` di git.

```text
.
├─ contracts/
│  └─ Allpaid.cash            kontrak CashScript (89 baris): distribute() dan merge()
├─ src/
│  ├─ lib/                    inti: jar.ts, shares.ts, chain.ts, engine.ts, wallet.ts, format.ts, sample*.ts
│  ├─ contract/               allpaid.artifact.ts, hasil kompilasi kontrak (tercatat git, dibuat ulang oleh npm run compile)
│  ├─ pages/                  Create.tsx (/new), JarPage.tsx (/jar#...)
│  ├─ components/             AppV3, Chrome (banner + nav), PayPanel, QR, SplitTree, WalletDialog, JarParts, TinMark
│  ├─ hooks/                  useJar.ts (menjalankan JarEngine di React)
│  ├─ landing3/               landing V3 yang tayang: 12 adegan di sections/, kit.tsx, motion3.ts, v3.css
│  ├─ landing/                landing V2, tidak lagi dipasang di App.tsx; hanya pembantunya (cheat-result, deposit-cursor, demo-config, scene-progress, route-geometry) masih diimpor oleh test/
│  ├─ demo/                   demo otomatis "Watch it run itself" (driver, script, trigger, AutoDemo)
│  ├─ styles/                 tokens.css, base.css, app*.css, chrome-v3.css, landing.css
│  ├─ App.tsx · main.tsx · router.ts · site.ts · sdk.ts
├─ test/                      10 berkas tes vitest (87 tes)
├─ keeper/                    cli.ts (allpaid-keeper) dan jars.txt (daftar jar untuk jadwal)
├─ scripts/                   compile-contract.mjs, chipnet-proof.ts, mainnet-proof.ts, shot-live.mjs, icons.mjs, og.html, og.py
├─ public/                    embed.js, badge.svg, logo, ikon, og.png, deck/ (gambar slide), v3/ (foto dan render landing)
├─ docs/                      Paket Lanjut, CHIPNET-PROOF.md, MAINNET-PROOF.md, shots/ (tangkapan layar)
├─ .github/workflows/         ci.yml (tes + build), keeper.yml (jadwal 5 menit, mati sampai KEEPER_ENABLED=true)
├─ index.html · vite.config.ts · tsconfig*.json · vercel.json · .vercelignore · package.json · package-lock.json · LICENSE
```

Folder yang ada di laptop tetapi tidak di git: `dist/`, `dist-keeper/`, `dist-chipnet/`, `dist-mainnet/` (keluaran build), `.vercel/` (tautan proyek Vercel), `.vitest/` (cache), `.codex-job/` (sisa pekerjaan alat), catatan desain dan skrip uji lokal di `docs/` dan `scripts/` (dikecualikan lewat `.git/info/exclude`), `.env.local` dan `.env.chipnet.local` (rahasia lokal, jangan dibuka atau disalin).

## 2. Teknologi

| Bagian | Teknologi | Versi (sumber) |
|---|---|---|
| Kontrak | CashScript, kompiler `cashc` | 0.14.0 (package.json) |
| Evaluasi transaksi | libauth (VM BCH) | 3.1.0-next.8 (package.json) |
| Dompet | WizardConnect core, dapp, react | 0.2.10, 0.2.7, 0.2.6 (package.json) |
| Antarmuka | React, React DOM | 19.3.1 (package.json) |
| Build | Vite, @vitejs/plugin-react, TypeScript | 8.3.8, 6.3.0, 5.9.3 (package.json) |
| Gerak | GSAP, Lenis | 3.14.2, 1.3.27 (package.json) |
| QR | qrcode | 1.5.4 (package.json) |
| Tes | vitest, playwright, @axe-core/playwright | 5.1.0, 1.56.1, 4.10.2 (package.json; playwright dan axe dipakai skrip lokal, bukan `npm test`) |
| Runtime | Node | 22 atau lebih baru (`engines`); diuji di Node 24.21.0 pada 1 Des 2026 |
| Hosting | Vercel (situs statis) | https://allpaid.vercel.app |
| CI | GitHub Actions, Node 22 | `.github/workflows/ci.yml` |
| Font | Inter Tight, Archivo, Nunito Sans, IBM Plex Mono lewat Fontsource | package.json |

## 3. Modul utama

| Modul | Tanggung jawab | Berkas kunci |
|---|---|---|
| Kontrak | Memaksa satu input, satu output per anggota, penerima dan nominal persis, tanpa token; `merge()` hanya menyatukan dua koin di jar sendiri | `contracts/Allpaid.cash` (constructor baris 9, `distribute()` baris 27, `merge()` baris 79) |
| Aritmetika porsi | Hitung bagian (`splitPot`), minimum bayar rekursif (`minPaymentFor`), cek total 10.000 bps (`sharesProblem`), batas anggota dan kedalaman | `src/lib/shares.ts` (baris 23, 59, 86) |
| Konfigurasi jar | Tipe `JarConfig`, validasi, kode tautan (base64 di sesudah `#`), argumen kontrak | `src/lib/jar.ts` (`validateJar` baris 120, `encodeJar` baris 167, `decodeJar` baris 173) |
| Rantai | Penyedia jaringan (Electrum), kontrak dari konfigurasi, pohon jar bersarang, susun `distribute`/`merge`/curang, jelaskan penolakan | `src/lib/chain.ts` (`resolveJar` 64, `jarTree` 85, `buildDistribute` 125, `cheatOutputs` 163, `buildCheat` 185, `explainCheat` 193) |
| Pengamat | Polling jar tiap 1,5 detik (250 ms di sandbox), kirim pembagian, lanjut ke jar bersarang, catat kejadian | `src/lib/engine.ts` (`JarEngine` 83, `once` 165, `split` 267) |
| Dompet | Pasangan WizardConnect, turunkan alamat dari xpub, cari koin (gap 20, maks 100 per jalur), minta tanda tangan | `src/lib/wallet.ts` (`scanWallet` 120, `payWithWallet` 131) |
| Halaman | Beranda, `/new`, `/try`, `/jar#...`, demo otomatis | `src/App.tsx`, `src/router.ts`, `src/pages/*`, `src/landing3/*`, `src/demo/*` |
| SDK | Ekspor yang dipakai situs dan keeper | `src/sdk.ts` |
| Keeper | Satu putaran atau `--watch`, tanpa kunci | `keeper/cli.ts` |
| Embed | Tombol satu baris dan badge | `public/embed.js`, `public/badge.svg` |
| Bukti jaringan | Skrip yang membayar, mencoba dua curang ke node, membagi, menulis laporan | `scripts/mainnet-proof.ts`, `scripts/chipnet-proof.ts` |

## 4. Model data

Tidak ada basis data dan tidak ada server aplikasi. Seluruh konfigurasi jar hidup di tautan (bagian sesudah `#`) dan dihitung menjadi alamat P2SH32 di browser. Uang hidup di rantai Bitcoin Cash sebagai koin (UTXO) di alamat jar.

```mermaid
erDiagram
  JAR_CONFIG ||--|{ MEMBER : "2 sampai 4"
  JAR_CONFIG { string name  string net "mainnet, chipnet, sandbox" }
  MEMBER { string name  string address  int bps "10000 = 100 persen" }
  MEMBER |o--o| SUB_JAR : "boleh berupa jar lain"
  SUB_JAR ||--|{ MEMBER : "2 sampai 4, maks 3 level"
  JAR_CONFIG ||--|| JAR_ADDRESS : "dihitung dari kontrak"
  JAR_ADDRESS ||--o{ COIN : "menampung"
```

## 5. Layanan luar dan env var

Tidak ada env var yang dibaca kode aplikasi, keeper, atau tes (dicek 1 Des 2026 dengan `grep -rnoE "process\.env\.[A-Z0-9_]+|import\.meta\.env\.[A-Z0-9_]+"` pada `src`, `keeper`, `scripts`, `test`, `vite.config.ts`: kosong). Satu-satunya nama rahasia adalah `CHIPNET_SEED`, yang ditulis dan dibaca skrip chipnet dari berkas `.env.chipnet.local` (tidak ikut git).

| Layanan | Untuk apa | Env var | Diatur di |
|---|---|---|---|
| Server Electrum mainnet (`bch.imaginary.cash`, `electroncash.de`, `bch.loping.net`, port 50004) | baca koin, siarkan transaksi | tidak ada | `ELECTRUM_HOSTS` di `src/lib/chain.ts` |
| Server Electrum chipnet (`chipnet.bch.ninja`, `chipnet.imaginary.cash`) | jaringan uji | tidak ada | `src/lib/chain.ts` |
| Relay WizardConnect (`relay.riften.net`, `relay.cauldron.quest`) | pasangan dompet | tidak ada | diizinkan di `connect-src` pada `vercel.json` |
| Vercel | hosting statis, header CSP | tidak ada yang dibaca kode | `vercel.json`; `.vercel/` lokal |
| GitHub Actions | CI dan keeper terjadwal | variabel repo `KEEPER_ENABLED` (menyalakan keeper; belum diatur per 1 Des 2026) | pengaturan repo GitHub |
| Faucet chipnet (pihak luar) | koin uji untuk `npm run chipnet` | `CHIPNET_SEED` (kunci uji, berkas lokal) | `.env.chipnet.local` |

## 6. Alur data

```mermaid
sequenceDiagram
  participant P as Dompet pembayar
  participant J as Alamat jar (kovenan)
  participant E as JarEngine (halaman atau keeper)
  participant N as Node BCH lewat Electrum
  participant M as Anggota
  P->>J: bayar (QR BIP21 atau WizardConnect)
  loop tiap 1,5 detik
    E->>N: ada koin baru di alamat jar?
  end
  N-->>E: koin masuk
  E->>E: buildDistribute (jumlah output dan nominal persis seperti kontrak)
  E->>N: siarkan transaksi pembagian
  N->>N: VM menjalankan kontrak, tolak bila ada yang beda
  N-->>M: tiap anggota menerima porsinya
  Note over E,M: bila anggota adalah jar lain, E membagi jar itu juga dengan koin yang baru dibuat
```

```mermaid
flowchart LR
  A[Tautan jar sesudah #] --> B[decodeJar + validateJar + sharesProblem]
  B --> C[resolveJar: alamat jar bersarang dari yang terdalam]
  C --> D[Contract CashScript 0.14 + argumen] --> E[Alamat P2SH32 + QR]
  C --> F[jarTree: node tiap level]
  F --> G[JarEngine memantau semua node]
```

## 7. Keputusan arsitektur

| Tanggal | Keputusan | Alasan |
|---|---|---|
| 17 Nov 2026 | Satu kontrak tanpa kunci pemilik; pembagian dipaksa oleh introspeksi (output, penerima, nominal) | Tidak ada bendahara dan tidak ada yang bisa mengubah porsi; BCH tidak punya pemicu saat koin tiba, jadi kontrak membuat pembagian satu-satunya jalan keluar koin |
| 17 Nov 2026 | Jar bersarang lewat locking bytecode P2SH32 biasa, kontrak tidak berubah | Alamat jar sama bentuknya dengan penerima lain; maksimal 3 level di app, kontrak tidak membatasi |
| 17 Nov 2026 | Konfigurasi di tautan, tanpa server atau basis data | Tidak ada yang disimpan di server; situs statis cukup di Vercel |
| 17 Nov 2026 | Pembagian deterministik, siapa pun boleh memicu | Halaman terbuka, keeper, dan perangkat lain mengirim transaksi yang sama persis, konflik dianggap sukses (`isConflict`, `isAlreadyKnown`) |
| 17 Nov 2026 | Biaya tetap 1.000 sat dari uang yang dibagi | Anggota tidak butuh dompet berisi saldo untuk memicu pembagian; 1,8 sampai 2,3 sat/byte di atas batas relay 1 sat/byte |
| 17 Nov 2026 | Kontrak tidak mengecek total porsi 10.000 bps; app, SDK, keeper yang menolak | Menghemat opcode; risikonya (jar buatan luar yang mengunci koin) dicatat di README bagian Security |
| 17 Nov 2026 | Nama produk Allpaid (sebelumnya Kencleng, lalu Splitjar) | Splitjar sudah dipakai produk lain (catatan kerja projek) |
| 18 Nov 2026 | Landing V3 menggantikan V2; halaman dalam tetap memakai pola aplikasi dengan nav menempel | Disetujui pemilik 18 Nov 2026 (catatan kerja projek) |
