# PRD: Allpaid

Diperbarui 1 Des 2026. Sumber: kode repo, git log, catatan kerja projek, aturan resmi BCH BLAZE 2026 (DoraHacks), README berbahasa Inggris untuk juri, hasil uji lokal 1 Des 2026.

## 1. Masalah

Tim kecil yang dibayar bersama (band jalanan, kru acara, podcast, kafe) biasanya menerima uang di satu dompet milik satu orang, lalu orang itu membagi uangnya dengan tangan. Orang itu menjadi titik gagal tunggal: bisa salah hitung, telat, atau mengubah porsi setelah uang masuk. Asal ide: kencleng (kaleng tip) yang diedarkan band jalanan, dipegang satu orang yang lalu membayar yang lain (README bagian Credits).

Bukti pasar yang dikutip README (sumber dan tautannya ada di README bagian Business model, dicek penulisnya 17 Nov 2026):
- Di Amerika Serikat saja sekitar 26 miliar dolar tip per tahun masuk ke pekerja yang bisa ikut kolam tip (EPI, data 2016).
- Di Bitcoin Cash, 134 kampanye Flipstarter mengumpulkan 15.545 BCH untuk tim; uangnya mendarat di satu dompet atau multisig lalu dibagi manual.

Bukti bahwa pengguna nyata merasakan masalah ini: `? — tanya Dex` (belum ada pengguna luar yang tercatat; tiga calon pengguna disebut README tetapi belum ada yang setuju).

## 2. Pengguna

| Pengguna | Situasi | Yang dia butuhkan |
|---|---|---|
| Pembayar | Memberi tip atau membayar tim dengan dompet BCH mana pun | Cukup pindai satu QR dan bayar, tanpa tahu siapa anggotanya |
| Anggota tim | Menunggu bagiannya | Menerima porsinya di dompet sendiri, dalam hitungan detik, tanpa percaya pada bendahara |
| Pembuat jar (koordinator tim) | Menyiapkan alamat untuk tim | Mengisi nama, alamat, porsi dalam satu formulir tanpa akun; membagikan tautan atau QR |
| Siapa saja yang memicu pembagian (halaman terbuka, keeper) | Koin menunggu di jar | Mengirim transaksi pembagian yang sama persis, tanpa kunci |
| Juri lomba dan pengembang | Menilai atau melanjutkan | Mencoba tanpa dompet (`/try`), melihat penolakan curang, membaca kontrak |

## 3. Tujuan dan ukuran berhasil

| Tujuan | Ukuran (angka atau kejadian yang bisa dicek) | Sumber angka |
|---|---|---|
| Satu alamat membayar seluruh tim, tanpa kunci pemilik | `contracts/Allpaid.cash` tidak memuat kunci publik apa pun dan `distribute()` tidak butuh tanda tangan | baca kontrak, 89 baris, 233 opcode (hasil `npm run compile`, 1 Des 2026) |
| Pembagian selalu tepat | 87 dari 87 tes hijau, termasuk 123.457 sat pada 33,33/33,33/33,34% menjadi 40.814 + 40.814 + 40.829 | `npm test`, 1 Des 2026 |
| Percobaan curang ditolak | Dua curang (semua ke anggota pertama; tukar dua nominal) ditolak di baris 32 dan baris 39 | `npm run mainnet -- --dry`, 1 Des 2026 |
| Biaya pembagian kecil | 1.000 sat per pembagian, sekitar 0,002 dolar (BCH 209,07 dolar, CoinGecko 17 Nov 2026) | README bagian Business model |
| Terbukti di jaringan sungguhan | Ada paling sedikit satu transaksi mainnet nyata berikut txid di `docs/MAINNET-PROOF.md` | belum ada: berkas itu masih berisi "Run pending" (dicek 1 Des 2026) |
| Dicoba orang luar | Paling sedikit satu tim luar memakai jar | belum ada (`? — tanya Dex`) |

## 4. Lingkup MVP 1

Lingkup MVP 1 disusun dari "Selesai artinya" di catatan kerja projek (transaksi mainnet oleh juri, WizardConnect teruji dompet nyata, demo live publik, repo publik), syarat resmi lomba, dan kode yang ada. Daftar F-xx dipecah oleh penulis paket (lihat bagian 9).

