# 🏦 Abadi Lestari Mandiri
### Aplikasi Manajemen Koperasi Simpan Pinjam

[![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-222?logo=github)](https://pages.github.com)
[![Firebase](https://img.shields.io/badge/Database-Firebase%20Firestore-orange?logo=firebase)](https://firebase.google.com)
[![jsPDF](https://img.shields.io/badge/PDF-jsPDF%20%2B%20html2canvas-red)](https://github.com/parallax/jsPDF)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)

> Aplikasi web koperasi harian berbasis HTML5. Tidak perlu instalasi — buka langsung di browser.

---

## 🌐 Akses Aplikasi

```
https://<username>.github.io/<nama-repo>/
```

---

## 📱 Fitur Lengkap

### 🏠 Beranda
- Dashboard statistik real-time: Total Anggota, Berjalan, Macet, Lunas
- Ringkasan Modal Pokok & Modal + Bunga
- Angsuran terkumpul hari ini & bulan ini
- Daftar pinjaman terbaru
- Notifikasi otomatis Tutup Buku (muncul tiap tanggal 1–3)

### 👥 Anggota
- Tambah, edit, hapus anggota
- **Status bebas input** — chip cepat (Aktif, Tidak Aktif, Calon, Keluar, Macet) atau ketik sendiri
- **Cek nama duplikat real-time** dengan debounce 350ms:
  - ❌ Nama sama persis → tombol Simpan di-disable otomatis
  - ⚠️ Nama mirip → peringatan kuning, bisa tetap lanjut
  - ✅ Nama bersih → border hijau

### 💳 Pinjaman
**Rumus Angsuran:**
```
Total = Pokok + (Pokok × Bunga%)
Angsuran = Total ÷ Tenor
```
*Contoh: Rp500.000 × 20% = Rp100.000 → Total Rp600.000 ÷ 24 hari = Rp25.000/hari*

**Potongan Pencairan:**
```
Dana Cair = Pokok − 5% Admin − 5% Tabungan
```

- Kalkulator angsuran real-time sebelum simpan
- Tempo: Harian / Mingguan / Bulanan
- Tenor & bunga bebas input
- Progress bar visual per pinjaman
- Tombol **📄 Draft Tagihan** di setiap data pinjaman

### 💵 Angsuran
- Pilih anggota → tampil semua tagihan aktif
- Bayar angsuran (jumlah bebas)
- Riwayat 5 pembayaran terakhir
- Status otomatis → **Lunas** saat sisa = 0
- Tombol **📄 Draft Tagihan** di tab angsuran

### 📄 Draft Tagihan (PDF)
- Kop surat: **Abadi Lestari Mandiri — Koperasi Simpan Pinjam**
- Data peminjam, rincian pinjaman, potongan pencairan
- Status saat ini: angsuran ke-, progress bar, sisa utang
- Riwayat 5 pembayaran terakhir
- Kolom tanda tangan Petugas & Peminjam
- **🖨️ Print / Simpan PDF** → langsung generate file `.pdf` via **jsPDF + html2canvas**
- **📋 Salin Teks** → format teks untuk WhatsApp/SMS

### 📈 Laporan
Filter cepat:
| Tombol | Periode |
|--------|---------|
| 📅 Hari Ini | Tanggal hari ini |
| 📆 Minggu Ini | Senin s/d hari ini |
| 🗓️ Bulan Ini | Awal bulan s/d hari ini |
| ⬅️ Bulan Lalu | Seluruh bulan kemarin |
| 📊 Tahun Ini | 1 Jan s/d hari ini |
| 📉 Tahun Lalu | Seluruh tahun kemarin |
| 🔍 Semua | Semua data |

Isi laporan:
- Ringkasan: total pinjaman, bunga, admin, tabungan, terkumpul
- Tabel detail pinjaman
- Riwayat semua pembayaran
- Arsip tutup buku (klik untuk lihat detail)

### 📋 Profil
Tabel semua anggota: Nama, Status, Tgl Pinjaman, Pinjaman, Sisa Utang, Tabungan, Sisa Tenor

**📒 Tutup Buku Bulanan:**
- Preview data sebelum konfirmasi
- Snapshot keuangan tersimpan permanen
- Notifikasi otomatis awal bulan
- Riwayat tutup buku bisa dilihat di Laporan

### 🔍 Audit Keuangan
- Filter periode (termasuk bulan lalu & tahun lalu)
- **⚠️ Temuan Audit** — deteksi anomali otomatis (orphan, status salah, sisa negatif, duplikat, rasio macet ≥30%)
- **💰 Arus Kas** — kas masuk vs keluar vs saldo bersih
- **📋 Posisi Piutang** — total sisa utang + rasio macet
- **📊 Statistik Pinjaman** — efektivitas penagihan %
- **🏦 Posisi Tabungan** — total & rata-rata
- **👥 Rincian per Anggota** — tabel progress per orang
- **🎯 Analisis Risiko** — badge 🟢/🟠/🔴 + peringatan tertinggal
- **📜 Audit Trail** — log semua transaksi kronologis

---

## 🗂️ Struktur File

```
abadi-lestari-mandiri/
├── index.html      ← Seluruh aplikasi (HTML + CSS + JS, ~124KB)
├── README.md       ← Dokumentasi ini
└── .gitignore      ← Abaikan file sistem
```

---

## 💾 Penyimpanan Data

| Layer | Keterangan |
|-------|-----------|
| **localStorage** | Otomatis, offline, tersimpan di browser |
| **Firebase Firestore** | Cloud sync — sudah terkonfigurasi |

Key localStorage: `kop_anggota`, `kop_pinjaman`, `kop_angsuran`, `kop_tutupbuku`

---

## 🔥 Konfigurasi Firebase (Sudah Terpasang)

Firebase project **koperasiku-cf162** sudah dikonfigurasi di `index.html`:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSyB5uzopGzDGJAqEtB0Mbhk7U0KwAXkUI_Q",
  authDomain: "koperasiku-cf162.firebaseapp.com",
  projectId: "koperasiku-cf162",
  storageBucket: "koperasiku-cf162.firebasestorage.app",
  messagingSenderId: "592308759390",
  appId: "1:592308759390:web:fd34dac54a3b5718fefdcf",
  measurementId: "G-B572C0V91J"
};
```

Pastikan Firestore sudah aktif di Firebase Console dengan rules:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

---

## 🚀 Deploy ke GitHub Pages

### Cara Upload (Tanpa Terminal)
1. Buka [github.com](https://github.com) → Login → **New repository**
2. Nama repo (misal: `koperasi-abadi`) → **Public** → **Create**
3. Klik **"uploading an existing file"**
4. Drag & drop: `index.html`, `README.md`, `.gitignore`
5. Klik **Commit changes**
6. Klik **Settings** → **Pages** → Source: branch `main`, folder `/(root)` → **Save**
7. Tunggu 1–2 menit → link muncul ✅

### Cara Update (Setelah Edit)
Upload ulang `index.html` → Commit → GitHub Pages otomatis update.

---

## 📦 Library Eksternal

| Library | Versi | CDN | Fungsi |
|---------|-------|-----|--------|
| **html2canvas** | 1.4.1 | Cloudflare | Render HTML → gambar |
| **jsPDF** | 2.5.1 | Cloudflare | Gambar → file PDF |
| **Firebase SDK** | 10.12.0 | gstatic.com | Database cloud |
| **Plus Jakarta Sans** | — | Google Fonts | Font utama |
| **JetBrains Mono** | — | Google Fonts | Font angka/kode |

---

## 🛠️ Teknologi

- **HTML5** — Struktur
- **CSS3** — Flexbox, Grid, animasi, custom properties
- **Vanilla JavaScript** — Logika (ES6+, tanpa framework)
- **Firebase Firestore** — Database cloud
- **localStorage** — Penyimpanan offline

**Tidak menggunakan:** React, Vue, Node.js, npm, webpack, atau build tool apapun.

---

## ⌨️ Alur Kerja Normal

```
1. Daftarkan Anggota
   Tab Anggota → "+ Tambah" → isi data → Simpan

2. Buat Pinjaman
   Tab Pinjaman → "+ Pinjaman" → pilih anggota →
   isi nominal, bunga, tempo, tenor → lihat simulasi → Simpan

3. Bayar Angsuran
   Tab Angsuran → pilih anggota → "💵 Bayar" →
   isi tanggal & jumlah → Bayar

4. Cetak Tagihan PDF
   Tab Pinjaman/Angsuran → "📄 Draft Tagihan" →
   "🖨️ Print / Simpan PDF" → file .pdf terunduh

5. Lihat Laporan Bulanan
   Tab Laporan → klik "🗓️ Bulan Ini" → lihat ringkasan

6. Tutup Buku (awal bulan)
   Tab Profil → "📒 Tutup Buku" → review data → Konfirmasi

7. Audit Keuangan
   Tab Audit → pilih periode → "🔍 Generate Audit"
```

---

## 🙋 FAQ

**Q: Data hilang kalau browser di-clear?**
A: Data localStorage hilang jika cache browser dihapus. Firebase Firestore menjaga data permanen di cloud.

**Q: Bisa dipakai offline?**
A: Ya. Semua fitur bekerja offline via localStorage. Firebase sync saat ada koneksi.

**Q: Bisa diakses dari HP?**
A: Ya, dioptimalkan untuk mobile (max-width 480px), tab bar fixed di bawah.

**Q: PDF kosong saat disimpan?**
A: Pastikan koneksi internet ada (untuk load library jsPDF dari CDN). Tunggu 3–5 detik setelah halaman terbuka sebelum klik Print PDF.

**Q: Bisa multi-user?**
A: Bisa via Firebase Firestore — semua user melihat data yang sama secara real-time.

---

## 📝 Lisensi

MIT License — bebas digunakan, dimodifikasi, dan didistribusikan.

---

<div align="center">
  <b>Abadi Lestari Mandiri</b> — Koperasi Simpan Pinjam<br>
  Dibangun dengan ❤️ menggunakan HTML5 + Firebase
</div>
