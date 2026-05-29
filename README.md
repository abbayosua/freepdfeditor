<div align="center">
  <img src="https://raw.githubusercontent.com/abbayosua/freepdfeditor/main/public/favicon.svg" width="80" alt="FreePDFEditor logo"/>
  <h1>FreePDFEditor</h1>
  <p><strong>Edit, timpa, dan kelola PDF langsung di browser — gratis, tanpa upload.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License"/>
    <img src="https://img.shields.io/badge/stack-Vanilla%20JS%20%7C%20Tailwind%20%7C%20PDF.js%20%7C%20pdf--lib-brightgreen" alt="Tech Stack"/>
    <img src="https://img.shields.io/badge/status-stable-success" alt="Status"/>
  </p>

  <br>
  <a href="#fitur">Fitur</a> •
  <a href="#demo">Demo</a> •
  <a href="#cara-pakai">Cara Pakai</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#development">Development</a>
</div>

<br>

---

## ✨ Fitur

| Fitur | Keterangan |
|-------|-----------|
| **📝 Edit Teks** | Klik 2x teks di preview PDF untuk mengubah konten. Font, size, alignment bisa diatur. |
| **⬜ Whiteout** | Mode khusus untuk menutup area teks dengan kotak putih — sempurna untuk menimpa informasi lama. |
| **↕️ Drag Teks** | Di Select mode, klik & drag teks untuk memindah posisinya. |
| **📑 Thumbnail Sidebar** | Preview mini tiap halaman di sidebar. Klik untuk navigasi, drag untuk reorder. |
| **➕ Halaman** | Tambah halaman kosong, duplikasi halaman, atau hapus halaman. |
| **↩️ Undo / Redo** | `Ctrl+Z` / `Ctrl+Y` — riwayat 50 langkah untuk whiteout, teks, halaman. |
| **🖱️ Context Menu** | Klik kanan pada whiteout, teks, atau halaman → langsung hapus. |
| **⌨️ Shortcuts** | `V` Select, `T` Text, `W` Whiteout, `Ctrl+Z` Undo, `Ctrl+Y` Redo. |
| **🔒 Privasi 100%** | Semua proses di browser. File PDF **tidak pernah** diupload ke server. |
| **📥 Download** | Hasil editan bisa langsung di-download sebagai PDF baru. |

---

## 🚀 Demo

Akses langsung: **http://157.15.40.90/freepdfeditor/public/**

Atau buka file `public/index.html` di browser — karena murni client-side, tidak butuh server khusus.

---

## 🎯 Cara Pakai

### 1. Upload PDF
Drag & drop file PDF ke area upload, atau klik tombol "Select File".

### 2. Pilih Tool
| Tool | Shortcut | Fungsi |
|------|----------|--------|
| **Select** | `V` | Pilih & drag teks untuk dipindah |
| **Text** | `T` | Klik di area kosong untuk buat teks baru |
| **Whiteout** | `W` | Drag untuk tutup area dengan kotak putih |

### 3. Edit
- **Edit teks**: Double-click pada teks, lalu ketik perubahan.
- **Pindah teks**: Di Select mode, drag teks ke posisi baru.
- **Whiteout**: Aktifkan Whiteout tool, drag area yang ingin ditutup.
- **Hapus**: Klik kanan pada teks/whiteout/halaman → Delete.

### 4. Download
Klik **Save PDF** — file hasil editan akan terdownload otomatis.

---

## 🛠 Tech Stack

| Teknologi | Kegunaan |
|-----------|----------|
| [Vanilla JS](https://developer.mozilla.org/en-US/docs/Web/JavaScript) | Tanpa framework — ringan, cepat |
| [Tailwind CSS](https://tailwindcss.com/) | Styling via CDN — zero build |
| [PDF.js](https://mozilla.github.io/pdf.js/) | Render preview halaman + text layer |
| [pdf-lib](https://pdf-lib.js.org/) | Manipulasi PDF — whiteout, teks, halaman |
| [Phosphor Icons](https://phosphoricons.com/) | Icon set |

Semua library di-load via CDN — **tidak perlu npm install, build, atau server**.

---

## 📂 Struktur Proyek

```
freepdfeditor/
├── public/
│   └── index.html        # Aplikasi utama (single file)
└── .omo/
    └── plans/             # Catatan perencanaan fitur
```

---

## 💻 Development

Proyek ini 100% client-side. Cukup clone dan buka di browser:

```bash
git clone https://github.com/abbayosua/freepdfeditor.git
cd freepdfeditor
# Buka public/index.html di browser
```

Atau via Laragon:
```
http://157.15.40.90/freepdfeditor/public/
```

### Ingin berkontribusi?
Fitur yang bisa dikembangkan selanjutnya:
- Merge PDF
- Split PDF
- Compress PDF (via Ghostscript backend)
- Dark mode toggle
- Mobile responsive

---

## 📄 Lisensi

MIT © [abbayosua](https://github.com/abbayosua)

---

<div align="center">
  <sub>Dibuat dengan ❤️. File PDF kamu tetap aman — tidak ada yang diupload kemana-mana.</sub>
</div>
