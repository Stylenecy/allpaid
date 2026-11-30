# Proses bisnis: Allpaid

Diperbarui 1 Des 2026.

## 1. Aktor

| Aktor | Tujuan | Pakai bagian mana |
|---|---|---|
| Pembayar | Membayar tim dengan satu pindai QR, tanpa tahu isi tim | QR BIP21 di halaman jar, atau tombol "Pay with WizardConnect" |
| Pembuat jar | Menyiapkan satu alamat untuk tim dengan porsi yang tidak bisa diubah | `/new` |
| Anggota tim (penerima) | Menerima porsinya langsung di dompet sendiri | dompet BCH sendiri; tautan transaksi di pohon pembagian |
| Pemicu pembagian (halaman jar yang terbuka, keeper, siapa saja) | Mengirim transaksi pembagian untuk koin yang menunggu | `JarEngine`, `keeper/cli.ts` |
| Jaringan Bitcoin Cash (node lewat Electrum) | Menjalankan kontrak dan menolak yang tidak sesuai | server Electrum di `src/lib/chain.ts` |
| Juri atau pengunjung | Mencoba tanpa dompet dan mencoba mencurangi | `/try`, `/?demo` |
| Pemilik repo (Dex) | Mengubah, merilis, dan memutuskan arah | repo, Vercel |

## 2. Alur utama

### Alur 1: Tim dibayar lewat satu QR

Mulai dari pembuat jar mengisi formulir, berakhir di anggota yang menerima porsi dan pohon pembagian yang menyala.

```mermaid
flowchart TD
  A[Pembuat jar mengisi nama, alamat, porsi di /new] --> B{Porsi total 100 persen,<br/>alamat sah, 2 sampai 4 anggota?}
  B -- tidak --> A
  B -- ya --> C[Tautan jar dan QR dengan alamat P2SH32]
  C --> D[Pembayar memindai QR atau memakai WizardConnect]
  D --> E[Koin masuk ke alamat jar]
  E --> F[Halaman jar atau keeper melihat koin]
  F --> G{Nominal cukup untuk dibagi?}
  G -- tidak --> H[Koin menunggu di jar, boleh digabung dengan koin lain lewat merge]
  H --> F
  G -- ya --> I[Kirim distribute: satu output per anggota]
  I --> J{Anggota adalah jar lain?}
  J -- ya --> K[Bagi jar itu juga dengan koin baru, maks 3 level]
  J -- tidak --> L[Anggota menerima porsi]
  K --> L
```

### Alur 2: Percobaan curang ditolak

Mulai dari pengunjung menekan tombol curang, berakhir di penolakan node beserta baris kontrak, lalu pembagian jujur tetap jalan.

```mermaid
sequenceDiagram
  participant V as Pengunjung
  participant A as Halaman /try atau /jar
  participant N as Node (VM BCH)
  V->>A: pilih curang (semua ke anggota pertama, atau tukar dua nominal)
  A->>N: siarkan transaksi pencuri atas koin yang sama
  N-->>A: tolak, dengan pesan asli
  A-->>V: tampilkan pesan, aturan, baris 32 atau 39, dan kodenya
  A->>N: siarkan pembagian jujur
  N-->>V: anggota menerima porsi
```

### Alur 3: Tim dibayar saat tab tertutup

Mulai dari pembayaran dari HP tanpa halaman terbuka, berakhir di pembagian yang dikirim keeper pada putaran berikutnya.

```mermaid
flowchart TD
  A[Pembayar membayar dari HP] --> B[Koin menunggu di jar]
  B --> C{Ada halaman jar terbuka?}
  C -- ya --> D[JarEngine membagi dalam beberapa detik]
  C -- tidak --> E[Keeper: npm run keeper atau jadwal GitHub Actions tiap 5 menit]
  E --> F[Kirim distribute dan pembagian bersarang]
  D --> G[Anggota menerima porsi]
  F --> G
```

## 3. Aturan bisnis

