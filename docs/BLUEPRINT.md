# Blueprint: Allpaid

Diperbarui 1 Des 2026. Nomor `ITM`, `SPK`, `BUG` tidak pernah dipakai ulang; yang batal diberi status `BLOCKED` + alasan. Judul tugas di catatan kerja privat pemilik masih memakai nama lama Splitjar; nomornya sama dengan di sini.

## 1. Posisi sekarang

MVP 1: Belum (65%), dicek 1 Des 2026. Hitungan: 6 dari 9 fitur PASS (6 ÷ 9 = 66,7%, dibulatkan ke bawah ke kelipatan 5). Gerbang G1 gagal (F-06, F-07, F-08 belum terbukti), G2 lulus (situs 200, 87 tes, build hijau), G3 gagal (tidak ada transaksi mainnet nyata, WizardConnect belum diuji dengan dompet nyata, roll call lomba terlewat). Alasan satu kalimat: kontrak, app, dan demo sudah bekerja dan teruji di simulasi, tetapi belum ada satu pun bukti di jaringan sungguhan.

Konteks: Allpaid tersubmit ke BCH BLAZE 2026 (Mainnet Track) pada 20 Nov 2026 dan tidak menang (siaran hasil 28 Nov 2026). Projek sekarang berada di fase "lanjutkan menuju MVP 1".

## 2. Jarak ke MVP 1

Tempat uji: lokal dari klon `main` `4f96964` dan produksi https://allpaid.vercel.app (berkas JS utamanya sama dengan hasil build lokal, 1 Des 2026).

| Fitur (PRD) | Status | Bukti | Tutup lewat |
|---|---|---|---|
| F-01 Kontrak membagi persis | PASS | `npm test` 87 dari 87 lolos, 1 Des 2026; `test/allpaid.test.ts` ("pays 2/3/4 members their exact shares", pembulatan 40.814 + 40.814 + 40.829); ukuran transaksi 441, 502, 561 byte (README) | - |
| F-02 Kontrak menolak curang | PASS | `npm run mainnet -- --dry`, 1 Des 2026: `cheat "all" refused (contract line 32)` dan `cheat "swap" refused (contract line 39)`; tes redirect, biaya besar, output tambahan di `test/allpaid.test.ts`. Penolakan oleh node asli: belum (SPK-02, ITM-11) | - |
| F-03 Jar bersarang | PASS | `test/allpaid.test.ts` ("split trees": tujuh dompet menerima bayar dikurangi 2 biaya; tiga level dikurangi 3 biaya); `test/jar.test.ts` ("allows three levels and refuses a fourth"), 1 Des 2026 | - |
| F-04 Buat jar tanpa akun | PASS | `test/jar.test.ts` (validasi alamat, jaringan, porsi, nama kembar; putaran tautan identik); `curl -sI https://allpaid.vercel.app/new` = 200, 1 Des 2026. Tata letak 360 px: tangkapan `docs/shots/live/new-360.png` dan catatan kerja 17 Nov 2026; uji browser belum diulang | - |
| F-05 Coba tanpa dompet | PASS | `test/engine.test.ts` (satu pembayaran, dua level, tujuh dompet; dua curang lalu pembagian jujur); `/try` dan `/?demo` = 200, 1 Des 2026; rekaman `docs/shots/try-demo.gif`; demo diputar penuh di produksi tanpa galat (catatan kerja 18 Nov 2026). Uji browser belum diulang | - |
| F-06 Bayar di mainnet lewat QR | TODO | QR BIP21 dan polling Electrum mainnet tampil (status "Watching the jar" di mainnet dan chipnet, catatan kerja 17 Nov 2026; tangkapan layar hanya ada di arsip lokal pemilik) tetapi tidak ada txid mainnet nyata; `docs/MAINNET-PROOF.md` berisi "Run pending" | SPK-02, SPK-03, ITM-10 |
| F-07 WizardConnect | TODO | dialog dengan URI `wiz://` muncul (uji Chrome 17 Nov 2026); tanda tangan dompet nyata belum terbukti | SPK-01 |
| F-08 Keeper saat tab tertutup | TODO | `npm run keeper -- --help` jalan; putaran terhadap Electrum nyata melaporkan "nothing waiting" (catatan kerja 17 Nov 2026); tidak ada pembagian nyata; jadwal GitHub `skipped` semua (1 Des 2026) | SPK-02, ITM-10 |
| F-09 Embed dan badge | PASS | `test/embed.test.ts` hijau (6 tes, termasuk menolak `javascript:`); `embed.js` dan `badge.svg` menjawab 200, 1 Des 2026. Dicoba di halaman pihak ketiga: belum | ITM-08 (sisa) |

