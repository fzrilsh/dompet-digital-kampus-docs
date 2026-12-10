# Spesifikasi Visual, Motion Graphics, dan Audio (HyperFrames)

Dokumen ini menjadi standar tunggal tampilan visual, tipografi, komponen animasi, pengisian suara AI (Voiceover), musik latar (BGM), dan efek suara (SFX) untuk video demo **Dompet Digital Kampus** (Tema B: Klik Dua Kali) pada seleksi **IT Architecture & Technology (IT AT), IT Division BINUS University**.

---

## 1. Spesifikasi Kanvas & Tata Letak (1080p)

- **Resolusi**: `1920 x 1080 px` (rasio 16:9)
- **Frame Rate**: `30 fps` (deterministik per frame lewat HyperFrames + FFmpeg)
- **Margin Aman (Safe Area)**:
  - Kiri dan kanan: `80 px` (area konten utama `1760 px`)
  - Atas: `56 px`
  - Bawah: `128 px` (dikosongkan khusus untuk zona subtitle agar tidak pernah menutupi diagram, tabel, atau tombol UI)
- **Header Konsisten (Persisten di Scene Konten)**:
  - Kiri atas: indikator bab aktif (`01 / 09 · Latar Masalah` sampai `09 / 09 · Skala 100x & Penutup`)
  - Kanan atas: pill identitas proyek `Dompet Digital Kampus · Tema B`
- **Zona Subtitle Bawah**:
  - Posisi: `bottom: 36px`, terpusat horizontal, lebar maksimal `1320 px`, maksimal 2 baris
  - Gaya: kapsul gelap semi-transparan (`rgba(15, 23, 42, 0.88)`, blur latar `10 px`, padding `12px 24px`, radius `12 px`), teks putih `#F8FAFC`, ukuran `24 px`, font `Plus Jakarta Sans`

---

## 2. Sistem Warna: Clean Light Fintech

Palet dirancang agar selaras dengan dokumen resmi soal seleksi IT AT (biru navy tegas dan aksen amber hangat), bersih untuk demo UI, dan tetap kontras tinggi saat membedah kueri SQL atau terminal.

| Peran Warna | Token CSS | Hex | Pemakaian |
|---|---|---|---|
| Kanvas Utama | `--bg-canvas` | `#F8FAFC` | Latar belakang utama seluruh scene |
| Kartu / Panel | `--bg-surface` | `#FFFFFF` | Kartu UI, tabel ERD, container diagram |
| Permukaan Sekunder | `--bg-subtle` | `#F1F5F9` | Header tabel, track timeline, baris selang-seling |
| Garis Batas | `--border-default` | `#E2E8F0` | Border kartu `1.5 px` yang rapi |
| Navy Utama | `--brand-navy` | `#0F294A` | Judul bab, header utama, panel brand |
| Navy Sekunder | `--brand-navy-mid` | `#1B365D` | Garis panah arsitektur, aksen sekunder |
| Amber / Emas Aksen | `--accent-amber` | `#D97706` | Highlight kasus khusus, badge `FOR UPDATE`, angka penting |
| Amber Lembut | `--accent-amber-bg` | `#FEF3C7` | Latar callout peringatan / highlight |
| Hijau Sukses | `--status-success` | `#059669` | `201 Created`, `200 OK`, `COMMIT`, test PASS |
| Hijau Lembut | `--status-success-bg` | `#ECFDF5` | Latar badge sukses & kotak test lulus |
| Merah Error | `--status-danger` | `#DC2626` | `403`, `422`, `500`, `ROLLBACK`, saldo gagal |
| Merah Lembut | `--status-danger-bg` | `#FEF2F2` | Latar toast ProblemDetails & pesan error |
| Teks Utama | `--ink-primary` | `#0F172A` | Heading dan nilai utama |
| Teks Isi | `--ink-body` | `#334155` | Deskripsi, label, keterangan diagram |
| Teks Sekunder | `--ink-muted` | `#64748B` | Subtitle kecil, timestamp, metadata |
| Panel Terminal / SQL | `--surface-code` | `#0F172A` | Kartu gelap tersemat di atas kanvas terang untuk terminal & SQL |
| Teks Terminal | `--code-text` | `#E2E8F0` | Isi log terminal, perintah bash, dan JSON |
| Keyword Kode / SQL | `--code-cyan` | `#38BDF8` | Keyword SQL (`SELECT`, `FOR UPDATE`, `UPDATE`) & nama endpoint |

