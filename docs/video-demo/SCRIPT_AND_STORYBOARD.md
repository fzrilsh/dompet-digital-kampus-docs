# Naskah Lengkap & Storyboard Video Demo: Dompet Digital Kampus

- **Total Target Durasi**: 8 menit (`480 detik`, tepat berada di rentang wajib 5 sampai 10 menit)
- **Format**: 9 Scene terstruktur (`60%` full motion graphics & diagram animasi + `40%` slot UI & terminal yang bisa ditukar mulus ke rekaman layar asli)
- **Sumber Data Tim**: dibaca dinamis dari `docs/video-demo/team-config.json` (Nama Lengkap, NIM, dan peran engineering resmi tanpa kode internal).

> **Catatan Sinkronisasi Audio-First:** Rentang waktu pada setiap scene di bawah merupakan target penyusunan naskah. Saat build HyperFrames dijalankan, `data-start` dan `data-duration` setiap scene wajib dihitung otomatis dari durasi file MP3 voiceover hasil pengukuran `ffprobe`, ditambah jeda pembuka `0.5s` dan jeda penutup `0.8s`.

---

## Ringkasan Timeline 9 Scene

| Scene | Perkiraan Timecode | Durasi | Judul | Mode Visual | Pembicara Konsep |
|---|---|---|---|---|---|
| 01 | `0:00 - 0:42` | 42s | Hook Masalah Kantin & Profil Tim | Full Motion Graphics | Tim / Narrator |
| 02 | `0:42 - 1:38` | 56s | Arsitektur Sistem, Tech Stack & ERD PostgreSQL | Full Motion Graphics | Tech Lead & Backend Core Engineer |
| 03 | `1:38 - 2:28` | 50s | Login Dua Role & Proteksi Akses (`SLOT_DEMO_01`) | Browser Frame (Swappable) | Frontend Lead |
| 04 | `2:28 - 3:22` | 54s | Alur Admin: Daftar Pengguna, Top Up & Audit (`SLOT_DEMO_02`) | Browser Frame (Swappable) | Frontend & Documentation / Admin Flow |
| 05 | `3:22 - 4:38` | 76s | Alur User: Bayar Kantin, Riwayat & Validasi (`SLOT_DEMO_03`) | Browser Frame (Swappable) | Frontend Lead |
| 06 | `4:38 - 6:08` | 90s | Kasus Khusus 1: Klik Dua Kali & Idempotency (`SLOT_DEMO_04`) | Dual-Lane Motion Graphics + Terminal | Tech Lead & Backend Core Engineer |
| 07 | `6:08 - 6:52` | 44s | Kasus Khusus 2: Gagal di Tengah & Rollback (`SLOT_DEMO_05`) | Transaction Flow + Terminal | Tech Lead & Backend Core Engineer |
| 08 | `6:52 - 7:32` | 40s | Bukti Test Otomatis & Infrastruktur Bonus (`SLOT_DEMO_06`) | Terminal Testcontainers + Cards | QA & DevOps Engineer |
| 09 | `7:32 - 8:00` | 28s | Keterbatasan, Rencana 100x & Penutup | Full Motion Graphics | Tech Lead & Seluruh Tim |

---

## Scene 01: Hook Masalah Kantin & Profil Tim
- **Perkiraan Timecode**: `0:00 - 0:42` (`42s`)
- **Mode Visual**: Full Motion Graphics
- **BGM Volume**: `0.28` (`0:00-0:04`), duck ke `0.12` saat VO masuk (`0:04`)
- **SFX**: `click-double.wav` (detik ke-5 saat kursor klik dua kali), `alert-soft.wav` (detik ke-11 saat perbandingan bahaya saldo terpotong ganda), `whoosh-soft.wav` (detik ke-26 saat transisi ke grid tim)