Gerbang: G1 fitur gagal · G2 jalan lulus · G3 syarat keras gagal (S01 transaksi mainnet lewat app belum terbukti, S02 WizardConnect belum teruji dompet nyata, S05 roll call terlewat).

## 3. Tugas bernomor

Urutan kerja yang disarankan: ITM-09 (dokumen, tanpa uang) lebih dulu; sisanya menunggu tangan pemilik (dana dan dompet).

| ID | Judul | Bergantung pada | Status |
|---|---|---|---|
| ITM-09 | Selaraskan README dengan kode dan hasil lomba | - | TODO |
| ITM-10 | Jar demo mainnet publik di beranda dan di jadwal keeper | SPK-02 | TODO |
| ITM-11 | Bukti chipnet nyata (node asli menolak dua curang) | koin faucet dari pemilik | TODO |
| ITM-01 | Kontrak `Allpaid.cash` + tes | - | PASS (unit); integrasi nyata lewat SPK-02 |
| ITM-02 | App bayar (QR BIP21 + WizardConnect) | SPK-01 | PARSIAL |
| ITM-03 | Pengamat + pembagian otomatis + pohon bersarang | SPK-02 | PASS (sandbox) |
| ITM-04 | Adegan "Try to cheat it" | ITM-11, SPK-02 | PASS (sandbox) |
| ITM-05 | Landing dan halaman dalam | - | PASS (V3 disetujui pemilik 18 Nov 2026) |
| ITM-06 | README untuk juri | ITM-09 | PARSIAL |
| ITM-07 | Keeper CLI + jadwal GitHub Actions | ITM-10 | PARSIAL |
| ITM-08 | Embed satu baris + badge + SDK | - | PARSIAL |

Sisa kriteria ITM lama (dari catatan kerja, kriteria PASS lain sudah tercatat di bagian 2): ITM-01.integrasi (SPK-02) · ITM-02.3 dompet nyata pair dan tanda tangan (SPK-01) · ITM-03.4 pembagian mainnet nyata dan ITM-04.2 penolakan node mainnet (SPK-02) · ITM-04.4 penolakan node chipnet (ITM-11) · ITM-06.2 txid mainnet di README (SPK-02 lalu ITM-09) · ITM-07.2 keeper membagi di mainnet dan ITM-07.3 jadwal GitHub berjalan (ITM-10) · ITM-08.2 embed di halaman pihak ketiga dan ITM-08.3 SDK dan keeper diterbitkan ke npm (butuh akun npm pemilik; `package.json` masih `private: true`).

### ITM-09: Selaraskan README dengan kode dan hasil lomba

- **Kenapa:** README (dipakai juri) masih berbicara sebelum submit: bagian "Pending before submission" menyebut video demo yang sudah ada sejak 20 Nov, dan nomor baris `wallet.ts` di Code map meleset sehingga pembaca baru salah tempat.
- **Berkas yang disentuh:** hanya `README.md` (tiga tempat: Code map di bagian "The contract"; baris tabel "WizardConnect integration"; bagian "Pending before submission"). Sisa lain dicari di seluruh kode: `grep -rnE "Pending before submission|pending-before-submission|scanWallet. line 91|payWithWallet. line 102" . --include=*.md --include=*.ts --include=*.tsx --include=*.json --include=*.html --exclude-dir=node_modules --exclude-dir=dist` hanya menemukan `README.md` (dan berkas lokal tak tercatat `.codex-job/gauntlet-r1.md`, abaikan). README tidak dibaca kode (`grep -rn README src keeper scripts/*.ts` hanya menemukan teks "Source and README" di `src/components/Chrome.tsx:84`), jadi build tidak berubah.
- **Data yang dibutuhkan (teks persis, tidak perlu bertanya):**
  1. Di Code map ganti `(`scanWallet` line 91, `payWithWallet` line 102)` menjadi `(`scanWallet` line 120, `payWithWallet` line 131)`. Nomor baris dari `grep -n "export async function scanWallet\|export async function payWithWallet" src/lib/wallet.ts` (120 dan 131, 1 Des 2026).
  2. Di baris tabel "WizardConnect integration" ganti `see [Pending](#pending-before-submission)` menjadi `see [Status after BCH BLAZE 2026](#status-after-bch-blaze-2026)`.
  3. Ganti judul `## Pending before submission` menjadi `## Status after BCH BLAZE 2026`.
  4. Ganti paragraf di bawahnya, yang berbunyi `Waiting on the author: the first funded mainnet run (transaction ids into [`docs/MAINNET-PROOF.md`](docs/MAINNET-PROOF.md) and the table above), WizardConnect pairing with Selene, a public demo jar on the home page, and the demo video.`, menjadi `Submitted to the Mainnet Track on 20 November 2026; not among the winners announced on 28 November 2026. Still open: the first funded mainnet run (transaction ids into [`docs/MAINNET-PROOF.md`](docs/MAINNET-PROOF.md) and the table above), WizardConnect pairing with a real wallet, and a public demo jar on the home page. What to do next: [`docs/BLUEPRINT.md`](docs/BLUEPRINT.md).`
  5. Jangan menyentuh bagian lain, termasuk blok `## For maintainers` di paling bawah.
