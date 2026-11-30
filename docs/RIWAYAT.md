# Riwayat: Allpaid

Diperbarui 1 Des 2026.

## 1. Linimasa

Repo ini sudah berada di akun Stylenexy, jadi SHA pendek boleh ditulis. Semua 49 commit berasal dari satu author (Stylenexy) dan bertanggal 17 sampai 18 Nov 2026 (`git log`). Tanggal lain dari catatan kerja projek dan kartu projek.

| Tanggal | Kejadian | Bukti |
|---|---|---|
| 17 Nov 2026 | Dewan ide AI memilih "alamat pembagi" untuk BCH BLAZE 2026 Mainnet Track; pemilik setuju | catatan kerja projek (keputusan D-1) |
| 17 Nov 2026 | Commit pertama: kontrak yang membagi tiap pembayaran menurut porsi tetap, dengan tes | `1e5ace4` |
| 17 Nov 2026 | Aplikasi web: buat jar, bayar lewat QR atau WizardConnect, pembagian otomatis, adegan curang, landing | `a7ed1e8`, `71f564b` |
| 17 Nov 2026 | Nama berganti dari Kencleng ke Splitjar, lalu ke Allpaid (Splitjar sudah dipakai produk lain); jar bersarang tiga level | `41bed9e`, `6d48845` |
| 17 Nov 2026 | Positioning "alamat yang membayar satu tim", keeper CLI dan jadwal, embed, badge, SDK | `bec9057` |
| 17 Nov 2026 | Curang kedua (tukar nominal, ditolak baris 39); klaim FundMe dihapus karena tidak terbukti | `d97e9b8`, catatan keputusan D-10 dan D-11 |
| 17 Nov 2026 | Skrip bukti chipnet dan mainnet (dengan mode simulasi); 61 lalu 87 tes | `8fcce5b`, `0cd526c`, `73479aa` |
| 17 Nov 2026 | Registrasi DoraHacks (±13.00), konfirmasi "projek nyata" di grup Telegram BLAZE, deck Widget Factory 7 slide dibagikan publik | catatan kerja projek (syarat S10, S06, S09) |
| 17 Nov 2026 | Repo dibuat publik sesudah riwayat dibersihkan dengan `git filter-repo`; cadangan mirror disimpan pemilik | `503b6c7` (README: repo publik), catatan keputusan D-13 |
| 18 Nov 2026 | Landing V3 sinematik, halaman dalam dirombak, demo otomatis "Watch it run itself"; pemilik menyetujui V3 dan naik live | `b6d3579`, `e843972`, `97e3f56`, `6658e31`, `4f96964`; CI sukses pada `4f96964` |
| 18 Nov 2026 | Kritikus juri ronde 6: 6,5 dari 10, REVISI; temuan dikerjakan dan live | catatan kerja projek |
| 20 Nov 2026 | Submit ke BCH BLAZE 2026, Mainnet Track, status "Under Review" | https://dorahacks.io/build/51410 (halaman menolak klien non-browser, dicek 1 Des 2026) |
| 20 Nov 2026 | Video demo final (1080p, 1:16) diunggah dan ditautkan; video pertama diganti | https://youtu.be/lKV67L_4M-o |
| 22 Nov 2026 | Tenggat submit (21.00 WIB); tidak ada perubahan kode sesudah 18 Nov | `git log -1` = `4f96964` |
| 23 sampai 27 Nov 2026 | Penjurian oleh panitia | jadwal di aturan resmi lomba |
| 28 Nov 2026 | Siaran Showcase and Results: Allpaid tidak menang | lihat bagian 3 |
| 1 Des 2026 | Paket Lanjut v1 ditulis; MVP 1 diukur: Belum (65%) | `docs/BLUEPRINT.md` |

Dokumen riwayat lain di repo: tidak ada `CLAIMS.md`, `CHANGELOG.md`, `CONTRIBUTING`, atau `SECURITY` (dicek `git ls-files`, 1 Des 2026). Pernyataan batasan dan keamanan ada di README bagian "Security and honest limits".

## 2. Keputusan penting

Hanya keputusan teknis, produk, dan desain.

