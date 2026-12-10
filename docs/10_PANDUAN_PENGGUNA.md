# 10. Panduan Pengguna — Penginputan Data & Penjelasan Fitur
## Enterprise Document Management System (EDMS)

| Item | Keterangan |
|---|---|
| Versi | 1.0 |
| Berlaku untuk | Aplikasi EDMS versi prototipe saat ini (React + backend Postgres/Vercel atau PHP/MySQL cPanel) |
| Pembaca | Seluruh pengguna akhir: Requester, Drafter, Reviewer, Approver, Document Controller, Ratifier, Function Head, Compliance Admin, System Administrator, Auditor, Viewer |

> Dokumen ini menjelaskan **apa yang benar-benar ada di aplikasi saat ini**: setiap menu, setiap kolom isian, dan urutan klik. Untuk SOP per peran yang lebih umum (termasuk fitur roadmap), lihat [`08_TASK_INSTRUCTION.md`](08_TASK_INSTRUCTION.md).

---

## Daftar Isi

1. [Mengenal Tampilan EDMS](#1-mengenal-tampilan-edms)
2. [Masuk & Memilih Pengguna/Peran](#2-masuk--memilih-penggunaperan)
3. [Istilah & Kode Penting](#3-istilah--kode-penting)
4. [Penjelasan Fitur per Menu](#4-penjelasan-fitur-per-menu)
5. [Panduan Penginputan (Langkah demi Langkah)](#5-panduan-penginputan-langkah-demi-langkah)
6. [Matriks Hak Akses per Peran](#6-matriks-hak-akses-per-peran)
7. [Skenario Lengkap: Dari Permintaan sampai Dokumen Resmi](#7-skenario-lengkap-dari-permintaan-sampai-dokumen-resmi)
8. [Batasan Versi Saat Ini & Tips](#8-batasan-versi-saat-ini--tips)
9. [Tanya Jawab (FAQ)](#9-tanya-jawab-faq)

---

## 1. Mengenal Tampilan EDMS

Layar EDMS terdiri dari tiga bagian:

| Bagian | Letak | Isi |
|---|---|---|
| **Sidebar (menu)** | Kiri | Daftar menu dikelompokkan per domain: Analytics, Document Repository, Document Lifecycle, Records Management, Governance & Compliance, Search & AI, Collaboration, Operasional. Menu bertanda **ROADMAP** belum aktif. |
| **Topbar** | Atas | Kotak **pencarian cepat**, ikon **lonceng notifikasi**, dan **pemilih pengguna/peran** (nama Anda + peran aktif). |
| **Area kerja** | Tengah | Isi halaman yang sedang dibuka. |

Di bagian paling atas bisa muncul **banner kuning "Prototipe demo"**. Banner ini hanya pengingat bahwa aplikasi masih versi prototipe; klik **✕** untuk menutupnya.

---

## 2. Masuk & Memilih Pengguna/Peran

### 2.1 Login (jika diaktifkan)
Jika administrator mengaktifkan password aplikasi, Anda akan melihat layar **EDMS — Masuk**.
1. Ketik password yang diberikan administrator pada kolom **Password**.
2. Klik **Masuk**.
3. Jika muncul pesan *"Gagal masuk"*, periksa kembali password. Jika muncul *"Tidak dapat menghubungi server"*, periksa koneksi internet atau hubungi admin.

### 2.2 Memilih Pengguna & Peran Aktif
Hak akses di EDMS ditentukan oleh **peran aktif**, bukan hanya nama pengguna. Satu pengguna bisa memiliki lebih dari satu peran (mis. Rangga = Requester + Drafter).

1. Klik **nama Anda** di pojok kanan atas.
2. Di bagian **Ganti Pengguna**, pilih nama Anda (hanya pengguna berstatus *Aktif* yang muncul).
3. Di bagian **Peran Aktif**, pilih peran yang akan dipakai untuk pekerjaan saat ini.
4. Nama dan peran yang tampil di topbar kini berubah. Semua aksi Anda (membuat dokumen, mengubah status, dll.) tercatat di Audit Trail atas nama pengguna tersebut.

> **Penting:** Jika tombol aksi berwarna abu-abu (tidak bisa diklik) atau muncul pesan *"Peran aktif Anda tidak berwenang…"*, artinya peran aktif Anda tidak punya hak untuk aksi itu. Ganti ke peran yang sesuai (lihat [Bagian 6](#6-matriks-hak-akses-per-peran)).

---

## 3. Istilah & Kode Penting

### 3.1 Jenis Dokumen & Kode Jenis
| Jenis Dokumen | Kode | Kegunaan umum |
|---|---|---|
| Kebijakan | `KBJ` | Pernyataan arah & komitmen organisasi |
| Manual | `MAN` | Pedoman sistem manajemen secara menyeluruh |
| SOP | `SOP` | Prosedur standar lintas aktivitas |
| Work Instruction | `WI` | Instruksi kerja rinci untuk satu tugas |
| Formulir | `FRM` | Template isian/rekaman |

### 3.2 Penomoran Dokumen Otomatis
Nomor dokumen dibuat **otomatis oleh sistem** — Anda tidak perlu (dan tidak bisa) mengetiknya sendiri.

Format: **`JENIS-FUNGSI-NNN`**

Contoh: `SOP-QA-003` = SOP ke-3 milik fungsi Quality Assurance; `WI-HSSE-001` = Work Instruction pertama milik HSSE.

- `JENIS` = kode jenis dokumen (tabel 3.1)
- `FUNGSI` = kode fungsi/departemen (huruf besar), mis. `QA`, `HSSE`, `INFOSEC`, `HC`, `LEGAL`, `FINANCE`, `PROCUREMENT`, `IT`, `ENGINEERING`, `OPS`
- `NNN` = nomor urut 3 digit, lanjut dari nomor terbesar yang sudah ada untuk kombinasi jenis + fungsi yang sama

### 3.3 Nomor Permintaan Penyusunan
Format: **`REQ-YYYY-NNN`**, mis. `REQ-2026-004`. Nomor urut diulang dari 001 setiap tahun.

### 3.4 Status Dokumen (Siklus Hidup)
```
Draft  →  Review  →  Approval  →  Released  →  Obsolete
```
| Status | Arti |
|---|---|
| **Draft** | Dokumen sedang disusun |
| **Review** | Sedang ditinjau Reviewer |
| **Approval** | Menunggu persetujuan Approver |
| **Released** | Dokumen resmi & berlaku |
| **Obsolete** | Dokumen sudah tidak dipakai/digantikan |

### 3.5 Status Validitas
Diatur otomatis mengikuti status dokumen:
| Validitas | Kapan |
|---|---|
| **Belum Berlaku** | Saat Draft, Review, Approval |
| **Berlaku** | Saat Released |
| **Tidak Berlaku** | Saat Obsolete |
| **Kadaluarsa** | Dokumen yang masa berlakunya habis (data contoh/impor) |

### 3.6 Level Klasifikasi Keamanan
| Level | Penggunaan | Ikon gembok |
|---|---|---|
| `public` | Boleh dibaca publik | – |
| `internal` | Hanya untuk internal organisasi (default) | – |
| `restricted` | Terbatas pada fungsi/kelompok tertentu | 🔒 |
| `confidential` | Rahasia | 🔒 |
| `secret` | Sangat rahasia | 🔒 |
| `top_secret` | Paling rahasia | 🔒 |

Pilih level **serendah mungkin yang masih aman**. Jika ragu, gunakan `internal` lalu konsultasikan dengan Document Controller.

### 3.7 Versi & Revisi
- Dokumen baru dimulai dari **versi 0.1, Revisi 0**.
- Saat dokumen dirilis (Released), versi menjadi **1.0**, nomor revisi bertambah 1, dan **Tanggal Efektif** terisi tanggal hari itu.
- Setiap perubahan status otomatis menambah satu baris di **Riwayat Revisi**.

---

## 4. Penjelasan Fitur per Menu

### 4.1 Dashboard (`Analytics → Dashboard`)
Halaman ringkasan yang muncul pertama kali.
- **4 kartu angka:** Total Dokumen, Penyusunan Berjalan (permintaan yang belum selesai), Mendekati Review (dokumen Released yang tanggal review-nya akan datang), Pengguna Aktif.
- **Dokumen per Status:** jumlah dokumen di tiap status.
- **Dokumen per Fungsi:** grafik batang jumlah dokumen tiap fungsi/departemen.
- **Aktivitas Terbaru:** 6 kejadian terakhir dari Audit Trail (klik *Lihat semua* untuk membuka Audit Trail).
- **Dokumen Mendekati Review:** 5 dokumen terdekat jadwal review-nya; klik judul untuk membuka detail.

### 4.2 Register Dokumen (`Document Repository → Register Dokumen`)
Daftar induk seluruh dokumen lintas fungsi.
- **Kolom tabel:** Kode, Judul, Fungsi, Standar, Klasifikasi, Status, Validitas, Versi.
- **6 filter** yang dapat dikombinasikan:
  1. **Cari kata kunci** — mencari di judul, kode, dan kata kunci dokumen
  2. **Status**
  3. **Fungsi**
  4. **Jenis**
  5. **Standar**
  6. **Klasifikasi**
- Judul halaman menampilkan *"X dari Y dokumen"* sesuai filter.
- Tombol **+ Dokumen Baru** untuk menambah dokumen (lihat [5.2](#52-membuat-dokumen-baru-langsung-di-register)).
- Klik **judul** untuk membuka **Detail Dokumen**.

### 4.3 Detail Dokumen
Dibuka dengan mengklik judul dokumen di Register, Papan Approval, Dashboard, atau notifikasi.
- **Header:** judul, kode, fungsi, versi, nomor revisi, dan tombol aksi status (**Majukan ke …** atau **Nyatakan Obsolete**).
- **Kartu Konten:** badge status, validitas, klasifikasi, standar terkait, isi dokumen, dan kata kunci (`#kata`).
- **Riwayat Revisi:** setiap revisi dengan versi, status, catatan, editor, dan tanggal.
- **Metadata:** Pemilik, Jenis, Tanggal Efektif, Tanggal Review, Kedaluwarsa, Dibuat, Diperbarui.
- **Asal Penyusunan:** muncul jika dokumen terbit dari menu Tracking; tombol **Lihat Proyek Penyusunan** membawa Anda ke proyek asalnya.

### 4.4 Papan Approval (`Document Lifecycle → Papan Approval`)
Tampilan **Kanban** 5 kolom: Draft, Review, Approval, Released, Obsolete. Angka di pojok kolom = jumlah dokumen.
- Tiap kartu menampilkan judul, kode, dan klasifikasi.
- Tombol di bawah kartu (mis. **Review →**) memindahkan dokumen ke kolom berikutnya — aktif hanya jika peran Anda berwenang.
- Cocok untuk Reviewer/Approver/Controller yang ingin melihat antrean kerja sekaligus.

### 4.5 Tracking Penyusunan Dokumen (`Document Lifecycle → Tracking Penyusunan Dokumen`)
Mengelola proses **pembuatan dokumen resmi melalui rapat pembahasan**, dalam 8 tahap:

| # | Tahap | Yang dilakukan | Syarat lanjut |
|---|---|---|---|
| 1 | **Permintaan** | Requester mengajukan kebutuhan dokumen | – |
| 2 | **Undangan Rapat** | Drafter menjadwalkan rapat pembahasan | – |
| 3 | **Rapat Pembahasan** | Mencatat sesi rapat (anggaran, peserta, bukti) | Minimal **1 sesi rapat** tercatat |
| 4 | **Bukti Notulen** | Memastikan notulen ada | Minimal 1 sesi dengan **Bukti notulen** dicentang |
| 5 | **Daftar Hadir & TTD** | Memastikan tanda tangan kehadiran | Minimal 1 sesi dengan **Tanda tangan kehadiran lengkap** dicentang |
| 6 | **Finalisasi** | Menulis konten final dokumen | – |
| 7 | **Pengesahan** | Ratifier memverifikasi & mengesahkan | – |
| 8 | **Register Utama** | Dokumen otomatis terbit di Register sebagai **Released v1.0** dengan nomor otomatis | Selesai |

- **Halaman daftar** menampilkan kartu tiap permintaan dengan nomor `REQ-…`, fungsi, pemohon, **progress bar**, dan tahap saat ini (*Tahap X/8*).
- **Halaman detail** menampilkan stepper 8 tahap (✔ = selesai, biru = tahap berjalan), standar & klasifikasi, panel kerja sesuai tahap, dan kartu **Ringkasan** (Nomor, Jenis, Pemohon, Diajukan, Diperbarui, jumlah Sesi Rapat).

### 4.6 Reporting & KPI (`Operasional → Reporting & KPI`)
- Rekap jumlah dokumen **per Jenis**, **per Status**, dan **per Standar**.
- Tombol **Ekspor CSV** mengunduh seluruh Register Dokumen menjadi file `edms-register-dokumen-YYYY-MM-DD.csv` (kolom: Kode, Judul, Jenis, Fungsi, Standar, Klasifikasi, Status, Validitas, Versi, Tanggal Efektif). File dapat dibuka di Excel/Google Sheets untuk keperluan audit.

### 4.7 Manajemen Pengguna & Hak Akses (`Operasional → Manajemen Pengguna & Hak Akses`)
- Tabel seluruh pengguna: Nama, Email, Fungsi, Peran, Status (Aktif/Nonaktif).
- Khusus **System Administrator**: tombol **+ Pengguna Baru** dan tombol **Nonaktifkan/Aktifkan** per pengguna.

### 4.8 Master Data (`Operasional → Master Data`)
- **Fungsi / Departemen:** daftar fungsi beserta kodenya.
- **Daftar Standar:** daftar standar (ISO 9001, 14001, 45001, 27001, 22301, 37001, 31000, 15489, SMK3, dll.) beserta kodenya.
- Khusus **System Administrator**: form tambah fungsi dan tambah standar. Peran lain hanya dapat melihat.

### 4.9 Audit Trail (`Operasional → Audit Trail`)
Catatan **append-only** (tidak bisa diubah/dihapus) seluruh aktivitas.
- Kolom: Waktu, Aktor, Aksi, Entitas, Keterangan.
- Filter: kotak **Cari aktor atau keterangan** dan pilihan **Aksi** (Login, Buat, Perubahan Status, Hapus, Pulihkan, Perubahan Master Data, Lihat, Ekspor).
- Menampilkan maksimal 200 entri terbaru sesuai filter.

### 4.10 Pusat Notifikasi (ikon lonceng)
- Angka merah = jumlah notifikasi belum dibaca.
- Kategori: **Menunggu Persetujuan**, **Mendekati Kedaluwarsa**, **Dokumen Dibagikan**, **Ditugaskan**.
- Klik notifikasi untuk langsung membuka dokumen terkait (notifikasi otomatis ditandai dibaca).
- **Tandai semua dibaca** untuk mengosongkan penanda.

### 4.11 Pencarian Cepat (topbar)
Ketik judul, kode, atau kata kunci lalu tekan **Enter** — Anda dibawa ke Register Dokumen dengan filter kata kunci sudah terisi.

### 4.12 Menu Bertanda ROADMAP
Folder Virtual & Kategori, Records Register, Retention & Archive, Compliance Matrix, Legal Register, Register Risiko, Knowledge Base & Discovery, Asisten AI, Comment & Discussion, Integration & API, System Administration. Menu ini **belum aktif**; jika diklik hanya muncul halaman penjelasan.

---

## 5. Panduan Penginputan (Langkah demi Langkah)

Keterangan simbol: **(wajib)** = harus diisi, form tidak bisa disimpan jika kosong.

### 5.1 Mengajukan Permintaan Penyusunan Dokumen
**Peran:** Requester (atau siapa saja yang membutuhkan dokumen baru)
**Menu:** Tracking Penyusunan Dokumen → **+ Permintaan Baru**

| Kolom | Cara mengisi | Contoh |
|---|---|---|
| **Judul Dokumen** (wajib) | Judul lengkap dan jelas, diawali jenis dokumen | `SOP Evaluasi Kepuasan Pelanggan` |
| **Jenis Dokumen** | Pilih: Kebijakan / Manual / SOP / Work Instruction / Formulir | `SOP` |
| **Fungsi/Departemen Pengaju** | Pilih fungsi pemilik dokumen — menentukan kode fungsi pada nomor dokumen nanti | `Quality Assurance` |
| **Standar Terkait** | Klik satu atau lebih *chip* standar; chip terpilih berwarna biru. Klik lagi untuk membatalkan | `ISO9001` |
| **Level Klasifikasi Awal** | Pilih level keamanan (lihat 3.6) | `internal` |
| **Alasan Kebutuhan** (wajib) | Jelaskan latar belakang, temuan audit, atau regulasi yang mendasari | `Temuan audit eksternal ISO 9001 klausul 9.1.2 — belum ada prosedur baku pengukuran kepuasan pelanggan.` |

Klik **Ajukan Permintaan**. Sistem membuat nomor `REQ-YYYY-NNN`, permintaan muncul di daftar Tracking pada tahap **1/8 — Permintaan**, dan tercatat di Audit Trail.

### 5.2 Membuat Dokumen Baru Langsung di Register
Gunakan jalur ini untuk dokumen yang **tidak memerlukan rapat pembahasan** (mis. revisi kecil, formulir sederhana). Untuk dokumen yang wajib dibahas lintas fungsi, gunakan 5.1.

**Menu:** Register Dokumen → **+ Dokumen Baru**

| Kolom | Cara mengisi | Contoh |
|---|---|---|
| **Judul Dokumen** (wajib) | Judul lengkap | `SOP Penanganan Keluhan Pelanggan` |
| **Jenis Dokumen** | Pilih jenis | `SOP` |
| **Fungsi/Departemen Pengaju** | Pilih fungsi pemilik | `Quality Assurance` |
| **Standar Terkait** | Klik satu/lebih chip standar | `ISO9001` |
| **Level Klasifikasi Awal** | Pilih level | `internal` |
| **Kata Kunci** | Beberapa kata dipisah **koma** — memudahkan pencarian | `keluhan, layanan pelanggan, CAPA` |

Klik **Simpan sebagai Draft**. Hasilnya:
- Nomor otomatis (mis. `SOP-QA-004`), status **Draft**, versi **0.1**, validitas **Belum Berlaku**.
- **Pemilik** = nama pengguna yang sedang aktif.
- Revisi 0 tercatat dengan catatan *"Draf awal disusun."*

Klik **Batal** untuk kembali tanpa menyimpan.

### 5.3 Memajukan Status Dokumen (Review → Approval → Released → Obsolete)
**Cara 1 — dari Detail Dokumen:**
1. Buka dokumen dari Register.
2. Pastikan peran aktif Anda sesuai (tabel di bawah).
3. Klik tombol **Majukan ke [status berikutnya]** (atau **Nyatakan Obsolete** untuk dokumen Released).
4. Pada jendela **Konfirmasi Perubahan Status**, baca ringkasannya lalu klik **Konfirmasi**.

**Cara 2 — dari Papan Approval:**
1. Cari kartu dokumen di kolom statusnya.
2. Klik tombol di bawah kartu (mis. **Approval →**).
3. Klik **OK** pada jendela konfirmasi.

| Perpindahan | Peran yang berwenang |
|---|---|
| Draft → Review | Document Drafter, Document Controller |
| Review → Approval | Reviewer, Document Controller |
| Approval → Released | Approver, Document Controller |
| Released → Obsolete | Ratifier, Document Controller |

Setiap perpindahan otomatis: menambah baris Riwayat Revisi, memperbarui validitas, dan mencatat Audit Trail. Saat **Released**: versi jadi 1.0 dan Tanggal Efektif = hari ini.

### 5.4 Memproses Tracking Penyusunan (Tahap 1–8)
**Menu:** Tracking Penyusunan Dokumen → klik kartu permintaan.

**Tahap 1 — Permintaan**
Baca **Alasan Kebutuhan**. Jika permintaan layak diproses, klik **Kirim Undangan Rapat**.

**Tahap 2 — Undangan Rapat**
Jadwalkan rapat bersama fungsi terkait dan reviewer (di luar aplikasi: email/kalender). Lalu klik **Mulai Sesi Rapat**.

**Tahap 3 — Rapat Pembahasan: mencatat sesi rapat**
1. Klik **+ Sesi Rapat**.
2. Isi form:

| Kolom | Cara mengisi | Contoh |
|---|---|---|
| **Anggaran (Rp)** | Angka saja tanpa titik/koma; isi `0` jika tanpa biaya | `750000` |
| **Peserta** | Nama-nama peserta dipisah **koma** | `Rangga Pradipta, Siti Marlina, Bayu Kusuma` |
| **Foto dokumentasi** | Centang jika foto rapat sudah ada | ☑ |
| **Bukti notulen** | Centang jika notulen rapat sudah dibuat | ☑ |
| **Tanda tangan kehadiran lengkap** | Centang jika daftar hadir sudah ditandatangani seluruh peserta | ☑ |

3. Klik **Simpan Sesi Rapat**. Sesi tercatat sebagai *Rapat N* dengan **tanggal hari ini** (tanggal diisi otomatis).
4. Ulangi untuk Rapat 2, 3, dst. bila pembahasan berlanjut.
5. Klik **Lanjut ke Bukti Notulen** (aktif jika minimal 1 sesi sudah dicatat).

**Tahap 4 — Bukti Notulen**
Pastikan minimal satu sesi bertanda *Notulen lengkap*. Jika belum, tambahkan sesi rapat baru dengan **Bukti notulen** dicentang. Lalu klik **Lanjut ke Daftar Hadir & TTD**.

**Tahap 5 — Daftar Hadir & TTD**
Pastikan minimal satu sesi bertanda *✅ TTD lengkap*. Jika belum, tambahkan sesi dengan **Tanda tangan kehadiran lengkap** dicentang. Lalu klik **Lanjut ke Finalisasi**.

> Tombol "Lanjut" akan tetap abu-abu selama syarat tahap belum terpenuhi.

**Tahap 6 — Finalisasi**
1. Ketik isi final dokumen pada kolom **Konten Final** (tujuan, ruang lingkup, definisi, prosedur, tanggung jawab, lampiran, dsb.).
2. Klik **Finalisasi & Kirim untuk Pengesahan**.
   *Jika kolom dibiarkan kosong, sistem mengisi teks bawaan "Draf final disetujui tim penyusun." — sebaiknya selalu isi konten yang sebenarnya.*

**Tahap 7 — Pengesahan** *(peran Ratifier)*
1. Baca konten final yang ditampilkan.
2. Verifikasi kelengkapan rapat: notulen, daftar hadir, dan tanda tangan.
3. Klik **Pengesahan Dokumen**.

**Tahap 8 — Register Utama (otomatis)**
Sistem langsung:
- Membuat dokumen di Register dengan nomor otomatis `JENIS-FUNGSI-NNN`,
- Status **Released**, versi **1.0**, Revisi 1, validitas **Berlaku**, Tanggal Efektif = hari ini,
- Pemilik = pemohon (Requester),
- Menautkan dokumen ke proyek penyusunannya.

Halaman detail Tracking akan menampilkan *"Selesai — Dokumen di Register Utama"* dengan tombol **Lihat Dokumen**.

### 5.5 Menambah Pengguna Baru
**Peran:** System Administrator
**Menu:** Manajemen Pengguna & Hak Akses → **+ Pengguna Baru**

| Kolom | Cara mengisi | Contoh |
|---|---|---|
| **Nama** (wajib) | Nama lengkap | `Andi Saputra` |
| **Email** (wajib) | Email kantor, format valid | `andi.saputra@perusahaan.co.id` |
| **Fungsi/Departemen** | Pilih fungsi asal | `Finance` |
| **Peran** (minimal 1) | Klik satu/lebih chip peran; default **Viewer** | `Requester`, `Reviewer` |

Klik **Tambah Pengguna**. Pengguna langsung berstatus **Aktif** dan muncul di pemilih pengguna. Peran pertama yang dipilih akan menjadi peran awal saat pengguna tersebut dipilih.

**Prinsip pemberian peran:** berikan peran **seminimal mungkin** sesuai tugas (*least privilege*). Hindari memberi Drafter dan Approver pada orang yang sama untuk dokumen yang sama (pemisahan tugas).

### 5.6 Menonaktifkan / Mengaktifkan Pengguna
**Peran:** System Administrator
1. Buka Manajemen Pengguna & Hak Akses.
2. Klik **Nonaktifkan** pada baris pengguna (mis. karyawan mutasi/resign). Klik **Aktifkan** untuk memulihkan.
3. Pengguna nonaktif tidak lagi muncul di pemilih pengguna. Riwayatnya tetap tersimpan di Audit Trail.

### 5.7 Menambah Fungsi/Departemen
**Peran:** System Administrator
**Menu:** Master Data → kartu **Fungsi / Departemen**
1. Ketik nama pada kolom **Nama fungsi/departemen baru**, mis. `Corporate Secretary`.
2. Klik tombol **+**.
3. Kode fungsi dibuat otomatis dari nama (huruf kecil, spasi → tanda hubung), mis. `corporate-secretary`, dan akan dipakai **dalam huruf besar** di nomor dokumen (`SOP-CORPORATE-SECRETARY-001`).

> **Tips:** Karena kode diambil dari nama, gunakan nama yang **singkat** dan pastikan ejaannya benar sebelum menyimpan — fungsi yang sudah dibuat belum bisa diubah atau dihapus di versi ini.

### 5.8 Menambah Standar
**Peran:** System Administrator
**Menu:** Master Data → kartu **Daftar Standar**

| Kolom | Cara mengisi | Contoh |
|---|---|---|
| **Kode** (wajib) | Singkat, tanpa spasi; otomatis dijadikan huruf besar | `ISO50001` |
| **Nama Standar** (wajib) | Nama lengkap standar/regulasi | `ISO 50001 — Energy Management` |

Klik **+**. Standar baru langsung tersedia sebagai pilihan chip di form dokumen dan filter Register.

### 5.9 Mencari & Menyaring Dokumen
1. Ketik kata di **pencarian topbar** lalu Enter, *atau* buka Register Dokumen.
2. Kombinasikan filter Status/Fungsi/Jenis/Standar/Klasifikasi. Contoh: semua **SOP** fungsi **HSSE** standar **ISO45001** berstatus **Released**.
3. Kosongkan filter (pilih *"Semua …"*) untuk melihat seluruh dokumen kembali.

### 5.10 Mengekspor Laporan
1. Buka **Reporting & KPI**.
2. Klik **Ekspor CSV**.
3. File terunduh ke folder *Downloads*. Buka di Excel; jika kolom tidak terpisah, gunakan *Data → From Text/CSV* dengan pemisah koma dan encoding UTF-8.

### 5.11 Memeriksa Jejak Audit
1. Buka **Audit Trail**.
2. Ketik nama aktor atau judul dokumen di kotak pencarian, dan/atau pilih jenis **Aksi**.
3. Gunakan untuk menjawab pertanyaan audit seperti *"Siapa yang merilis SOP-QA-001 dan kapan?"*.

---

## 6. Matriks Hak Akses per Peran

✔ = dapat dilakukan · 👁 = hanya melihat · – = tidak tampil/tidak berwenang

| Aksi | Requester | Drafter | Reviewer | Approver | Controller | Ratifier | Func. Head | Compliance Admin | SysAdmin | Auditor | Viewer |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Lihat Dashboard, Register, Detail | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| Ajukan permintaan (Tracking) | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| Draft → Review | – | ✔ | – | – | ✔ | – | – | – | – | – | – |
| Review → Approval | – | – | ✔ | – | ✔ | – | – | – | – | – | – |
| Approval → Released | – | – | – | ✔ | ✔ | – | – | – | – | – | – |
| Released → Obsolete | – | – | – | – | ✔ | ✔ | – | – | – | – | – |
| Tambah/nonaktifkan pengguna | – | – | – | – | – | – | – | – | ✔ | – | – |
| Tambah fungsi & standar | 👁 | 👁 | 👁 | 👁 | 👁 | 👁 | 👁 | 👁 | ✔ | 👁 | 👁 |
| Reporting & Ekspor CSV | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| Audit Trail | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |

> **Catatan versi ini:** Pembatasan hak akses baru diterapkan pada perpindahan status dokumen, Manajemen Pengguna, dan Master Data. Menu lain (Tracking, Dokumen Baru, Reporting, Audit Trail) masih dapat dibuka semua peran. Ikuti **tanggung jawab peran** pada [`08_TASK_INSTRUCTION.md`](08_TASK_INSTRUCTION.md) — misalnya tombol **Pengesahan Dokumen** seharusnya hanya diklik oleh Ratifier, meskipun peran lain secara teknis dapat mengkliknya.

---

## 7. Skenario Lengkap: Dari Permintaan sampai Dokumen Resmi

Contoh: fungsi QA membutuhkan **SOP Evaluasi Kepuasan Pelanggan**.

| # | Siapa (peran aktif) | Langkah di aplikasi |
|---|---|---|
| 1 | Rangga — *Requester* | Tracking → + Permintaan Baru → isi form (5.1) → **Ajukan Permintaan** → terbit `REQ-2026-00X` |
| 2 | Rangga — *Drafter* | Buka permintaan → **Kirim Undangan Rapat** → **Mulai Sesi Rapat** |
| 3 | Rangga — *Drafter* | **+ Sesi Rapat**: anggaran, peserta, centang foto/notulen/TTD → **Simpan Sesi Rapat** |
| 4 | Rangga — *Drafter* | **Lanjut ke Bukti Notulen** → **Lanjut ke Daftar Hadir & TTD** → **Lanjut ke Finalisasi** |
| 5 | Rangga — *Drafter* | Isi **Konten Final** → **Finalisasi & Kirim untuk Pengesahan** |
| 6 | Fajar — *Ratifier* | Buka permintaan → verifikasi kelengkapan → **Pengesahan Dokumen** |
| 7 | (otomatis) | Dokumen `SOP-QA-00X` terbit di Register: **Released v1.0, Berlaku** |
| 8 | Dewi — *Document Controller* | Cek metadata di Register; bila kelak sudah digantikan → **Nyatakan Obsolete** |

**Jalur alternatif (tanpa rapat):** Drafter membuat dokumen via Register → + Dokumen Baru (Draft) → Drafter majukan ke Review → Reviewer ke Approval → Approver ke Released.

---

## 8. Batasan Versi Saat Ini & Tips

| Batasan | Dampak | Saran |
|---|---|---|
| **Belum ada fitur edit/hapus** dokumen, permintaan, fungsi, atau standar | Salah ketik tidak bisa diperbaiki dari aplikasi | Periksa kembali isian sebelum klik Simpan |
| **Status hanya bisa maju**, belum ada tombol *Tolak/Kembalikan ke Draft* | Dokumen yang ditolak tidak bisa dikembalikan | Diskusikan catatan perbaikan **sebelum** memajukan status |
| **Tahap Tracking hanya bisa maju** | Tidak bisa kembali ke tahap sebelumnya | Pastikan seluruh rapat tercatat sebelum menekan Lanjut |
| Konten dokumen yang dibuat via *Dokumen Baru* belum bisa diisi | Dokumen tampil "Belum ada konten." | Gunakan jalur Tracking jika konten perlu disimpan di sistem |
| Belum ada unggah berkas (Word/PDF), foto, atau notulen | Bukti rapat hanya berupa centang | Simpan berkas asli di repositori resmi organisasi |
| Tanggal Review & Kedaluwarsa belum bisa diinput | Kolom tampil "—" | Catat jadwal review di luar sistem sementara |
| Login masih password bersama + pilih peran manual | Belum ada akun per orang | Selalu pilih **nama Anda sendiri** agar Audit Trail akurat |
| Belum untuk data sangat rahasia | Belum ada enkripsi/watermark | Jangan unggah isi dokumen `secret`/`top_secret` yang sebenarnya |

**Tips umum**
- Gunakan judul yang konsisten: `[Jenis] [Topik]` — mis. *SOP Pengendalian Dokumen*.
- Isi **Kata Kunci** dengan istilah yang biasa dicari rekan kerja (sinonim, singkatan).
- Pilih **semua standar** yang relevan — satu dokumen boleh memenuhi beberapa standar sekaligus (mis. ISO9001 + ISO14001 + ISO45001 untuk prosedur terintegrasi).
- Cek **lonceng notifikasi** setiap hari untuk dokumen yang menunggu tindakan Anda.

---

## 9. Tanya Jawab (FAQ)

**T: Tombol "Majukan ke …" tidak bisa diklik.**
J: Peran aktif Anda tidak berwenang untuk status tersebut. Klik nama Anda di kanan atas → pilih peran yang sesuai (lihat tabel 5.3). Jika peran itu tidak ada di daftar, minta System Administrator menambahkannya.

**T: Tombol "Lanjut ke …" di Tracking abu-abu.**
J: Syarat tahap belum terpenuhi. Tahap Rapat butuh minimal 1 sesi; Bukti Notulen butuh sesi dengan *Bukti notulen* dicentang; Daftar Hadir butuh sesi dengan *Tanda tangan kehadiran lengkap* dicentang.

**T: Kenapa saya tidak bisa mengetik nomor dokumen sendiri?**
J: Nomor dibuat otomatis untuk mencegah duplikasi dan menjaga konsistensi format `JENIS-FUNGSI-NNN`.

**T: Nama saya tidak ada di pilihan pengguna.**
J: Akun Anda belum dibuat atau berstatus Nonaktif. Hubungi System Administrator.

**T: Form tidak mau tersimpan.**
J: Ada kolom wajib yang kosong (Judul; Alasan Kebutuhan pada permintaan; Nama & Email pada pengguna; Kode & Nama pada standar). Untuk pengguna, minimal satu peran harus dipilih.

**T: Muncul pesan "Tidak dapat menghubungi server" atau "Gagal menyimpan perubahan".**
J: Periksa koneksi internet, lalu muat ulang halaman. Jika berlanjut, hubungi admin/IT (lihat [`09_RUNBOOK.md`](09_RUNBOOK.md)).

**T: Apakah data saya tersimpan jika browser ditutup?**
J: Ya. Data dokumen, pengguna, tracking, dan audit disimpan di database server dan dapat dilihat oleh semua pengguna. Hanya pilihan "pengguna & peran aktif" yang disimpan di browser masing-masing.

**T: Bagaimana mengetahui siapa yang mengubah status dokumen?**
J: Buka **Audit Trail** dan cari judul dokumen, atau lihat **Riwayat Revisi** di Detail Dokumen (kolom editor & tanggal).
