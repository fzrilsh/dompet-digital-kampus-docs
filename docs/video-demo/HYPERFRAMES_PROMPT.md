# Master Instruction & Prompt HyperFrames (Siap Pakai di Session Baru)

Dokumen ini berisi prompt siap tempel beserta panduan teknis lengkap untuk membangun proyek video demo **Dompet Digital Kampus** menggunakan **HyperFrames** pada session AI yang baru, tanpa menyentuh atau mengotori repository kode utama di `project/`.

---

## 1. Copy-Paste Prompt untuk Session Baru

Salin seluruh isi blok teks di bawah ini dan tempelkan sebagai pesan pertama di session baru yang akan merender video HyperFrames:

```text
Buatkan video demo motion graphics berdurasi sekitar 8 menit (1920x1080, 30 fps) untuk proyek "Dompet Digital Kampus" (Tema B: Klik Dua Kali, seleksi IT Architecture & Technology - IT Division BINUS University) menggunakan framework HyperFrames (HTML, CSS, GSAP, FFmpeg).

Sebelum menulis kode apa pun, WAJIB baca seluruh file referensi berikut secara berurutan:
1. /Volumes/StorageTeamGroup/Projects/dompet-digital-kampus/docs/video-demo/HYPERFRAMES_PROMPT.md
2. /Volumes/StorageTeamGroup/Projects/dompet-digital-kampus/docs/video-demo/team-config.json
3. /Volumes/StorageTeamGroup/Projects/dompet-digital-kampus/docs/video-demo/AUDIO_AND_VISUAL_SPEC.md
4. /Volumes/StorageTeamGroup/Projects/dompet-digital-kampus/docs/video-demo/SCRIPT_AND_STORYBOARD.md
5. /Volumes/StorageTeamGroup/Projects/dompet-digital-kampus/project/docs/diagrams/data-design.md
6. /Volumes/StorageTeamGroup/Projects/dompet-digital-kampus/project/docs/api/api-contract.md

Aturan keras yang harus dipatuhi:
- Bangun seluruh proyek HyperFrames di direktori BARU: /Volumes/StorageTeamGroup/Projects/dompet-digital-kampus/video-demo/
- DILARANG mengubah, menambah, atau menghapus file apa pun di dalam folder /Volumes/StorageTeamGroup/Projects/dompet-digital-kampus/project/
- Terapkan palet Clean Light Fintech (tanpa warna asal-asalan) sesuai AUDIO_AND_VISUAL_SPEC.md.
- Tampilkan Nama Lengkap, NIM, dan peran engineering dari team-config.json. JANGAN pernah menampilkan label kode urutan anggota internal (cukup peran engineering resmi saja).
- Jangan menulis karakter em dash Unicode U+2014 di teks layar, subtitle, ataupun komentar kode (gunakan koma, titik dua, atau tanda kurung).
- Gunakan pendekatan Audio-First: generate seluruh AI Voiceover Bahasa Indonesia per scene terlebih dahulu (edge-tts id-ID-ArdiNeural, rate -4%, dengan normalisasi pelafalan istilah teknis), ukur durasi asli tiap file lewat ffprobe, lalu hitung data-start dan data-duration tiap composition HyperFrames otomatis agar tidak pernah ada narasi terpotong atau bertabrakan.
- Sediakan backsound (BGM) instrumental clean tech ambient yang nyaman (unduh track royalty-free/CC0 terverifikasi atau sintesis musik progresi akor Rhodes/ambient yang musikal jika unduhan gagal), normalisasi ke -16 LUFS, dan terapkan audio ducking saat VO aktif, ditambah 5 file SFX halus di assets/audio/sfx/.
- Bangun keenam slot demo (SLOT_DEMO_01 sampai SLOT_DEMO_06) agar bersifat swappable melalui team-config.json: saat mode masih "mockup", tampilkan animasi UI/terminal realistis di dalam BrowserFrame/TerminalFrame; saat mode diubah ke "recording", otomatis tampilkan video rekaman asli (<video class="clip">) sambil mempertahankan VO, subtitle, badge callout, dan BGM.
- Jalankan preflight lint (npx hyperframes check), render sample frame PNG tiap scene lalu inspeksi visual satu per satu (pastikan nol teks terpotong, nol elemen bertabrakan, kontras tinggi, subtitle terbaca jelas), baru render video final ke /Volumes/StorageTeamGroup/Projects/dompet-digital-kampus/video-demo/out/dompet-digital-kampus-demo.mp4.
```

---

## 2. Instruksi Teknis Pembangunan untuk Agent HyperFrames

