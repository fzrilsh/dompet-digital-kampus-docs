# Rencana End-to-End Project ITDEV Binus University
## Tema B — Binus Wallet ("Klik dua kali")

| | |
|---|---|
| **Status dokumen** | **v2.0 — Finalized Stack, ERD, Governance & Sprint Plan (10 Desember 2026)** |
| **Tim (5 orang)** | Fazril (P1 / `@fzrilsh`), Ufai (P2), Kevin (P3 / `@kevinvalentinoyi`), Nathan (P4), Theo (P5 / `@sponjb0b`). Lihat [Bagian 14](#14-pembagian-peran) |
| **Nama aplikasi** | **Binus Wallet** (repo `binus-wallet`, database `binus_wallet`) |
| **Repository publik** | https://github.com/fzrilsh/binus-wallet |
| **Board Rencana Kerja (Public)** | https://github.com/users/fzrilsh/projects/8 |
| **Target selesai tim** | **Senin, 14 Desember 2026** (15–16 Des fokus ujian lab) |
| **Deadline resmi ITDEV** | **Kamis, 17 Desember 2026** (15–17 Des dipakai untuk buffer & finalisasi) |

> **Catatan Pembaruan v2.0 (10 Desember 2026)**
> - **Tech Stack Final:** Backend **Express + TypeScript + Prisma** (Node 24 LTS), Database **PostgreSQL 17** via Docker Compose, Frontend **React + TypeScript + Vite**, Testing **Vitest + Supertest + Testcontainers (`@testcontainers/postgresql`)**.
> - **Audit Improvements:** ERD diselaraskan ke tipe native PostgreSQL; ditambahkan kolom `sender_balance_after` & `receiver_balance_after` di `transactions` untuk replay idempotency deterministik; unique index `LOWER(username)` & `CHECK` constraints via raw SQL di Prisma migration; konversi `BigInt` → `Number` eksplisit di layer DTO; retry deadlock `40P01` & catch `P2002`/`23505` di luar `$transaction`.
> - **Workspace & Governance:** Menggunakan 2 repo terpisah secara lokal (`/Volumes/StorageTeamGroup/Projects/binus-wallet` tanpa remote untuk dokumen internal seperti file ini, dan subfolder `project/` yang terhubung ke GitHub publik `fzrilsh/binus-wallet`). Tracking tugas dipindah penuh ke **GitHub Milestones & GitHub Projects** (tanpa tabel spreadsheet di dalam dokumen ini).

---

## Daftar isi

0. [Cara pakai dokumen ini](#0-cara-pakai-dokumen-ini)
1. [Ringkasan proyek](#1-ringkasan-proyek)
2. [Keputusan tim yang sudah dikunci & poin terbuka](#2-keputusan-tim-yang-sudah-dikunci--poin-terbuka)
3. [Traceability: syarat soal → deliverable → bukti](#3-traceability-syarat-soal--deliverable--bukti)
4. [Keputusan teknis (tech stack)](#4-keputusan-teknis-tech-stack)
5. [Arsitektur sistem](#5-arsitektur-sistem)
6. [Desain data (ERD)](#6-desain-data-erd)
7. [Aturan bisnis](#7-aturan-bisnis)
8. [Kontrak API](#8-kontrak-api)
9. [Desain kasus khusus](#9-desain-kasus-khusus)
10. [Rencana testing](#10-rencana-testing)
11. [Frontend](#11-frontend)
12. [Struktur repository](#12-struktur-repository)
13. [Workflow GitHub & Governance](#13-workflow-github--governance)
14. [Pembagian peran](#14-pembagian-peran)
15. [Backlog, Milestones & GitHub Projects](#15-backlog-milestones--github-projects)
16. [Timeline & critical path (10–17 Desember 2026)](#16-timeline--critical-path-1017-desember-2026)
17. [Bonus](#17-bonus)
18. [Dokumen arsitektur (PDF)](#18-dokumen-arsitektur-pdf)
19. [README](#19-readme)
20. [Skrip video demo](#20-skrip-video-demo)
21. [Checklist pengumpulan & prosedur ZIP](#21-checklist-pengumpulan--prosedur-zip)
22. [Risiko & mitigasi](#22-risiko--mitigasi)
23. [Ritme kerja tim](#23-ritme-kerja-tim)
24. [Lampiran: template & glosarium](#24-lampiran)

---

## 0. Cara pakai dokumen ini

- Dokumen ini adalah **sumber kebenaran rencana internal tim** dan disimpan di repo lokal perencanaan (`docs/RENCANA.md` pada folder root, **tidak di-push** ke repo publik `project/`).
- Pelacakan seluruh task, PIC, jadwal rencana, realisasi waktu, dan milestone dikelola secara live di **GitHub Issues, Milestones, dan [GitHub Projects Board](https://github.com/users/fzrilsh/projects/8)** agar dapat dilihat langsung oleh seluruh anggota tim maupun penilai tanpa perlu membuka file spreadsheet terpisah.
- Istilah teknis dijelaskan di [Glosarium](#244-glosarium).

---

## 1. Ringkasan proyek

### 1.1 Tujuan

Membangun aplikasi web **Binus Wallet** (dompet digital kampus):
- **Admin** mengisi saldo (top up) pengguna dan melihat semua transaksi.
- **Pengguna** mengirim saldo ke pengguna lain (misalnya bayar ke akun kantin), serta melihat saldo dan riwayat transaksinya.

Dengan jaminan pada **kasus khusus**:
1. Request pembayaran yang sama terkirim 2x → **saldo hanya terpotong sekali**.
2. **Saldo tidak boleh minus.**
3. **Uang tidak boleh hilang**: transfer gagal di tengah jalan → saldo pengirim kembali utuh.

Dan **membuktikannya dengan integration test otomatis** terhadap PostgreSQL asli.

### 1.2 Prinsip yang dipegang tim

| Prinsip | Artinya buat kita |
|---|---|
| "Jalan, rapi, bisa dijelaskan" (kutipan soal) | Fitur secukupnya, kualitas kasus khusus & arsitektur maksimal |
| Contract-first | ERD & kontrak API dibekukan di Hari 1 sebelum coding paralel besar-besaran |
| Database adalah wasit | Semua jaminan uang ditegakkan di PostgreSQL (transaksi + row lock + constraint), bukan cuma di kode TypeScript |
| Kerja paralel lewat kontrak | FE dan BE kerja barengan pakai kontrak API yang sama (dan MSW mock bila diperlukan) |
| Setiap anggota paham kasus khusus | Semua anggota wajib memahami alur `TransferService` & mampu menjelaskannya saat interview/review |

### 1.3 Scope

**Masuk scope (wajib):**
- Login dengan 2 role (`ADMIN`, `USER`), tanpa registrasi publik (akun dari seed)
- Admin: top up saldo user, lihat daftar user + saldo, lihat semua transaksi + filter
- User: lihat saldo, kirim saldo ke user lain, lihat riwayat transaksi sendiri
- Kasus khusus + integration test pembuktian (Testcontainers PostgreSQL)
- Dokumen arsitektur PDF, README, Swagger UI / OpenAPI, seed, rencana kerja (GitHub Projects + export PDF), video demo

**Di luar scope (sengaja tidak dikerjakan, dan dicatat di dokumen sebagai keterbatasan):**
- Registrasi mandiri, lupa password, ubah profil
- Top up mandiri lewat payment gateway
- Refund / pembatalan transaksi
- Notifikasi (email/push)
- Multi-currency, desimal (rupiah dibulatkan ke integer `BIGINT`)

---

## 2. Keputusan tim yang sudah dikunci & poin terbuka

| # | Topik | Keputusan | Status |
|---|---|---|---|
| K1 | **Deadline & target tim** | Deadline resmi ITDEV **17 Des 2026**; target internal selesai **14 Des 2026** (ujian lab 15–16 Des). | Terkunci |
| K2 | **Nama proyek & repo** | **Binus Wallet**, repo `fzrilsh/binus-wallet` (Public), DB `binus_wallet`. | Terkunci |
| K3 | **Tech Stack** | Backend **Express + TypeScript + Prisma**, DB **PostgreSQL 17 (Docker Compose, bukan Supabase)**, Frontend **React + TypeScript + Vite**, Validation **Zod**, Testing **Vitest + Supertest + Testcontainers**. | Terkunci |
| K4 | **Arsitektur Repo** | Simple Monorepo (`backend/`, `frontend/`, `docs/`, `scripts/` di `project/`). Folder root lokal adalah repo tanpa remote untuk dokumen internal. | Terkunci |
| K5 | **Batas nominal** | Transfer: Rp1 – Rp5.000.000; Top up: Rp1.000 – Rp10.000.000 (integer rupiah). | Terkunci |
| K6 | **Penerima transfer** | Autocomplete/search dari daftar user aktif role `USER` (kecuali diri sendiri) via `E4`. | Terkunci |
| K7 | **Dompet Admin** | Admin **tidak** punya wallet / tidak bisa transfer; hanya top up & monitoring. | Terkunci |
| K8 | **Bahasa UI & Repo** | UI & dokumen arsitektur: Bahasa Indonesia; kode, API error code, branch & commit: Bahasa Inggris. | Terkunci |
| Q1 | **Username GitHub P2 (Ufai) & P4 (Nathan)** | Menunggu info username GitHub agar bisa di-invite ke repo & dimasukkan ke `.github/CODEOWNERS`. | Terbuka |
| Q2 | **UI Library Frontend** | Tailwind CSS / shadcn/ui / Mantine — ditentukan cepat oleh Nathan (P4) & Theo (P5) saat `S-04`. | Terbuka |
| Q3 | **Bonus target** | Docker Compose penuh & CI test **wajib**; Rate limiting, Redis cache idempotency & deploy cloud **opsional jika M0–M5 selesai tepat waktu**. | Terkunci |
| Q4 | **Format pengumpulan & NIM** | Nama & NIM lengkap semua 5 anggota dicantumkan di `README.md` dan dokumen arsitektur PDF; 1 submission per kelompok. | Terkunci |

---

## 3. Traceability: syarat soal → deliverable → bukti

> Tabel ini dipakai sebagai **checklist akhir**. Tiap baris harus punya bukti sebelum submit.

| ID | Syarat dari soal | Diwujudkan di | Task ID | Bukti |
|---|---|---|---|---|
| R01 | Admin top up saldo pengguna | `POST /api/admin/topups` + halaman Top Up | BE-03, FE-03 | Test T-13, video |
| R02 | Pengguna kirim saldo ke pengguna lain (mis. kantin) | `POST /api/me/transfers` + halaman Kirim Saldo | BE-02, FE-02 | Test T-01..T-07, video |
| R03 | Pengguna lihat saldo & riwayat | `GET /api/me/wallet`, `GET /api/me/transactions` | BE-04, FE-02, FE-03 | Test T-14, video |
| R04 | Admin lihat semua transaksi | `GET /api/admin/transactions` | BE-04, FE-03 | Video |
| R05 | Request bayar sama terkirim 2x → saldo terpotong sekali | Idempotency key + unique constraint | BE-02 | **Test T-01, T-02** |
| R06 | Saldo tidak boleh minus | Update bersyarat + `CHECK (balance >= 0)` | BE-02, DB-01 | **Test T-04, T-05** |
| R07 | Transfer gagal di tengah → saldo pengirim utuh | Transaksi DB + rollback, fault injection | BE-02 | **Test T-06** |
| R08 | Dokumen arsitektur PDF (9 isi wajib, lihat [Bagian 18](#18-dokumen-arsitektur-pdf)) | `docs/ARSITEKTUR.pdf` | DOC-01 | File PDF |
| R09 | REST API JSON untuk semua fitur wajib | Express + TypeScript REST API | BE-* | Swagger UI |
| R10 | Login dengan role; user biasa tidak bisa panggil endpoint admin | JWT + middleware `requireRole('ADMIN')` | BE-01 | **Test T-08, T-09** |
| R11 | Validasi input & status code tepat | Zod validator + ProblemDetails middleware | S-03, BE-01 | Test T-10..T-12 |
| R12 | Kasus khusus ditangani di backend + test | Integration test Testcontainers | TEST-01, TEST-02 | CI hijau |
| R13 | FE: login + halaman semua fitur wajib | React + TypeScript | FE-01..03 | Video |
| R14 | FE: menu menyesuaikan role | Route guard + menu per role | FE-01 | Video |
| R15 | FE: pesan error backend tampil jelas | Komponen error dari ProblemDetails | FE-01 | Video (saldo kurang, 403) |
| R16 | DB: alasan pemilihan dijelaskan | ADR + dokumen arsitektur | D-06, DOC-01 | PDF |
| R17 | Migration/script + seed (1 admin, 2+ user, data contoh) | Prisma migration + `prisma/seed.ts` | DB-01, DB-02 | `docker compose up` langsung ada data |
| R18 | README: cara jalan, cara test, versi, akun demo, dokumentasi API | `README.md` | DOC-02 | Uji ZIP bersih |
| R19 | Rencana kerja: task, siapa, rencana & realisasi waktu | GitHub Projects (public) + export PDF | S-01, DOC-01 | Link board + PDF |
| R20 | FE & BE terpisah, komunikasi REST | Dua app terpisah, dua container | S-03, S-04, OPS-01 | Diagram arsitektur |
| R21 | Tidak commit password/API key | `.env` di-ignore, `.env.example` di-commit | S-05 | Secret scanning + cek git log |
| R22 | Commit setelah deadline tidak dinilai | Code freeze 14 Des (buffer 15–17 Des) | — | Riwayat commit GitHub |
| R23 | ZIP = commit terakhir + file konfigurasi | `git archive` + `.env` | DEL-01 | Prosedur [Bagian 21](#21-checklist-pengumpulan--prosedur-zip) |
| R24 | Video 5–10 menit: login 2 role, alur utama, kasus khusus | Skrip [Bagian 20](#20-skrip-video-demo) | DOC-03 | File video |
| R25 | Semua link bisa dibuka tanpa minta akses | Repo & board public, video "anyone with link" | DEL-01 | Dicek pakai browser incognito |
| R26 | Menyalin project orang lain = gugur | Semua kode ditulis tim, tiap anggota paham | — | Riwayat commit tiap anggota |

---

## 4. Keputusan teknis (tech stack)

> Penilai menilai **alasan arsitektural**, bukan sekadar teknologinya. Kolom alasan di bawah langsung dipakai di dokumen arsitektur (`docs/ARSITEKTUR.pdf`) dan ADR.

| Lapisan | Pilihan | Versi | Alasan (khususnya untuk Tema B) |
|---|---|---|---|
| Runtime & Backend | **Node.js + Express + TypeScript** | Node **24 LTS**, Express 5/4 | Seluruh tim sudah familiar dengan ekosistem JS/TS; TypeScript menjamin keamanan tipe antara schema Zod, Prisma, dan DTO; ringan dan cepat untuk sprint 4–5 hari. |
| ORM & Migration | **Prisma ORM** | 6.x | Schema deklaratif (`schema.prisma`), migration SQL yang bisa dikustomisasi (menambahkan raw `CHECK` constraint dan functional unique index PostgreSQL), serta mendukung interactive transaction (`$transaction`) dan raw query (`$queryRaw` / `$executeRaw`) untuk `SELECT ... FOR UPDATE` dan atomic update. |
| Validasi | **Zod** | 3.x / 4.x | Validasi skema input request sekaligus menghasilkan tipe TypeScript; mudah dipetakan ke format error ProblemDetails (RFC 9457). |
| Database | **PostgreSQL (via Docker)** | **17** | Transaksi keuangan butuh jaminan **ACID**, **`CHECK` constraint** (`balance >= 0`), **unique constraint** (idempotency), dan **row-level locking** (`FOR UPDATE`). Alasan utama memilih RDBMS dibanding NoSQL, dan memilih container Docker lokal dibanding managed BaaS seperti Supabase agar penilai dapat menjalankan keseluruhan sistem secara deterministik dengan 1 perintah tanpa ketergantungan internet/kredensial cloud eksternal. |
| Frontend | **React + TypeScript + Vite** | React 19/18 + Vite | Komponen terpisah dari backend, build statis cepat, TypeScript mencegah ketidakcocokan tipe kontrak API. |
| Data fetching FE | **TanStack Query + Axios** | terbaru | Manajemen loading/error state rapi, interceptor 401 terpusat, dan kontrol retry eksplisit untuk mengirim ulang header `Idempotency-Key` yang sama. |
| Auth | **JWT (`jsonwebtoken`) + `bcryptjs`** | — | Backend **stateless** (tidak menyimpan sesi di memori server), cocok untuk frontend SPA terpisah dan mudah di-scale horizontal. |
| Dokumentasi API | **Swagger UI (`swagger-ui-express` + `zod-to-openapi` / OpenAPI 3.1 YAML/JSON)** | — | Diminta soal; menyediakan interactive API docs sekaligus file `docs/api/openapi.json` untuk sinkronisasi tipe ke frontend. |
| Test backend | **Vitest + Supertest + Testcontainers (`@testcontainers/postgresql`)** | — | Integration test concurrency & constraint **wajib memakai PostgreSQL asli**, bukan mock/SQLite, karena perilaku row lock (`FOR UPDATE`), unique violation (`23505`), dan deadlock (`40P01`) hanya akurat di engine PostgreSQL nyata. |
| Kontainer & Proxy | **Docker Compose + Nginx** | — | Penilai cukup menjalankan `docker compose up --build`; Nginx melayani bundle React sekaligus melakukan reverse proxy `/api/*` dan `/health` ke container backend (single-origin di port `3000`). |
| CI/CD | **GitHub Actions** | — | Menjalankan PR title lint, typecheck, lint, build, dan integration test otomatis pada setiap Pull Request ke `main`. |
| Rate limiting (bonus) | `express-rate-limit` | — | Mencegah spam request pembayaran/login di level API (lapisan kenyamanan, bukan pengganti idempotency). |
| Cache (bonus) | Redis (`ioredis`) | 7.x | Opsional cache respons idempotency (cache-aside); PostgreSQL tetap menjadi sumber kebenaran tunggal. |

**Uang disimpan sebagai `BIGINT` rupiah (integer), bukan `DECIMAL`/`FLOAT`**, agar tidak ada galat pembulatan floating-point. Karena Prisma memetakan `BIGINT` PostgreSQL ke tipe JavaScript `bigint` (yang tidak bisa diserialisasi langsung oleh `JSON.stringify`), seluruh response DTO melakukan konversi eksplisit `Number(amount)` / `Number(balance)` (aman hingga $\approx 9 \times 10^{15}$, jauh di atas batas transaksi rupiah).

**ADR (`docs/adr/`, ditulis P1):**
- `ADR-001`: Pemilihan Stack Express TS, Prisma, React TS, dan PostgreSQL Docker (vs managed cloud/Supabase)
- `ADR-002`: Autentikasi Stateless dengan JWT Bearer
- `ADR-003`: Strategi Idempotency (Insert-First + Unique Constraint + `balance_after`)
- `ADR-004`: Representasi Uang sebagai `BIGINT` Rupiah
- `ADR-005`: Integration Testing Menggunakan PostgreSQL Asli via Testcontainers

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

- **Browser** menjalankan React SPA, menyimpan token JWT, memanggil API.
- **Nginx** (container `web`) melayani file statis React dan meneruskan `/api/*` serta `/health` ke container `api`. Dengan begitu frontend & backend satu origin di Docker (`http://localhost:3000`).
- **API** stateless: tidak menyimpan sesi di memori, semua identitas & role user berasal dari verifikasi JWT.
- **PostgreSQL** satu-satunya sumber kebenaran saldo dan status transaksi.
- **Redis** opsional (bonus); jika Redis mati atau belum diimplementasikan, sistem tetap 100% akurat lewat PostgreSQL.

### 5.2 Container Docker Compose

| Service | Image / build | Port host | Catatan |
|---|---|---|---|
| `db` | `postgres:17-alpine` | 5432 | Volume `pgdata`, healthcheck `pg_isready` |
| `redis` | `redis:7-alpine` | 6379 | Opsional (bonus, profile `bonus` atau menyusul di M6) |
| `api` | build `backend/` | 8080 | Menjalankan `prisma migrate deploy` + seed idempotent saat startup |
| `web` | build `frontend/` (Nginx) | 3000 | Proxy `/api` dan `/health` ke `api:8080` |

### 5.3 Lapisan di dalam backend

```text
Routes & Middlewares → auth JWT, requireRole, rate limiter, Zod validation
Controllers          → terima HTTP, ekstrak userId dari req.user, panggil Service, kembalikan status code
Services             → aturan bisnis & transaksi database (TransferService, TopupService, AuthService, Query Services)
Prisma / Data        → schema.prisma, migrations (termasuk raw SQL CHECK & index), prisma/seed.ts
Infrastructure       → JWT helper, bcrypt helper, FaultInjector, logger
Error Middleware     → ubah semua AppError / ZodError / unexpected error menjadi ProblemDetails (RFC 9457)
```

Sengaja menggunakan struktur modular berlapis sederhana (Routes → Controllers → Services → Prisma) dalam 1 package backend agar tim 5 orang mudah navigasi dan melakukan code review dalam tenggat waktu ketat.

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

### 6.2 Kamus data & constraint (PostgreSQL 17)

**`users`**

| Kolom | Tipe PostgreSQL | Aturan & Constraint |
|---|---|---|
| `id` | `uuid` | `PK`, default `gen_random_uuid()` |
| `username` | `varchar(50)` | `NOT NULL`, **UNIQUE case-insensitive** via `CREATE UNIQUE INDEX uq_users_username_lower ON users (LOWER(username))` |
| `full_name` | `varchar(100)` | `NOT NULL` |
| `password_hash` | `varchar(100)` | `NOT NULL` (bcrypt hash) |
| `role` | `varchar(10)` | `NOT NULL`, `CONSTRAINT ck_users_role CHECK (role IN ('ADMIN', 'USER'))` |
| `is_active` | `boolean` | `NOT NULL DEFAULT true` |
| `created_at` | `timestamptz` | `NOT NULL DEFAULT now()` |

**`wallets`**

| Kolom | Tipe PostgreSQL | Aturan & Constraint |
|---|---|---|
| `id` | `uuid` | `PK`, default `gen_random_uuid()` |
| `user_id` | `uuid` | `FK → users(id)`, `UNIQUE` (`uq_wallets_user_id`, 1 user 1 wallet) |
| `balance` | `bigint` | `NOT NULL DEFAULT 0`, **`CONSTRAINT ck_wallets_balance CHECK (balance >= 0)`** ← pertahanan terakhir saldo minus |
| `updated_at` | `timestamptz` | `NOT NULL DEFAULT now()` |

**`transactions`**

| Kolom | Tipe PostgreSQL | Aturan & Constraint |
|---|---|---|
| `id` | `uuid` | `PK`, default `gen_random_uuid()` |
| `type` | `varchar(10)` | `NOT NULL`, `CONSTRAINT ck_transactions_type CHECK (type IN ('TOPUP', 'TRANSFER'))` |
| `sender_wallet_id` | `uuid NULL` | `FK → wallets(id)`. `NULL` hanya untuk `TOPUP` |
| `receiver_wallet_id` | `uuid` | `FK → wallets(id)`, `NOT NULL` |
| `amount` | `bigint` | `NOT NULL`, **`CONSTRAINT ck_transactions_amount CHECK (amount > 0)`** |
| `sender_balance_after` | `bigint NULL` | `NULL` untuk `TOPUP`; menyimpan saldo akhir pengirim tepat saat transaksi `TRANSFER` terjadi agar replay idempotency selalu deterministik |
| `receiver_balance_after` | `bigint NULL` | Menyimpan saldo akhir penerima tepat saat transaksi (`TOPUP`/`TRANSFER`) terjadi |
| `note` | `varchar(140) NULL` | Catatan opsional |
| `initiated_by_user_id` | `uuid` | `FK → users(id)` (user pengirim untuk `TRANSFER`, admin untuk `TOPUP`) |
| `idempotency_key` | `uuid` | `NOT NULL` |
| `created_at` | `timestamptz` | `NOT NULL DEFAULT now()` |

Constraint & index tambahan di `transactions`:
- **`CONSTRAINT uq_transactions_idempotency UNIQUE (initiated_by_user_id, idempotency_key)`** ← inti jaminan "request dobel = 1 efek"
- **`CONSTRAINT ck_transactions_type_wallets CHECK ((type = 'TOPUP' AND sender_wallet_id IS NULL) OR (type = 'TRANSFER' AND sender_wallet_id IS NOT NULL AND sender_wallet_id <> receiver_wallet_id))`**
- Index: `(sender_wallet_id, created_at DESC)`, `(receiver_wallet_id, created_at DESC)` untuk riwayat user; `(created_at DESC)` untuk halaman admin.

**Catatan implementasi Prisma Migration:**
Karena Prisma `schema.prisma` belum mendukung expression index (`LOWER(username)`) dan SQL `CHECK` constraint secara native, maka pada `DB-01` kita membuat migration dengan `prisma migrate dev --create-only`, menambahkan statement `ALTER TABLE ... ADD CONSTRAINT ... CHECK (...)` dan `CREATE UNIQUE INDEX uq_users_username_lower ...` di file `migration.sql`, lalu menjalankannya dengan `prisma migrate dev`.

**Catatan desain:**
- Tabel `transactions` **hanya berisi transaksi yang berhasil**. Transaksi yang gagal di-rollback sehingga tidak tercatat (dicatat sebagai keterbatasan di [Bagian 18](#18-dokumen-arsitektur-pdf)).
- Semua timestamp disimpan sebagai `timestamptz` (UTC) dan diformat ke WIB (`Asia/Jakarta`) di frontend.

### 6.3 Invarian sistem

1. `balance >= 0` untuk semua wallet, setiap saat.
2. **Total uang di sistem = total semua top up.** `SUM(wallets.balance) = SUM(transactions.amount WHERE type = 'TOPUP')`. Transfer hanya memindahkan saldo antar wallet, tidak menciptakan atau menghilangkan uang. Invarian ini dibuktikan dengan test konvergen (`T-07`).
3. Untuk setiap pasangan `(initiated_by_user_id, idempotency_key)` paling banyak terdapat 1 baris di `transactions`.

---

## 7. Aturan bisnis

| Kode | Aturan |
|---|---|
| BR-01 | Hanya user role `USER` yang memiliki wallet dan dapat mengirim/menerima saldo |
| BR-02 | Admin (`ADMIN`) tidak memiliki wallet; admin hanya melakukan top up & monitoring |
| BR-03 | Nominal berupa integer rupiah. Transfer: `1 – 5.000.000`. Top up: `1.000 – 10.000.000` |
| BR-04 | Tidak boleh transfer ke diri sendiri (`SELF_TRANSFER`, HTTP 400) |
| BR-05 | Penerima transfer / target top up harus user aktif dengan role `USER` |
| BR-06 | Saldo pengirim harus `>= amount`; jika kurang → ditolak (HTTP 422 `INSUFFICIENT_BALANCE`), saldo tidak berubah |
| BR-07 | Setiap request transfer & top up **wajib** membawa header `Idempotency-Key` berformat UUID |
| BR-08 | Key yang sama + payload sama (penerima/target, nominal, note yang dinormalisasi `trim() ?? null`) → kembalikan hasil transaksi yang sudah ada dengan status `200 OK` + header `Idempotent-Replayed: true` |
| BR-09 | Key yang sama + payload berbeda → ditolak (`422 IDEMPOTENCY_KEY_REUSED`) |
| BR-10 | Catatan (`note`) opsional, maksimal 140 karakter |
| BR-11 | Akun kantin = user biasa dengan role `USER` |

---

## 8. Kontrak API

> **Kontrak dibekukan pada Milestone M1 (10 Desember 2026).** Perubahan setelah M1 wajib lewat PR yang disetujui P1 + perwakilan FE (P4/P5).

### 8.1 Konvensi umum

- Base URL: `/api` (kecuali `/health`)
- Format: JSON, `camelCase`
- Auth: header `Authorization: Bearer <token>`
- Waktu: ISO-8601 UTC (`2026-12-10T03:15:00Z`)
- Uang: integer rupiah (`25000`), hasil konversi `Number(...)` dari `BigInt` di backend
- Paging: query `page` (mulai 1), `pageSize` (default 20, max 100). Response:
  ```json
  { "items": [], "page": 1, "pageSize": 20, "totalItems": 57, "totalPages": 3 }
  ```

### 8.2 Format error (ProblemDetails — RFC 9457)

Semua error memakai format standar `application/problem+json` + field `code`:

```json
{
  "type": "about:blank",
  "title": "Saldo tidak cukup",
  "status": 422,
  "detail": "Saldo kamu Rp20.000, kurang untuk transfer Rp25.000.",
  "code": "INSUFFICIENT_BALANCE"
}
```

Error validasi Zod menambah `errors`:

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
| 200 OK | GET sukses; **replay idempotency** (`Idempotent-Replayed: true`) | — |
| 201 Created | Transfer / top up baru berhasil | — |
| 400 Bad Request | Validasi gagal, header `Idempotency-Key` hilang/bukan UUID, transfer ke diri sendiri | `VALIDATION_ERROR`, `IDEMPOTENCY_KEY_MISSING`, `SELF_TRANSFER` |
| 401 Unauthorized | Token tidak ada / salah / kadaluarsa; login gagal | `UNAUTHENTICATED`, `INVALID_CREDENTIALS` |
| 403 Forbidden | Token valid tetapi role tidak sesuai prefix | `FORBIDDEN` |
| 404 Not Found | Penerima / user tidak ditemukan atau tidak aktif | `RECIPIENT_NOT_FOUND`, `USER_NOT_FOUND` |
| 422 Unprocessable Content | Saldo tidak cukup; idempotency key dipakai ulang dengan isi berbeda | `INSUFFICIENT_BALANCE`, `IDEMPOTENCY_KEY_REUSED` |
| 429 Too Many Requests | Rate limit (bonus) | `RATE_LIMITED` |
| 500 Internal Server Error | Error tak terduga (termasuk simulasi gagal di tengah) | `INTERNAL_ERROR` |
| 503 Service Unavailable | Database mati pada `/health` | — |

### 8.4 Daftar endpoint

Prefix `/api/auth/*` (publik/login), `/api/me/*` (khusus `USER`), `/api/admin/*` (khusus `ADMIN`).

| # | Method | Path | Role | Deskripsi | Controller | Service |
|---|---|---|---|---|---|---|
| E1 | POST | `/api/auth/login` | Publik | Login, dapat JWT + data user | `auth.controller.ts` | `AuthService` |
| E2 | GET | `/api/auth/me` | Login (semua role) | Data user yang sedang login | `auth.controller.ts` | `AuthService` |
| E3 | GET | `/api/me/wallet` | `USER` | Saldo sendiri | `me/wallet.controller.ts` | `WalletService` |
| E4 | GET | `/api/me/recipients?search=` | `USER` | Maks. 10 user `USER` aktif selain diri sendiri, urut `username`. Jika `search` kosong, tetap kembalikan hingga 10 user pertama | `me/recipients.controller.ts` | `UserQueryService` |
| E5 | POST | `/api/me/transfers` | `USER` | Kirim saldo (**idempotent**, kasus khusus) | `me/transfers.controller.ts` | `TransferService` |
| E6 | GET | `/api/me/transactions?page=&pageSize=` | `USER` | Riwayat sendiri (`IN`/`OUT`), urut terbaru (`pageSize=5` di Dashboard) | `me/transactions.controller.ts` | `TransactionQueryService` |
| E7 | GET | `/api/admin/users?search=&page=&pageSize=` | `ADMIN` | Daftar user + saldo (`balance: null` untuk admin) | `admin/users.controller.ts` | `UserQueryService` |
| E8 | POST | `/api/admin/topups` | `ADMIN` | Top up saldo user (**idempotent**) | `admin/topups.controller.ts` | `TopupService` |
| E9 | GET | `/api/admin/transactions?type=&userId=&from=&to=&page=&pageSize=` | `ADMIN` | Semua transaksi + filter WIB inklusif (`[from 00:00+07, nextDay(to) 00:00+07)`). Filter `userId` memakai `OR` (`sender`, `receiver`, `initiatedBy`) agar `TOPUP` tetap muncul | `admin/transactions.controller.ts` | `TransactionQueryService` |
| E10 | GET | `/health` | Publik | Health check (API + query `SELECT 1` ke PostgreSQL) | `health.controller.ts` | — |

### 8.5 Sinkronisasi tipe FE ↔ BE

- Backend mengekspor spesifikasi OpenAPI ke `docs/api/openapi.json`.
- Frontend men-generate tipe TypeScript memakai `openapi-typescript` → `frontend/src/api/types.gen.ts` agar kontrak FE dan BE selalu sinkron.

---

## 9. Desain kasus khusus

### 9.1 Masalah yang diselesaikan

| Ancaman | Contoh nyata | Jaminan yang dipakai |
|---|---|---|
| Request dobel | Sinyal kantin lemah, user tekan Bayar 2x atau retry jaringan | **Idempotency key** + `UNIQUE (initiated_by_user_id, idempotency_key)` |
| Request dobel **bersamaan** | Dua request identik masuk di milidetik yang sama | Unique constraint di PostgreSQL memaksa transaksi ke-2 **menunggu** sampai transaksi ke-1 commit/rollback, lalu kena unique violation (`23505`/`P2002`) → di-replay |
| Saldo minus | Saldo 50rb, dua transfer berbeda 40rb masuk bersamaan | **Row lock berurutan** + **update bersyarat** `WHERE balance >= amount` + `CHECK (balance >= 0)` |
| Gagal di tengah | Saldo pengirim sudah dipotong, lalu server error sebelum penerima ditambah | **Transaksi database ACID**: semua langkah dalam 1 transaksi, gagal → **rollback otomatis** |
| Deadlock | A→B dan B→A bersamaan saling mengunci | Kunci kedua wallet **berurutan berdasarkan `id` ascending** + retry loop di luar transaksi jika PostgreSQL melempar `40P01` |

### 9.2 Algoritma `TransferService` (BE-02)

> **Catatan Krusial Prisma + PostgreSQL:**
> Di PostgreSQL, begitu sebuah query di dalam transaksi menghasilkan SQL error (seperti unique violation `23505` atau deadlock `40P01`), transaksi tersebut masuk status *aborted* dan tidak bisa menjalankan query lagi sampai di-rollback. Karena itu, **catch error `P2002` / `23505` (untuk jalur REPLAY) dan loop retry deadlock `40P01` WAJIB diletakkan di luar `prisma.$transaction(...)`**, dengan opsi `{ timeout: 15000, maxWait: 10000 }`.

```text
transfer(senderUserId, idempotencyKey, recipientUserId, amount, note):

0. Validasi input (amount 1..5.000.000, recipientUserId != senderUserId, key UUID) → 400
   Normalisasi note = note?.trim() || null
1. Cari wallet pengirim & penerima (penerima harus aktif & role USER)             → 404
2. Loop retry deadlock (maks. 3 percobaan):
   TRY {
     prisma.$transaction(async (tx) => {
       a. INSERT ke transactions (type='TRANSFER', amount, note,
          senderWalletId, receiverWalletId, initiatedByUserId, idempotencyKey)
          → jika key sedang dipakai transaksi lain yang belum commit,
            PostgreSQL MENAHAN INSERT ini sampai transaksi pertama selesai.
       b. Kunci kedua wallet berurutan UUID ascending:
          SELECT id FROM wallets WHERE id IN ($1, $2) ORDER BY id FOR UPDATE
       c. Potong saldo pengirim secara atomic + ambil saldo akhir:
          UPDATE wallets
          SET balance = balance - $amount, updated_at = NOW()
          WHERE id = $senderWalletId AND balance >= $amount
          RETURNING balance
          → jika 0 rows: throw InsufficientBalanceError → auto-ROLLBACK → 422
       d. [HOOK faultInjector.hit("Transfer.AfterDebit") — hanya aktif di test/demo]
       e. Tambah saldo penerima secara atomic + ambil saldo akhir:
          UPDATE wallets
          SET balance = balance + $amount, updated_at = NOW()
          WHERE id = $receiverWalletId
          RETURNING balance
          → jika 0 rows: throw Error → auto-ROLLBACK → 500
       f. Update sender_balance_after & receiver_balance_after pada row transaksi
          sebelum COMMIT (masih dalam 1 transaksi yang sama).
     }, { timeout: 15000, maxWait: 10000 })
     → Return 201 Created
   } CATCH (err) {
     - Jika err = unique violation (Prisma P2002 / PG 23505):
         Keluar dari $transaction (sudah ter-rollback).
         SELECT transaksi berdasarkan (initiated_by_user_id, idempotency_key).
         Bandingkan (recipientWalletId, amount, note):
           • Sama  → Return 200 OK + header Idempotent-Replayed: true (pakai senderBalanceAfter tersimpan)
           • Beda  → Return 422 IDEMPOTENCY_KEY_REUSED
     - Jika err = deadlock detected (PG 40P01) dan percobaan < 3:
         Ulangi loop (transaksi sudah aman ter-rollback).
     - Error bisnis (InsufficientBalanceError) / unexpected error:
         Lempar ke Error Middleware → ProblemDetails.
   }
```

**Kenapa INSERT transaksi dilakukan di langkah (a) sebelum potong saldo?**
Supaya request kembaran langsung **tertahan di unique constraint** sejak awal sebelum menyentuh baris `wallets`.

**Top up (`TopupService`, BE-03)** memakai pola yang sama di luar & dalam `$transaction`, tanpa langkah potong saldo pengirim: insert row `TOPUP` → `UPDATE wallets SET balance = balance + $amount ... RETURNING balance` → simpan `receiver_balance_after` → commit.

### 9.3 Fault injection ("sengaja dibikin gagal di tengah")

Dibutuhkan untuk membuktikan R07 (saldo utuh saat error setelah debit).

```ts
export interface IFaultInjector {
  hit(point: string): void;
}

// Produksi: no-op
export class NoOpFaultInjector implements IFaultInjector {
  hit(_point: string): void {}
}
```

- Di **integration test (`T-06`)**: inject mock/test implementation yang melempar error saat `point === 'Transfer.AfterDebit'`.
- Di **demo video** (opsional): jika `FAULT_INJECTION_ENABLED === 'true'` **dan** `NODE_ENV !== 'production'`, header `X-Simulate-Failure: after-debit` memicu throw di titik tersebut. Default **false**.

### 9.4 Sequence diagram yang wajib ada di dokumen

Theo (P5) sudah membuat draft 13 diagram (3 flowchart + 10 sequence diagram) di Visual Paradigm. Penyesuaian yang perlu disinkronkan di versi final (`D-04`):
- Mengubah label database umum/`.NET` jika ada menjadi **Express API + PostgreSQL**.
- Menambahkan penyimpanan `sender_balance_after` & `receiver_balance_after` sebelum `COMMIT` agar replay `200 OK` selalu konsisten.

---

## 10. Rencana testing

### 10.1 Infrastruktur test (`TEST-01`)

- **Vitest** sebagai test runner & assertion framework.
- **Supertest** memanggil Express `app` secara langsung di memori tanpa perlu menjalankan port produksi terpisah.
- **Testcontainers (`@testcontainers/postgresql`)**: otomatis menyalakan container `postgres:17-alpine` asli saat suite berjalan, menjalankan `prisma migrate deploy` (termasuk raw SQL `CHECK` & index), lalu membersihkan data antar test (`TRUNCATE ... CASCADE`).
- Helper test: `loginAs('andi')`, `createUserWithBalance(...)`, `getWalletBalance(...)`.
- Syarat menjalankan test: **Docker harus menyala**.

### 10.2 Daftar test

| ID | Skenario | Langkah | Hasil yang diharapkan | Syarat soal |
|---|---|---|---|---|
| **T-01** | Bayar 2x berurutan, key sama | Saldo 100.000. Kirim transfer 15.000 key K, lalu kirim lagi persis sama | Request 1: 201. Request 2: 200 + `Idempotent-Replayed: true`. Saldo = 85.000. Jumlah transaksi = 1 | R05 |
| **T-02** | Bayar 2x **bersamaan**, key sama | Kirim 2 (dan 10) request identik via `Promise.all` | Tepat 1 × 201, sisanya 200. Saldo terpotong sekali. 1 baris transaksi | R05 |
| T-03 | Key sama, isi beda | Key K nominal 15.000, lalu key K nominal 20.000 | Request 2: 422 `IDEMPOTENCY_KEY_REUSED`. Saldo terpotong sekali | R05 |
| **T-04** | Saldo tidak cukup | Saldo 10.000, transfer 15.000 | 422 `INSUFFICIENT_BALANCE`. Saldo tetap 10.000. Tidak ada transaksi | R06 |
| **T-05** | Dua transfer **berbeda** bersamaan melebihi saldo | Saldo 100.000. Dua transfer 70.000 (key beda) via `Promise.all` | Tepat 1 × 201 dan 1 × 422. Saldo akhir 30.000, tidak pernah minus | R06 |
| **T-06** | Gagal di tengah | Aktifkan fault `Transfer.AfterDebit`. Transfer 15.000 | 500. Saldo pengirim **dan** penerima tidak berubah. Tidak ada baris transaksi. Retry dengan key sama setelah fault dimatikan → 201, terpotong sekali | R07 |
| **T-07** | Invarian total uang | Top up beberapa user, jalankan 50 transfer acak bersamaan | `SUM(balance) == SUM(topup)`. Tidak ada saldo minus | R06, R07 |
| T-08 | USER panggil endpoint admin | Login andi, panggil `GET /api/admin/transactions` | 403 `FORBIDDEN` | R10 |
| T-09 | Tanpa token | Panggil `/api/me/wallet` tanpa token | 401 `UNAUTHENTICATED` | R10 |
| T-10 | Validasi nominal | amount 0, -5, 5.000.001 | 400 `VALIDATION_ERROR` | R11 |
| T-11 | Transfer ke diri sendiri | recipient = diri sendiri | 400 `SELF_TRANSFER` | R11 |
| T-12 | Penerima tidak ada | recipient uuid acak | 404 `RECIPIENT_NOT_FOUND` | R11 |
| T-13 | Top up | Admin top up 200.000 ke andi | 201, saldo bertambah. Top up dobel key sama → 200 replay, bertambah sekali | R01 |
| T-14 | Riwayat hanya milik sendiri | Andi & Budi transaksi, Andi ambil riwayat | Hanya transaksi yang melibatkan Andi | R03 |
| T-15 | Deadlock A↔B | Ulangi 20x: A→B dan B→A bersamaan | Tidak ada 500; semua 201 atau 422 yang sah | R06 |
| T-16 | Header key hilang | POST transfer tanpa `Idempotency-Key` | 400 `IDEMPOTENCY_KEY_MISSING` | R11 |
| T-17 | Login salah | Password salah | 401 `INVALID_CREDENTIALS` | R10 |

Test bercetak **tebal** = bukti utama kasus khusus. Output `npm test` (Vitest) dimasukkan ke dokumen arsitektur.

### 10.3 Skrip demo manual (`TEST-03`)

`scripts/double-pay.sh` dan `scripts/double-pay.ps1`:
1. Login sebagai `andi`, ambil JWT.
2. Cetak saldo awal.
3. Kirim **2 request transfer bersamaan dengan `Idempotency-Key` yang sama**.
4. Cetak status kedua response (201 + 200) dan saldo akhir.

---

## 11. Frontend

### 11.1 Route & halaman

| Route | Role | Halaman | Isi |
|---|---|---|---|
| `/login` | publik | Login | Form username & password, pesan error dari backend |
| `/` | login | Redirect | `USER` → `/app`, `ADMIN` → `/admin` |
| `/app` | `USER` | Dashboard | Saldo besar + 5 transaksi terakhir + tombol "Kirim saldo" |
| `/app/transfer` | `USER` | Kirim saldo | Cari penerima (`E4`), nominal, catatan, konfirmasi, hasil |
| `/app/history` | `USER` | Riwayat | Tabel IN/OUT, paging |
| `/admin` | `ADMIN` | Daftar user | Tabel user + saldo, pencarian |
| `/admin/topup` | `ADMIN` | Top up | Pilih user, nominal, catatan |
| `/admin/transactions` | `ADMIN` | Semua transaksi | Tabel + filter (tipe, user, tanggal), paging |
| `/403` | — | Tidak punya akses | Halaman 403 |
| `*` | — | 404 | Halaman tidak ditemukan |

### 11.2 Perilaku penting di halaman Kirim Saldo (`FE-02`)

1. **Idempotency key dibuat saat user menekan tombol "Bayar"** (`crypto.randomUUID()`), lalu disimpan di state.
2. **Retry memakai key yang sama.** Jika request timeout / gagal jaringan, frontend mengulang otomatis maksimal 2x dengan `Idempotency-Key` yang sama.
3. **Key di-reset** hanya jika transaksi berhasil (`201`/`200`), atau user mengubah isi form (penerima/nominal/catatan).
4. Tombol Bayar dinonaktifkan + status loading selama request berjalan (kenyamanan UI; jaminan tetap di backend).
5. Respons `200` dengan `Idempotent-Replayed: true` ditampilkan sebagai sukses normal.

### 11.3 Penanganan error & utilitas (`FE-01`)

- `parseApiError(error)` membaca ProblemDetails → `{ message, code, fieldErrors }`.
- `401` → hapus token di `localStorage`, arahkan ke `/login` dengan pesan "Sesi berakhir, silakan login lagi".
- `403` → halaman `/403`.
- Format rupiah: `Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', maximumFractionDigits: 0 })`
- Format tanggal WIB: `Intl.DateTimeFormat('id-ID', { timeZone: 'Asia/Jakarta', dateStyle: 'medium', timeStyle: 'short' })`

---

## 12. Struktur repository

### 12.1 Struktur 2-Repo Lokal

```text
/Volumes/StorageTeamGroup/Projects/binus-wallet/   ← Repo Lokal Internal (TANPA remote)
├─ .gitignore                                      ← Mengabaikan project/ sepenuhnya
├─ docs/
│  └─ RENCANA.md                                   ← Dokumen perencanaan internal ini (v2.0)
└─ project/                                        ← Repo GitHub Publik (fzrilsh/binus-wallet)
```

### 12.2 Struktur Monorepo di dalam `project/` (`fzrilsh/binus-wallet`)

```text
binus-wallet/ (project/)
├─ backend/
│  ├─ prisma/
│  │  ├─ schema.prisma
│  │  ├─ migrations/         (termasuk raw SQL CHECK & LOWER(username) index)
│  │  └─ seed.ts             (seeder idempotent: admin, andi, budi, kantin + contoh transaksi)
│  ├─ src/
│  │  ├─ app.ts              (Express app setup untuk server & Supertest)
│  │  ├─ server.ts           (Entrypoint HTTP + graceful shutdown)
│  │  ├─ config/             (env validation via Zod, constants)
│  │  ├─ controllers/
│  │  │  ├─ auth.controller.ts
│  │  │  ├─ health.controller.ts
│  │  │  ├─ me/              (wallet, recipients, transfers, transactions)
│  │  │  └─ admin/           (users, topups, transactions)
│  │  ├─ services/           (auth, wallet, userQuery, transfer, topup, transactionQuery)
│  │  ├─ middlewares/        (authJwt, requireRole, validateZod, errorHandler → ProblemDetails)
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
POSTGRES_DB=binus_wallet
DATABASE_URL=postgresql://wallet:ganti_saya@db:5432/binus_wallet?schema=public

# Express & JWT
NODE_ENV=development
PORT=8080
JWT_SECRET=ganti_dengan_string_acak_minimal_32_karakter
JWT_EXPIRES_IN=2h
CORS_ALLOWED_ORIGINS=http://localhost:5173,http://localhost:3000

# Startup
SEED_ON_STARTUP=true

# Demo kasus khusus (WAJIB false di luar demo)
FAULT_INJECTION_ENABLED=false

# Bonus (Opsional)
REDIS_URL=redis://redis:6379
RATE_LIMIT_WINDOW_MS=10000
RATE_LIMIT_MAX_TRANSFER=5
```

`.env` tidak pernah di-commit ke git, tetapi disertakan ke root ZIP saat pengumpulan.

---

## 13. Workflow GitHub & Governance

### 13.1 Branch & Ruleset `main`

- **`main`** selalu dalam kondisi green/buildable dan dilindungi **GitHub Ruleset** (`Protect main branch`):
  - **No direct push & no force push**, **No branch deletion**.
  - **Require Pull Request** sebelum merge: minimal **1 approval**, **dismiss stale reviews** saat ada commit baru, **require review from Code Owners**, **require conversation resolution**.
  - **Require status checks** lulus + branch up-to-date (`PR Title Check`, dan nantinya CI build/test dari P3).
- **Merge strategy:** dikunci ke **Squash and merge** + **auto-delete head branches** agar history `main` linear dan bersih (1 PR = 1 commit).
- Penamaan branch: `<type>/<TASK-ID>-<short-desc>` (mis. `feat/BE-02-transfer-service`, `fix/BE-01-error-handler`, `docs/D-06-adr`).

### 13.2 Commit & PR Title (Conventional Commits)

Karena memakai Squash and Merge, **judul PR menjadi commit message di `main`**. Workflow `PR Title Check` memvalidasi format:
```text
feat(transfer): add idempotent transfer with conditional debit
fix(auth): return 401 problem details for invalid token
test(transfer): add concurrent double-pay test (T-02)
docs(adr): add ADR-003 idempotency strategy
chore(docker): add postgres 17 compose and env example
```

Setiap anggota wajib commit memakai akun GitHub pribadinya agar histori kontribusi tercatat valid.

### 13.3 CODEOWNERS & Aturan Review

- `backend/prisma/`, `backend/src/services/transfer*`, `backend/src/controllers/me/transfers*` → `@fzrilsh` (P1)
- `backend/tests/`, `docker-compose.yml`, `.env.example`, `scripts/` → `@kevinvalentinoyi` (P3) + `@fzrilsh`
- `frontend/`, `docs/` → `@sponjb0b` (P5) *(plus P4 Nathan & P2 Ufai setelah username diterima)*
- SLA review PR: **maksimal 24 jam** (PR `special-case` & critical path diprioritaskan).
- Komentar review memakai awalan `blocker:`, `saran:`, atau `tanya:`.

### 13.4 GitHub Projects Board (Pengganti Spreadsheet)

Seluruh tugas dikelola di [Binus Wallet — Rencana Kerja](https://github.com/users/fzrilsh/projects/8) (visibilitas **Public**) dengan kolom status `Todo` → `In Progress` → `Done` dan custom fields:
- `Task ID`, `Area`, `PIC`, `Rencana Mulai`, `Rencana Selesai`, `Realisasi Mulai`, `Realisasi Selesai`, `Estimasi (jam)`, `Realisasi (jam)`.

---

## 14. Pembagian peran

> **Final per 10 Desember 2026.**

| Kode | Nama | GitHub | Peran | Tanggung jawab utama | Backup |
|---|---|---|---|---|---|
| **P1** | **Fazril** | `@fzrilsh` | Tech Lead & Backend Core | Finalisasi ERD & daftar endpoint (review draft); setup repo GitHub & governance; Database (tabel, constraint, migration); **Transfer (kasus khusus)**: idempotency key, kunci dompet, potong saldo bersyarat, rollback; test kasus khusus bareng P3; review semua PR kasus khusus; dokumen (bagian kasus khusus & alasan tech stack); narasi kasus khusus di video. | P2 (Ufai) |
| **P2** | **Ufai** | *TBD* | Backend | Skeleton backend (Express TS + Prisma); login, JWT, role (`USER`/`ADMIN`), format error ProblemDetails; top up, saldo, cari penerima, riwayat, endpoint admin; Swagger (dokumentasi API); review daftar endpoint bareng Fazril. | P1 (Fazril) |
| **P3** | **Kevin** | `@kevinvalentinoyi` | QA & DevOps | Docker (database dulu, lalu aplikasi lengkap Nginx + FE + BE + PG), `.env.example`, `.gitignore`; CI (build & test otomatis tiap PR); seed data (1 admin, 2+ user, contoh transaksi); infrastruktur test (Testcontainers) + test login/role/validasi/riwayat; test kasus khusus bareng P1; README final, uji ZIP di folder bersih, bukti test di video. | P2 (Ufai) |
| **P4** | **Nathan** | *TBD* | Frontend Lead | Skeleton frontend (React TS Vite); login, menu sesuai role, tampilan pesan error dari backend; halaman pengguna (dashboard & kirim saldo); sambungkan frontend ke backend (bareng Ufai); approve daftar endpoint dari sisi frontend; video demo. | P5 (Theo) |
| **P5** | **Theo** | `@sponjb0b` | Frontend & Dokumentasi | Halaman riwayat & semua halaman admin (daftar pengguna, top up, semua transaksi); diagram arsitektur & flow diagram (disepakati bersama Kevin); susun dokumen arsitektur (PDF); kelola GitHub Projects rencana kerja & export PDF di akhir; approve daftar endpoint dari sisi frontend. | P4 (Nathan) |

---

## 15. Backlog, Milestones & GitHub Projects

Daftar tugas tim tidak lagi diduplikasi sebagai tabel statis di dokumen ini. Seluruh task (**S-01..S-08**, **D-01..D-06**, **DB-01..DB-02**, **BE-01..BE-05**, **FE-01..FE-03**, **INT-01**, **TEST-01..TEST-03**, **OPS-01**, **DOC-01..DOC-03**, **DEL-01**, **BON-01**) sudah dibuat sebagai **GitHub Issues** yang dikelompokkan dalam **Milestones `M0`–`M6`** dan dipantau real-time di:
- **Issues & Milestones:** https://github.com/fzrilsh/binus-wallet/milestones
- **Projects Board (Table / Board / Roadmap):** https://github.com/users/fzrilsh/projects/8

---

## 16. Timeline & critical path (10–17 Desember 2026)

> **Target selesai utama: Senin, 14 Desember 2026** (15–16 Des ujian lab; **17 Desember 2026** batas akhir pengumpulan resmi ITDEV).

| Tanggal | Milestone | Fokus utama |
|---|---|---|
| **Kam, 10 Des** | **M0 & M1** | Kickoff & lock tech stack (`S-02`); setup repo GitHub & board (`S-01`); skeleton BE (`S-03`), FE (`S-04`), Docker DB (`S-05`), CI awal (`S-06`); finalisasi ERD (`D-01`), Kontrak API (`D-02`), Diagram (`D-03`, `D-04`), Wireframe (`D-05`), ADR (`D-06`). |
| **Jum, 11 Des** | **M2 & M3 (awal)** | Prisma schema + raw SQL `CHECK` & migration (`DB-01`); Seed data (`DB-02`); Auth JWT & role (`BE-01`); mulai `TransferService` (`BE-02`); Testcontainers setup (`TEST-01`); FE login/guard (`FE-01`) & admin/riwayat (`FE-03`). |
| **Sab, 12 Des** | **M2 & M3 (inti)** | Selesai `TransferService` (`BE-02`), `TopupService` (`BE-03`), endpoint saldo/riwayat/admin (`BE-04`); Dashboard & Kirim Saldo FE (`FE-02`); mulai integration test kasus khusus (`TEST-02`) & auth/role (`TEST-03`); mulai draft PDF arsitektur (`DOC-01`). |
| **Min, 13 Des** | **M3 & M4** | Swagger (`BE-05`); **Integrasi FE ↔ BE + bug bash bareng** (`INT-01`); `TEST-02` lulus 5x tanpa flaky; Docker Compose full stack + CI test (`OPS-01`); mulai rekam video demo (`DOC-03`). |
| **Sen, 14 Des (Target)** | **M4 & M5** | Finalisasi `docs/ARSITEKTUR.pdf` (`DOC-01`), `README.md` (`DOC-02`), Video demo (`DOC-03`); **Code freeze**; buat ZIP & uji di folder bersih (`DEL-01`). |
| **Sel–Kam, 15–17 Des** | **M6 (Buffer)** | Ujian lab (15–16 Des); perbaikan minor bila ditemukan saat uji bersih, bonus (`BON-01`: rate limit/Redis/deploy) jika ada waktu luang, final submission paling lambat **17 Des**. |

### Critical Path

```text
S-01/S-03 → D-01/D-02 (Kontrak Beku) → DB-01 → BE-02 (TransferService) → TEST-02
          → INT-01 (FE+BE) → OPS-01 (Docker Full) → DOC-01/02/03 → DEL-01 (Uji ZIP & Submit)
```

Task pada critical path selalu mendapat prioritas review tertinggi.

---

## 17. Bonus

Dikerjakan hanya jika seluruh fitur wajib, integration test kasus khusus, Docker full stack, PDF arsitektur, dan video sudah aman:
1. **Docker Compose lengkap** (target wajib pada `OPS-01`)
2. **CI/CD GitHub Actions** dengan Testcontainers PostgreSQL (target wajib pada `OPS-01`)
3. **Rate limiting (`express-rate-limit`)** per user/IP pada login, transfer, dan topup → 429 ProblemDetails (`BON-01`)
4. **Redis cache idempotency** (cache-aside, fallback aman ke PostgreSQL jika Redis mati) (`BON-01`)
5. **Deploy publik** (opsional paling akhir)

---

## 18. Dokumen arsitektur (PDF)

Disusun P5 (Theo) bersama P1 (Fazril) ke `docs/ARSITEKTUR.pdf` dengan 9 konten wajib:
1. Pendahuluan & Pembagian Peran Tim
2. Diagram Arsitektur (Komponen & Container Docker)
3. Flow Diagram & Sequence Diagram seluruh alur (termasuk 5 skenario kasus khusus)
4. Desain Data (ERD PostgreSQL, Kamus Data, `CHECK`/`UNIQUE` Constraints, Invarian)
5. Daftar Endpoint API (E1–E10 + Status Code + ProblemDetails)
6. Alasan Pemilihan Tech Stack & Database (dari ADR-001..005)
7. Cara Menyelesaikan Kasus Khusus (Algoritma `TransferService`, alasan urutan insert-first & locking, alternatif yang ditolak, bukti screenshot & hasil `vitest` T-01..T-07)
8. Keterbatasan Sistem (in-memory rate limit, JWT di `localStorage`, transaksi gagal tidak diaudit permanen, single DB node, top up manual, saldo bukan double-entry ledger)
9. Rencana Skalabilitas 100x Pengguna (multi-instance stateless API + Redis rate-limit/cache, PgBouncer + read replica + table partitioning, solusi *hot row* akun kantin via append-only ledger/sub-wallets, message queue untuk notifikasi/reporting async, observability)

---

## 19. README

`README.md` di root `project/` difinalisasi oleh P3 (Kevin) di M5 dan wajib mencakup:
1. Deskripsi proyek + anggota tim (Nama, NIM, Peran)
2. Tech stack & prasyarat versi (Docker Desktop, Node 24 LTS)
3. Cara menjalankan via Docker Compose (`docker compose up --build` → `http://localhost:3000` & Swagger)
4. Cara menjalankan lokal tanpa full Docker (DB via Docker, BE `npm run dev`, FE `npm run dev`)
5. Daftar akun demo (`admin`, `andi`, `budi`, `kantin`)
6. Cara menjalankan automated tests (`npm test` dengan Docker menyala)
7. Cara menjalankan skrip demo manual (`scripts/double-pay.sh` / `.ps1`) & catatan fitur simulasi error
8. Link Dokumentasi API, Dokumen Arsitektur PDF, GitHub Projects Board, dan Video Demo

---

## 20. Skrip video demo

Target **5–10 menit** (ideal ~8 menit):
- `0:00–0:40` Pembuka (tim, Binus Wallet, masalah Tema B) — P4
- `0:40–1:30` Arsitektur & alasan stack (Express TS + Prisma + PostgreSQL Docker + React TS) — P1
- `1:30–2:30` Login 2 role & proteksi akses (`USER` akses `/admin` → 403) — P4
- `2:30–3:30` Alur Admin (Daftar User, Top Up `andi`, Semua Transaksi + filter) — P4
- `3:30–5:00` Alur User (Dashboard, Kirim ke `kantin`, Riwayat, error saldo kurang 422) — P4
- `5:00–6:30` **Kasus khusus 1: Double-pay** (`scripts/double-pay` → 201 + 200 replay, saldo terpotong sekali) — P1
- `6:30–7:15` **Kasus khusus 2: Gagal di tengah** (simulasi `AfterDebit` → 500, rollback, saldo utuh) — P1
- `7:15–7:45` **Bukti test otomatis** (`vitest` Testcontainers hijau & GitHub Actions CI) — P3
- `7:45–8:00` Penutup (keterbatasan & rencana 100x singkat) — P1

---

## 21. Checklist pengumpulan & prosedur ZIP

```bash
cd /Volumes/StorageTeamGroup/Projects/binus-wallet/project
git checkout main && git pull
git status   # wajib clean

# 1. Buat ZIP persis dari commit terakhir
git archive --format=zip --output=../binus-wallet.zip HEAD

# 2. Masukkan file .env ke root ZIP (sejajar docker-compose.yml)
zip -u ../binus-wallet.zip .env
```

**Wajib uji di folder/laptop bersih** oleh anggota non-penulis Docker (P4 Nathan): extract ZIP → ikuti `README.md` apa adanya → `docker compose up --build` → test alur wajib → jalankan integration test. Cek seluruh link (repo, Projects board, video) via browser **Incognito**.

---

## 22. Risiko & mitigasi

| Risiko | Mitigasi |
|---|---|
| Jadwal mepet (target 14 Des, ujian lab 15–16 Des) | Scope disiplin, gunakan MSW mock atau kontrak beku sejak Hari 1, bonus hanya setelah fitur wajib & test lulus; 15–17 Des disiapkan sebagai buffer |
| Test concurrency flaky | Gunakan PostgreSQL 17 asli (Testcontainers), deterministik tanpa `sleep` acak, wajib lolos 5x berturut-turut |
| Deadlock / aborted tx di Prisma | Lock wallet urut ID ascending; catch `P2002`/`23505` & loop retry `40P01` di **luar** `$transaction` |
| BigInt serialization crash di Express | Konversi eksplisit `Number(...)` di layer DTO sebelum `res.json()` |
| Rahasia `.env` bocor ke git publik | `.gitignore` sejak commit #1 + GitHub Secret Scanning & Push Protection |

---

## 23. Ritme kerja tim

- **Standup harian async** di grup chat (Kemarin / Hari ini / Blocker + nomor issue).
- **Sync singkat harian** (15–20 menit malam hari selama sprint 10–14 Des) untuk review blocker dan merge PR.
- **Aturan 2 jam:** jika stuck > 2 jam, langsung lapor di grup agar dibantu atau diambil alih backup.

---

## 24. Lampiran

### 24.1 Template & Otomasi GitHub

Repository `fzrilsh/binus-wallet` telah dilengkapi:
- `.github/ISSUE_TEMPLATE/task.yml` & `bug.yml` (YAML Issue Forms)
- `.github/PULL_REQUEST_TEMPLATE.md` (checklist DoD & `special-case`)
- `.github/CODEOWNERS`
- `.github/workflows/pr-governance.yml` (validasi Conventional Commits pada judul PR)

### 24.4 Glosarium

| Istilah | Arti singkat |
|---|---|
| **ACID** | Atomicity, Consistency, Isolation, Durability — jaminan transaksi database |
| **ADR** | Architecture Decision Record — catatan keputusan arsitektur & alasannya |
| **Idempotency** | Request identik yang dikirim berkali-kali menghasilkan efek yang sama dengan 1 kali |
| **Idempotency key** | UUID unik per percobaan pembayaran dari frontend |
| **ProblemDetails** | Format standar JSON RFC 9457 untuk respons error REST API |
| **Row lock (`FOR UPDATE`)** | Mengunci baris wallet di PostgreSQL sehingga transaksi lain menunggu giliran |
| **Testcontainers** | Menjalankan container PostgreSQL asli secara otomatis selama integration test |
| **Update bersyarat** | `UPDATE ... WHERE balance >= amount` untuk cek & potong saldo secara atomic |