### Naskah Voiceover (Indonesian)
> "Bayangkan jam makan siang di kantin kampus. Antrean panjang, sinyal Wi-Fi melemah, dan mahasiswa menekan tombol bayar dua puluh lima ribu rupiah. Karena layar tampak macet, tombol ditekan sekali lagi. Tanpa perlindungan yang tepat, saldo bisa terpotong dua kali, menjadi lima puluh ribu rupiah, atau bahkan minus saat transaksi terjadi bersamaan.
>
> Untuk seleksi IT Architecture and Technology, IT Division BINUS University, kami membangun Dompet Digital Kampus pada Tema B: memastikan pembayaran dobel hanya memotong saldo satu kali, dan tidak ada uang yang hilang jika sistem gagal di tengah jalan.
>
> Perkenalkan tim kami yang merancang dan membangun sistem ini dari arsitektur hingga pengujian otomatis."

### Storyboard Detik-per-Detik
1. **`0:00 - 0:04`**: Kanvas `#F8FAFC` muncul bersih. Kartu mock aplikasi kasir kantin muncul di kanan dengan indikator sinyal bar berwarna merah (1 bar berkedip). Saldo `andi`: `Rp 100.000`. Tagihan `Kantin Kampus`: `Rp 25.000`.
2. **`0:04 - 0:10`**: Kursor menekan tombol **"Bayar Sekarang"** 2 kali berurutan (`click-double.wav`). Dua gelombang request animasi (`Request #1` dan `Request #2`) melesat keluar ke kanan.
3. **`0:10 - 0:18`**: Layar terbelah 2 kartu perbandingan:
   - Kiri (merah `#FEF2F2`): *"Tanpa Proteksi"*, saldo `Rp 100.000` turun ganda ke `Rp 50.000` (atau berkedip `-Rp 25.000` saat race condition). Label: *"Saldo terpotong 2x / Uang tidak konsisten"*.
   - Kanan (hijau `#ECFDF5`): *"Dengan Dompet Digital Kampus"*, `Request #2` tertahan rapi, saldo berhenti tepat di `Rp 75.000`. Label: *"Terpotong 1x · Transaksi Atomik"*.
4. **`0:18 - 0:27`**: Kartu kiri memudar. Judul utama muncul di tengah: **Dompet Digital Kampus**, subjudul pill amber: **Tema B · Kasus Khusus Klik Dua Kali**, badge navy: **IT Architecture & Technology · IT Division BINUS University**.
5. **`0:27 - 0:42`**: Muncul grid 5 kartu anggota tim dari `team-config.json`. Setiap kartu menampilkan **Nama Lengkap**, **NIM**, **Peran Engineering** (`Tech Lead & Backend Core Engineer`, `Backend Engineer`, `QA & DevOps Engineer`, `Frontend Lead`, `Frontend & Documentation Engineer`), dan handle GitHub.

---

## Scene 02: Arsitektur Sistem, Tech Stack & ERD PostgreSQL
- **Perkiraan Timecode**: `0:42 - 1:38` (`56s`)
- **Mode Visual**: Full Motion Graphics
- **BGM Volume**: `0.22` (transisi `1.0s`), duck ke `0.11` saat VO aktif
- **SFX**: `whoosh-soft.wav` di awal scene, subtle pulse saat garis koneksi antar-komponen menyala

### Naskah Voiceover (Indonesian)
> "Di tim IT Architecture and Technology, kami merancang sistem lebih dulu sebelum menulis kode. Arsitektur kami memisahkan frontend dan backend secara tegas melalui REST API berformat JSON dan standar error RFC 9457 ProblemDetails.
>
> Di sisi antarmuka, kami memakai React TypeScript dengan Vite dan TanStack Query. Di belakang reverse proxy Nginx, backend berjalan di atas Express 5 TypeScript dan Prisma ORM yang terhubung ke PostgreSQL 17 di dalam container Docker.
>
> Mengapa PostgreSQL menjadi inti dari kasus khusus kami? Karena aplikasi uang membutuhkan transaksi ACID yang ketat, row-level locking, serta constraint langsung di level database.
>
> Kami merancang tiga tabel utama: users, wallets, dan transactions. Seluruh nominal rupiah disimpan dalam tipe BIGINT agar bebas dari galat pembulatan desimal. Pada tabel wallets, terdapat check constraint saldo minimal nol. Dan pada tabel transactions, kombinasi unique initiated_by_user_id dan idempotency_key menjaga agar pembayaran identik tidak pernah diproses dua kali, lengkap dengan kolom sender_balance_after dan receiver_balance_after untuk replay yang deterministik."

