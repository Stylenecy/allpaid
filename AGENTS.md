# AGENTS.md: Allpaid

Berkas ini untuk AI apa pun (Claude, Codex, OpenCode, Gemini, ChatGPT) dan orang yang melanjutkan projek. `CLAUDE.md` dan `GEMINI.md` hanya menunjuk ke sini. README berbahasa Inggris ditulis untuk juri lomba; dokumen kerja ada di sini dan di `docs/`.

## 1. Projek ini

Allpaid adalah alamat Bitcoin Cash yang membayar satu tim: satu QR dibayar sekali, lalu kovenan CashScript membagi uangnya ke tiap anggota menurut porsi tetap, tanpa bendahara dan tanpa kunci pemilik. Anggota boleh berupa jar lain (air terjun pendapatan sampai tiga level) dan halaman bisa mengundang pengunjung mencoba mencurangi kontrak. Dibuat solo oleh Dex Bennett (Stylenexy) untuk BCH BLAZE 2026, Mainnet Track: tersubmit 20 Nov 2026, tidak menang (siaran hasil 28 Nov 2026).

MVP 1: Belum (65%), dicek 1 Des 2026. 6 dari 9 fitur PASS; belum ada transaksi mainnet nyata, WizardConnect belum diuji dengan dompet nyata, keeper belum membagi uang sungguhan. Rincian: `docs/BLUEPRINT.md`.

## 2. Urutan baca

1. `README.md` (untuk juri, Bahasa Inggris; bagian "For maintainers" di paling bawah menunjuk ke sini)
2. `docs/BLUEPRINT.md` bagian 1 sampai 3: posisi dan tugas berikutnya
3. `docs/PRD.md` bagian 4 dan 5: lingkup MVP 1 dan kriteria terima
4. `docs/ARSITEKTUR.md`: sebelum menyentuh kode
5. `docs/WORKFLOW.md`: sebelum menjalankan, menguji, commit
6. `docs/PROSES-BISNIS.md` dan `docs/RIWAYAT.md`: bila perlu konteks (aturan bisnis `AB-xx`, hasil lomba)

**Tugas berikutnya:** ITM-09 Selaraskan README dengan kode dan hasil lomba (`docs/BLUEPRINT.md` bagian 3). Selesai bila semua perintah PASS-nya terbukti. ITM-10 dan ITM-11 serta SPK-01, SPK-02, SPK-03 butuh tangan pemilik (dana BCH, koin faucet, dompet Selene); jangan menebak, tulis pertanyaannya.

## 3. Perintah persis

Semua dari akar repo. Node 22 atau lebih baru.