- **Langkah:** 1) buka `README.md`; 2) terapkan empat penggantian di atas, masing-masing teks lama harus cocok tepat satu kali; 3) jalankan perintah PASS; 4) commit `ITM-09: selaraskan README dengan kode dan hasil lomba`.
- **PASS bila** (semua dari akar repo):
  - `grep -c "pending-before-submission\|Pending before submission" README.md` = 0
  - `grep -o "scanWallet. line [0-9]*\|payWithWallet. line [0-9]*" README.md` mencetak `line 120` dan `line 131`, sama dengan `grep -n "export async function scanWallet\|export async function payWithWallet" src/lib/wallet.ts`
  - `grep -c "Status after BCH BLAZE 2026" README.md` = 2 (judul dan teks tautan)
  - `grep -c "demo video" README.md` = 0
  - `python -c "import re;t=open('README.md',encoding='utf-8').read();h={re.sub(r'[^a-z0-9 -]','',x.lower()).replace(' ','-') for x in re.findall(r'^#{1,6} (.+)$',t,re.M)};print(sorted(a for a in re.findall(r'\]\(#([a-z0-9-]+)\)',t) if a not in h))"` mencetak `[]` (semua tautan anchor punya judul)
  - `git diff --stat` hanya menyebut `README.md`
- **FAIL bila:** teks README lain berubah, anchor lain putus, atau hasil lomba ditulis lebih kuat dari "not among the winners announced on 28 November 2026".
- **Yang sudah dicoba (1 Des 2026):** empat penggantian diterapkan ke salinan `README.md` di folder sementara dengan skrip Python (tiap teks lama cocok tepat 1 kali). Hasil: perintah `pending-before-submission|Pending before submission` = 0, `demo video` = 0, `Status after BCH BLAZE 2026` = 2 baris, `scanWallet` line 120 dan `payWithWallet` line 131, daftar anchor yang tidak punya judul = `[]`. Tidak sampai build: README tidak ikut build.
- **Ukuran:** ±20 menit.
- **Bukti (diisi saat selesai):** -

### ITM-10: Jar demo mainnet publik di beranda dan jadwal keeper

- **Kenapa:** juri dan pengunjung hanya bisa mencoba uang mainan; satu jar mainnet publik memberi mereka jalur uang sungguhan dan membuat jadwal keeper punya pekerjaan.
- **Berkas yang disentuh:** `src/site.ts` (`demoJarPath`), pembaca baru di `src/landing3/sections/Hero.tsx` atau `src/landing3/sections/Closing.tsx` (pola: `src/landing/sections/Cta.tsx` baris 14 dan 15), `keeper/jars.txt`, `README.md` (baris "Pending" setelah ITM-09), `docs/MAINNET-PROOF.md` dan variabel repo GitHub `KEEPER_ENABLED`. Pencarian: `grep -rn "demoJarPath" src test scripts` (1 Des 2026) menemukan pembaca hanya di `src/landing/HeroPayment.tsx` dan `src/landing/sections/Cta.tsx`, yang tidak dipasang oleh `src/App.tsx` (App memasang `landing3/LandingV3`). Artinya mengisi `demoJarPath` saja tidak mengubah apa yang dilihat pengunjung beranda (BUG-03).
- **Data yang dibutuhkan:** dua alamat mainnet milik pemilik untuk anggota jar uji (hasil SPK-02) dan tautan `https://allpaid.vercel.app/jar#<kode>` jar itu. `? — tanya Dex`
- **Langkah:** 1) selesaikan SPK-02 (jar mainnet nyata, txid tercatat); 2) isi `demoJarPath` dengan jalur `/jar#<kode>`; 3) pasang pembaca `SITE.demoJarPath` di beranda V3 (tombol "Pay into our demo jar on mainnet" bila terisi, tombol `/try` bila kosong); 4) tambah tautan jar ke `keeper/jars.txt`; 5) setelah pemilik setuju, atur variabel repo `KEEPER_ENABLED=true`.
- **PASS bila:** `grep -rn "demoJarPath" src` menemukan pembaca di `src/landing3`; `npm run build` hijau; sesudah deploy, `curl -s https://allpaid.vercel.app | grep -c "demo jar"` lebih dari 0 pada beranda dan tautan itu membuka jar mainnet; `grep -vc "^#" keeper/jars.txt` = 1; `gh run list -R Stylenexy/allpaid --workflow keeper -L 1 --json conclusion` bukan `skipped`.
- **FAIL bila:** `demoJarPath` terisi tetapi tidak tampil di beranda (data tidak sampai ke layar); atau keeper menyala sebelum jar ada.
- **Ukuran:** ±60 menit sesudah SPK-02 selesai.
- **Bukti (diisi saat selesai):** -