### Storyboard Detik-per-Detik
1. **`0:42 - 0:44`**: Banner bab singkat: `02 · Arsitektur & Desain Data`.
2. **`0:44 - 1:05`**: Diagram topologi horizontal muncul berurutan kiri ke kanan dengan panah animasi paket JSON:
   - `[React + TS + Vite]` + badge `TanStack Query`
   - -> `[Nginx Reverse Proxy]` (`/api/*` & `/health`)
   - -> `[Express 5 + TS]` + badge `Zod · JWT · ProblemDetails`
   - -> `[Prisma 7]`
   - -> `[PostgreSQL 17 · Docker]`
3. **`1:05 - 1:16`**: Kartu highlight di bawah topologi menyorot 3 alasan PostgreSQL: **ACID Transaction**, **Row Lock (`FOR UPDATE`)**, **Database `CHECK` & `UNIQUE` Constraint**.
4. **`1:16 - 1:38`**: Diagram beralih ke 3 kartu ERD bersih (`users`, `wallets`, `transactions`) dengan garis relasi Crow's Foot sederhana:
   - Sorot `users`: `UNIQUE LOWER(username)` dan `role IN ('ADMIN', 'USER')`.
   - Sorot `wallets`: `balance BIGINT`, tag hijau `CHECK (balance >= 0)`.
   - Sorot `transactions`: tag amber `UNIQUE (initiated_by_user_id, idempotency_key)`, `amount BIGINT CHECK (> 0)`, serta sorot dua kolom baru `sender_balance_after` dan `receiver_balance_after`.

---

## Scene 03: Login Dua Role & Proteksi Akses (`SLOT_DEMO_01`)
- **Perkiraan Timecode**: `1:38 - 2:28` (`50s`)
- **Mode Visual**: `BrowserFrame` (`SLOT_DEMO_01`, default `"mockup"`, siap ditukar `assets/recordings/slot-01-rbac.mp4`)
- **BGM Volume**: `0.11` saat VO aktif
- **SFX**: `whoosh-soft.wav` di awal, `alert-soft.wav` saat error `403 FORBIDDEN` muncul

### Naskah Voiceover (Indonesian)
> "Sekarang mari kita lihat alur aplikasi dan proteksi hak akses untuk dua role, yaitu ADMIN dan USER.
>
> Saat masuk sebagai akun admin, aplikasi menampilkan menu khusus administrasi: Daftar Pengguna, Top Up Saldo, dan Semua Transaksi. Sebagai catatan keamanan, akun admin sengaja tidak memiliki dompet sehingga tidak dapat melakukan transfer.
>
> Sebaliknya, ketika kita masuk sebagai mahasiswa bernama Andi dengan role USER, sidebar langsung menyesuaikan hanya untuk fitur pengguna: Dashboard Saldo, Kirim Saldo, dan Riwayat Transaksi.
>
> Bagaimana jika pengguna biasa mencoba mengakses rute admin secara paksa? Middleware otorisasi di backend menolak permintaan tersebut dengan kode status 403 Forbidden berformat ProblemDetails, dan antarmuka menampilkan pesan penolakan yang jelas kepada pengguna."