| Masuk MVP 1 | Tidak masuk MVP 1 |
|---|---|
| F-01 Kontrak membagi persis | Token CashTokens (kontrak menolak token; app hanya menampilkan alamat biasa) |
| F-02 Kontrak menolak curang | Audit kontrak oleh pihak ketiga |
| F-03 Jar bersarang sampai tiga level | Keeper terhosting berbayar dengan notifikasi (rencana 9 dolar per venue per bulan) |
| F-04 Buat jar tanpa akun | Template acara dengan anggota opsional Allpaid 0,5% |
| F-05 Coba tanpa dompet (`/try`, demo otomatis) | Antarmuka bahasa Indonesia |
| F-06 Bayar di mainnet lewat QR BIP21, pembagian jalan | Porsi dalam rupiah atau dolar saat bayar |
| F-07 Bayar lewat WizardConnect dengan dompet nyata | Lebih dari empat anggota per jar |
| F-08 Keeper membagi saat tab tertutup | Biaya pembagian yang bisa diubah (kontrak v2) |
| F-09 Embed satu baris dan badge | Paket npm untuk SDK dan keeper |

## 5. Fitur dan kriteria terima

Status sama dengan `docs/BLUEPRINT.md` bagian 2. Tempat uji: lokal dari klon (cabang `main`, `4f96964`), kecuali disebut lain.

| ID | Fitur | Kriteria terima | MVP 1 |
|---|---|---|---|
| F-01 | Kontrak membagi persis | Satu `distribute()` mengambil satu koin dan membayar 2, 3, atau 4 anggota tepat `floor(pot × bps / 10000)`, anggota terakhir menerima sisa, tiap bagian paling sedikit 1.000 sat, biaya tepat 1.000 sat | ya |
| F-02 | Kontrak menolak curang | Transaksi yang mengirim semua ke anggota pertama ditolak di baris 32; transaksi yang membayar semua anggota dengan total benar tetapi menukar dua nominal ditolak di baris 39; output dibelokkan, biaya lebih besar, output tambahan, dua pembayaran sekaligus juga ditolak | ya |
| F-03 | Jar bersarang | Anggota boleh berupa jar lain; satu pembayaran ke jar band membuat dua transaksi dan tujuh dompet menerima `bayar − 2 × biaya`; level keempat ditolak app | ya |
| F-04 | Buat jar tanpa akun | Formulir `/new` menolak porsi yang tidak berjumlah 100%, alamat salah ketik, alamat beda jaringan, dan nama kembar; konfigurasi hidup di tautan sesudah `#` dan kembali identik lewat tautan; pengunjung di layar 360 px membuka formulir tanpa gulir samping | ya |
| F-05 | Coba tanpa dompet | Pengunjung membuka `/try` tanpa dompet, menekan satu tombol, dan melihat satu pembayaran menyala di dua level, tujuh dompet; tombol "Now try to cheat it" menampilkan penolakan asli beserta baris kontrak; `/?demo` memutar demo otomatis | ya |
| F-06 | Bayar di mainnet lewat QR | Dari dompet BCH mana pun, orang memindai QR BIP21 jar mainnet, membayar, dan dalam beberapa detik halaman jar menyiarkan pembagian; tiap baris pohon menaut ke transaksi di explorer; txid tercatat di `docs/MAINNET-PROOF.md` | ya |
| F-07 | WizardConnect | Dompet nyata (prioritas Selene) berpasangan lewat relay, saldo terbaca, menandatangani pembayaran ke jar, dan jar membagi | ya |
| F-08 | Keeper | Dengan semua tab tertutup, `npm run keeper -- <tautan jar>` atau jadwal GitHub Actions mengirim pembagian untuk koin yang menunggu di jar mainnet nyata | ya |
| F-09 | Embed dan badge | Satu baris `<script src=".../embed.js" data-allpaid="<tautan jar>">` menaruh tombol "Pay this team on BCH"; kode tidak valid (misal `javascript:`) ditolak; `badge.svg` tersaji | ya |

## 6. Kebutuhan non-fungsional

