# Plan: pdf-editor-plan

> Created: 2026-05-28 19:57:21
> **Status**: Draft

## Objective

Membuat aplikasi PDF editor online seperti Sejda menggunakan PHP dan MySQL

## Scope

**In Scope:**
-

**Out of Scope:**
-

## Context

User ingin membuat aplikasi web seperti Sejda.com (PDF editor) dengan backend PHP dan MySQL. Ini perlu direncanakan dulu: arsitektur, stack teknologi, fitur MVP, database schema, dan alur kerja. Proyek berada di C:/laragon/www/freepdfeditor. User ingin cara termudah dan tercepat.

## Acceptance Criteria

Rencana lengkap yang mencakup: arsitektur sistem, stack teknologi (tools PDF processing untuk PHP), fitur MVP, database schema, struktur direktori, dan urutan implementasi.

## Approach

### 1. Arsitektur Sistem

```
[Browser] <-> [PHP (Laravel/Plain)] <-> [MySQL] <-> [Storage]
                            |
                     [PDF Processing]
                     - Ghostscript (render/convert)
                     - QPDF (compress/repair)
                     - PDFtk (merge/split/stamp)
                     - ImageMagick (PDF <-> images)
```

### 2. Stack Teknologi

| Layer | Teknologi | Alasan |
|-------|-----------|--------|
| Frontend | Bootstrap 5 + vanilla JS | Cepat, ringan, tidak perlu build tool |
| Backend | PHP 8+ (Native OOP atau Laravel) | Permintaan user |
| Database | MySQL 8 | Permintaan user |
| PDF Tools | Ghostscript + QPDF + PDFtk | Mature, CLI, mudah dipanggil dari PHP via `exec()` |
| PDF PHP | FPDI + TCPDF | Manipulasi PDF native PHP tanpa CLI |
| Queue | MySQL-based queue (simple) | Hindari timeout pada proses berat |
| Storage | Local filesystem `storage/` | Sederhana untuk tahap awal |

### 3. Tools PDF Processing untuk PHP

| Tool | Fungsi | Install di Laragon |
|------|--------|-------------------|
| **Ghostscript** | Render PDF ke image, kompresi, konversi | `gs` — sudah include di Laragon? |
| **QPDF** | Linearize, encrypt, decrypt, optimize | Download qpdf.exe |
| **PDFtk** | Merge, split, rotate, stamp, fill forms | Download pdftk.exe |
| **ImageMagick** | PDF ke JPG/PNG, gambar ke PDF | `convert` command |
| **FPDI + TCPDF** | Import halaman PDF, buat PDF baru | Via Composer |

### 4. Fitur MVP (Prioritas Tertinggi)

1. **Upload PDF** + preview halaman pertama
2. **Merge PDF** — gabung multiple PDF
3. **Split PDF** — pisahkan halaman tertentu
4. **Extract Pages** — ambil halaman tertentu
5. **Compress PDF** — kecilkan ukuran file (via Ghostscript)
6. **PDF to Images** — konversi per halaman ke JPG/PNG
7. **Download hasil** — single file atau ZIP

### 5. Database Schema

```sql
-- users (opsional untuk MVP, bisa skip dulu)
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) UNIQUE,
    password_hash VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- files
CREATE TABLE files (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NULL,
    original_name VARCHAR(255),
    stored_name VARCHAR(255),
    file_path VARCHAR(500),
    file_size BIGINT,
    mime_type VARCHAR(100),
    status ENUM('pending','processing','done','failed') DEFAULT 'pending',
    session_id VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE SET NULL
);

-- jobs (queue sederhana)
CREATE TABLE jobs (
    id INT AUTO_INCREMENT PRIMARY KEY,
    file_id INT NOT NULL,
    type ENUM('merge','split','compress','convert','extract','rotate'),
    parameters JSON,
    status ENUM('queued','processing','done','failed') DEFAULT 'queued',
    output_path VARCHAR(500),
    error_message TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (file_id) REFERENCES files(id) ON DELETE CASCADE
);
```

### 6. Struktur Direktori

```
/public          - Entry point (index.php), assets (CSS/JS)
/src             - PHP source code
  /Controllers   - Request handlers
  /Models        - Database models
  /Services      - PDF processing logic
  /Helpers       - Utility functions
/storage         - File storage
  /uploads       - Original uploaded PDFs
  /processed     - Hasil processing
  /temp          - Temporary files
/templates       - HTML views
/migrations      - SQL migration files
```

### 7. Alur Kerja (User Flow)

1. User upload PDF via form drag-drop
2. PHP simpan file + metadata ke MySQL
3. User pilih operasi (merge/split/compress/dll)
4. PHP panggil tool CLI (gs/qpdf/pdftk) dengan parameter
5. Tool proses file, output ke storage/processed/
6. PHP update status job di database
7. User download hasil

### 8. Alternatif Framework

| Opsi | Pro | Kontra |
|------|-----|--------|
| **Native PHP** | Tanpa dependency, ringan, kontrol penuh | Lebih banyak boilerplate |
| **Laravel** | Queue built-in, Eloquent, Blade, cepat开发 | Heavy untuk project kecil |
| **Slim Framework** | Ringan, routing clean, cocok API | Tidak ada queue/ORM built-in |

**Rekomendasi untuk termudah+tercepat: Native PHP dengan struktur rapi** — atau Laravel jika user sudah familiar.

## Tasks

| # | Task | Files | Status |
|---|------|-------|--------|
| 1 | Setup lingkungan & install tools PDF | - | pending |
| 2 | Buat struktur direktori & konfigurasi | - | pending |
| 3 | Buat database & migration SQL | - | pending |
| 4 | Implementasi upload file | - | pending |
| 5 | Implementasi merge PDF | - | pending |
| 6 | Implementasi split PDF | - | pending |
| 7 | Implementasi compress PDF | - | pending |
| 8 | Implementasi PDF to Images | - | pending |
| 9 | Implementasi download hasil | - | pending |
| 10 | Frontend UI (Bootstrap) | - | pending |

## Risks & Mitigations

| Risk | Mitigasi |
|------|----------|
| File besar menyebabkan timeout | Proses sync, set max_execution_time, atau queue async |
| Tool CLI tidak terinstall | Deteksi dependency di awal, beri pesan error jelas |
| Keamanan file upload | Validasi MIME, rename file, simpan di luar public |
| Memory limit PHP habis | Proses chunked, set memory_limit tinggi |
| Ghostscript dan QPDF butuh install di Windows/Laragon | Sediakan panduan install + fallback FPDI untuk fitur dasar |

## Verification

- [ ] All tasks completed
- [ ] Tests pass
- [ ] Edge cases handled