### Storyboard Detik-per-Detik
1. **`1:38 - 1:40`**: Banner bab `03 · Login Dua Role & Proteksi Akses`.
2. **`1:40 - 1:58`**: Browser Frame menunjukkan form `/login`, login sebagai `admin` -> masuk ke layout dengan sidebar **Daftar Pengguna**, **Top Up Saldo**, **Semua Transaksi**. Callout pill di kanan: `Role: ADMIN · Tanpa Dompet`.
3. **`1:58 - 2:12`**: Transisi ganti akun login sebagai `andi` (`role: USER`) -> sidebar berubah menampilkan **Dashboard**, **Kirim Saldo**, **Riwayat**. Callout pill: `POST /api/auth/login -> JWT + Role Guard`.
4. **`2:12 - 2:28`**: Simulasi `andi` membuka `/admin` atau request `GET /api/admin/transactions`. Muncul toast merah rapi di kanan atas UI dan badge status `403 FORBIDDEN` (`code: "FORBIDDEN"`, `detail: "Akses hanya untuk admin"`).

---

## Scene 04: Alur Admin: Daftar Pengguna, Top Up & Audit Transaksi (`SLOT_DEMO_02`)
- **Perkiraan Timecode**: `2:28 - 3:22` (`54s`)
- **Mode Visual**: `BrowserFrame` (`SLOT_DEMO_02`, default `"mockup"`, siap ditukar `assets/recordings/slot-02-admin-flow.mp4`)
- **BGM Volume**: `0.11` saat VO aktif
- **SFX**: `chime-success.wav` saat top up Rp 50.000 berhasil

### Naskah Voiceover (Indonesian)
> "Mari kita ikuti alur utama dari sisi Admin. Pada halaman Daftar Pengguna, admin dapat memantau seluruh pengguna beserta saldo dompet mereka saat ini. Terlihat saldo awal Andi sebesar seratus ribu rupiah, dan akun Kantin Kampus sebesar lima puluh ribu rupiah.
>
> Admin kemudian membuka halaman Top Up untuk menambah saldo Andi sebesar lima puluh ribu rupiah. Permintaan dikirim ke POST /api/admin/topups disertai Idempotency-Key. Endpoint ini juga bersifat idempotent sehingga penekanan ulang tidak pernah mengisi saldo dua kali. Setelah berhasil, status 201 Created kembali dan saldo Andi otomatis bertambah menjadi seratus lima puluh ribu rupiah.
>
> Terakhir, seluruh aktivitas keuangan tercatat pada halaman Semua Transaksi yang dapat difilter oleh admin berdasarkan pengguna maupun rentang tanggal."

### Storyboard Detik-per-Detik
1. **`2:28 - 2:30`**: Banner bab `04 · Alur Admin`.
2. **`2:30 - 2:45`**: Browser Frame di `/admin/users` menampilkan tabel pengguna: `andi` (`Rp 100.000`), `budi` (`Rp 75.000`), `kantin` (`Rp 50.000`), dengan badge status aktif.
3. **`2:45 - 3:08`**: Pindah ke `/admin/topups`. Pilih pengguna `andi`, isi nominal `50000`, klik **Kirim Top Up**. Muncul badge `201 Created`, animasi ticker saldo `andi` naik dari `Rp 100.000` -> `Rp 150.000` (`chime-success.wav`).
4. **`3:08 - 3:22`**: Pindah ke `/admin/transactions`, filter pengguna `andi` atau rentang tanggal (WIB), baris transaksi `TOPUP +Rp 50.000` muncul di paling atas tabel.

---

## Scene 05: Alur User: Bayar Kantin, Riwayat & Validasi Saldo (`SLOT_DEMO_03`)
- **Perkiraan Timecode**: `3:22 - 4:38` (`76s`)
- **Mode Visual**: `BrowserFrame` (`SLOT_DEMO_03`, default `"mockup"`, siap ditukar `assets/recordings/slot-03-user-flow.mp4`)
- **BGM Volume**: `0.11` saat VO aktif
- **SFX**: `chime-success.wav` saat bayar kantin sukses, `alert-soft.wav` saat error saldo tidak cukup (`422`)