| Tanggal | Keputusan | Alasan |
|---|---|---|
| 17 Nov 2026 | Kode ditulis dari nol untuk BCH; konsep BonBagi (Zcash, milik penulis yang sama) hanya disebut di Credits | aturan lomba soal karya yang sudah ada; README bagian Credits |
| 17 Nov 2026 | Semua teks situs dan README dalam Bahasa Inggris | juri internasional |
| 17 Nov 2026 | Jar bersarang sampai tiga level sebagai fitur wajib, kontrak tidak berubah | satu-satunya pembeda dari kovenan pembagi yang sudah ada; alamat jar adalah locking bytecode seperti penerima lain |
| 17 Nov 2026 | Dua transaksi: bayar ke alamat kontrak, lalu `distribute()` tanpa kunci yang boleh dipicu siapa pun; biaya tetap 1.000 sat dari uang yang dibagi; `merge()` untuk koin kecil | tanpa kunci pemilik; pembagian deterministik sehingga semua perangkat mengirim transaksi sama |
| 17 Nov 2026 | Klaim "FundMe" dihapus, diganti "team-run campaigns" | belum terbukti ada layanan yang menerima alamat P2SH32 sebagai tujuan bayar |
| 17 Nov 2026 | Bukti chipnet opsional; bukti node asli lewat `npm run mainnet` (curang ditolak node tanpa kunci) | koin faucet butuh CAPTCHA yang harus diselesaikan manusia |
| 17 Nov 2026 | Riwayat git dibersihkan dengan `git filter-repo` sebelum repo publik | catatan internal tidak boleh terbaca publik |
| 18 Nov 2026 | Halaman dalam memakai nav menempel dan footer satu baris; penutup besar hanya di landing | pola aplikasi (kontrol dan jalan pulang selalu terlihat) |
| 17 Nov 2026 | Deploy pertama sebuah proyek Vercel lewat CLI menjadi produksi; preview berikutnya memakai `--target preview` | kejadian DEV-1 pada deploy proyek `kencleng` |

## 3. Hasil dan prestasi

| Tanggal | Hasil | Bukti |
|---|---|---|
| 20 Nov 2026 | Tersubmit ke BCH BLAZE 2026, Mainnet Track | https://dorahacks.io/build/51410 (status "Under Review" tercatat 20 Nov 2026) |
| 28 Nov 2026 | Tidak menang: tidak termasuk tiga besar Mainnet Track yang diumumkan di siaran hasil; 0 suara Community Choice (alamat EMBER2026) | tangkapan slide siaran 28 Nov 2026, bukti di arsip pribadi pemilik |
| 18 Nov 2026 | Skor kritikus internal (bukan hasil lomba): 6,5 dari 10 REVISI, batas atas karena belum ada transaksi mainnet nyata dan pengguna nyata | catatan kerja projek |

Tidak ada hadiah, sertifikat, atau umpan balik juri tertulis yang tercatat. Ada umpan balik tertulis dari juri? `? — tanya Dex`

## 4. Kredit tim

Entri solo. Pembagian peran ditulis setara.

| Nama | Peran | Kontribusi |
|---|---|---|
| Dex Bennett (Stylenexy) | pemilik, arsitek produk, pengirim | memilih ide dan arah, memutuskan nama, bisnis, dan desain, menyetujui tiap rilis, mengurus registrasi, grup Telegram, deck, repo publik, submit, dan unggahan video |
| Rekan editor video | pembuat video final | video demo final 1080p berdurasi 1:16 yang tertaut di submisi; nama: `? — tanya Dex` |
| Pustaka sumber terbuka | fondasi | CashScript, libauth, WizardConnect (Riften Labs), React, Vite, GSAP, Lenis, qrcode, Fontsource; daftar dan lisensi di README bagian Credits |

## 5. Pelajaran

- Juri teknis ekosistem menilai bukti di jaringan sungguhan. Kritikus internal sudah menyebut batas atasnya (transaksi mainnet nyata dan pengguna luar), dan keduanya bergantung pada langkah manusia (dana, CAPTCHA, dompet). Jadwalkan langkah itu di awal, bukan di akhir.
- Mode simulasi (`--dry`) dan uji dalam memori membuat 87 tes bisa dijalankan tanpa uang, tetapi tidak menggantikan satu transaksi nyata.
- Tulis klaim hanya sekuat buktinya: klaim FundMe dihapus, README menulis "pending" untuk hal yang belum jalan.