### ITM-11: Bukti chipnet nyata

- **Kenapa:** menjalankan skrip bukti di chipnet membuat node asli menolak dua curang dan membagi satu pembayaran bersarang, tanpa memakai uang nyata; itu menutup ITM-04.4 dan memberi isi nyata pada `docs/CHIPNET-PROOF.md`.
- **Berkas yang disentuh:** `docs/CHIPNET-PROOF.md` dan `docs/chipnet-proof.json` (ditulis oleh skrip), `docs/BLUEPRINT.md` (status). Skrip: `scripts/chipnet-proof.ts` (tidak diubah).
- **Data yang dibutuhkan:** koin uji chipnet minimal 183.000 sat (3 × 60.000 + 3.000, konstanta `NEED` di skrip) dikirim ke alamat pendanaan; alamat dicetak `npm run chipnet -- address` (kunci uji ada di `.env.chipnet.local`, jangan dibuka). Catatan kerja menyebut alamat `bchtest:qrky5zvnsu3wxl4jnyeh4qgez48zz8pdnu68qeul5z` dan dua faucet (`tbch.googol.cash` pilih chipnet; `faucet.paytaca.com` jaringan Chipnet); meminta koin butuh CAPTCHA, jadi tugas manusia. `? — tanya Dex`
- **Langkah:** 1) pemilik meminta koin ke alamat itu; 2) `npm run chipnet -- run`; 3) periksa laporan; 4) commit dua berkas yang ditulis.
- **PASS bila:** perintah selesai dengan kode 0 dan mencetak `wrote docs/CHIPNET-PROOF.md`; `grep -c "waiting for test coins" docs/CHIPNET-PROOF.md` = 0; `grep -cE "line 32|line 39" docs/CHIPNET-PROOF.md` paling sedikit 2; `grep -oE "[0-9a-f]{64}" docs/CHIPNET-PROOF.md | sort -u | wc -l` paling sedikit 8 (txid dan tautan explorer).
- **FAIL bila:** salah satu curang diterima node, atau pembagian jujur gagal.
- **Ukuran:** ±30 menit sesudah koin masuk.
- **Bukti (diisi saat selesai):** -

## 4. Spike

| ID | Asumsi yang diuji | Lulus bila | Status |
|---|---|---|---|
| SPK-01 | Dompet WizardConnect nyata (prioritas Selene, lalu Paytaca, Cashonize) bisa berpasangan dengan app dan menandatangani pembayaran dari P2PKH ke alamat P2SH32 jar | dompet berpasangan, saldo terbaca, tanda tangan kembali, transaksi diterima jaringan, jar membagi; txid + nama dompet + versi dicatat. Gagal bila dompet menolak request: catat pesan persis | TODO |
| SPK-02 | Pembagian, kaskade bersarang, keeper, dan penolakan curang bekerja di mainnet dengan uang sungguhan | bayar 0,0005 BCH ke jar dua alamat pemilik lalu pembagian diterima (txid); jar bersarang membagi ke semua dompet (dua txid); `npm run mainnet -- <tautan jar>` mencatat dua penolakan node; tab ditutup lalu keeper mengirim pembagian (log) | TODO |
| SPK-03 | Pembagian mainnet nyata terkirim "dalam beberapa detik" seperti klaim README | selisih waktu dari pembayaran terlihat sampai transaksi pembagian tersiar tercatat pada SPK-02 dan paling besar 30 detik dengan halaman jar terbuka | TODO |