### Naskah Voiceover (Indonesian)
> "Sekarang kita masuk ke sisi pengguna sebagai Andi. Di halaman Dashboard, Andi melihat saldo terbarunya yaitu seratus lima puluh ribu rupiah.
>
> Ketika ingin membayar makan siang, Andi membuka halaman Kirim Saldo. Saat mengetikkan kata kantin pada kolom pencarian penerima, frontend memanggil endpoint pencarian penerima yang hanya mengembalikan akun aktif ber-role USER selain pengirim sendiri, tanpa pernah membocorkan saldo pengguna lain.
>
> Andi memilih Kantin Kampus, memasukkan nominal dua puluh lima ribu rupiah dengan catatan makan siang, lalu menekan Bayar. Pada saat klik pertama, frontend membuat satu UUID sebagai header Idempotency-Key. Pembayaran berhasil dengan status 201 Created, saldo langsung berkurang menjadi seratus dua puluh lima ribu rupiah, dan tercatat rapi di halaman Riwayat Transaksi lengkap dengan label keluar dan masuk.
>
> Bagaimana jika Andi mencoba mengirim nominal sembilan ratus sembilan puluh sembilan ribu rupiah yang melebihi saldonya? Backend langsung menolak dengan kode 422 INSUFFICIENT_BALANCE, dan antarmuka menampilkan pesan yang jelas tanpa mengubah saldo."

### Storyboard Detik-per-Detik
1. **`3:22 - 3:24`**: Banner bab `05 · Alur Pengguna`.
2. **`3:24 - 3:38`**: Dashboard `andi` menampilkan kartu saldo besar `Rp 150.000` (`tabular-nums`) dan ringkasan transaksi terakhir.
3. **`3:38 - 4:02`**: Halaman Kirim Saldo: ketik `kan` pada input penerima -> dropdown menampilkan `kantin (Kantin Kampus)`. Isi `amount: 25000`, `note: Makan siang`. Callout kecil di kanan menampilkan badge UUID `Idempotency-Key: 6f1c2b7e-...`.
4. **`4:02 - 4:18`**: Klik **Bayar** -> status `201 Created` (`chime-success.wav`), saldo `andi` turun ke `Rp 125.000`, pindah ke `/history` memperlihatkan baris `KELUAR -Rp 25.000 -> Kantin Kampus (Makan siang)`.
5. **`4:18 - 4:38`**: Kembali ke form Kirim Saldo, isi `999000` -> klik **Bayar** -> panel error merah muncul di UI menampilkan teks ProblemDetails: `"Saldo kamu Rp125.000, kurang untuk transfer Rp999.000."` bersama badge `422 INSUFFICIENT_BALANCE` (`alert-soft.wav`). Saldo tetap `Rp 125.000`.

---

## Scene 06: Kasus Khusus 1: Klik Dua Kali & Idempotency (`FULL MOTION + SLOT_DEMO_04`)
- **Perkiraan Timecode**: `4:38 - 6:08` (`90s`)
- **Mode Visual**:
  - Bagian A (`4:38 - 5:35`, `57s`): Full Motion Graphics Dual-Lane Race Diagram
  - Bagian B (`5:35 - 6:08`, `33s`): `TerminalFrame` (`SLOT_DEMO_04`, default `"mockup"`, siap ditukar `assets/recordings/slot-04-double-pay-terminal.mp4`)
- **BGM Volume**: `0.11` saat VO aktif
- **SFX**: `click-double.wav` (pembuka), `lock-click.wav` (saat `FOR UPDATE` aktif), `chime-success.wav` (saat `201` & `200 Replay` terverifikasi)