| Aspek | Kebutuhan | Cara cek |
|---|---|---|
| Perangkat | Layar 360 px tanpa gulir samping di `/`, `/try`, `/new`, `/jar` | catatan kerja 17 Nov 2026 (`scrollWidth` 360); uji browser belum diulang 1 Des 2026 |
| Kinerja | Halaman pertama tidak memuat libauth; halaman jar memuat modul rantai terpisah | `npm run build`, 1 Des 2026: berkas `chain-*.js` terpisah dari `index-*.js` |
| Keamanan dan privasi | Tanpa kunci pemilik; tanpa server; konfigurasi jar hanya di tautan; CSP membatasi `connect-src` ke server Electrum dan relay WizardConnect yang dipakai | `vercel.json`; README bagian Security and honest limits |
| Keamanan | Jar yang porsinya tidak berjumlah 10.000 bps ditolak app, SDK, dan keeper sebelum kontrak dibuat | `test/sdk.test.ts` hijau |
| Aksesibilitas | Dialog dompet menutup dengan Escape dan fokus kembali; kontras teks AA | catatan kerja 17 Nov 2026 (kontras teks 17,8 : 1); uji ulang belum |
| Bahasa | Semua teks situs dan README dalam Bahasa Inggris (permintaan pemilik untuk juri internasional); dokumen paket ini Bahasa Indonesia | keputusan 17 Nov 2026 |

## 7. Kriteria juri

Sumber rubrik: aturan resmi BCH BLAZE 2026 di DoraHacks, bagian kriteria, dicatat 17 Nov 2026 dan dibaca ulang 28 Nov 2026. Tiga juri menilai empat kategori, masing-masing 10 poin, total 120; tiap kategori berbobot 25%.

| Kriteria | Bobot | Bagaimana produk ini menjawabnya |
|---|---|---|
| Inovasi | 25% | Alamat yang adalah satu tim; jar bersarang membuat air terjun pendapatan (penyelenggara, band, kru) dari pembayaran biasa; halaman mengajak mencoba curang dan menunjukkan jaringan menolaknya |
| Desain dan usability | 25% | Pembayar hanya memindai dan membayar; tim menyiapkan dalam satu formulir tanpa akun; pohon pembagian menyala per level dengan nominal dan tautan transaksi; diuji di 360 px |
| Kekuatan teknis | 25% | Kovenan dengan introspeksi native (jumlah output, penerima, nominal, token); tanpa kunci pemilik; bersarang tanpa mengubah kontrak; pembagian deterministik sehingga semua perangkat mengirim transaksi yang sama; 87 tes dievaluasi VM BCH |
| Potensi bisnis | 25% | Gratis untuk tim; biaya 0,002 dolar per pembagian; keeper terhosting 9 dolar per venue per bulan (rencana); template acara dengan anggota opsional 0,5% |

- 30 detik pertama: satu kode QR Bitcoin Cash membayar satu tim; sekali bayar, kovenan membayar tiap anggota dalam hitungan detik, tanpa bendahara dan tanpa cara mengubah porsi.
- Satu momen wow: juri memindai QR, pohon pembagian menyala bertingkat (satu pembayaran, dua level, tujuh dompet, dua transaksi), lalu tombol "Try to cheat it" membuat node menolak transaksi pencuri beserta baris kontrak penangkapnya.
- Kenapa kita diingat: satu-satunya yang membuat alamat BCH menjadi air terjun pendapatan bersarang tanpa kunci pemilik, dan mengundang juri mencuranginya.
- Skor Juara terakhir: 6,5 dari 10, REVISI (kritikus juri ronde 6, 18 Nov 2026, bobot resmi; dari catatan kerja projek). Hasil sebenarnya: Allpaid tersubmit ke Mainnet Track pada 20 Nov 2026 dan tidak menang (siaran hasil 28 Nov 2026). Rincian di `docs/RIWAYAT.md`.

## 8. Asumsi dan di luar lingkup

- Server Electrum publik dan relay WizardConnect publik tersedia; app mencoba tiga server mainnet bergantian (`src/lib/chain.ts`).
- Dompet pembayar menaruh biaya jaringan sendiri; pembagian membayar biayanya sendiri dari uang yang dibagi (1.000 sat).
- Harga BCH yang dipakai untuk angka dolar adalah 209,07 dolar (17 Nov 2026); angka dolar bergeser mengikuti harga.
- Kontrak belum diaudit. Pakai nominal kecil.
- Di luar lingkup selama MVP 1: token, kontrak versi 2, aplikasi seluler asli, penyimpanan di server.

## 9. Pertanyaan terbuka

- Daftar F-01 sampai F-09 dan pembagian "Masuk/Tidak masuk" disusun oleh penulis paket dari catatan kerja projek dan kode per 1 Des 2026, belum disetujui Dex.
- Pengguna luar nyata yang merasakan masalah ini: `? — tanya Dex`
- Apakah projek ini dilanjutkan sesudah hasil 28 Nov 2026 (dana untuk uji mainnet, tim luar pertama)? `? — tanya Dex`
- Ada umpan balik tertulis dari juri BLAZE untuk Allpaid? `? — tanya Dex`
