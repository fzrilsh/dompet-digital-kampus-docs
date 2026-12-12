# Catatan Bahan Penting untuk `docs/ARSITEKTUR.pdf` (`DOC-01`)

Dokumen ini merangkum temuan teknis nyata selama implementasi `DB-01`, `BE-02`, dan integrasi awal bersama tim. Bahan ini disiapkan agar penyusunan `docs/ARSITEKTUR.pdf` di akhir proyek tidak melewatkan poin-poin kuat yang paling dicari penilai seleksi IT Architecture & Technology (IT AT), IT Division BINUS University.

---

## 1. Bahan Utama Bab 7: Bedah Kasus Khusus & Temuan Konkurensi PostgreSQL 17

### 1.1 Temuan Nyata: `FOR KEY SHARE` vs `FOR UPDATE` -> Solusi `FOR NO KEY UPDATE`
Ini nilai jual paling kuat di Bab 7 karena ditemukan langsung saat pengujian beban 50 transfer paralel (`T-07`) pada PostgreSQL 17 asli:

- **Masalah yang ditemukan**:
  Pada pola *insert-first* (`INSERT INTO transactions` lebih dulu untuk menahan `Idempotency-Key` kembar sebelum menyentuh saldo), PostgreSQL secara otomatis mengambil kunci foreign key **`FOR KEY SHARE`** pada baris parent `wallets` (`sender_wallet_id` dan `receiver_wallet_id`).
  Ketika kode berikutnya menjalankan `SELECT id FROM wallets WHERE id IN (...) ORDER BY id ASC FOR UPDATE`, dua transaksi paralel yang sama-sama sudah memegang `FOR KEY SHARE` pada dompet yang bersinggungan sama-sama mencoba meng-upgrade kuncinya menjadi `FOR UPDATE`. Akibatnya muncul **`40P01: deadlock detected`** di tengah 50 transfer acak bersamaan (`T-07`), hingga melampaui batas 3x retry.
- **Solusi di kode (`TransferService`)**:
  Mengubah penguncian dompet dari `FOR UPDATE` menjadi **`ORDER BY id ASC FOR NO KEY UPDATE`**.
  - `FOR NO KEY UPDATE` tetap **saling memblokir antar-update saldo** (karena transaksi transfer hanya mengubah kolom non-kunci `balance` dan `updated_at`), sehingga proteksi saldo minus dan *race condition* tetap 100% ketat.
  - Di sisi lain, `FOR NO KEY UPDATE` **kompatibel dengan `FOR KEY SHARE`** dari foreign key `INSERT INTO transactions`, sehingga deadlock upgrade kunci hilang tanpa mengorbankan pola *insert-first*.
- **Hasil bukti**: Setelah diganti ke `FOR NO KEY UPDATE`, seluruh rangkaian uji termasuk `T-07` (50 transfer acak paralel) dan `T-15` (20 ronde transfer berlawanan A dan B bersamaan) lolos **3 kali berturut-turut** di PostgreSQL 17 asli dengan nol deadlock.

### 1.2 Penanganan `P2002 / 23505` dan Retry `P2034 / 40P01` di Luar `$transaction`
- Di PostgreSQL, error SQL pertama di dalam blok transaksi langsung mengubah state transaksi menjadi aborted (`25P02`), sehingga query lanjutan di dalam `prisma.$transaction` pasti ditolak.
- Karena itu, menangkap unique violation (`P2002` / `23505`) untuk mengambil data replay transaksi lama **serta** loop retry deadlock (`P2034` / `40P01`, maks. 3x) ditempatkan **di luar** `prisma.$transaction(..., { timeout: 15000, maxWait: 10000 })`.
- Pada Prisma 7 dengan `@prisma/adapter-pg`, SQLSTATE asli PostgreSQL bisa berada di nested metadata (`meta.code` atau `driverAdapterError.cause.originalCode`), bukan hanya di `err.code` tingkat atas (misalnya `P2010` saat `$queryRaw` melempar `40P01`). Helper ekstraksi kode error rekursif menangani keduanya secara seragam.

### 1.3 Snapshot `balance_after` sebelum `COMMIT` (`T-01`, `T-02`)
- Kolom `sender_balance_after` dan `receiver_balance_after` diisi di dalam transaksi database yang sama sebelum `COMMIT`.
- Dengan begitu, ketika request kembar (`200 OK` + `Idempotent-Replayed: true`) datang setelah transfer lain sudah mengubah saldo dompet pengguna, server tetap mengembalikan saldo historis tepat saat transaksi asli terjadi secara deterministik.

### 1.4 Isolasi Fault Injection (`T-06`)
- `IFaultInjector` (`NoOpFaultInjector` di produksi, `PointFaultInjector("Transfer.AfterDebit")` di pengujian/demo) memicu error terkendali tepat setelah debit pengirim dan sebelum kredit penerima.
- Di endpoint HTTP, header `X-Simulate-Failure: after-debit` hanya aktif bila `FAULT_INJECTION_ENABLED=true` **dan** `NODE_ENV !== "production"` (parsing variabel boolean env memakai enum eksplisit `"true" | "false"`, menghindari jebakan `z.coerce.boolean()` di JavaScript yang mengubah string `"false"` menjadi `true`).
- Karena rollback atomik membatalkan seluruh `INSERT transactions` beserta debit pengirim, `Idempotency-Key` yang gagal karena crash/fault tengah jalan tidak tersimpan di DB dan aman dipakai ulang oleh client pada percobaan berikutnya (`T-06`).