Aturan kontras: seluruh pasangan teks terhadap latar wajib memenuhi rasio kontras minimal WCAG AA (`>= 4.5:1` untuk teks isi dan `>= 3:1` untuk teks besar). `npx hyperframes check` akan memvalidasi ini otomatis sebelum render.

---

## 3. Tipografi & Skala Ukuran (1080p)

Gunakan Google Fonts (atau bundle lokal agar bisa dirender offline secara konsisten):
- **Display & UI**: `Plus Jakarta Sans` (weight `500`, `600`, `700`, `800`)
- **Kode, Terminal, HTTP & Angka**: `JetBrains Mono` (weight `400`, `500`, `700`)

Skala wajib untuk keterbacaan proyektor / video 1080p:
- **Hero Title (Opening / Chapter Card)**: `60 px`, bold `800`, line-height `1.12`
- **Judul Bab (Top Header)**: `36 px`, bold `700`, line-height `1.2`
- **Judul Kartu / Sub-bagian**: `24 px`, semibold `700`
- **Teks Penjelasan / Poin**: `20 px`, regular/medium `500`, max `3-5` baris per kartu (hindari paragraf panjang di layar)
- **Kode, Terminal, SQL, JSON**: `17 px - 18 px` di dalam panel gelap (`--surface-code`), line-height `1.5`
- **Angka Saldo Rupiah (`Rp 50.000`)**: wajib memakai `font-variant-numeric: tabular-nums` dan `JetBrains Mono` agar animasi penghitungan angka tidak bergeser ke kiri/kanan.

---

## 4. Bahasa Animasi & Motion Graphics (GSAP)

Gunakan GSAP timeline yang terikat ke jam deterministik HyperFrames (`timeline.seek(localTime)` atau integrasi runtime HyperFrames) supaya setiap frame dirender stabil tanpa jitter.

### Kurva & Tempo Gerak
- **Kartu masuk**: `opacity: 0 -> 1`, `y: 24 -> 0`, durasi `0.5s`, easing `power3.out`, stagger antar-kartu `0.08s`.
- **Panah & paket data (Arsitektur & Race Condition)**: `strokeDashoffset` animasi garis SVG diikuti titik paket yang meluncur (`power2.inOut`, `0.6s - 0.9s`).
- **Counter Saldo Rupiah**: interpolasi integer halus (`0.6s`, `power2.out`) dengan format pemisah ribuan titik (`Rp 150.000` -> `Rp 125.000`).
- **Indikator Lock / Commit / Rollback**: perubahan warna border + scale pulse ringan (`1 -> 1.04 -> 1`, `0.35s`) sehingga fokus mata penilai langsung tertuju ke status transaksi.
- **Aturan anti-berlebihan**: dilarang memakai animasi memantul (`bounce`/`elastic` berlebihan), rotasi 360 derajat yang tidak relevan, atau background partikel ramai yang mengganggu keterbacaan kode.

### Komponen Ulang-Pakai (`src/components/`)
1. `ChapterBanner`: pembuka singkat setiap pergantian fokus besar (`0.8s - 1.2s`).
2. `TeamRosterGrid` & `TeamLowerThird`: membaca `team-config.json`, menampilkan `fullName`, `nim`, `role` (menggunakan peran engineering resmi tanpa kode slot anggota internal), dan username GitHub.
3. `BrowserFrame`: bingkai browser modern dengan address bar dinamis (`/login`, `/admin/topups`, `/dashboard`, `/transfers`). Mendukung dua mode dari `team-config.json`:
   - `mode: "mockup"`: merender animasi UI React/Tailwind simulasi yang responsif terhadap timeline narasi.
   - `mode: "recording"`: merender `<video class="clip" muted playsinline>` memakai file rekaman layar asli (`assets/recordings/slot-*.mp4`) lengkap dengan border bingkai dan callout overlay di luar area UI.