## 5. Bug diketahui

| ID | Gejala | Langkah mengulang | Dugaan penyebab | Berkas |
|---|---|---|---|---|
| BUG-01 | Nomor baris `wallet.ts` di Code map README meleset | `grep -o "scanWallet. line [0-9]*" README.md` mencetak 91; `grep -n "export async function scanWallet" src/lib/wallet.ts` mencetak 120 (payWithWallet: 102 vs 131) | `wallet.ts` bertambah sesudah README ditulis | `README.md` (ITM-09) |
| BUG-02 | README masih menulis "Pending before submission" dan menyebut video demo yang belum ada, padahal sudah submit dan video ada | `grep -n "Pending before submission" README.md` | teks ditulis sebelum submit 20 Nov 2026 | `README.md` (ITM-09) |
| BUG-03 | Mengisi `SITE.demoJarPath` tidak mengubah beranda | `grep -rn "demoJarPath" src` menunjukkan pembaca hanya di `src/landing/*` yang tidak dipasang `App.tsx` | beranda V3 menggantikan V2 tanpa memindahkan pembaca | `src/site.ts`, `src/landing/HeroPayment.tsx`, `src/landing/sections/Cta.tsx` (ITM-10) |
| BUG-04 | Keeper terjadwal tidak pernah bekerja | `gh variable list -R Stylenexy/allpaid` kosong; `gh run list -R Stylenexy/allpaid --workflow keeper -L 4` semua `skipped`; `keeper/jars.txt` hanya berisi komentar | `KEEPER_ENABLED` belum diatur dan tidak ada jar terdaftar (disengaja sampai ada jar demo) | `.github/workflows/keeper.yml`, `keeper/jars.txt` (ITM-10) |
| BUG-05 | Deploy Vercel dari folder repo bisa ditolak | `vercel deploy` dari akar repo; Vercel menjawab bahwa author commit tidak punya izin (tercatat 17 Nov 2026, belum diuji ulang 1 Des 2026) | author commit bukan anggota tim Vercel pemilik proyek `allpaid` | pengaturan Vercel (bukan kode). Jalan keluar: deploy dari salinan tanpa `.git`, atau tambah akun ke tim. Butuh tangan pemilik bila masih terjadi |

Catatan kerja yang bukan bug: build `npm run build` tidak mencetak peringatan; `chunkSizeWarningLimit` dinaikkan ke 1600 kB di `vite.config.ts` karena libauth dan CashScript besar.

## 6. Ide diparkir

- Kontrak versi 2 dengan cek total porsi di rantai dan biaya yang bisa diatur (asal: README bagian Security, 17 Nov 2026).
- Template acara dengan anggota opsional Allpaid 0,5% (rencana bisnis di README, 17 Nov 2026).
- Keeper terhosting berbayar dengan notifikasi pembayaran, 9 dolar per venue per bulan (rencana README, 17 Nov 2026).
- Antarmuka bahasa Indonesia dan porsi dalam rupiah saat bayar (roadmap README, 17 Nov 2026).
- Tiga calon tim pertama yang disebut README (podcast BCH, proyek node BCH, merchant Paytaca di Visayas): belum ada yang setuju, ajak setelah ada bukti mainnet.
- Audit kontrak oleh pihak ketiga (README: hadiah akan membiayainya; belum ada hadiah).

## 7. Pertanyaan terbuka

- Pengguna luar nyata yang merasakan masalah ini, dan tim luar pertama yang mau memakai jar? `? — tanya Dex`
- Projek dilanjutkan sesudah hasil 28 Nov 2026 (dana BCH untuk SPK-02, waktu untuk dompet Selene)? `? — tanya Dex`
- Ada umpan balik tertulis dari juri BLAZE untuk Allpaid? `? — tanya Dex`
- Apakah proyek Vercel `allpaid` tersambung ke GitHub (deploy otomatis), dan akun mana yang boleh deploy? `? — tanya Dex`
- Siapa yang dikreditkan dengan nama untuk video final (1080p, 1:16)? `? — tanya Dex`
- Sudah ada saldo BCH di dompet pemilik untuk SPK-02, atau pembelian belum dilakukan? `? — tanya Dex`
- Akun npm pemilik untuk menerbitkan SDK dan keeper (ITM-08.3)? `? — tanya Dex`
- Daftar F-01 sampai F-09 di PRD disusun penulis paket, perlu disetujui pemilik sebelum dipakai mengukur MVP 1 berikutnya.
