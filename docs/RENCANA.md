# Rencana End-to-End Project IT Division BINUS University
## Tema B: Dompet Digital Kampus (skenario klik dua kali)

| | |
|---|---|
| **Status dokumen** | v2.0 (10 Desember 2026), stack, ERD, aturan repo, dan jadwal sprint sudah dikunci |
| **Tim (5 orang)** | Fazril (P1 / `@fzrilsh`), Ufai (P2 / `@Ufaii01`), Kevin (P3 / `@kevinvalentinoyi`), Nathan (P4 / `@thanthun`), Theo (P5 / `@sponjb0b`). Lihat [Bagian 14](#14-pembagian-peran) |
| **Nama aplikasi** | Dompet Digital Kampus (repo `dompet-digital-kampus`, database `dompet_digital_kampus`) |
| **Repository publik** | https://github.com/fzrilsh/dompet-digital-kampus |
| **Board Rencana Kerja (Public)** | https://github.com/users/fzrilsh/projects/8 |
| **Target selesai tim** | Senin, 14 Desember 2026 (15-16 Des fokus ujian lab) |
| **Deadline resmi IT Division** | Kamis, 17 Desember 2026 (15-17 Des dipakai sebagai cadangan waktu) |

> **Catatan Pembaruan v2.0 (10 Desember 2026)**
> - Tech stack final memakai Express 5, TypeScript, dan Prisma 7.x (dikunci) di backend (Node 24 LTS), PostgreSQL 17 di Docker Compose, React, TypeScript, dan Vite di frontend, serta Vitest, Supertest, dan Testcontainers (`@testcontainers/postgresql`) untuk pengujian.
> - Perbaikan hasil evaluasi: ERD memakai tipe data asli PostgreSQL; tabel `transactions` menyimpan `sender_balance_after` dan `receiver_balance_after` agar replay idempotency selalu konsisten; `LOWER(username)` unik dan constraint `CHECK` ditulis lewat raw SQL di Prisma migration; nilai `BigInt` dikonversi dengan `Number(...)` sebelum dikirim sebagai JSON; error `P2002`/`23505` serta retry deadlock (`P2034` / PG `40P01`) ditangani di luar `$transaction`.
> - Struktur folder lokal memakai dua repo terpisah: `/Volumes/StorageTeamGroup/Projects/dompet-digital-kampus` terhubung ke `https://github.com/fzrilsh/dompet-digital-kampus-docs` (publik baca, hak tulis hanya untuk `@fzrilsh` dan `@kevinvalentinoyi`), dan subfolder `project/` yang terhubung ke repo kode utama `https://github.com/fzrilsh/dompet-digital-kampus`. Pelacakan tugas dipindah penuh ke GitHub Milestones dan GitHub Projects.

---

## Daftar isi

0. [Cara pakai dokumen ini](#0-cara-pakai-dokumen-ini)
1. [Ringkasan proyek](#1-ringkasan-proyek)
2. [Keputusan tim yang sudah dikunci dan poin terbuka](#2-keputusan-tim-yang-sudah-dikunci-dan-poin-terbuka)
3. [Traceability: syarat soal ke deliverable dan bukti](#3-traceability-syarat-soal-ke-deliverable-dan-bukti)
4. [Keputusan teknis (tech stack)](#4-keputusan-teknis-tech-stack)
5. [Arsitektur sistem](#5-arsitektur-sistem)
6. [Desain data (ERD)](#6-desain-data-erd)
7. [Aturan bisnis](#7-aturan-bisnis)
8. [Kontrak API](#8-kontrak-api)
9. [Desain kasus khusus](#9-desain-kasus-khusus)
10. [Rencana testing](#10-rencana-testing)
11. [Frontend](#11-frontend)
12. [Struktur repository](#12-struktur-repository)
13. [Workflow GitHub dan aturan kolaborasi](#13-workflow-github-dan-aturan-kolaborasi)
14. [Pembagian peran](#14-pembagian-peran)
15. [Backlog, Milestones, dan GitHub Projects](#15-backlog-milestones-dan-github-projects)
16. [Timeline dan jalur kritis (10-17 Desember 2026)](#16-timeline-dan-jalur-kritis-10-17-desember-2026)
17. [Bonus](#17-bonus)
18. [Dokumen arsitektur (PDF)](#18-dokumen-arsitektur-pdf)
19. [README](#19-readme)
20. [Skrip video demo](#20-skrip-video-demo)
21. [Checklist pengumpulan dan prosedur ZIP](#21-checklist-pengumpulan-dan-prosedur-zip)
22. [Risiko dan mitigasi](#22-risiko-dan-mitigasi)
23. [Ritme kerja tim](#23-ritme-kerja-tim)
24. [Lampiran: template dan glosarium](#24-lampiran)

---

## 0. Cara pakai dokumen ini

- Dokumen ini menjadi acuan rencana tim dan tersinkron ke repo dokumen `https://github.com/fzrilsh/dompet-digital-kampus-docs` (`docs/RENCANA.md` di folder root, dapat dibaca siapa pun dan diedit oleh `@fzrilsh` serta `@kevinvalentinoyi`, tidak masuk ke repo kode `project/`).
- Pelacakan seluruh task, PIC, tanggal rencana, realisasi waktu, dan milestone dikelola di GitHub Issues, Milestones, dan [GitHub Projects Board](https://github.com/users/fzrilsh/projects/8) agar dapat dibuka langsung oleh tim maupun penilai tanpa file spreadsheet terpisah.
- Penjelasan istilah teknis ada di [Glosarium](#244-glosarium).

---

## 1. Ringkasan proyek

### 1.1 Tujuan

Tim membangun aplikasi web **Dompet Digital Kampus**:
- **Admin** mengisi saldo (top up) pengguna dan melihat semua transaksi.
- **Pengguna** mengirim saldo ke pengguna lain (misalnya membayar ke akun kantin), serta melihat saldo dan riwayat transaksinya.

Aplikasi harus menjamin tiga kasus khusus berikut:
1. Request pembayaran yang sama terkirim dua kali hanya memotong saldo sekali.
2. Saldo tidak pernah bernilai negatif.
3. Transfer yang gagal di tengah proses tidak mengubah saldo pengirim.

Ketiga jaminan itu dibuktikan lewat integration test otomatis terhadap PostgreSQL asli.

### 1.2 Prinsip kerja tim

| Prinsip | Artinya buat tim |
|---|---|
| Jalan, rapi, bisa dijelaskan (kutipan soal) | Fitur cukup sesuai kebutuhan soal, penanganan kasus khusus dan arsitektur dibuat tuntas |
| Contract-first | ERD dan kontrak API dikunci di Hari 1 sebelum coding paralel |
| Database sebagai penentu akhir | Jaminan saldo ditegakkan di PostgreSQL lewat transaksi, row lock, dan constraint, bukan hanya di kode TypeScript |
| Kerja paralel lewat kontrak | Frontend dan backend berjalan bersamaan memakai kontrak API yang sama |
| Semua anggota paham kasus khusus | Setiap orang mengerti alur `TransferService` dan siap menjelaskannya saat review |

### 1.3 Ruang lingkup

Termasuk dalam scope wajib:
- Login dengan dua role (`ADMIN` dan `USER`), tanpa registrasi publik (akun dari seed)
- Admin: top up saldo user, melihat daftar user beserta saldo, melihat semua transaksi dengan filter
- User: melihat saldo, mengirim saldo ke user lain, melihat riwayat transaksi sendiri
- Kasus khusus beserta integration test menggunakan Testcontainers PostgreSQL
- Dokumen arsitektur PDF, README, Swagger UI dan OpenAPI, seed data, rencana kerja (GitHub Projects dan export PDF), serta video demo

Di luar scope (dicatat di dokumen sebagai keterbatasan):
- Registrasi mandiri, lupa password, ubah profil
- Top up mandiri lewat payment gateway
- Refund atau pembatalan transaksi
- Notifikasi (email atau push)
- Multi-currency dan desimal (rupiah dibulatkan ke integer `BIGINT`)

---

## 2. Keputusan tim yang sudah dikunci dan poin terbuka

| # | Topik | Keputusan | Status |
|---|---|---|---|
| K1 | Deadline dan target tim | Deadline resmi IT Division 17 Des 2026; target internal tim selesai 14 Des 2026 (ujian lab 15-16 Des). | Terkunci |
| K2 | Nama proyek dan repo | Dompet Digital Kampus, repo `fzrilsh/dompet-digital-kampus` (Public), DB `dompet_digital_kampus`. | Terkunci |
| K3 | Tech stack | Backend Express, TypeScript, dan Prisma; DB PostgreSQL 17 (Docker Compose, bukan Supabase); Frontend React, TypeScript, dan Vite; validasi Zod; testing Vitest, Supertest, dan Testcontainers. | Terkunci |
| K4 | Arsitektur repo | Monorepo sederhana (`backend/`, `frontend/`, `docs/`, `scripts/` di `project/`). Folder root lokal terhubung ke `fzrilsh/dompet-digital-kampus-docs` khusus dokumen tim. | Terkunci |
| K5 | Batas nominal | Transfer Rp1 sampai Rp5.000.000; top up Rp1.000 sampai Rp10.000.000 (integer rupiah). | Terkunci |
| K6 | Penerima transfer | Pencarian/autocomplete dari daftar user aktif role `USER` (kecuali diri sendiri) lewat `E4`. | Terkunci |
| K7 | Dompet admin | Admin tidak memiliki wallet dan tidak bisa transfer; admin hanya top up dan memantau transaksi. | Terkunci |
| K8 | Bahasa UI dan repo | UI dan dokumen arsitektur berbahasa Indonesia; kode, kode error API, branch, dan pesan commit berbahasa Inggris. | Terkunci |
| Q1 | Username GitHub seluruh anggota | Seluruh 5 anggota sudah terkonfirmasi (`@fzrilsh`, `@Ufaii01`, `@kevinvalentinoyi`, `@thanthun`, `@sponjb0b`) dan di-invite ke repo. | Terkunci |
| Q2 | UI library frontend | Tailwind CSS v4 (plugin @tailwindcss/vite), disepakati Nathan (P4) dan Theo (P5) saat S-04. | Terkunci |
| Q3 | Target fitur bonus | Docker Compose penuh dan CI test menjadi target wajib; rate limiting, cache Redis untuk idempotency, dan deploy cloud opsional jika M0-M5 selesai tepat waktu. | Terkunci |
| Q4 | Format pengumpulan dan NIM | Nama dan NIM lengkap lima anggota dicantumkan di `README.md` dan dokumen arsitektur PDF; satu pengumpulan per kelompok. | Terkunci |

---

## 3. Traceability: syarat soal ke deliverable dan bukti

> Tabel ini dipakai sebagai checklist akhir. Setiap baris harus punya bukti sebelum dikumpulkan.

| ID | Syarat dari soal | Diwujudkan di | Task ID | Bukti |
|---|---|---|---|---|
| R01 | Admin top up saldo pengguna | `POST /api/admin/topups` dan halaman Top Up | BE-03, FE-03 | Test T-13, video |
| R02 | Pengguna kirim saldo ke pengguna lain (mis. kantin) | `POST /api/me/transfers` dan halaman Kirim Saldo | BE-02, FE-02 | Test T-01..T-07, video |
| R03 | Pengguna lihat saldo dan riwayat | `GET /api/me/wallet`, `GET /api/me/transactions` | BE-04, FE-02, FE-03 | Test T-14, video |
| R04 | Admin lihat semua transaksi | `GET /api/admin/transactions` | BE-04, FE-03 | Video |
| R05 | Request bayar sama terkirim 2x -> saldo terpotong sekali | Idempotency key dan unique constraint | BE-02 | Test T-01, T-02 |
| R06 | Saldo tidak boleh minus | Update bersyarat dan `CHECK (balance >= 0)` | BE-02, DB-01 | Test T-04, T-05 |
| R07 | Transfer gagal di tengah -> saldo pengirim utuh | Transaksi DB, rollback, dan fault injection | BE-02 | Test T-06 |
| R08 | Dokumen arsitektur PDF (9 isi wajib, lihat [Bagian 18](#18-dokumen-arsitektur-pdf)) | `docs/ARSITEKTUR.pdf` | DOC-01 | File PDF |
| R09 | REST API JSON untuk semua fitur wajib | Express + TypeScript REST API | BE-* | Swagger UI |
| R10 | Login dengan role; user biasa tidak bisa panggil endpoint admin | JWT dan middleware `requireRole('ADMIN')` | BE-01 | Test T-08, T-09 |
| R11 | Validasi input dan status code tepat | Validator Zod dan middleware ProblemDetails | S-03, BE-01 | Test T-10..T-12 |
| R12 | Kasus khusus ditangani di backend dan diuji | Integration test Testcontainers | TEST-01, TEST-02 | CI hijau |
| R13 | FE: login dan halaman semua fitur wajib | React + TypeScript | FE-01..03 | Video |
| R14 | FE: menu menyesuaikan role | Route guard dan menu per role | FE-01 | Video |
| R15 | FE: pesan error backend tampil jelas | Komponen error dari ProblemDetails | FE-01 | Video (saldo kurang, 403) |
| R16 | DB: alasan pemilihan dijelaskan | ADR dan dokumen arsitektur | D-06, DOC-01 | PDF |
| R17 | Migration dan seed (1 admin, 2+ user, data contoh) | Prisma migration dan `prisma/seed.ts` | DB-01, DB-02 | `docker compose up` langsung berisi data |
| R18 | README: cara jalan, cara test, versi, akun demo, dokumentasi API | `README.md` | DOC-02 | Uji ZIP bersih |
| R19 | Rencana kerja: task, PIC, rencana dan realisasi waktu | GitHub Projects (public) dan export PDF | S-01, DOC-01 | Link board dan PDF |
| R20 | FE dan BE terpisah, komunikasi REST | Dua aplikasi terpisah, dua container | S-03, S-04, OPS-01 | Diagram arsitektur |
| R21 | Tidak commit password atau API key | `.env` di-ignore, `.env.example` di-commit | S-05 | Secret scanning dan cek git log |
| R22 | Commit setelah deadline tidak dinilai | Code freeze 14 Des (cadangan 15-17 Des) | - | Riwayat commit GitHub |
| R23 | ZIP = commit terakhir + file konfigurasi | `git archive` + `.env` | DEL-01 | Prosedur [Bagian 21](#21-checklist-pengumpulan-dan-prosedur-zip) |
| R24 | Video 5-10 menit: login 2 role, alur utama, kasus khusus | Skrip [Bagian 20](#20-skrip-video-demo) | DOC-03 | File video |
| R25 | Semua link bisa dibuka tanpa minta akses | Repo dan board public, video "anyone with the link" | DEL-01 | Dicek lewat browser incognito |
| R26 | Menyalin project orang lain berarti gugur | Semua kode ditulis tim, tiap anggota paham | - | Riwayat commit tiap anggota |

---

## 4. Keputusan teknis (tech stack)

> Penilai menilai alasan di balik setiap pilihan teknologi. Penjelasan di tabel ini dipakai langsung di `docs/ARSITEKTUR.pdf` dan ADR.

| Lapisan | Pilihan | Versi | Alasan |
|---|---|---|---|
| Runtime dan Backend | Node.js, Express 5, TypeScript | Node 24 LTS, Express 5 | Seluruh tim terbiasa dengan ekosistem JS/TS. Express 5 otomatis meneruskan error dari route `async` ke error middleware, dan TypeScript menjaga kecocokan tipe antara schema Zod, Prisma, dan DTO. |
| ORM dan Migration | Prisma ORM (dikunci versi 7.x) | 7.x | Menyediakan `schema.prisma` deklaratif dan file SQL migration yang dapat ditambah raw `CHECK` constraint maupun functional unique index PostgreSQL, serta mendukung `$transaction` dan raw query (`$queryRaw`/`$executeRaw`). Versi dikunci di 7.x agar tidak terkena perubahan API pada Prisma 8 RC. |
| Validasi | Zod | 3.x / 4.x | Memvalidasi bentuk request sekaligus menurunkan tipe TypeScript, dan mudah dipetakan ke respons error ProblemDetails (RFC 9457). |
| Database | PostgreSQL (Docker) | 17 | Transaksi keuangan butuh sifat ACID, constraint `CHECK (balance >= 0)`, unique constraint idempotency, dan row lock (`FOR UPDATE`). Container Docker lokal dipilih dibanding layanan cloud seperti Supabase agar penilai dapat menjalankan sistem dengan satu perintah tanpa internet atau kredensial eksternal. |
| Frontend | React, TypeScript, Vite, Tailwind CSS | React 18/19, Tailwind 4 | Terpisah dari backend, build statis cepat, dan TypeScript mencegah ketidakcocokan dengan kontrak API. Tailwind dipakai supaya gaya tampilan konsisten tanpa menulis CSS terpisah. |
| Data fetching FE | TanStack Query dan Axios | terbaru | Mengelola status loading dan error, interceptor 401 terpusat, serta retry terkontrol dengan header `Idempotency-Key` yang sama. |
| Auth | JWT (`jsonwebtoken`) dan `bcryptjs` | - | Backend bersifat stateless (tidak menyimpan sesi di memori), cocok untuk frontend SPA terpisah dan siap di-scale horizontal. |
| Dokumentasi API | Swagger UI (`swagger-ui-express` dan OpenAPI 3.1) | - | Menyediakan dokumentasi interaktif di browser sekaligus file `docs/api/openapi.json` untuk sinkronisasi tipe ke frontend. |
| Test backend | Vitest, Supertest, Testcontainers (`@testcontainers/postgresql`) | - | Pengujian concurrency dan constraint harus memakai PostgreSQL asli karena perilaku row lock (`FOR UPDATE`), unique violation (`23505`), dan deadlock (`40P01`) berbeda jika memakai mock atau SQLite. |
| Kontainer dan Proxy | Docker Compose dan Nginx | - | Penilai cukup menjalankan `docker compose up --build`. Nginx melayani build React dan meneruskan `/api/*` serta `/health` ke container backend pada satu origin di port `3000`. |
| CI | GitHub Actions | - | Menjalankan pemeriksaan judul PR, typecheck, lint, build, dan integration test di setiap Pull Request ke `main`. |
| Rate limiting (bonus) | `express-rate-limit` | - | Membatasi spam tombol bayar atau percobaan login di level API sebagai lapisan tambahan di luar idempotency. |
| Cache (bonus) | Redis (`ioredis`) | 7.x | Opsional untuk cache respons idempotency dengan pola cache-aside; PostgreSQL tetap menjadi sumber kebenaran. |

Nilai uang disimpan sebagai `BIGINT` rupiah (bilangan bulat) agar tidak muncul galat pembulatan floating-point. Karena Prisma memetakan `BIGINT` PostgreSQL ke tipe JavaScript `bigint` yang ditolak `JSON.stringify`, lapisan DTO mengonversi nilai uang secara eksplisit dengan `Number(...)`. Angka hingga 9 kuadriliun tetap presisi di JavaScript, jauh melebihi batas transaksi rupiah.

Lima ADR ditulis P1 di `docs/adr/`:
- `ADR-001`: Pemilihan Express TS, Prisma, React TS, dan PostgreSQL Docker (dibanding layanan cloud/Supabase)
- `ADR-002`: Autentikasi stateless dengan JWT Bearer
- `ADR-003`: Strategi idempotency (insert-first, unique constraint, dan `balance_after`)
- `ADR-004`: Representasi uang sebagai `BIGINT` rupiah
- `ADR-005`: Integration testing dengan PostgreSQL asli lewat Testcontainers

---

## 5. Arsitektur sistem

### 5.1 Diagram komponen

```mermaid
flowchart LR
    U[Browser<br/>React SPA] -->|HTTP JSON<br/>Authorization: Bearer JWT| N[Nginx<br/>serve build React + proxy /api & /health]
    N -->|/api/* & /health| A[Express + TypeScript API<br/>stateless]
    A -->|Prisma ORM & SQL| P[(PostgreSQL 17<br/>sumber kebenaran)]
    A -.->|opsional: cache respons idempotency| R[(Redis 7)]
```

- Browser menjalankan React SPA, menyimpan token JWT, dan memanggil API.
- Nginx (container `web`) melayani file statis React serta meneruskan `/api/*` dan `/health` ke container `api` sehingga frontend dan backend berada pada satu origin (`http://localhost:3000`).
- API bersifat stateless: identitas dan role user dibaca dari JWT.
- PostgreSQL menjadi satu-satunya penentu saldo dan status transaksi.
- Redis bersifat opsional (bonus); jika Redis mati atau belum dipakai, sistem tetap akurat lewat PostgreSQL.

### 5.2 Container Docker Compose

| Service | Image / build | Port host | Catatan |
|---|---|---|---|
| `db` | `postgres:17-alpine` | 5432 | Volume `pgdata`, healthcheck `pg_isready` |
| `redis` | `redis:7-alpine` | 6379 | Opsional (bonus di M6) |
| `api` | build `backend/` | 8080 | Menjalankan `prisma migrate deploy` dan seed idempotent saat start |
| `web` | build `frontend/` (Nginx) | 3000 | Proxy `/api` dan `/health` ke `api:8080` |

### 5.3 Lapisan di dalam backend

```text
Routes & Middlewares -> verifikasi JWT, requireRole, rate limiter, validasi Zod
Controllers          -> terima HTTP, ambil userId dari req.user, panggil Service, kembalikan status code
Services             -> aturan bisnis dan transaksi DB (TransferService, TopupService, AuthService, Query Services)
Prisma / Data        -> schema.prisma, migrations (termasuk raw SQL CHECK & index), prisma/seed.ts
Infrastructure       -> helper JWT, helper bcrypt, FaultInjector, logger
Error Middleware     -> petakan AppError, ZodError, dan error tak terduga ke ProblemDetails (RFC 9457)
```

Backend disusun dalam satu package modular sederhana (`Routes -> Controllers -> Services -> Prisma`) agar lima anggota mudah membaca kode dan review PR dalam jadwal singkat.

---

## 6. Desain data (ERD)

### 6.1 ERD

```mermaid
erDiagram
    USERS ||--o| WALLETS : "punya (hanya role USER)"
    USERS ||--o{ TRANSACTIONS : "memulai (initiated_by)"
    WALLETS ||--o{ TRANSACTIONS : "pengirim (sender)"
    WALLETS ||--o{ TRANSACTIONS : "penerima (receiver)"

    USERS {
        uuid id PK
        varchar username UK
        varchar full_name
        varchar password_hash
        varchar role "ADMIN | USER"
        boolean is_active
        timestamptz created_at
    }
    WALLETS {
        uuid id PK
        uuid user_id FK,UK
        bigint balance "CHECK >= 0"
        timestamptz updated_at
    }
    TRANSACTIONS {
        uuid id PK
        varchar type "TOPUP | TRANSFER"
        uuid sender_wallet_id FK "NULL kalau TOPUP"
        uuid receiver_wallet_id FK
        bigint amount "CHECK > 0"
        bigint sender_balance_after "NULL kalau TOPUP"
        bigint receiver_balance_after "saldo penerima setelah tx"
        varchar note
        uuid initiated_by_user_id FK
        uuid idempotency_key
        timestamptz created_at
    }
```

### 6.2 Kamus data dan constraint (PostgreSQL 17)

**`users`**

| Kolom | Tipe PostgreSQL | Aturan dan constraint |
|---|---|---|
| `id` | `uuid` | PK, default `gen_random_uuid()` |
| `username` | `varchar(50)` | `NOT NULL`, unik case-insensitive lewat `CREATE UNIQUE INDEX uq_users_username_lower ON users (LOWER(username))` |
| `full_name` | `varchar(100)` | `NOT NULL` |
| `password_hash` | `varchar(100)` | `NOT NULL` (hash bcrypt) |
| `role` | `varchar(10)` | `NOT NULL`, `CONSTRAINT ck_users_role CHECK (role IN ('ADMIN', 'USER'))` |
| `is_active` | `boolean` | `NOT NULL DEFAULT true` |
| `created_at` | `timestamptz` | `NOT NULL DEFAULT now()` |

**`wallets`**

| Kolom | Tipe PostgreSQL | Aturan dan constraint |
|---|---|---|
| `id` | `uuid` | PK, default `gen_random_uuid()` |
| `user_id` | `uuid` | FK ke `users(id)`, `UNIQUE` (`uq_wallets_user_id`, 1 user 1 wallet) |
| `balance` | `bigint` | `NOT NULL DEFAULT 0`, `CONSTRAINT ck_wallets_balance CHECK (balance >= 0)` sebagai pengaman terakhir terhadap saldo minus |
| `updated_at` | `timestamptz` | `NOT NULL DEFAULT now()` |

**`transactions`**

| Kolom | Tipe PostgreSQL | Aturan dan constraint |
|---|---|---|
| `id` | `uuid` | PK, default `gen_random_uuid()` |
| `type` | `varchar(10)` | `NOT NULL`, `CONSTRAINT ck_transactions_type CHECK (type IN ('TOPUP', 'TRANSFER'))` |
| `sender_wallet_id` | `uuid NULL` | FK ke `wallets(id)`, bernilai `NULL` khusus `TOPUP` |
| `receiver_wallet_id` | `uuid` | FK ke `wallets(id)`, `NOT NULL` |
| `amount` | `bigint` | `NOT NULL`, `CONSTRAINT ck_transactions_amount CHECK (amount > 0)` |
| `sender_balance_after` | `bigint NULL` | `NULL` untuk `TOPUP`; menyimpan saldo akhir pengirim saat transaksi `TRANSFER` terjadi agar replay idempotency tetap konsisten |
| `receiver_balance_after` | `bigint NULL` | Menyimpan saldo akhir penerima tepat saat transaksi (`TOPUP`/`TRANSFER`) terjadi |
| `note` | `varchar(140) NULL` | Catatan opsional |
| `initiated_by_user_id` | `uuid` | FK ke `users(id)` (pengirim untuk `TRANSFER`, admin untuk `TOPUP`) |
| `idempotency_key` | `uuid` | `NOT NULL` |
| `created_at` | `timestamptz` | `NOT NULL DEFAULT now()` |

Constraint dan index tambahan di `transactions`:
- `CONSTRAINT uq_transactions_idempotency UNIQUE (initiated_by_user_id, idempotency_key)` sebagai inti jaminan satu key hanya diproses sekali
- `CONSTRAINT ck_transactions_type_wallets CHECK ((type = 'TOPUP' AND sender_wallet_id IS NULL) OR (type = 'TRANSFER' AND sender_wallet_id IS NOT NULL AND sender_wallet_id <> receiver_wallet_id))`
- Index `(sender_wallet_id, created_at DESC)` dan `(receiver_wallet_id, created_at DESC)` untuk riwayat user; index `(created_at DESC)` untuk halaman admin.

**Catatan Prisma Migration:**
Karena `schema.prisma` tidak mendukung expression index (`LOWER(username)`) dan SQL `CHECK` constraint secara langsung, pada `DB-01` migration dibuat memakai `prisma migrate dev --create-only`, lalu ditambah statement `ALTER TABLE ... ADD CONSTRAINT ... CHECK (...)` serta `CREATE UNIQUE INDEX uq_users_username_lower ...` di file `migration.sql` sebelum dijalankan lewat `prisma migrate dev`.

**Catatan desain:**
- Tabel `transactions` hanya mencatat transaksi yang berhasil. Transaksi yang gagal di-rollback sehingga tidak tercatat (dicatat sebagai keterbatasan di [Bagian 18](#18-dokumen-arsitektur-pdf)).
- Semua waktu disimpan dalam UTC (`timestamptz`) dan ditampilkan dalam WIB (`Asia/Jakarta`) di frontend.

### 6.3 Invarian sistem

1. `balance >= 0` untuk seluruh wallet setiap saat.
2. Total uang di sistem sama dengan total top up: `SUM(wallets.balance) = SUM(transactions.amount WHERE type = 'TOPUP')`. Transfer hanya memindahkan saldo antar wallet, bukan menambah atau mengurangi total uang. Aturan ini diuji pada `T-07`.
3. Untuk setiap pasangan `(initiated_by_user_id, idempotency_key)` paling banyak ada satu baris transaksi.

---

## 7. Aturan bisnis

| Kode | Aturan |
|---|---|
| BR-01 | Hanya user dengan role `USER` yang memiliki wallet dan dapat mengirim atau menerima saldo |
| BR-02 | Admin (`ADMIN`) tidak memiliki wallet dan hanya dapat top up serta memantau transaksi |
| BR-03 | Nominal berupa integer rupiah. Transfer: `1 - 5.000.000`. Top up: `1.000 - 10.000.000` |
| BR-04 | Pengguna tidak boleh transfer ke diri sendiri (`SELF_TRANSFER`, HTTP 400) |
| BR-05 | Penerima transfer atau target top up harus user aktif dengan role `USER` |
| BR-06 | Saldo pengirim harus `>= amount`; jika kurang, request ditolak (`422 INSUFFICIENT_BALANCE`) dan saldo tidak berubah |
| BR-07 | Setiap request transfer dan top up wajib menyertakan header `Idempotency-Key` berformat UUID |
| BR-08 | Key sama dengan payload sama (penerima/target, nominal, note yang di-trim) mengembalikan hasil transaksi pertama (`200 OK` + header `Idempotent-Replayed: true`) |
| BR-09 | Key sama dengan payload berbeda ditolak (`422 IDEMPOTENCY_KEY_REUSED`) |
| BR-10 | Catatan (`note`) opsional, maksimal 140 karakter |
| BR-11 | Akun kantin menggunakan role `USER` biasa |

---

## 8. Kontrak API

> Kontrak dibekukan pada Milestone M1 (10 Desember 2026). Perubahan setelah M1 harus melalui PR yang disetujui P1 dan perwakilan FE (P4 atau P5).

### 8.1 Konvensi umum

- Base URL: `/api` (kecuali `/health`)
- Format: JSON, `camelCase`
- Auth: header `Authorization: Bearer <token>`
- Waktu: ISO-8601 UTC (`2026-12-10T03:15:00Z`)
- Uang: integer rupiah (`25000`), dikonversi dengan `Number(...)` dari `BigInt` di backend
- Paging: query `page` (mulai 1) dan `pageSize` (default 20, maksimal 100), dengan bentuk respons:
  ```json
  { "items": [], "page": 1, "pageSize": 20, "totalItems": 57, "totalPages": 3 }
  ```

### 8.2 Format error (ProblemDetails, RFC 9457)

Seluruh error memakai format `application/problem+json` ditambah field `code`:

```json
{
  "type": "about:blank",
  "title": "Saldo tidak cukup",
  "status": 422,
  "detail": "Saldo kamu Rp20.000, kurang untuk transfer Rp25.000.",
  "code": "INSUFFICIENT_BALANCE"
}
```

Error validasi Zod menambahkan field `errors`:

```json
{
  "type": "about:blank",
  "title": "Input tidak valid",
  "status": 400,
  "detail": "Periksa kembali isian kamu.",
  "code": "VALIDATION_ERROR",
  "errors": { "amount": ["Nominal minimal Rp1"] }
}
```

### 8.3 Tabel status code

| Status | Kapan | `code` |
|---|---|---|
| 200 OK | GET sukses; replay idempotency (`Idempotent-Replayed: true`) | - |
| 201 Created | Transfer atau top up baru berhasil | - |
| 400 Bad Request | Validasi gagal, header `Idempotency-Key` hilang atau bukan UUID, transfer ke diri sendiri | `VALIDATION_ERROR`, `IDEMPOTENCY_KEY_MISSING`, `SELF_TRANSFER` |
| 401 Unauthorized | Token tidak ada, salah, atau kedaluwarsa; login gagal | `UNAUTHENTICATED`, `INVALID_CREDENTIALS` |
| 403 Forbidden | Token valid tetapi role tidak sesuai prefix | `FORBIDDEN` |
| 404 Not Found | Penerima atau user tidak ditemukan atau tidak aktif | `RECIPIENT_NOT_FOUND`, `USER_NOT_FOUND` |
| 422 Unprocessable Content | Saldo tidak cukup; idempotency key dipakai ulang dengan isi berbeda | `INSUFFICIENT_BALANCE`, `IDEMPOTENCY_KEY_REUSED` |
| 429 Too Many Requests | Rate limit terlampaui (bonus) | `RATE_LIMITED` |
| 500 Internal Server Error | Error tak terduga (termasuk simulasi gagal di tengah) | `INTERNAL_ERROR` |
| 503 Service Unavailable | Database tidak dapat dihubungi pada `/health` | - |

### 8.4 Daftar endpoint

Prefix `/api/auth/*` (publik dan akun login), `/api/me/*` (khusus `USER`), `/api/admin/*` (khusus `ADMIN`).

| # | Method | Path | Role | Deskripsi | Controller | Service |
|---|---|---|---|---|---|---|
| E1 | POST | `/api/auth/login` | Publik | Login, mengembalikan JWT dan data user | `auth.controller.ts` | `AuthService` |
| E2 | GET | `/api/auth/me` | Login (semua role) | Data user yang sedang login | `auth.controller.ts` | `AuthService` |
| E3 | GET | `/api/me/wallet` | `USER` | Saldo sendiri | `me/wallet.controller.ts` | `WalletService` |
| E4 | GET | `/api/me/recipients?search=` | `USER` | Maksimal 10 user `USER` aktif selain diri sendiri, urut `username`. Jika `search` kosong, tetap kembalikan hingga 10 user pertama | `me/recipients.controller.ts` | `UserQueryService` |
| E5 | POST | `/api/me/transfers` | `USER` | Kirim saldo (idempotent, kasus khusus) | `me/transfers.controller.ts` | `TransferService` |
| E6 | GET | `/api/me/transactions?page=&pageSize=` | `USER` | Riwayat sendiri (`IN`/`OUT`), urut terbaru (`pageSize=5` di Dashboard) | `me/transactions.controller.ts` | `TransactionQueryService` |
| E7 | GET | `/api/admin/users?search=&page=&pageSize=` | `ADMIN` | Daftar user dan saldo (`balance: null` untuk admin) | `admin/users.controller.ts` | `UserQueryService` |
| E8 | POST | `/api/admin/topups` | `ADMIN` | Top up saldo user (idempotent) | `admin/topups.controller.ts` | `TopupService` |
| E9 | GET | `/api/admin/transactions?type=&userId=&from=&to=&page=&pageSize=` | `ADMIN` | Semua transaksi dengan filter WIB inklusif (`[from 00:00+07, nextDay(to) 00:00+07)`). Filter `userId` memakai `OR` (`sender`, `receiver`, `initiatedBy`) agar `TOPUP` tetap muncul | `admin/transactions.controller.ts` | `TransactionQueryService` |
| E10 | GET | `/health` | Publik | Health check (API dan query `SELECT 1` ke PostgreSQL) | `health.controller.ts` | - |

### 8.5 Sinkronisasi tipe FE dan BE

- Backend mengekspor spesifikasi OpenAPI ke `docs/api/openapi.json`.
- Frontend men-generate tipe TypeScript memakai `openapi-typescript` ke `frontend/src/api/types.gen.ts` agar tipe frontend selalu selaras dengan backend.

---

## 9. Desain kasus khusus

### 9.1 Masalah yang diselesaikan

| Ancaman | Contoh nyata | Jaminan yang dipakai |
|---|---|---|
| Request dobel | Sinyal kantin lemah, user menekan Bayar 2x atau jaringan mengirim ulang | Idempotency key dan `UNIQUE (initiated_by_user_id, idempotency_key)` |
| Request dobel bersamaan | Dua request identik masuk di milidetik yang sama | Unique constraint di PostgreSQL menahan transaksi kedua sampai transaksi pertama selesai, lalu memicu unique violation (`23505`/`P2002`) dan masuk jalur replay |
| Saldo minus | Saldo 50rb, dua transfer berbeda 40rb masuk bersamaan | Row lock berurutan, update bersyarat `WHERE balance >= amount`, dan `CHECK (balance >= 0)` |
| Gagal di tengah | Saldo pengirim sudah dipotong, lalu server error sebelum penerima ditambah | Transaksi database ACID: semua langkah berada dalam satu transaksi, gagal berarti rollback |
| Deadlock | A->B dan B->A berjalan bersamaan dan saling mengunci | Penguncian wallet selalu urut `id` ascending, ditambah retry di luar transaksi jika PostgreSQL melempar `40P01` |

### 9.2 Algoritma `TransferService` (`BE-02`)

> **Catatan Prisma + PostgreSQL:**
> Di PostgreSQL, satu SQL error di dalam transaksi (misalnya unique violation `23505` atau deadlock `40P01`) langsung membatalkan transaksi aktif tersebut hingga di-rollback. Karena itu, penanganan error `P2002` / `23505` (untuk jalur replay) dan loop retry deadlock (Prisma `P2034` maupun PG `40P01`) diletakkan **di luar** `prisma.$transaction(...)`, dengan opsi `{ timeout: 15000, maxWait: 10000 }` agar request kembar yang menunggu unique constraint tidak terpotong timeout bawaan 5 detik.

```text
transfer(senderUserId, idempotencyKey, recipientUserId, amount, note):

0. Validasi input (amount 1..5.000.000, recipientUserId != senderUserId, key UUID) -> 400
   Normalisasi note = note?.trim() || null
1. Cari wallet pengirim & penerima (penerima harus aktif & role USER)             -> 404
2. Loop retry deadlock (maks. 3 percobaan):
   TRY {
     prisma.$transaction(async (tx) => {
       a. INSERT ke transactions (type='TRANSFER', amount, note,
          senderWalletId, receiverWalletId, initiatedByUserId, idempotencyKey)
          -> jika key sedang dipakai transaksi lain yang belum commit,
             PostgreSQL menahan INSERT ini sampai transaksi pertama selesai.
       b. Kunci kedua wallet berurutan UUID ascending:
          SELECT id FROM wallets WHERE id IN ($1, $2) ORDER BY id FOR UPDATE
       c. Potong saldo pengirim secara atomic + ambil saldo akhir:
          UPDATE wallets
          SET balance = balance - $amount, updated_at = NOW()
          WHERE id = $senderWalletId AND balance >= $amount
          RETURNING balance
          -> jika 0 rows: throw InsufficientBalanceError -> auto-ROLLBACK -> 422
       d. [HOOK faultInjector.hit("Transfer.AfterDebit"), hanya aktif di test/demo]
       e. Tambah saldo penerima secara atomic + ambil saldo akhir:
          UPDATE wallets
          SET balance = balance + $amount, updated_at = NOW()
          WHERE id = $receiverWalletId
          RETURNING balance
          -> jika 0 rows: throw Error -> auto-ROLLBACK -> 500
       f. Update sender_balance_after & receiver_balance_after pada row transaksi
          sebelum COMMIT (masih dalam 1 transaksi yang sama).
     }, { timeout: 15000, maxWait: 10000 })
     -> Return 201 Created
   } CATCH (err) {
     - Jika err = unique violation (Prisma P2002 / PG 23505):
         Keluar dari $transaction (sudah ter-rollback).
         SELECT transaksi berdasarkan (initiated_by_user_id, idempotency_key).
         Bandingkan (recipientWalletId, amount, note):
           * Sama  -> Return 200 OK + header Idempotent-Replayed: true (pakai senderBalanceAfter tersimpan)
           * Beda  -> Return 422 IDEMPOTENCY_KEY_REUSED
     - Jika err = deadlock detected (Prisma P2034 atau PG 40P01) dan percobaan < 3:
         Ulangi loop (transaksi sudah aman ter-rollback).
     - Error bisnis (InsufficientBalanceError) / unexpected error:
         Lempar ke Error Middleware -> ProblemDetails.
   }
```

**Kenapa `INSERT` transaksi dilakukan di langkah (a) sebelum memotong saldo?**
Dengan urutan itu, request kembaran langsung tertahan di unique constraint sejak awal sebelum menyentuh tabel `wallets`.

**Top up (`TopupService`, `BE-03`)** memakai pola yang sama di luar dan di dalam `$transaction`, tanpa langkah pemotongan saldo pengirim: insert row `TOPUP`, jalankan `UPDATE wallets SET balance = balance + $amount ... RETURNING balance`, simpan `receiver_balance_after`, lalu commit.

### 9.3 Fault injection (simulasi gagal di tengah)

Fitur ini dipakai untuk membuktikan syarat `R07` (saldo tetap utuh ketika error terjadi setelah debit).

```ts
export interface IFaultInjector {
  hit(point: string): void;
}

// Produksi: no-op
export class NoOpFaultInjector implements IFaultInjector {
  hit(_point: string): void {}
}
```

- Pada integration test (`T-06`), suite menyuntikkan implementasi test yang melempar error saat `point === 'Transfer.AfterDebit'`.
- Pada demo video (opsional), jika `FAULT_INJECTION_ENABLED === 'true'` dan `NODE_ENV !== 'production'`, header `X-Simulate-Failure: after-debit` memicu error di titik tersebut. Nilai default adalah `false`.

### 9.4 Sequence diagram yang wajib ada di dokumen

Theo (P5) sudah membuat draft 13 diagram (3 flowchart dan 10 sequence diagram) di Visual Paradigm. Penyesuaian untuk versi final (`D-04`):
- Mengganti label database umum menjadi Express API + PostgreSQL.
- Menambahkan langkah penyimpanan `sender_balance_after` dan `receiver_balance_after` sebelum commit agar replay `200 OK` selalu konsisten.

---

## 10. Rencana testing

### 10.1 Infrastruktur test (`TEST-01`)

- Vitest sebagai test runner dan assertion framework.
- Supertest memanggil Express `app` langsung di memori tanpa membuka port produksi terpisah.
- Testcontainers (`@testcontainers/postgresql`) menyalakan container `postgres:17-alpine` asli saat suite berjalan, menjalankan `prisma migrate deploy` (termasuk raw SQL `CHECK` dan index), serta membersihkan data antar test (`TRUNCATE ... CASCADE`).
- Helper test: `loginAs('andi')`, `createUserWithBalance(...)`, `getWalletBalance(...)`.
- Syarat menjalankan test: Docker harus dalam keadaan menyala.

### 10.2 Daftar test

| ID | Skenario | Langkah | Hasil yang diharapkan | Syarat soal |
|---|---|---|---|---|
| **T-01** | Bayar 2x berurutan, key sama | Saldo 100.000. Kirim transfer 15.000 key K, lalu kirim lagi persis sama | Request 1: 201. Request 2: 200 + `Idempotent-Replayed: true`. Saldo = 85.000. Jumlah transaksi = 1 | R05 |
| **T-02** | Bayar 2x bersamaan, key sama | Kirim 2 (dan 10) request identik lewat `Promise.all` | Tepat 1 x 201, sisanya 200. Saldo terpotong sekali. 1 baris transaksi | R05 |
| T-03 | Key sama, isi beda | Key K nominal 15.000, lalu key K nominal 20.000 | Request 2: 422 `IDEMPOTENCY_KEY_REUSED`. Saldo terpotong sekali | R05 |
| **T-04** | Saldo tidak cukup | Saldo 10.000, transfer 15.000 | 422 `INSUFFICIENT_BALANCE`. Saldo tetap 10.000. Tidak ada transaksi | R06 |
| **T-05** | Dua transfer berbeda bersamaan melebihi saldo | Saldo 100.000. Dua transfer 70.000 (key beda) lewat `Promise.all` | Tepat 1 x 201 dan 1 x 422. Saldo akhir 30.000, tidak pernah minus | R06 |
| **T-06** | Gagal di tengah | Aktifkan fault `Transfer.AfterDebit`. Transfer 15.000 | 500. Saldo pengirim dan penerima tidak berubah. Tidak ada baris transaksi. Retry dengan key sama setelah fault dimatikan -> 201, terpotong sekali | R07 |
| **T-07** | Invarian total uang | Top up beberapa user, jalankan 50 transfer acak bersamaan | `SUM(balance) == SUM(topup)`. Tidak ada saldo minus | R06, R07 |
| T-08 | USER panggil endpoint admin | Login andi, panggil `GET /api/admin/transactions` | 403 `FORBIDDEN` | R10 |
| T-09 | Tanpa token | Panggil `/api/me/wallet` tanpa token | 401 `UNAUTHENTICATED` | R10 |
| T-10 | Validasi nominal | amount 0, -5, 5.000.001 | 400 `VALIDATION_ERROR` | R11 |
| T-11 | Transfer ke diri sendiri | recipient = diri sendiri | 400 `SELF_TRANSFER` | R11 |
| T-12 | Penerima tidak ada | recipient uuid acak | 404 `RECIPIENT_NOT_FOUND` | R11 |
| T-13 | Top up | Admin top up 200.000 ke andi | 201, saldo bertambah. Top up dobel key sama -> 200 replay, bertambah sekali | R01 |
| T-14 | Riwayat hanya milik sendiri | Andi dan Budi transaksi, Andi ambil riwayat | Hanya transaksi yang melibatkan Andi | R03 |
| T-15 | Deadlock A dan B | Ulangi 20x: A->B dan B->A bersamaan | Tidak ada 500; semua 201 atau 422 yang sah | R06 |
| T-16 | Header key hilang | POST transfer tanpa `Idempotency-Key` | 400 `IDEMPOTENCY_KEY_MISSING` | R11 |
| T-17 | Login salah | Password salah | 401 `INVALID_CREDENTIALS` | R10 |

Test bercetak tebal adalah bukti utama kasus khusus. Hasil eksekusi `npm test` (Vitest) dilampirkan di dokumen arsitektur.

### 10.3 Skrip demo manual (`TEST-03`)

`scripts/double-pay.sh` dan `scripts/double-pay.ps1`:
1. Login sebagai `andi` untuk mengambil JWT.
2. Cetak saldo awal.
3. Kirim dua request transfer secara bersamaan dengan `Idempotency-Key` yang sama.
4. Cetak status kedua respons (201 dan 200) beserta saldo akhir.

---

## 11. Frontend

### 11.1 Route dan halaman

| Route | Role | Halaman | Isi |
|---|---|---|---|
| `/login` | publik | Login | Form username dan password, pesan error dari backend |
| `/` | login | Redirect | `USER` -> `/app`, `ADMIN` -> `/admin` |
| `/app` | `USER` | Dashboard | Saldo utama + 5 transaksi terakhir + tombol Kirim saldo |
| `/app/transfer` | `USER` | Kirim saldo | Cari penerima (`E4`), nominal, catatan, konfirmasi, hasil |
| `/app/history` | `USER` | Riwayat | Tabel IN/OUT, paging |
| `/admin` | `ADMIN` | Daftar user | Tabel user dan saldo, pencarian |
| `/admin/topup` | `ADMIN` | Top up | Pilih user, nominal, catatan |
| `/admin/transactions` | `ADMIN` | Semua transaksi | Tabel dengan filter (tipe, user, tanggal) dan paging |
| `/403` | - | Tidak punya akses | Halaman 403 |
| `*` | - | 404 | Halaman tidak ditemukan |

### 11.2 Perilaku di halaman Kirim Saldo (`FE-02`)

1. Idempotency key dibuat saat user menekan tombol Bayar (`crypto.randomUUID()`), lalu disimpan di state.
2. Jika request timeout atau jaringan gagal, frontend mengulang otomatis maksimal 2 kali memakai `Idempotency-Key` yang sama.
3. Key di-reset hanya setelah transaksi berhasil (`201` atau `200`), atau ketika user mengubah isi form (penerima, nominal, atau catatan).
4. Tombol Bayar dinonaktifkan dan menampilkan status loading selama request berlangsung (kenyamanan UI; pengaman utama tetap di backend).
5. Respons `200` dengan header `Idempotent-Replayed: true` ditampilkan sebagai transaksi berhasil.

### 11.3 Penanganan error dan utilitas (`FE-01`)

- `parseApiError(error)` membaca ProblemDetails menjadi `{ message, code, fieldErrors }`.
- Respons `401` menghapus token di `localStorage` dan mengarahkan ke `/login` dengan pesan "Sesi berakhir, silakan login lagi".
- Respons `403` diarahkan ke halaman `/403`.
- Format rupiah: `Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', maximumFractionDigits: 0 })`
- Format tanggal WIB: `Intl.DateTimeFormat('id-ID', { timeZone: 'Asia/Jakarta', dateStyle: 'medium', timeStyle: 'short' })`

---

## 12. Struktur repository

### 12.1 Struktur 2-Repo Lokal

```text
/Volumes/StorageTeamGroup/Projects/dompet-digital-kampus/   <- Repo Dokumen (fzrilsh/dompet-digital-kampus-docs)
├─ .gitignore                                      <- Mengabaikan project/ sepenuhnya
├─ README.md                                       <- Ringkasan & tautan ke repo kode + board
├─ docs/
│  └─ RENCANA.md                                   <- Dokumen perencanaan tim ini (v2.0)
└─ project/                                        <- Repo Kode Utama (fzrilsh/dompet-digital-kampus)
```

### 12.2 Struktur Monorepo di dalam `project/` (`fzrilsh/dompet-digital-kampus`)

```text
dompet-digital-kampus/ (project/)
├─ backend/
│  ├─ prisma/
│  │  ├─ schema.prisma
│  │  ├─ migrations/         (termasuk raw SQL CHECK & LOWER(username) index)
│  │  └─ seed.ts             (seeder idempotent: admin, andi, budi, kantin + contoh transaksi)
│  ├─ src/
│  │  ├─ app.ts              (Express app setup untuk server & Supertest)
│  │  ├─ server.ts           (Entrypoint HTTP + graceful shutdown)
│  │  ├─ config/             (validasi env via Zod, constants)
│  │  ├─ controllers/
│  │  │  ├─ auth.controller.ts
│  │  │  ├─ health.controller.ts
│  │  │  ├─ me/              (wallet, recipients, transfers, transactions)
│  │  │  └─ admin/           (users, topups, transactions)
│  │  ├─ services/           (auth.service.ts, wallet.service.ts, user-query.service.ts, transfer.service.ts, topup.service.ts, transaction-query.service.ts)
│  │  ├─ middlewares/        (auth-jwt.middleware.ts, require-role.middleware.ts, validate-zod.middleware.ts, error-handler.middleware.ts)
│  │  ├─ validators/         (Zod schemas)
│  │  ├─ infrastructure/     (prisma.ts, jwt.ts, password.ts, faultInjector.ts)
│  │  └─ docs/               (OpenAPI / Swagger setup)
│  ├─ tests/
│  │  ├─ fixtures/           (testcontainers.ts, appHelper.ts, dbReset.ts)
│  │  ├─ auth/
│  │  ├─ transfers/          (T-01..T-07, T-15, T-16)
│  │  └─ admin/
│  ├─ package.json
│  ├─ tsconfig.json
│  └─ Dockerfile
├─ frontend/
│  ├─ src/
│  │  ├─ api/                (client.ts, types.gen.ts, endpoints/*.ts, errors.ts)
│  │  ├─ auth/               (AuthContext.tsx, RequireAuth.tsx, RequireRole.tsx)
│  │  ├─ components/         (Layout, Navbar, ErrorBanner, MoneyText, Pagination)
│  │  ├─ pages/user/         (DashboardPage, TransferPage, HistoryPage)
│  │  ├─ pages/admin/        (UsersPage, TopupPage, TransactionsPage)
│  │  ├─ pages/              (LoginPage, ForbiddenPage, NotFoundPage)
│  │  ├─ utils/              (format.ts, idempotency.ts)
│  │  └─ main.tsx, App.tsx, routes.tsx
│  ├─ nginx.conf             (serve static SPA + proxy /api & /health)
│  ├─ package.json
│  ├─ Dockerfile
│  └─ .env.example
├─ docs/
│  ├─ adr/                   (ADR-001..005)
│  ├─ api/                   (openapi.json)
│  ├─ diagrams/              (diagram arsitektur, flow, wireframe)
│  └─ ARSITEKTUR.pdf         (final deliverable)
├─ scripts/
│  ├─ double-pay.sh / double-pay.ps1
│  └─ make-zip.sh / make-zip.ps1
├─ .github/
│  ├─ workflows/
│  │  ├─ pr-governance.yml   (PR Title Check: Conventional Commits)
│  │  └─ ci.yml              (nanti oleh P3: build, lint, test Testcontainers)
│  ├─ ISSUE_TEMPLATE/        (config.yml, task.yml, bug.yml)
│  ├─ PULL_REQUEST_TEMPLATE.md
│  └─ CODEOWNERS
├─ docker-compose.yml
├─ .env.example
├─ .gitignore
├─ .gitattributes
├─ .editorconfig
├─ CONTRIBUTING.md
├─ SECURITY.md
└─ README.md
```

### 12.3 Variabel lingkungan (`.env.example`)

```dotenv
# PostgreSQL (Docker)
POSTGRES_USER=wallet
POSTGRES_PASSWORD=ganti_saya
POSTGRES_DB=dompet_digital_kampus
DATABASE_URL=postgresql://wallet:ganti_saya@db:5432/dompet_digital_kampus?schema=public

# Express & JWT
NODE_ENV=development
PORT=8080
JWT_SECRET=ganti_dengan_string_acak_minimal_32_karakter
JWT_EXPIRES_IN=2h
CORS_ORIGIN=http://localhost:5173,http://localhost:3000

# Startup
MIGRATE_ON_STARTUP=true
SEED_ON_STARTUP=true

# Demo kasus khusus (wajib false di luar demo)
FAULT_INJECTION_ENABLED=false

# Bonus (Opsional)
REDIS_URL=redis://redis:6379
RATE_LIMIT_WINDOW_SECONDS=10
RATE_LIMIT_TRANSFER_PER_WINDOW=5

# Frontend (Vite)
VITE_API_BASE_URL=/api
```

`.env` tidak pernah di-commit ke git, tetapi disertakan ke root ZIP saat pengumpulan.

---

## 13. Workflow GitHub dan aturan kolaborasi

### 13.1 Branch dan Ruleset `main`

- `main` harus selalu buildable dan hijau, dilindungi GitHub Ruleset (`Protect main branch`):
  - Push langsung, force push, dan penghapusan branch diblokir.
  - Setiap perubahan masuk lewat Pull Request dengan minimal 1 approval, dismiss stale reviews jika ada commit baru, approval Code Owners, dan semua thread komentar resolved.
  - Status check `PR Title Check` (dan nantinya CI build serta test dari P3) wajib lulus dengan branch terbaru.
- Metode merge dikunci ke Squash and merge dengan penghapusan branch otomatis setelah merge agar riwayat `main` linear (1 PR = 1 commit).
- Format branch: `<type>/<TASK-ID>-<short-desc>` (mis. `feat/BE-02-transfer-service`, `fix/BE-01-error-handler`, `docs/D-06-adr`).

### 13.2 Commit dan judul PR (Conventional Commits)

Karena memakai Squash and merge, judul PR menjadi pesan commit di `main`. Workflow `PR Title Check` memvalidasi format:
```text
feat(transfer): add idempotent transfer with conditional debit
fix(auth): return 401 problem details for invalid token
test(transfer): add concurrent double-pay test (T-02)
docs(adr): add ADR-003 idempotency strategy
chore(docker): add postgres 17 compose and env example
```

Setiap anggota wajib commit dari akun GitHub pribadi masing-masing agar histori kontribusi tercatat jelas.

### 13.3 CODEOWNERS dan aturan review

- `*` -> `@fzrilsh` (default fallback)
- `/backend/` -> `@Ufaii01` (P2) dan `@fzrilsh` (P1)
- `/backend/prisma/`, `/backend/src/services/transfer*`, `/backend/src/controllers/me/transfers*` -> `@fzrilsh` (P1)
- `/backend/tests/`, `/docker-compose.yml`, `/.env.example`, `/scripts/` -> `@kevinvalentinoyi` (P3) dan `@fzrilsh`
- `/.github/` -> `@fzrilsh` dan `@kevinvalentinoyi`
- `/frontend/` -> `@thanthun` (P4) dan `@sponjb0b` (P5)
- `/docs/` -> `@sponjb0b` (P5) dan `@fzrilsh` (P1)
- Batas waktu review PR maksimal 24 jam (task pada jalur kritis diprioritaskan).
- Komentar review memakai awalan `blocker:`, `saran:`, atau `tanya:`.

### 13.4 GitHub Projects Board (pengganti spreadsheet)

Seluruh task dikelola di [Dompet Digital Kampus: Rencana Kerja](https://github.com/users/fzrilsh/projects/8) (publik) dengan kolom status `Todo`, `In Progress`, dan `Done`, serta custom fields:
- `Task ID`, `Area`, `PIC`, `Rencana Mulai`, `Rencana Selesai`, `Realisasi Mulai`, `Realisasi Selesai`, `Estimasi (jam)`, `Realisasi (jam)`.

---

## 14. Pembagian peran

> Final per 10 Desember 2026.

| Kode | Nama | GitHub | Peran | Tanggung jawab utama | Backup |
|---|---|---|---|---|---|
| P1 | Fazril | `@fzrilsh` | Tech Lead dan Backend Core | Finalisasi ERD dan daftar endpoint; setup repo GitHub dan aturan kolaborasi; tabel, constraint, dan migration database; `TransferService` (idempotency key, kunci dompet, potong saldo bersyarat, rollback); test kasus khusus bareng P3; review semua PR kasus khusus; bagian kasus khusus dan alasan tech stack di PDF; narasi kasus khusus di video. | P2 (Ufai) |
| P2 | Ufai | `@Ufaii01` | Backend | Skeleton backend (Express TS dan Prisma); login, JWT, role (`USER`/`ADMIN`), format error ProblemDetails; top up, saldo, cari penerima, riwayat, endpoint admin; Swagger; review daftar endpoint bareng Fazril. | P1 (Fazril) |
| P3 | Kevin | `@kevinvalentinoyi` | QA dan DevOps | Docker (database dulu, lalu full stack Nginx, FE, BE, dan PG), `.env.example`, `.gitignore`; CI (build dan test otomatis tiap PR); seed data (admin, dua user, kantin, contoh transaksi); infrastruktur test (Testcontainers) serta test login, role, validasi, dan riwayat; test kasus khusus bareng P1; README final, uji ZIP di folder bersih, bukti test di video. | P2 (Ufai) |
| P4 | Nathan | `@thanthun` | Frontend Lead | Skeleton frontend (React TS Vite); login, menu sesuai role, tampilan error dari backend; halaman pengguna (dashboard dan kirim saldo); sambungkan frontend ke backend (bareng Ufai); approve daftar endpoint dari sisi frontend; video demo. | P5 (Theo) |
| P5 | Theo | `@sponjb0b` | Frontend dan Dokumentasi | Halaman riwayat dan semua halaman admin (daftar pengguna, top up, semua transaksi); diagram arsitektur dan flow diagram (disepakati bersama Kevin); menyusun dokumen arsitektur PDF; menjaga GitHub Projects rencana kerja tetap terbaru dan export PDF di akhir; approve daftar endpoint dari sisi frontend. | P4 (Nathan) |

---

## 15. Backlog, Milestones, dan GitHub Projects

Daftar tugas tidak lagi diduplikasi sebagai tabel statis di dokumen ini. Seluruh task (**S-01..S-06**, **D-01..D-06**, **DB-01..DB-02**, **BE-01..BE-05**, **FE-01..FE-03**, **INT-01**, **TEST-01..TEST-03**, **OPS-01**, **DOC-01..DOC-03**, **DEL-01**, **BON-01**) sudah tercatat sebagai GitHub Issues di bawah Milestones **M0** sampai **M6** dan dipantau langsung di:
- **Issues dan Milestones:** https://github.com/fzrilsh/dompet-digital-kampus/milestones
- **Projects Board (Table, Board, Roadmap):** https://github.com/users/fzrilsh/projects/8

---

## 16. Timeline dan jalur kritis (10-17 Desember 2026)

> Target selesai utama adalah Senin, 14 Desember 2026 (15-16 Des ujian lab; 17 Desember 2026 batas akhir resmi IT Division).

| Tanggal | Milestone | Fokus utama |
|---|---|---|
| Kam, 10 Des | M0 dan M1 | Kickoff dan kunci tech stack (`S-02`); setup repo GitHub dan board (`S-01`); skeleton BE (`S-03`), FE (`S-04`), Docker DB (`S-05`), CI awal (`S-06`); finalisasi ERD (`D-01`), Kontrak API (`D-02`), Diagram (`D-03`, `D-04`), Wireframe (`D-05`), ADR (`D-06`). |
| Jum, 11 Des | M2 dan M3 (awal) | Prisma schema, raw SQL `CHECK`, dan migration (`DB-01`); Seed data (`DB-02`); Auth JWT dan role (`BE-01`); mulai `TransferService` (`BE-02`); Testcontainers setup (`TEST-01`); FE login/guard (`FE-01`) dan halaman riwayat/admin (`FE-03`). |
| Sab, 12 Des | M2 dan M3 (inti) | Selesai `TransferService` (`BE-02`), `TopupService` (`BE-03`), endpoint saldo/riwayat/admin (`BE-04`); Dashboard dan Kirim Saldo FE (`FE-02`); mulai integration test kasus khusus (`TEST-02`) dan auth/role (`TEST-03`); mulai draft PDF arsitektur (`DOC-01`). |
| Min, 13 Des | M3 dan M4 | Swagger (`BE-05`); integrasi FE dan BE asli plus bug bash bareng (`INT-01`); `TEST-02` lulus 5x tanpa flaky; Docker Compose full stack dan CI test (`OPS-01`); mulai rekam video demo (`DOC-03`). |
| Sen, 14 Des (Target) | M4 dan M5 | Finalisasi `docs/ARSITEKTUR.pdf` (`DOC-01`), `README.md` (`DOC-02`), video demo (`DOC-03`); code freeze; buat ZIP dan uji di folder bersih (`DEL-01`). |
| Sel-Kam, 15-17 Des | M6 (Buffer) | Ujian lab (15-16 Des); perbaikan kecil jika ditemukan saat uji bersih, bonus (`BON-01`: rate limit, Redis, atau deploy) jika sempat, pengumpulan final paling lambat 17 Des. |

### Jalur kritis

```text
S-01/S-03 -> D-01/D-02 (Kontrak Beku) -> DB-01 -> BE-02 (TransferService) -> TEST-02
          -> INT-01 (FE+BE) -> OPS-01 (Docker Full) -> DOC-01/02/03 -> DEL-01 (Uji ZIP & Submit)
```

Task pada jalur kritis selalu mendapat prioritas review tertinggi.

---

## 17. Bonus

Dikerjakan hanya setelah fitur wajib, integration test kasus khusus, Docker full stack, PDF arsitektur, dan video selesai:
1. Docker Compose lengkap (target wajib pada `OPS-01`)
2. CI GitHub Actions dengan Testcontainers PostgreSQL (target wajib pada `OPS-01`)
3. Rate limiting (`express-rate-limit`) per user atau IP pada login, transfer, dan top up -> `429` ProblemDetails (`BON-01`)
4. Cache Redis untuk respons idempotency dengan pola cache-aside dan fallback aman ke PostgreSQL (`BON-01`)
5. Deploy publik (opsional paling akhir; Supabase boleh dipakai khusus untuk PostgreSQL cloud saat deploy, dengan kredensial hanya di server hosting dan tidak pernah masuk repo atau ZIP)

---

## 18. Dokumen arsitektur (PDF)

Disusun oleh P5 (Theo) bersama P1 (Fazril) menjadi `docs/ARSITEKTUR.pdf` dengan sembilan konten wajib:
1. Pendahuluan dan pembagian peran tim
2. Diagram arsitektur (komponen dan container Docker)
3. Flow diagram dan sequence diagram seluruh alur (termasuk lima skenario kasus khusus)
4. Desain data (ERD PostgreSQL, kamus data, constraint `CHECK` dan `UNIQUE`, serta invarian)
5. Daftar endpoint API (E1-E10, status code, dan format ProblemDetails)
6. Alasan pemilihan tech stack dan database (dari `ADR-001` sampai `ADR-005`)
7. Cara menyelesaikan kasus khusus (algoritma `TransferService`, alasan urutan insert-first dan locking, alternatif yang ditolak, bukti screenshot dan hasil `vitest` T-01..T-07)
8. Keterbatasan sistem (rate limiter in-memory, JWT di `localStorage`, transaksi gagal tidak diaudit permanen, single DB node, top up manual, saldo bukan double-entry ledger)
9. Rencana skalabilitas 100x pengguna (multi-instance stateless API dengan Redis rate-limit dan cache, PgBouncer, read replica, partisi tabel, solusi hot row akun kantin lewat append-only ledger atau sub-wallet, message queue untuk notifikasi/reporting async, serta observability)

---

## 19. README

`README.md` di root `project/` difinalisasi oleh P3 (Kevin) di M5 dan mencakup:
1. Deskripsi proyek beserta anggota tim (Nama, NIM, Peran)
2. Tech stack dan prasyarat versi (Docker Desktop, Node 24 LTS)
3. Cara menjalankan lewat Docker Compose (`docker compose up --build` ke `http://localhost:3000` dan Swagger)
4. Cara menjalankan lokal tanpa full Docker (DB via Docker, BE `npm run dev`, FE `npm run dev`)
5. Daftar akun demo (`admin`, `andi`, `budi`, `kantin`)
6. Cara menjalankan automated tests (`npm test` dengan Docker menyala)
7. Cara menjalankan skrip demo manual (`scripts/double-pay.sh` / `.ps1`) dan catatan fitur simulasi error
8. Tautan ke dokumentasi API, dokumen arsitektur PDF, GitHub Projects board, dan video demo

---

## 20. Skrip video demo

Target durasi 5-10 menit (ideal sekitar 8 menit):
- `0:00-0:40` Pembuka: tim, Dompet Digital Kampus, dan masalah Tema B (P4)
- `0:40-1:30` Arsitektur dan alasan stack: Express TS, Prisma, PostgreSQL Docker, dan React TS (P1)
- `1:30-2:30` Login 2 role dan proteksi akses: `USER` membuka `/admin` ditolak 403 (P4)
- `2:30-3:30` Alur Admin: Daftar User, Top Up `andi`, Semua Transaksi dan filter (P4)
- `3:30-5:00` Alur User: Dashboard, Kirim ke `kantin`, Riwayat, error saldo kurang 422 (P4)
- `5:00-6:30` Kasus khusus 1 (bayar dobel): jalankan `scripts/double-pay` -> 201 dan 200 replay, saldo terpotong sekali (P1)
- `6:30-7:15` Kasus khusus 2 (gagal di tengah): simulasi `AfterDebit` -> 500, rollback, saldo utuh (P1)
- `7:15-7:45` Bukti test otomatis: `vitest` Testcontainers hijau dan GitHub Actions CI (P3)
- `7:45-8:00` Penutup: keterbatasan dan rencana 100x singkat (P1)

---

## 21. Checklist pengumpulan dan prosedur ZIP

```bash
cd /Volumes/StorageTeamGroup/Projects/dompet-digital-kampus/project
git checkout main && git pull
git status   # wajib clean

# 1. Buat ZIP persis dari commit terakhir
git archive --format=zip --output=../dompet-digital-kampus.zip HEAD

# 2. Masukkan file .env ke root ZIP (sejajar docker-compose.yml)
zip -u ../dompet-digital-kampus.zip .env
```

P4 (Nathan, yang tidak menulis konfigurasi Docker) menguji ZIP di folder atau laptop bersih: ekstrak ZIP, ikuti `README.md` apa adanya, jalankan `docker compose up --build`, uji alur wajib, lalu jalankan integration test. Seluruh tautan (repo, Projects board, video) dicek lewat browser incognito.

---

## 22. Risiko dan mitigasi

| Risiko | Mitigasi |
|---|---|
| Jadwal padat (target 14 Des, ujian lab 15-16 Des) | Disiplin pada scope wajib, kunci kontrak sejak Hari 1, bonus hanya dikerjakan setelah fitur wajib dan test lulus; 15-17 Des menjadi buffer |
| Test concurrency flaky | Pakai PostgreSQL 17 asli lewat Testcontainers, tanpa `sleep` acak, wajib lolos 5x berturut-turut |
| Deadlock atau transaksi aborted di Prisma | Kunci wallet urut ID ascending; tangani `P2002`/`23505` dan loop retry `40P01` di luar `$transaction` |
| Crash serialisasi `BigInt` di Express | Konversi eksplisit dengan `Number(...)` di layer DTO sebelum `res.json()` |
| Rahasia `.env` bocor ke git publik | `.gitignore` sejak commit pertama ditambah GitHub Secret Scanning dan Push Protection |

---

## 23. Ritme kerja tim

- Standup harian async di grup chat (selesai kemarin, rencana hari ini, hambatan, dan nomor issue).
- Sync singkat harian (15-20 menit malam hari selama 10-14 Des) untuk menyelesaikan blocker dan me-review PR.
- Aturan 2 jam: jika stuck lebih dari 2 jam, langsung kabari di grup supaya dibantu atau diambil alih oleh backup.

---

## 24. Lampiran

### 24.1 Template dan otomasi GitHub

Repository `fzrilsh/dompet-digital-kampus` sudah dilengkapi:
- `.github/ISSUE_TEMPLATE/task.yml` dan `bug.yml` (YAML Issue Forms)
- `.github/PULL_REQUEST_TEMPLATE.md` (checklist DoD dan `special-case`)
- `.github/CODEOWNERS`
- `.github/workflows/pr-governance.yml` (validasi Conventional Commits pada judul PR)

### 24.4 Glosarium

| Istilah | Arti singkat |
|---|---|
| ACID | Atomicity, Consistency, Isolation, Durability: empat sifat transaksi database |
| ADR | Architecture Decision Record: catatan keputusan arsitektur beserta alasannya |
| Idempotency | Request identik yang dikirim berkali-kali memberi efek yang sama dengan satu kali |
| Idempotency key | UUID unik per percobaan pembayaran dari frontend |
| ProblemDetails | Format standar JSON RFC 9457 untuk respons error REST API |
| Row lock (`FOR UPDATE`) | Mengunci baris wallet di PostgreSQL sehingga transaksi lain menunggu giliran |
| Testcontainers | Menjalankan container PostgreSQL asli secara otomatis selama integration test |
| Update bersyarat | `UPDATE ... WHERE balance >= amount` untuk mengecek dan memotong saldo dalam satu langkah |