### 2.1 Lingkungan & Lokasi Kerja
- **Root Proyek Video**: `/Volumes/StorageTeamGroup/Projects/dompet-digital-kampus/video-demo/` (direktori ini diabaikan oleh `.gitignore` repo dokumentasi sehingga hasil render `.mp4` dan `node_modules` tetap bersih dari Git).
- **Cek Prasyarat Lingkungan Terlebih Dahulu**:
  1. Verifikasi `node -v`, `npx`, `ffmpeg -version`, `ffprobe -version`, dan `python3 --version`.
  2. Cek apakah `hyperframes` / `hyperframes-cli` tersedia lewat `npx hyperframes --help` atau install di dalam `video-demo/package.json`.
  3. Cek `edge-tts` (`python3 -m pip install edge-tts` atau `pipx install edge-tts` jika belum terpasang) serta library audio Python (`numpy`, `scipy`) bila perlu sintesis BGM/SFX.
  4. Jika paket resmi skill/dokumentasi HyperFrames tersedia di registry npm (`hyperframes`), baca dokumentasi CLI dan runtime API yang terpasang di `node_modules` sebelum menyusun HTML agar atribut `data-*` dan hook timeline GSAP 100% sesuai versi terpasang.

### 2.2 Struktur Folder Target (`video-demo/`)
```text
video-demo/
├── package.json
├── index.html                  # Root composition (1920x1080, 30fps) merangkai scene-01..09 + BGM + SFX + VO
├── team-config.json            # Salinan atau sinkronisasi langsung dari ../docs/video-demo/team-config.json
├── assets/
│   ├── audio/
│   │   ├── vo/                 # scene-01.mp3 .. scene-09.mp3 (dan metadata timings.json)
│   │   ├── bgm/                # bgm-main-norm.wav (normalized -16 LUFS, tanpa vokal)
│   │   └── sfx/                # click-double.wav, whoosh-soft.wav, lock-click.wav, chime-success.wav, alert-soft.wav
│   ├── fonts/                  # Plus Jakarta Sans & JetBrains Mono (atau @fontsource) agar render headless bebas gagal jaringan
│   └── recordings/             # Folder kosong dengan .keep / README kecil tempat drop slot-01..06.mp4 nanti
├── scripts/
│   ├── generate-vo.py          # Generate VO edge-tts id-ID-ArdiNeural + kamus pelafalan + ukur durasi ffprobe -> timings.json
│   ├── prepare-bgm-sfx.py      # Unduh BGM royalty-free (atau sintesis musikal Cmaj9-Am9-Fmaj7-G6) + normalisasi -16 LUFS + 5 SFX
│   └── build-composition.mjs   # Membaca team-config.json + timings.json untuk merakit data-start & data-duration deterministik
├── src/
│   ├── styles/tokens.css       # Palet Clean Light Fintech dari AUDIO_AND_VISUAL_SPEC.md
│   ├── components/             # ChapterBanner, TeamCard, BrowserFrame, TerminalFrame, HttpBadge, SubtitleOverlay
│   └── scenes/                 # scene-01.js .. scene-09.js (atau HTML partials + GSAP timeline terikat waktu deterministik)
└── out/
    ├── preview-frames/         # PNG frame tiap scene untuk visual QA sebelum render penuh
    └── dompet-digital-kampus-demo.mp4
```

### 2.3 Aturan Wajib HyperFrames & Determinisme Animasi
1. **Atribut Composition & Clip**:
   - Gunakan kontainer root `<div id="root" data-composition-id="root" data-width="1920" data-height="1080" data-fps="30">`.
   - Setiap scene dibungkus menjadi sub-komposisi/klip dengan `class="clip"`, `data-start`, `data-duration`, dan `data-track-index`.
   - Elemen video rekaman (saat mode `"recording"`) memakai `<video class="clip" src="..." muted playsinline data-start="..." data-duration="...">`.
   - Elemen audio VO, SFX, dan BGM memakai `<audio class="clip" src="..." data-start="..." data-duration="..." data-volume="...">` (gunakan `data-media-start` jika mengulang segmen BGM atau memotong rekaman).
2. **Animasi GSAP Harus Terikat ke Timeline HyperFrames**:
   - Jangan bergantung pada `requestAnimationFrame` bebas waktu dunia nyata (`Date.now()`). Daftarkan seluruh GSAP timeline per scene ke hook waktu frame/seek HyperFrames (`window.__hfSeek` atau API runtime resmi HyperFrames yang terpasang) sehingga render frame-by-frame di headless Chromium selalu deterministik dan mulus pada 30 fps.
3. **Font Offline**:
   - Sertakan font `Plus Jakarta Sans` dan `JetBrains Mono` secara lokal (melalui paket `@fontsource/plus-jakarta-sans` & `@fontsource/jetbrains-mono` atau unduhan file `.woff2` ke `assets/fonts/`) supaya Chromium headless tidak pernah fallback ke Arial/Times saat render.

### 2.4 Alur Kerja Build Audio-First & Audio Ducking
1. Ekstrak seluruh naskah VO dari `SCRIPT_AND_STORYBOARD.md` beserta pemetaan pelafalan istilah teknis (tabel Bagian 5 di `AUDIO_AND_VISUAL_SPEC.md`).
2. Jalankan `generate-vo.py` menghasilkan `assets/audio/vo/scene-01.mp3` hingga `scene-09.mp3` dan menulis `assets/audio/vo/timings.json` berisi durasi eksak tiap scene dari `ffprobe`.
3. Hitung timeline:
   - `scene.voOffset = 0.5` detik setelah awal scene (atau `4.0` detik untuk Scene 01 agar hook visual & klik ganda terasa dulu).
   - `scene.duration = scene.voOffset + voDuration + 0.8` detik.
   - `scene.start` adalah akumulasi `duration` scene sebelumnya.