| ID | Aturan | Asal |
|---|---|---|
| AB-01 | Uang yang dibagi adalah nilai koin masuk dikurangi biaya tetap 1.000 sat | `contracts/Allpaid.cash` baris 34; `SPLIT_FEE` di `src/lib/shares.ts` |
| AB-02 | Tiap anggota menerima `floor(pot × bps / 10000)`; anggota terakhir menerima sisa, jadi tidak ada satoshi hilang | `contracts/Allpaid.cash` baris 36 sampai 73; tes pembulatan di `test/allpaid.test.ts` |
| AB-03 | Setiap bagian paling sedikit 1.000 sat; bagian yang lebih kecil membuat kontrak menolak | `contracts/Allpaid.cash` (`share below 1000 sats`); `MIN_SHARE` di `src/lib/shares.ts` |
| AB-04 | Jar membayar 2 sampai 4 anggota | `contracts/Allpaid.cash` baris 28 dan 29; `MIN_MEMBERS`, `MAX_MEMBERS` di `src/lib/shares.ts` |
| AB-05 | Porsi semua anggota harus berjumlah tepat 10.000 bps; kontrak tidak memeriksanya, app, SDK, dan keeper menolak jar yang melanggar sebelum kontrak dibuat | `sharesProblem` di `src/lib/shares.ts`; README bagian Security and honest limits; `test/sdk.test.ts` |
| AB-06 | Anggota boleh berupa jar lain, paling dalam 3 level di app | `MAX_DEPTH` di `src/lib/shares.ts`; `test/jar.test.ts` ("allows three levels and refuses a fourth") |
| AB-07 | Pembayaran minimum ke jar bersarang dihitung rekursif (biaya ditambah 1.000 sat per dompet) dan ditampilkan di halaman jar | `minPaymentFor` di `src/lib/shares.ts` |
| AB-08 | Tidak ada token yang boleh keluar dari jar; token yang terlanjur dikirim ke jar terbakar saat koin dibagi | `contracts/Allpaid.cash` (`no tokens leave the jar`); README bagian Security |
| AB-09 | Siapa saja boleh memicu pembagian; hasilnya selalu transaksi yang sama persis | `contracts/Allpaid.cash` (tanpa tanda tangan); tes "same txid on every device" |
| AB-10 | `merge()` hanya menyatukan dua koin di jar yang sama, keluaran satu-satunya adalah jar itu sendiri, selisih hanya biaya | `contracts/Allpaid.cash` baris 79 sampai 88; tes `small payments` |
| AB-11 | Konfigurasi jar hidup di tautan dan tidak dikirim ke server | `src/lib/jar.ts` (komentar kepala berkas); `encodeJar`, `decodeJar` |
| AB-12 | Jar uji (`/try`) memakai uang mainan di memori tab dan tidak menyentuh jaringan | `getProvider('sandbox')` di `src/lib/chain.ts` |
| AB-13 | Allpaid gratis untuk tim dan kontrak tidak mengambil bagian; keeper terhosting berbayar 9 dolar per venue per bulan adalah rencana, belum ada | README bagian Business model |
| AB-14 | Template acara boleh memuat Allpaid sebagai anggota 0,5% yang terlihat dan opsional (rencana) | README bagian Business model |
| AB-15 | Penyelenggara lomba mensyaratkan: demo live satu klik, banner dengan tautan slide, repo, dan alamat EMBER2026, repo publik, transaksi mainnet yang berguna lewat app | aturan resmi BCH BLAZE 2026 (DoraHacks), dicatat 17 Nov 2026 |

## 4. Siklus status

Objek yang berpindah status adalah koin di jar.

```mermaid
stateDiagram-v2
  [*] --> Menunggu: pembayar mengirim koin ke alamat jar
  Menunggu --> Dibagi: distribute dikirim dan diterima node
  Menunggu --> Digabung: merge dengan koin lain di jar yang sama
  Digabung --> Menunggu: koin gabungan masih di jar
  Menunggu --> Terkunci: jar buatan luar dengan total porsi salah (tidak dijaga app)
  Dibagi --> [*]: anggota menerima; bila anggota adalah jar, koin baru Menunggu di jar itu
```

## 5. Pengecualian

| Kejadian | Yang terjadi | Asal |
|---|---|---|
| Pembayaran di bawah minimum | Koin menunggu; app menampilkan minimum; dua koin kecil bisa digabung | `minPayment` di `src/lib/shares.ts`; `merge()` |
| Dua perangkat membagi koin yang sama | Transaksi identik; "already known" atau konflik dianggap sukses | `isAlreadyKnown`, `isConflict` di `src/lib/chain.ts` |
| Server Electrum tidak menjawab | App mencoba server berikutnya (3 mainnet, 2 chipnet), lalu menampilkan galat | `getProvider` di `src/lib/chain.ts` |
| Tidak ada halaman terbuka dan keeper mati | Koin menunggu aman sampai ada pemicu; jadwal GitHub paling cepat tiap 5 menit dan hanya jalan bila `KEEPER_ENABLED=true` | `.github/workflows/keeper.yml` |
| Token CashTokens dikirim ke jar | Terbakar saat koin dibagi | README bagian Security |
| Jadwal keeper melewati repo privat | Menghabiskan menit Actions; karena itu dimatikan secara bawaan | komentar di `.github/workflows/keeper.yml` |
| Biaya relay jaringan naik di atas sekitar 1,7 sat/byte | Jar empat anggota butuh kontrak versi baru dengan biaya lebih tinggi | README bagian Security (Fixed fee) |