| Untuk | Perintah | Folder | Status uji |
|---|---|---|---|
| Pasang dependensi | `npm ci` | akar | teruji di klon bersih 1 Des 2026 (lihat `docs/WORKFLOW.md` bagian 4) |
| Jalankan lokal | `npm run dev` (http://localhost:5173) | akar | teruji 1 Des 2026 (`/` dan `/try` menjawab 200) |
| Uji | `npm test` | akar | teruji 1 Des 2026 (87 dari 87 lolos) |
| Cek tipe | `npm run typecheck` | akar | teruji 1 Des 2026 (hijau) |
| Build | `npm run build` | akar | teruji 1 Des 2026 (hijau) |
| Build keeper | `npm run build:keeper` | akar | teruji 1 Des 2026 (hijau) |
| Jalankan keeper | `npm run keeper -- "<tautan jar>"` | akar | `--help` teruji 1 Des 2026; putaran nyata belum |
| Bukti mainnet (simulasi) | `npm run mainnet -- --dry` | akar | teruji 1 Des 2026 ("dry run passed") |
| Bukti mainnet (nyata) | `npm run mainnet -- "<tautan jar mainnet>"` | akar | belum dijalankan (butuh BCH nyata) |
| Bukti chipnet (simulasi) | `npm run chipnet -- run --dry` | akar | teruji 1 Des 2026 ("dry run passed") |
| Bukti chipnet (nyata) | `npm run chipnet -- run` | akar | belum dijalankan (butuh koin faucet) |
| Kompilasi kontrak | `npm run compile` | akar | teruji 1 Des 2026 (233 opcode) |
| Deploy | Vercel CLI dari akar, hanya sesudah izin pemilik | akar | tidak dijalankan di sesi ini |

## 4. Aturan kerja

- Identitas commit: `Stylenexy <335611836+Stylenexy@users.noreply.github.com>`. Set per repo: `git config user.name Stylenexy` dan `git config user.email 335611836+Stylenexy@users.noreply.github.com`.
- Tanpa trailer atau branding alat AI di commit, PR, kode, dan dokumen (tidak ada "Co-Authored-By" AI, tidak ada "Generated with ...").
- Satu commit = satu perubahan yang bisa dijelaskan. Judul `ITM-xx: apa yang berubah`; badan berisi kenapa + bukti (tes, angka, URL). Sebut berkas satu per satu, jangan `git add -A`.
- Cabang: `main` tunggal. Cabang kerja `itm-xx-<slug>`, digabung ke `main` sesudah cek bagian 7 `docs/WORKFLOW.md`; jangan menumpuk cabang di atas cabang.
- Push: jangan push sendiri. Commit lokal; pemilik mendorong lewat antrean rilis (akun GitHub baru dijaga dari rentetan operasi).
- Deploy produksi: hanya sesudah pemilik mengizinkan tayang; preview boleh kapan saja. Deploy pertama proyek Vercel baru lewat CLI otomatis menjadi produksi, jadi pakai `--target preview`.
- Selesai satu ITM: perbarui `docs/BLUEPRINT.md` (status + bukti). Status MVP 1 berubah: perbarui README bagian "For maintainers", bagian 1 berkas ini, dan `docs/BLUEPRINT.md`.
- Teks situs dan README tetap Bahasa Inggris (juri internasional). Dokumen paket ini Bahasa Indonesia, kalimat pendek, tanpa tanda pisah panjang.
- Klaim hanya sekuat buktinya: yang belum jalan di jaringan sungguhan ditulis "pending", bukan "works".
- Kontrak (`contracts/Allpaid.cash`) tidak diubah tanpa izin pemilik: alamat jar dihitung dari kontrak, jadi mengubahnya mengganti alamat semua jar yang sudah dibagikan.

## 5. Definisi selesai

- Satu ITM selesai bila semua kriteria `PASS`-nya terbukti dan buktinya ditulis di BLUEPRINT.
- Selalu: `npm test` hijau, `npm run build` hijau, cek sebelum push (`docs/WORKFLOW.md` bagian 7) bersih.
- Untuk perubahan tampilan: situs menjawab 200, `/try` dicoba (bayar, curang, pembagian) dan layar 360 px tanpa gulir samping; bila tidak bisa diuji di browser, tulis terang bahwa uji browser belum dilakukan.
- Untuk klaim hasil di jaringan sungguhan: txid tercatat di `docs/MAINNET-PROOF.md` atau `docs/CHIPNET-PROOF.md`.

## 6. Larangan

- Jangan menulis nilai rahasia (kunci, token, password, isi `.env*`) ke kode, dokumen, commit, atau chat. Nama env var boleh. Jangan membuka `.env.local` dan `.env.chipnet.local` (berisi token dan kunci uji; tidak ikut git).
- Jangan mengirim uang nyata, meminta koin lewat CAPTCHA, atau memindahkan dana atas nama pemilik. Itu langkah pemilik.
- Jangan memasukkan data pribadi orang lain (nomor HP, email, foto, isi chat).
- Jangan menghapus berkas atau data; pindahkan ke arsip dan catat.
- Jangan menulis ulang riwayat git, force push, atau mengubah cabang utama tanpa izin pemilik.
- Jangan deploy produksi atau mengubah layanan berbayar tanpa izin pemilik.
- Jangan membuka browser dengan profil baru (`chromium.launch()`, Chrome atau Edge tanpa kepala). Skrip yang butuh browser harus menyambung ke browser yang sudah berjalan (`connectOverCDP` ke `http://127.0.0.1:9333`, seperti `scripts/shot-live.mjs`).
- Jangan menyalakan `KEEPER_ENABLED` atau jadwal keeper sebelum ada jar yang terdaftar di `keeper/jars.txt` dan pemilik setuju (jadwal 5 menit menghabiskan menit Actions).
- Jangan menjalankan server di latar tanpa mematikannya lagi.

## 7. Kalau ragu

Jangan menebak. Tulis pertanyaannya di `docs/BLUEPRINT.md` bagian 7 dengan penanda `? — tanya Dex`, kerjakan ITM lain yang tidak bergantung pada jawaban itu, lalu sebut pertanyaannya di laporan.

## 8. Di laptop Dex

**Di laptop Dex:** catatan kerja privat (tidak ikut git) ada di `C:\AT Kuliah\All of Hackathon\BCH-BLAZE-2026\.dex\`, baca `00-MULAI.md` dan akhir `STATE.md` dulu karena bisa lebih baru dari paket ini (judul item di vault memakai nama lama Splitjar); kartu projek: `20-PROJEK/bch-blaze-2026.md` di Dex-Brain.