### Naskah Voiceover (Indonesian)
> "Sekarang kita masuk ke inti persoalan Tema B: bagaimana backend menangani tombol bayar yang tertekan dua kali atau terkirim paralel akibat jaringan lambat.
>
> Misalnya dua request identik dari Andi dengan Idempotency-Key yang sama persis tiba bersamaan di backend.
>
> Strategi kami memakai pola insert-first di dalam satu transaksi database. Pertama, kedua request mencoba menyisipkan baris ke tabel transactions yang dilindungi unique index atas initiated_by_user_id dan idempotency_key. Request pertama menang menyisipkan baris. Request kedua otomatis ditahan oleh lock constraint PostgreSQL sampai transaksi pertama selesai.
>
> Di dalam transaksi pemenang, backend mengunci baris dompet pengirim dan penerima memakai SELECT FOR UPDATE dengan urutan ID menaik agar tidak pernah terjadi deadlock. Lalu backend memotong saldo pengirim secara bersyarat: UPDATE hanya berhasil jika saldo lebih besar atau sama dengan nominal bayar. Setelah dompet kantin dikreditkan dan nilai sender_balance_after disimpan, transaksi di-COMMIT dan mengembalikan 201 Created.
>
> Begitu transaksi pertama selesai, request kedua mendeteksi error unique violation di luar blok transaksi, mengambil hasil transaksi yang sudah tersimpan, lalu mengembalikan 200 OK dengan header Idempotent-Replayed: true tanpa memotong saldo ulang. Jika ada key sama dipakai lagi dengan nominal atau penerima berbeda, backend menolaknya dengan kode 422 IDEMPOTENCY_KEY_REUSED.
>
> Pada demo skrip double-pay di terminal ini, kita kirim dua request paralel ke API yang berjalan. Hasilnya persis satu respons 201 Created, satu respons 200 OK dengan header Idempotent-Replayed: true, dan saldo Andi hanya terpotong satu kali."