4. `TerminalFrame`: bingkai terminal macOS/Linux gelap untuk `scripts/double-pay.sh`, simulasi `AfterDebit`, dan `npm test` (mendukung mode `"mockup"` dan `"recording"`).
5. `HttpBadge`: pil status HTTP (`201 Created`, `200 OK · Idempotent-Replayed: true`, `403 FORBIDDEN`, `422 INSUFFICIENT_BALANCE`, `500 INTERNAL_ERROR`).
6. `SubtitleOverlay`: teks sinkron per kalimat yang muncul tepat selama durasi segmen narasi terkait.

---

## 5. Pipeline AI Voiceover (TTS) & Sinkronisasi Timeline

Tujuan utama AI Voiceover di sini adalah memberi alur suara yang natural, jelas, dan pas temponya agar tim dapat mengevaluasi ritme video sejak draft pertama, sekaligus mudah diganti rekaman suara manusia asli nanti.

### Pengaturan TTS Bawaan
- **Mesin**: `edge-tts` (Python CLI gratis, output MP3 bersih tanpa watermark)
- **Suara Utama**: `id-ID-ArdiNeural` (suara pria Bahasa Indonesia, intonasi tenang, jelas untuk presentasi teknis)
- **Kecepatan Bicara**: `--rate=-4%` (sekitar 135 sampai 140 kata per menit, memberi ruang jeda agar istilah teknis tetap nyaman diikuti)
- **Catatan Aksen / Multi-pembicara**: cukup 1 narator (`id-ID-ArdiNeural`) dari awal hingga akhir untuk draft contoh agar transisi antarkalimat mulus dan profesional. Saat rekaman tim asli dibuat nanti, suara dapat dipisah per anggota sesuai skrip.

### Kamus Pelafalan Khusus Input TTS
Teks yang **ditampilkan di subtitle layar** tetap menggunakan ejaan kode/teknis asli (`PostgreSQL`, `JWT`, `UUID`, `Idempotency-Key`), sedangkan teks yang dikirim ke `edge-tts` dinormalisasi agar pelafalan AI terdengar natural di telinga pendengar Indonesia:

| Teks Asli (Subtitle & Layar) | Teks Normalisasi untuk Input TTS |
|---|---|
| `PostgreSQL 17` | `Postgres Kiu El tujuh belas` |
| `JWT` | `Je We Te` |
| `UUID` | `Yu Yu Ai Di` |
| `Idempotency-Key` | `header Idempotensi Ki` |
| `Idempotent-Replayed` | `Idempoten Replay` |
| `RFC 9457 ProblemDetails` | `standar Er Ef Ce sembilan empat lima tujuh Problem Details` |
| `Nginx` | `Enjin-eks` |
| `Prisma` | `Prisma` |
| `Express` | `Ekspres` |
| `Vite` | `Vit` |
| `Vitest` | `Vi-test` |
| `Testcontainers` | `Test Konteiner` |
| `BIGINT` | `Big Int` |
| `FOR UPDATE` | `for apdet` |
| `CHECK` | `cek` |
| `COMMIT` | `komit` |
| `ROLLBACK` | `rolbek` |
| `201 Created` | `dua nol satu Created` |
| `200 OK` | `dua nol nol OK` |
| `400`, `401`, `403`, `404`, `422`, `500` | `empat nol nol`, `empat nol satu`, `empat nol tiga`, `empat nol empat`, `empat dua dua`, `lima nol nol` |
| `Rp 25.000`, `Rp 50.000`, `Rp 999.000` | `dua puluh lima ribu rupiah`, `lima puluh ribu rupiah`, `sembilan ratus sembilan puluh sembilan ribu rupiah` |
| `IT AT` | `Ai Ti Ei Ti` |
| `BINUS University` | `Binus University` |
| `AfterDebit` | `After Debit` |

### Prinsip Sinkronisasi Audio-First (Wajib)
Jangan menebak durasi video secara manual di HTML. Alur build HyperFrames wajib memakai urutan ini:
1. Generate seluruh file VO per scene/segmen (`assets/audio/vo/scene-01.mp3` sampai `scene-09.mp3`, atau dipecah per sub-beat jika diperlukan).
2. Ukur durasi eksak setiap MP3 dengan `ffprobe -v error -show_entries format=duration -of csv=p=0 <file>`.
3. Hitung durasi scene = `durasi_vo + jeda_pembuka (0.5s) + jeda_penutup (0.8s)`. Scene tanpa suara (seperti bumper chapter singkat) memakai durasi tetap `1.5s`.
4. Suntikkan `data-start` dan `data-duration` hasil kalkulasi ke elemen HTML composition secara otomatis melalui script build (`scripts/build-timeline.mjs`), lalu petakan posisi GSAP dalam persentase atau detik relatif scene tersebut. Dengan cara ini, suara narator tidak akan pernah terpotong di tengah kalimat atau saling bertabrakan antar-scene.