---

## 2. Bahan Tambahan Bab 4 & Bab 6: Desain Data & Alasan Pemilihan Tech Stack

- **PostgreSQL Raw DDL di luar `schema.prisma` (`DB-01`)**:
  Karena Prisma belum mendukung expression index dan `CHECK` constraint secara deklaratif, migrasi dibuat memakai `prisma migrate dev --create-only`, lalu ditambah SQL mentah untuk `uq_users_username_lower` (`LOWER(username)`), `ck_users_role`, `ck_wallets_balance` (`balance >= 0`), `ck_transactions_type`, `ck_transactions_amount` (`amount > 0`), dan `ck_transactions_type_wallets`.
  Seluruh 7 constraint telah dibuktikan langsung di PostgreSQL 17 menolak input ilegal (`23514` check violation dan `23505` unique violation), dan `prisma migrate deploy` teruji bersih pada database kosong.
- **Alasan penguncian versi tool & serialisasi**:
  - Prisma dikunci di **`7.10.1`** + `@prisma/adapter-pg` agar tidak terkena perubahan API breaking dari Prisma 8 RC.
  - TypeScript backend dikunci di **`~6.0`** untuk menjaga kompatibilitas `typescript-eslint` (`< 6.1.0`).
  - Kolom uang `BIGINT` (`bigint` di JavaScript) dikonversi eksplisit melalui `Number(...)` di layer DTO karena `JSON.stringify` menolak tipe `bigint`.
- **Catatan environment pengembangan**:
  - `backend/.env.example` memakai host `localhost:5432` untuk `npm run dev` lokal, sedangkan `.env.example` root memakai host `db:5432` untuk jaringan container Docker Compose.
  - Endpoint tidak dikenal dikembalikan seragam sebagai `404 NOT_FOUND` dengan format RFC 9457 `ProblemDetails` (perlu dicatat atau disinkronkan singkat ke `api-contract.md` Bagian 7).

---

## 3. Peta Penempatan Diagram di `docs/ARSITEKTUR.pdf`

Agar tidak tertukar dengan diagram rencana skala saat menyusun Bab 2 sampai Bab 9 PDF:

| Bab PDF | Sumber File di `project/docs/diagrams/` | Catatan Penting |
|---|---|---|
| Bab 2 (Diagram Arsitektur Sistem) | `architecture/docker_architecture.png` | Menggambarkan sistem Docker Compose nyata (`Browser -> Nginx web:3000 -> Express 5 + Prisma 7 api:8080 -> PostgreSQL 17 db:5432 + Redis opsional`) |
| Bab 3 (Flow & Sequence Diagram) | `Flow_Diagram.pdf` | Nama file case-sensitive (`Flow_Diagram.pdf`); tambahkan catatan kaki kecil bahwa implementasi final memakai `FOR NO KEY UPDATE` untuk mencegah deadlock upgrade dari FK `FOR KEY SHARE` |
| Bab 4 (Desain Data / ERD) | `erd.png` & `data-design.md` | Mencakup `sender_balance_after`, `receiver_balance_after`, 5 `CHECK`, `LOWER(username)`, serta 3 index riwayat |
| Bab 5 (Kontrak API) | `../api/api-contract.md` | Endpoint `E1` sampai `E10`, format `ProblemDetails` RFC 9457, dan header `Idempotency-Key` / `Idempotent-Replayed` |
| Bab 6 (Alasan Tech Stack) | `../adr/ADR-001` .. `ADR-005` | Ringkas poin dari kelima ADR ke tabel alasan tech stack |
| Bab 9 (Rencana Skala 100x) | `architecture/azure_diagram.png` | Ilustrasi arsitektur cloud skala 100x (multi-instance API + Container Apps, PgBouncer, Managed Redis, Front Door CDN) |

---

## 4. Checklist Bahan yang Masih Menunggu Tugas Lain Selesai

Sebelum `DOC-01` (`docs/ARSITEKTUR.pdf`) difinalisasi di akhir proyek, tinggal melengkapi item berikut:
- [ ] Daftar **Nama Lengkap** dan **NIM** kelima anggota tim untuk Bab 1 & `README.md`.
- [ ] Output dan screenshot `npm test` (Vitest + Supertest + Testcontainers PostgreSQL 17 untuk `T-01` s.d. `T-17` dari `TEST-01` / `TEST-02`) beserta verifikasi 5x berturut-turut tanpa flaky.
- [ ] Bukti `docker compose up --build` full stack berjalan (`OPS-01`) dan status lulus GitHub Actions CI.
- [ ] Pembaruan daftar keterbatasan sistem (Bab 8) bila ada tambahan bonus dari `BON-01` (misalnya rate limiter Redis vs in-memory atau cache idempotency Redis).