### Storyboard Detik-per-Detik
1. **`4:38 - 4:40`**: Banner bab `06 · Bedah Kasus Khusus: Klik Dua Kali`.
2. **`4:40 - 4:58`**: Dua jalur sejajar kiri ke kanan: **Lane A (Request #1)** dan **Lane B (Request #2)** membawa payload identik (`Andi -> Kantin, Rp 25.000, Key: 9a4f...`). Keduanya tiba bersamaan di `PostgreSQL Transaction Block`.
3. **`4:58 - 5:16`**: Visualisasi 3 mekanisme inti di dalam Lane A:
   - Langkah 1: `INSERT transactions` (Lane A hijau menang, Lane B tertahan di ikon gembok kuning `Waiting on uq_transactions_idempotency`).
   - Langkah 2: Kotak SQL `SELECT id FROM wallets WHERE id IN ($1, $2) ORDER BY id FOR UPDATE` (`lock-click.wav`), badge `Anti-Deadlock`.
   - Langkah 3: Kotak SQL `UPDATE wallets SET balance = balance - 25000 WHERE id = $sender AND balance >= 25000`, `COMMIT` -> Lane A keluar dengan `201 Created`.
4. **`5:16 - 5:35`**: Segera setelah Lane A `COMMIT`, Lane B menangkap kode unik PostgreSQL `23505 / P2002` di luar `$transaction`, membaca baris transaksi tersimpan (`sender_balance_after`), dan keluar dengan `200 OK` + header `Idempotent-Replayed: true`. Counter saldo di sisi kanan menunjukkan `Rp 125.000 -> Rp 100.000` (hanya turun 1x), plus pill catatan `Key sama, payload beda -> 422 IDEMPOTENCY_KEY_REUSED`.
5. **`5:35 - 6:08`**: (`SLOT_DEMO_04`) Transisi ke `TerminalFrame` gelap: mengeksekusi `./scripts/double-pay.sh`. Output baris demi baris menyorot `Req 1 -> HTTP 201`, `Req 2 -> HTTP 200 (Idempotent-Replayed: true)`, dan query cek saldo akhir `Andi` terpotong sekali (`chime-success.wav`).

---

## Scene 07: Kasus Khusus 2: Gagal di Tengah & Rollback Atomik (`FULL MOTION + SLOT_DEMO_05`)
- **Perkiraan Timecode**: `6:08 - 6:52` (`44s`)
- **Mode Visual**: Diagram Rollback Atomik (atas) + `TerminalFrame` (`SLOT_DEMO_05`, siap ditukar `assets/recordings/slot-05-rollback-terminal.mp4`)
- **BGM Volume**: `0.11` saat VO aktif
- **SFX**: `alert-soft.wav` saat hook `AfterDebit` melempar error dan rollback terjadi

### Naskah Voiceover (Indonesian)
> "Bagaimana dengan jaminan kedua bahwa uang tidak boleh hilang jika transfer gagal di tengah jalan?
>
> Untuk membuktikannya, sistem menyediakan simulasi gangguan khusus mode pengembangan menggunakan header X-Simulate-Failure: after-debit. Saat request masuk ke titik tepat setelah saldo pengirim terpotong tetapi sebelum saldo penerima bertambah, backend memicu kegagalan terencana.
>
> Karena seluruh proses dibungkus dalam satu transaksi atomik PostgreSQL, kegagalan tersebut langsung memicu ROLLBACK total. API mengembalikan kode 500 Internal Error tanpa meninggalkan baris transaksi apa pun, dan saldo Andi maupun Kantin Kampus tetap utuh seratus persen seperti sebelum request dikirim."

### Storyboard Detik-per-Detik
1. **`6:08 - 6:10`**: Banner bab `07 · Kegagalan di Tengah & Rollback Atomik`.
2. **`6:10 - 6:28`**: Diagram langkah vertikal di sisi kiri:
   - Step 1: `BEGIN` (hijau)
   - Step 2: `Potong saldo Andi -Rp 25.000` (sementara tertahan dalam transaksi)
   - Step 3: Petir merah muncul di `Hook Transfer.AfterDebit` (`X-Simulate-Failure: after-debit`) (`alert-soft.wav`) -> garis putus sebelum `Tambah saldo Kantin`
   - Step 4: Blok besar merah-emas `ROLLBACK ATOMIK` menyapu balik Step 2. Saldo `Andi` tetap `Rp 100.000`, saldo `Kantin` tetap `Rp 75.000`, tabel `transactions`: `0 baris baru`.
3. **`6:28 - 6:52`**: (`SLOT_DEMO_05`) Di sisi kanan, `TerminalFrame` mengirim `POST /api/me/transfers` dengan header `X-Simulate-Failure: after-debit` -> tampil respons `500 INTERNAL_ERROR` dan pemeriksaan saldo `GET /api/me/wallet` sebelum dan sesudah request identik persis. Catatan kecil muncul: karena transaksi di-rollback, `Idempotency-Key` tidak tercatat dan aman dipakai untuk percobaan ulang.

---

## Scene 08: Bukti Test Otomatis & Infrastruktur Bonus (`SLOT_DEMO_06`)
- **Perkiraan Timecode**: `6:52 - 7:32` (`40s`)
- **Mode Visual**: `TerminalFrame` (`SLOT_DEMO_06`, siap ditukar `assets/recordings/slot-06-vitest-ci.mp4`) + 3 Kartu Callout Bonus
- **BGM Volume**: naik halus ke `0.15` saat semua test hijau
- **SFX**: `chime-success.wav` saat ringkasan Vitest seluruh suite lulus

### Naskah Voiceover (Indonesian)
> "Seluruh skenario ini tidak hanya diuji secara manual, melainkan dibuktikan lewat integration test otomatis dengan Vitest, Supertest, dan PostgreSQL 17 asli menggunakan Testcontainers.
>
> Tujuh belas skenario pengujian dari T-01 hingga T-17 dijalankan ulang pada database nyata, mencakup pembayaran ganda berurutan maupun paralel sepuluh request bersamaan, bentrok key dengan isi berbeda, saldo kurang, kegagalan di tengah proses, uji bebas deadlock dua arah berulang kali, hingga proteksi role. Seluruh test lulus hijau tanpa ada pengecualian.
>
> Sebagai nilai tambah operasional, sistem juga dilengkapi Docker Compose penuh dengan Nginx, GitHub Actions CI yang menjalankan build serta pengujian otomatis di setiap Pull Request, dan dokumentasi interaktif Swagger OpenAPI."

### Storyboard Detik-per-Detik
1. **`6:52 - 6:54`**: Banner bab `08 · Bukti Automated Test & Bonus`.
2. **`6:54 - 7:16`**: (`SLOT_DEMO_06`) `TerminalFrame` menampilkan eksekusi `npm test`:
   - `T-01`: Pembayaran dobel berurutan (201 & 200 Replay) `PASS`
   - `T-02`: 10 request paralel (`Promise.all`) hanya 1 potong saldo `PASS`
   - `T-03`: Key sama payload berbeda -> `422 IDEMPOTENCY_KEY_REUSED` `PASS`
   - `T-04`..`T-05`: Saldo kurang & balapan dua transfer -> nol minus `PASS`
   - `T-06`: Gagal `AfterDebit` -> `500` + rollback sempurna `PASS`
   - `T-07` & `T-15`: Invarian total uang & anti-deadlock A<->B 20x `PASS`
   - Ringkasan hijau menyala (`chime-success.wav`): `17 / 17 Scenarios Passed · Real PostgreSQL 17 Testcontainers`.
3. **`7:16 - 7:32`**: Di sebelah kanan terminal, 3 kartu bonus masuk berurutan:
   - **Docker Compose**: `docker compose up --build` (Nginx + FE + BE + PostgreSQL 17)
   - **GitHub Actions CI**: Automated lint, build, dan PR governance
   - **Swagger / OpenAPI**: Dokumentasi endpoint interaktif di `/api-docs`

---

## Scene 09: Keterbatasan, Rencana Skala 100x & Penutup
- **Perkiraan Timecode**: `7:32 - 8:00` (`28s`)
- **Mode Visual**: Full Motion Graphics
- **BGM Volume**: naik perlahan ke `0.26` di kalimat penutup, lalu fade-out halus ke `0.00` di 3 detik terakhir
- **SFX**: `whoosh-soft.wav` di awal scene

### Naskah Voiceover (Indonesian)
> "Sebagai penutup, kami menyadari beberapa keterbatasan versi saat ini, seperti arsitektur database node tunggal, JWT stateless tanpa daftar blokir sesi, serta penyimpanan saldo tunggal yang belum memakai model double-entry ledger penuh.
>
> Jika jumlah pengguna meningkat seratus kali lipat, rencana peningkatan kami meliputi deployment API stateless multi-instance dengan Redis cache untuk idempotency dan rate limiting, PgBouncer beserta read replica untuk memisahkan beban riwayat, partisi tabel transaksi per bulan, serta pemecahan antrean akun kantin populer menggunakan append-only ledger atau sub-wallet.
>
> Terima kasih atas perhatiannya. Saya mewakili seluruh tim Dompet Digital Kampus undur diri."

### Storyboard Detik-per-Detik
1. **`7:32 - 7:45`**: Dua kolom berdampingan:
   - Kolom Kiri (Keterbatasan Saat Ini): Single DB Node · Stateless JWT · Single Balance Column (bukan double-entry ledger penuh).
   - Kolom Kanan (Rencana Skala 100x): Multi-Instance API + Redis Cache & Rate Limit · PgBouncer + Read Replica · Partisi Tabel `transactions` · Sub-Wallet / Append-Only Ledger untuk Hot-Row Kantin.
2. **`7:45 - 8:00`**: Kartu penutup elegan `#0F294A` (Navy) dengan logo teks **Dompet Digital Kampus · Tema B**, daftar lengkap **5 Anggota Tim** (Nama Lengkap, NIM, Peran Engineering dari `team-config.json`), serta link **Repository GitHub** (`github.com/fzrilsh/dompet-digital-kampus`) dan **GitHub Projects Board**. Musik latar fade-out halus hingga detik akhir.