---

## 6. Desain Backsound (BGM) & Efek Suara (SFX)

### Karakter Musik Latar (BGM)
- **Suasana**: *Clean modern corporate-tech / fintech ambient*, memberi kesan rapi, tenang, fokus engineering, dan terpercaya.
- **Instrumen ideal**: Rhodes / electric piano lembut, plucked synth arpeggio pelan, bass hangat ringan, perkusi minimal steady pulse.
- **Tempo**: `98 - 102 BPM`, **tanpa vokal**, tanpa drop EDM keras.
- **Target durasi**: minimal `60-120 detik` di-loop mulus (crossfade loop) hingga seluruh durasi video (~8 menit), ditambah fade-in `2.5 detik` di awal dan fade-out `4.0 detik` di penutup.

### Cara Pengadaan BGM oleh Agent di Session Baru
Karena saat ini belum tersedia file BGM lokal, agent di session baru wajib menjalankan prioritas berikut:
1. **Opsi Utama (Musik Royalty-Free Nyata)**: cari dan unduh satu track instrumental *ambient corporate tech / lo-fi focus* berlisensi bebas royalti (misalnya dari Pixabay / Mixkit / FreePD) dengan verifikasi durasi & spektrum tidak clipping, lalu normalisasi ke `-16 LUFS` menggunakan FFmpeg (`loudnorm`).
2. **Opsi Cadangan Bersih (Jika Jaringan/Download Terkendala)**: sintesis track ambient musikal berkualitas lewat Python (`numpy`) + filter warm low-pass FFmpeg memakai progresi akor lembut `Cmaj9 -> Am9 -> Fmaj7 -> G6` pada tempo `100 BPM` dengan envelope soft attack/release electric-piano dan sub-bass halus (bukan gelombang kotak/sine mentah yang menusuk telinga).

### Aturan Audio Ducking (Pengaturan Volume BGM per Momen)
Saat narator berbicara, musik latar harus turun halus agar artikulasi suara terdengar jelas:

| Kondisi | `data-volume` BGM | Keterangan |
|---|---|---|
| Intro visual pembuka (`0:00 - 0:04`) sebelum suara masuk | `0.28` | Menarik perhatian di detik pertama |
| Selama segmen Voiceover aktif | `0.11 - 0.12` | Latar lembut menjaga ritme tanpa mengganggu suara narator |
| Jeda transisi antar-bab (`1.0 - 1.5s`) | `0.22` | Naik perlahan saat jeda napas |
| Momen `npm test` seluruh test hijau (Scene 08) | `0.15` | Sedikit lebih berenergi saat hasil bukti lulus |
| Outro kartu tim (`4s` terakhir) | `0.28 -> 0.00` | Naik lalu fade-out halus sebelum video selesai |

### Daftar Efek Suara (SFX)
Semua SFX bersifat halus (level `-18 dB` hingga `-14 dB`, dipotong rapi tanpa ekor noise) dan dapat dibuat secara deterministik lewat Python/FFmpeg di `assets/audio/sfx/`:
- `click-double.wav`: klik ganda UI lembut (dipakai saat ilustrasi tombol "Bayar" ditekan 2x di Scene 01 dan Scene 06).
- `whoosh-soft.wav`: desir transisi pelan saat perpindahan antar-bab (Scene 02 sampai Scene 09).
- `lock-click.wav`: bunyi kunci mekanik mikro halus saat baris dompet dikunci (`FOR UPDATE`) di Scene 06.
- `chime-success.wav`: nada positif lembut 2-3 not saat top up berhasil, `201 Created`, dan saat seluruh test `npm test` hijau.
- `alert-soft.wav`: nada notifikasi pendek yang tidak memekakkan telinga saat status error `403`, `422`, atau `500 ROLLBACK` muncul.