4. Implementasi BGM ducking:
   - Cara paling bersih dan pasti mulus di render final adalah membuat track audio BGM utuh `assets/audio/bgm/bgm-ducked-master.wav` sepanjang total durasi video (dengan kurva volume halus `fade 0.4s` turun ke `0.11-0.12` saat setiap jendela VO aktif dan naik ke `0.22-0.28` saat jeda transisi serta fade-out di 4 detik terakhir menggunakan filter `volume` atau kurva amplitudo Python/FFmpeg), lalu dipasang sebagai satu `<audio class="clip" data-volume="1.0">` span penuh dari `0` sampai `totalDuration`. Ini menghindari patahnya suara BGM ketika memecah klip audio antar-scene.
5. Pastikan subtitle bawah muncul tersinkron berdasarkan pecahan kalimat proporsional dalam jendela VO tiap scene, menggunakan ejaan kode/teknis asli (`PostgreSQL`, `Idempotency-Key`, `403`, `422`).

### 2.5 Verifikasi Kualitas Sebelum Render Akhir (Wajib)
1. **Lint Otomatis**: Jalankan `npx hyperframes check` dan perbaiki 100% error/peringatan (layout overflow, kontras WCAG, aset hilang, atau JS error).
2. **Audit Konten & Anti-Slop**:
   - Pastikan 0 kemunculan label kode peran internal di HTML/JS/teks layar (selalu gunakan peran engineering dari `team-config.json`).
   - Pastikan 0 kemunculan karakter em dash Unicode U+2014.
   - Pastikan nama aplikasi selalu **Dompet Digital Kampus** dan nama kegiatan **IT Architecture & Technology (IT AT), IT Division BINUS University**.
   - Pastikan seluruh endpoint (`E1`-`E10`), status code (`201`, `200 + Idempotent-Replayed: true`, `403 FORBIDDEN`, `422 INSUFFICIENT_BALANCE`, `422 IDEMPOTENCY_KEY_REUSED`, `500 INTERNAL_ERROR`), kolom DB (`sender_balance_after`, `receiver_balance_after`), dan daftar test (`T-01`..`T-17`) cocok dengan `api-contract.md` dan `data-design.md`.
3. **Inspeksi Visual Frame PNG**:
   - Render minimal 1 frame perwakilan per scene (termasuk momen dual-lane di Scene 06, rollback di Scene 07, dan kartu tim di Scene 01 serta Scene 09) menjadi PNG ke `out/preview-frames/`.
   - Buka dan periksa PNG tersebut menggunakan tool pembaca gambar untuk memastikan tidak ada teks bertabrakan dengan panel subtitle, garis SVG tidak melenceng, dan angka saldo menggunakan `tabular-nums`.
4. **Render Video Final**:
   - Render menjadi `/Volumes/StorageTeamGroup/Projects/dompet-digital-kampus/video-demo/out/dompet-digital-kampus-demo.mp4` (`1920x1080`, `30 fps`, H.264 `yuv420p`, AAC audio `192 kbps`).
   - Cek ulang hasil akhir memakai `ffprobe` untuk memastikan ada stream video + audio valid dan durasinya di rentang `5 - 10` menit (~`7.5 - 8.5` menit).

---

## 3. Panduan Lanjutan untuk Fazril Setelah Draft Video Jadi

1. **Mengisi Nama Lengkap & NIM Resmi**:
   - Buka `docs/video-demo/team-config.json` (dan salinannya di `video-demo/team-config.json`), isi ke-5 nilai `fullName` dan `nim`, lalu jalankan ulang build/render HyperFrames.
2. **Menukar Mockup ke Rekaman Layar Aplikasi Asli**:
   - Rekam alur per bagian saat web frontend/backend & test sudah selesai, simpan sebagai `video-demo/assets/recordings/slot-01-rbac.mp4` sampai `slot-06-vitest-ci.mp4`.
   - Ubah `"mode": "mockup"` menjadi `"mode": "recording"` di `team-config.json` pada slot terkait, jalankan ulang `node scripts/build-composition.mjs` dan render ulang. Seluruh VO, BGM, SFX, badge callout, dan subtitle tetap utuh otomatis.
3. **Mengganti AI Voiceover dengan Suara Manusia (Opsional)**:
   - Rekam suara anggota tim sesuai pembagian di `SCRIPT_AND_STORYBOARD.md`, simpan menggantikan `assets/audio/vo/scene-01.mp3` sampai `scene-09.mp3`, lalu jalankan ulang script timeline agar durasi tiap scene otomatis menyesuaikan rekaman suara asli kalian.
