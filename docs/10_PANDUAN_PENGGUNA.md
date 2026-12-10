# 10. Panduan Pengguna DoGO / EDMS v2
## Cara Akses, Penjelasan Fitur & Panduan Penginputan Data

| Item | Keterangan |
|---|---|
| Versi panduan | 2.0 (Desember 2026) |
| Berlaku untuk | **EDMS v2 (DoGO — Document Governance)** berbasis Laravel, terpasang di **https://edmsv2.semestateknologiutama.com** |
| Pembaca | Seluruh pengguna: Requester, Document Drafter, Reviewer, Approver, Document Controller, Ratifier, Function/Department Head, Compliance & Risk Admin, System Administrator, Auditor, Viewer |
| Isi | Cara masuk, penjelasan setiap menu, langkah input data per formulir, matriks hak akses, skenario kerja, dan FAQ |

> **Tentang tangkapan layar.** Semua gambar diambil dari aplikasi versi yang sama dengan **data contoh (demo)**: nama perusahaan *PT Contoh Industri Nusantara*, nama pengguna, dan isi dokumen dalam gambar **fiktif**. **Kotak merah** pada gambar menandai bagian yang sedang dibahas. Menu yang tidak sesuai peran (hak akses) akun Anda tampil **abu-abu dan tidak bisa diklik**.

---

## Daftar Isi

1. [Cara Mengakses Aplikasi](#1-cara-mengakses-aplikasi)
2. [Mengenal Tampilan](#2-mengenal-tampilan)
3. [Istilah, Status & Kode Penting](#3-istilah-status--kode-penting)
4. [Penjelasan Fitur per Menu](#4-penjelasan-fitur-per-menu)
5. [Panduan Penginputan (Langkah demi Langkah)](#5-panduan-penginputan-langkah-demi-langkah)
6. [Matriks Hak Akses per Peran](#6-matriks-hak-akses-per-peran)
7. [Skenario Lengkap: Dari Permintaan sampai Dokumen Resmi](#7-skenario-lengkap-dari-permintaan-sampai-dokumen-resmi)
8. [Tips, Aturan Penting & Batasan](#8-tips-aturan-penting--batasan)
9. [Tanya Jawab (FAQ)](#9-tanya-jawab-faq)

---

## 1. Cara Mengakses Aplikasi

### 1.1 Alamat aplikasi

| Item | Keterangan |
|---|---|
| Alamat (link) | **https://edmsv2.semestateknologiutama.com** |
| Perangkat | Komputer/laptop dengan browser terbaru (Chrome, Edge, Firefox, Safari). Tampilan juga bisa dibuka di tablet. |
| Koneksi | Internet. Sesi masuk tersimpan di browser sampai Anda menekan **Keluar**. |

### 1.2 Akun pengguna (email & password)

DoGO **tidak punya akun bersama atau akun demo bawaan**. Setiap orang punya akun sendiri: **email kantor + password pribadi**. Hak aksesnya mengikuti peran yang diberikan.

| Situasi | Yang harus dilakukan |
|---|---|
| **Anda pengguna biasa** dan belum punya akun | Minta ke **System Administrator** perusahaan. Admin membuat akun di menu **Manajemen Pengguna & Hak Akses**, lalu memberi Anda **email + password sementara**. |
| **Anda admin pertama** di instalasi baru (belum ada akun sama sekali) | Akun admin pertama dibuat oleh pengelola server lewat perintah: `php artisan edms:create-user "Nama Lengkap" email@perusahaan.com --roles=sysadmin --function=it`. Password acak ditampilkan **sekali**. Setelah itu, semua akun lain dibuat lewat menu aplikasi. |
| Lupa password | Tidak ada tombol "lupa password" mandiri. Hubungi System Administrator untuk **Reset password**; Anda akan mendapat password sementara baru. |

### 1.3 Masuk (login)

1. Buka **https://edmsv2.semestateknologiutama.com**. Halaman **Masuk ke DoGO** tampil.
2. Isi **Email** dan **Password**.
3. Klik **Masuk**.

![Gambar 1 — Halaman masuk. Isi email dan password yang diberikan administrator.](images/panduan/01-login.png)
*Gambar 1. Halaman masuk. Isi email dan password yang diberikan administrator.*


**Pesan yang mungkin muncul:**

| Pesan | Arti & solusi |
|---|---|
| *Email atau password salah.* | Periksa ejaan email dan huruf besar/kecil password. |
| *Akun dikunci sementara karena terlalu banyak percobaan gagal.* | Setelah **5 kali** salah password, akun dikunci **15 menit**. Tunggu, atau minta admin mereset password. |
| *Akun Anda nonaktif. Hubungi administrator.* | Akun dinonaktifkan admin (misalnya karena mutasi atau keluar). |
| Layar *Lisensi tidak aktif atau sudah kedaluwarsa* | Lisensi aplikasi perlu diperpanjang. Hubungi penyedia layanan. Ini bukan masalah akun Anda. |

### 1.4 Wajib ganti password saat pertama kali masuk

Akun baru dan akun yang baru di-reset memakai **password sementara**. Begitu masuk, Anda langsung diarahkan ke layar **Wajib Ganti Password**, dan menu lain belum bisa dibuka sampai password diganti.

1. Isi **Password saat ini** dengan password sementara dari admin.
2. Isi **Password baru**: minimal **8 karakter** dan harus mengandung **huruf dan angka**.
3. Ulangi password baru, lalu klik **Simpan & Lanjutkan**.

![Gambar 2 — Layar wajib ganti password untuk akun yang baru dibuat atau baru di-reset.](images/panduan/02-ganti-password-awal.png)
*Gambar 2. Layar wajib ganti password untuk akun yang baru dibuat atau baru di-reset.*


### 1.5 Mengganti password sendiri & keluar

Kapan saja, klik **nama Anda** di pojok kanan atas. Menu ini berisi:

- **Ganti Password**: form kecil berisi password saat ini, password baru, dan ulangi password baru. Klik **Simpan Password Baru**.
- **Keluar**: mengakhiri sesi. Selalu keluar bila memakai komputer bersama.

![Gambar 3 — Menu pengguna di pojok kanan atas: Ganti Password dan Keluar.](images/panduan/05-menu-pengguna.png)
*Gambar 3. Menu pengguna di pojok kanan atas: Ganti Password dan Keluar.*


![Gambar 4 — Form Ganti Password dari menu pengguna.](images/panduan/06-ganti-password-menu.png)
*Gambar 4. Form Ganti Password dari menu pengguna.*


---

## 2. Mengenal Tampilan

Layar DoGO terdiri dari tiga bagian:

1. **Sidebar (kiri)** berisi menu yang dikelompokkan per area kerja. Menu yang boleh Anda akses tampil terang dan bisa diklik; menu di luar hak akses Anda tampil **abu-abu** (arahkan kursor untuk melihat keterangan *Anda tidak berwenang mengakses ini*). Nama dan peran Anda serta tombol **Keluar** ada di bagian bawah.
2. **Topbar (atas)** berisi:
   - *breadcrumb* (lokasi halaman);
   - kotak **Cari dokumen, kode, kata kunci…**;
   - tombol **Bantuan** (?);
   - lonceng **Pusat Notifikasi**;
   - menu pengguna.
3. **Area kerja (tengah)**: isi halaman yang sedang dibuka.

![Gambar 5 — Tampilan utama: sidebar menu di kiri, topbar di atas, area kerja di tengah (contoh: Dashboard).](images/panduan/03-dashboard.png)
*Gambar 5. Tampilan utama: sidebar menu di kiri, topbar di atas, area kerja di tengah (contoh: Dashboard).*


**Kelompok menu di sidebar:**

| Kelompok | Menu |
|---|---|
| Analytics | Dashboard |
| Document Repository | Register Dokumen; Folder Virtual & Kategori |
| Document Lifecycle | Papan Approval; Tracking Penyusunan Dokumen |
| Records Management | Records Register; Retention & Archive |
| Governance & Compliance | Compliance Matrix; Legal Register; Register Risiko |
| Audit & Review | Audit Internal; Audit Eksternal; Register Temuan & CAPA; Tinjauan Manajemen |
| Search & AI | Knowledge Base & Discovery; Asisten AI |
| Collaboration | Comment & Discussion |
| Operasional | Reporting & KPI; Manajemen Pengguna & Hak Akses; Master Data; Pengaturan Perusahaan; Pengaturan Penomoran Dokumen; Integration & API; System Administration; Audit Trail |

![Gambar 6 — Sidebar akun Document Controller: sebagian besar menu aktif.](images/panduan/04-sidebar.png)
*Gambar 6. Sidebar akun Document Controller: sebagian besar menu aktif.*


![Gambar 7 — Tampilan akun Requester: menu di luar hak aksesnya tampil abu-abu.](images/panduan/42-sidebar-requester.png)
*Gambar 7. Tampilan akun Requester: menu di luar hak aksesnya tampil abu-abu.*


**Pusat Notifikasi (ikon lonceng).** Angka merah menunjukkan notifikasi yang belum dibaca. Contohnya:

- dokumen yang perlu Anda tindak lanjuti;
- Anda disebut (@nama) dalam diskusi;
- penugasan penyusunan;
- temuan baru.

Klik notifikasi untuk langsung membuka halamannya, atau **Tandai semua dibaca**.

![Gambar 8 — Pusat Notifikasi.](images/panduan/07-notifikasi.png)
*Gambar 8. Pusat Notifikasi.*


---

## 3. Istilah, Status & Kode Penting

### 3.1 Status dokumen (siklus hidup)

Alur resmi dokumen terkontrol hanya bisa maju **satu tahap setiap kali**, dan tiap tahap hanya bisa didorong oleh peran yang berwenang:

**Draft → Review → Approval → Released → Obsolete**

| Status | Arti | Yang berhak mendorong ke tahap berikutnya |
|---|---|---|
| **Draft** | Sedang disusun | Document Drafter atau Document Controller (ke Review) |
| **Review** | Sedang ditinjau | Reviewer atau Document Controller (ke Approval) |
| **Approval** | Menunggu persetujuan | Approver atau Document Controller (ke Released) |
| **Released** | Resmi berlaku | Ratifier atau Document Controller (ke Obsolete) |
| **Obsolete** | Usang/digantikan | (akhir alur) |

Di luar alur resmi ada **tindakan pengecualian**. Tindakan ini hanya bisa dilakukan oleh Document Controller atau System Administrator, dan **wajib disertai alasan minimal 10 karakter** yang tercatat permanen di Audit Trail:

| Tindakan | Dari status | Menjadi |
|---|---|---|
| **Bekukan** | Released | Dibekukan (sementara tidak berlaku) |
| **Cairkan** | Dibekukan | Released kembali |
| **Cabut** | Released / Dibekukan | Dicabut |
| **Batalkan** | Draft / Review / Approval | Dibatalkan |
| **Tandai Digantikan** | Released | Obsolete. Wajib mengisi **kode dokumen pengganti**. |

### 3.2 Validitas

| Validitas | Kapan |
|---|---|
| **Belum Berlaku** | Draft, Review, Approval |
| **Berlaku** | Released. Tanggal berlaku terisi otomatis dan tanggal **tinjau ulang = 1 tahun** kemudian. |
| **Tidak Berlaku** | Obsolete, Dibekukan, Dicabut, Dibatalkan |

### 3.3 Klasifikasi keamanan dokumen

Ada enam tingkat, dari paling terbuka ke paling tertutup: **Public → Internal → Restricted → Confidential → Secret → Top Secret**.

Setiap peran punya **batas izin (clearance)**. Dokumen di atas batas izin Anda **tidak tampil** di daftar maupun pencarian. Aturan tambahan:

- Untuk dokumen milik **fungsi/departemen Anda sendiri**, izin naik **satu tingkat** (maksimal Secret).
- Pemilik atau pembuat dokumen selalu bisa melihat dokumennya sendiri.

| Peran | Izin klasifikasi tertinggi |
|---|---|
| Viewer, Requester, System Administrator | Internal |
| Document Drafter, Reviewer, Function Head | Restricted |
| Approver, Compliance & Risk Admin | Confidential |
| Document Controller, Auditor | Secret |
| Ratifier | Top Secret |

### 3.4 Penomoran dokumen otomatis

Nomor dokumen dibuat **otomatis** saat dokumen disimpan. Anda tidak perlu mengetiknya. Format bawaannya adalah **JENIS-FUNGSI-NNN**:

| Jenis | Kode | Contoh |
|---|---|---|
| Kebijakan | KBJ | KBJ-QA-001 |
| Manual | MAN | MAN-QA-001 |
| SOP | SOP | SOP-HSSE-001 |
| Work Instruction | WI | WI-HSSE-001 |
| Formulir | FRM | FRM-QA-001 |

Format bisa diubah admin di **Pengaturan Penomoran Dokumen** (lihat 4.21).

### 3.5 Kode fungsi & standar bawaan

| Kode fungsi | Nama | Kode standar | Nama |
|---|---|---|---|
| qa | Quality Assurance | ISO9001 | ISO 9001 — Mutu |
| hsse | Health, Safety & Environment | ISO14001 | ISO 14001 — Lingkungan |
| infosec | Information Security | ISO45001 | ISO 45001 — K3 |
| hc | Human Capital | ISO27001 | ISO/IEC 27001 — Keamanan Informasi |
| legal | Legal & Compliance | ISO22301 | ISO 22301 — Kelangsungan Bisnis |
| finance | Finance | ISO37001 | ISO 37001 — Anti Penyuapan |
| procurement | Procurement | ISO31000 | ISO 31000 — Manajemen Risiko |
| it | Information Technology | ISO15489 | ISO 15489 — Manajemen Rekaman |
| engineering | Engineering | SMK3 | SMK3 (PP 50/2012) |
| ops | Operations | | |

Daftar ini bisa ditambah atau diubah di **Master Data**.

### 3.6 Level risiko

Skor risiko = **Likelihood (1–5) × Impact (1–5)**:

| Skor | Level |
|---|---|
| 1–5 | Rendah |
| 6–11 | Sedang |
| 12–19 | Tinggi |
| 20–25 | Ekstrem |

---

## 4. Penjelasan Fitur per Menu

### 4.1 Dashboard

Ringkasan kondisi dokumen saat masuk:

- **Kartu angka**: Total Dokumen, Released, Menunggu Proses, **Perlu Tindakan Saya**, Tinjauan Lewat Tempo, dan Tinjauan ≤30 Hari.
- **Grafik**: dokumen per status, per klasifikasi, per jenis, dan tren dokumen dibuat selama 6 bulan terakhir.

Mulailah hari kerja dari kartu **Perlu Tindakan Saya**.

### 4.2 Register Dokumen

Daftar induk seluruh dokumen terkontrol yang boleh Anda lihat. Kolomnya:

- Kode, Judul, Fungsi, Standar;
- Klasifikasi, Status, Validitas;
- Versi dan jumlah Berkas.

Gunakan **filter** status, fungsi, jenis, standar, dan klasifikasi, atau kotak cari. Klik baris untuk membuka detail. Tombol **Dokumen Baru** hanya tampil untuk Document Drafter dan Document Controller.

![Gambar 9 — Register Dokumen dengan filter dan daftar dokumen.](images/panduan/08-register-dokumen.png)
*Gambar 9. Register Dokumen dengan filter dan daftar dokumen.*


![Gambar 10 — Register Dokumen dilihat oleh Viewer: hanya dokumen Released sesuai izin, tanpa tombol Dokumen Baru.](images/panduan/43-viewer-register.png)
*Gambar 10. Register Dokumen dilihat oleh Viewer: hanya dokumen Released sesuai izin, tanpa tombol Dokumen Baru.*


### 4.3 Detail Dokumen

Halaman detail berisi:

- **Identitas**: kode, judul, status, validitas, standar, fungsi, klasifikasi, versi/revisi, pemilik, tanggal berlaku, dan tanggal tinjau ulang.
- **Tombol alur**: misalnya **Dorong ke: review**. Tombol ini hanya tampil bila peran Anda berwenang.
- **Tombol pengecualian**: Bekukan, Cabut, Batalkan, dan Tandai Digantikan (khusus Document Controller/System Administrator).
- **Berkas Dokumen**:
  - Unggah berkas (PDF, Word, Excel, PowerPoint, atau gambar; maksimal 25 MB).
  - **Lihat** menampilkan salinan bertanda air *UNCONTROLLED COPY*.
  - **Unduh** berkas asli hanya untuk Document Controller.
  - Ikon perisai memverifikasi *checksum* (keaslian berkas).
- **Dokumen Terkait**: dokumen lain dengan standar atau fungsi yang sama, disarankan otomatis.
- **Diskusi**: komentar berutas dengan @mention, balasan, dan **Tandai selesai**.

![Gambar 11 — Detail dokumen Released beserta tombol alur dan tindakan pengecualian.](images/panduan/10-detail-dokumen.png)
*Gambar 11. Detail dokumen Released beserta tombol alur dan tindakan pengecualian.*


![Gambar 12 — Bagian Berkas Dokumen: daftar berkas (verifikasi, lihat, unduh, hapus) dan tombol Unggah.](images/panduan/11-berkas-dokumen.png)
*Gambar 12. Bagian Berkas Dokumen: daftar berkas (verifikasi, lihat, unduh, hapus) dan tombol Unggah.*


### 4.4 Folder Virtual & Kategori

Untuk mengelompokkan dokumen sesuai kebutuhan kerja **tanpa mengubah nomor atau lokasi resminya**:

- Satu dokumen boleh masuk beberapa folder.
- Menghapus folder **tidak** menghapus dokumen.
- **Kategori** adalah label berwarna, misalnya "Wajib Dibaca".

Folder dan kategori dikelola Document Controller atau System Administrator. Semua pengguna bisa menjelajahinya.

![Gambar 13 — Folder Virtual & Kategori: pilih folder di kiri untuk melihat isinya.](images/panduan/15-folder-virtual.png)
*Gambar 13. Folder Virtual & Kategori: pilih folder di kiri untuk melihat isinya.*


### 4.5 Papan Approval

Papan kanban berisi dokumen yang sedang berjalan, dalam tiga kolom **DRAFT, REVIEW, dan APPROVAL**. Setiap kartu menunjukkan:

- kode, judul, klasifikasi, standar, fungsi, dan pemilik;
- lama dokumen menunggu;
- tombol **Dorong ke …** bila Anda berwenang.

![Gambar 14 — Papan Approval: dokumen per tahap beserta tombol pendorong.](images/panduan/14-papan-approval.png)
*Gambar 14. Papan Approval: dokumen per tahap beserta tombol pendorong.*


### 4.6 Tracking Penyusunan Dokumen

Jejak pembuatan **dokumen baru** dari permintaan sampai masuk register resmi, dalam **8 tahap**:

1. Permintaan
2. Undangan Rapat
3. Rapat (anggaran & foto)
4. Bukti Notulen
5. Daftar Hadir & TTD
6. Finalisasi
7. Pengesahan
8. Masuk Register Utama

Halaman daftar menampilkan:

- jumlah proyek per status: Permintaan, Penyusunan, Menunggu Pengesahan, Disahkan, dan Ditolak;
- tabel proyek dengan progres (misalnya 2/8) dan tahap berikutnya.

Centang **Hanya milik/tugas saya** untuk menyaring daftar.

![Gambar 15 — Daftar proyek penyusunan dan progres tahapannya.](images/panduan/16-tracking-penyusunan.png)
*Gambar 15. Daftar proyek penyusunan dan progres tahapannya.*


![Gambar 16 — Detail proyek penyusunan: 8 tahap, pemohon, penyusun, anggaran rapat, dan daftar rapat pembahasan.](images/panduan/17-detail-penyusunan.png)
*Gambar 16. Detail proyek penyusunan: 8 tahap, pemohon, penyusun, anggaran rapat, dan daftar rapat pembahasan.*


### 4.7 Records Register

Register **rekaman terkendali** (bukti kegiatan, ISO 9001 klausul 7.5.3) beserta lokasi simpan dan jatuh tempo retensinya. Statusnya: **Aktif, Inaktif, Dimusnahkan, Permanen**. Rekaman yang sedang ditahan karena perkara diberi tanda **Legal Hold**. Klik baris untuk melihat detail dan aksi.

![Gambar 17 — Records Register.](images/panduan/19-records-register.png)
*Gambar 17. Records Register.*


### 4.8 Retention & Archive

Berisi **Jadwal Retensi Arsip (JRA)** per seri rekaman: masa aktif, masa inaktif, keterangan akhir (dimusnahkan, permanen, atau ditinjau ulang), dan dasar hukum. Halaman ini juga menampilkan daftar kerja:

- **Siap Dipindah ke Inaktif**;
- **Jatuh Tempo Retensi** (untuk dimusnahkan atau diserahkan permanen);
- **Legal Hold**.

Mengacu UU 43/2009 tentang Kearsipan.

![Gambar 18 — Retention & Archive: daftar kerja retensi dan Jadwal Retensi Arsip.](images/panduan/21-retensi-arsip.png)
*Gambar 18. Retention & Archive: daftar kerja retensi dan Jadwal Retensi Arsip.*


### 4.9 Compliance Matrix

Matriks **klausul standar × dokumen**. Setiap sel dinilai **Compliant, Partial, Gap**, atau Belum Dinilai. Bagian **Gap Analysis & Tindak Lanjut** merangkum gap, dan tombol **Buat Temuan** mengangkat gap menjadi temuan CAPA. Hanya Compliance & Risk Admin yang dapat menilai; peran lain dengan akses Reporting hanya melihat.

![Gambar 19 — Compliance Matrix: ringkasan penilaian dan matriks klausul × dokumen.](images/panduan/22-compliance-matrix.png)
*Gambar 19. Compliance Matrix: ringkasan penilaian dan matriks klausul × dokumen.*


### 4.10 Legal Register

Daftar peraturan perundang-undangan dan persyaratan lain yang berlaku (ISO 14001/45001 klausul 6.1.3 & 9.1.2), beserta **evaluasi kepatuhan berkala**:

- Kartu statistik: **Patuh, Patuh Sebagian, Tidak Patuh, Belum Dievaluasi, Evaluasi Terlambat**. Klik kartu untuk memfilter.
- Setiap peraturan menyimpan riwayat evaluasi dan jadwal evaluasi berikutnya.

![Gambar 20 — Legal Register dan status kepatuhan.](images/panduan/23-legal-register.png)
*Gambar 20. Legal Register dan status kepatuhan.*


### 4.11 Register Risiko

Manajemen risiko berbasis ISO 31000 dan ISO 9001 klausul 6.1:

- Kartu jumlah risiko per **level residual**.
- Daftar risiko: kode, fungsi/owner, kategori, nilai inherent dan residual, perlakuan, dan status.
- **Peta Panas Risiko** (matriks 5×5).
- Setiap risiko bisa diberi daftar **kontrol**.

![Gambar 21 — Register Risiko.](images/panduan/25-register-risiko.png)
*Gambar 21. Register Risiko.*


![Gambar 22 — Peta Panas Risiko (Likelihood × Impact).](images/panduan/25b-peta-panas.png)
*Gambar 22. Peta Panas Risiko (Likelihood × Impact).*


### 4.12 Audit Internal & Audit Eksternal

Program audit dari perencanaan, pelaksanaan, sampai temuan.

- **Audit Internal**: jenis audit sistem, proses, produk, atau tindak lanjut.
- **Audit Eksternal**: sertifikasi, surveilans, resertifikasi, pelanggan, regulator, atau pemasok, lengkap dengan nama lembaga dan nomor referensi.
- Status audit: **Terjadwal → Berlangsung → Selesai**, atau Dibatalkan.
- Di dalam audit ada **jadwal sesi** (siapa diaudit, kapan, di mana) dan **checklist**.
- Butir checklist bernilai *ketidaksesuaian* bisa langsung **dijadikan temuan**.

![Gambar 23 — Daftar Audit Internal.](images/panduan/27-audit-internal.png)
*Gambar 23. Daftar Audit Internal.*


![Gambar 24 — Detail audit: jadwal sesi dan checklist dengan hasil penilaian.](images/panduan/28-detail-audit.png)
*Gambar 24. Detail audit: jadwal sesi dan checklist dengan hasil penilaian.*


![Gambar 25 — Daftar Audit Eksternal.](images/panduan/28b-audit-eksternal.png)
*Gambar 25. Daftar Audit Eksternal.*


### 4.13 Register Temuan & CAPA

Temuan bisa berupa **NC Mayor, NC Minor, OFI** (peluang perbaikan), **Observasi**, atau **Strength**, dari audit internal, eksternal, maupun sumber lain. Alurnya:

**Terbuka → Analisis Akar Masalah (RCA) → CAPA berjalan → Verifikasi efektivitas → Tertutup** (atau Ditolak)

Kartu statistiknya: Terbuka, Terlambat, CAPA & Verifikasi, dan Tertutup. Klik **Rincian & CAPA** untuk mengisi akar masalah, tindakan, dan verifikasi.

![Gambar 26 — Register Temuan & CAPA.](images/panduan/29-temuan-capa.png)
*Gambar 26. Register Temuan & CAPA.*


![Gambar 27 — Rincian temuan: akar masalah, tindakan koreksi/preventif, verifikasi, dan penutupan.](images/panduan/29b-detail-temuan.png)
*Gambar 27. Rincian temuan: akar masalah, tindakan koreksi/preventif, verifikasi, dan penutupan.*


### 4.14 Tinjauan Manajemen

Rapat tinjauan manajemen sesuai ISO 9001 klausul 9.3. Bagian **Data Terkini sebagai Bahan Input Rapat** mengambil data otomatis dari modul lain:

- temuan terbuka;
- risiko tinggi/ekstrem;
- audit selesai;
- tindak lanjut terbuka.

Notulen memuat **Input (9.3.2)** dan **Output (9.3.3)**. **Tindak lanjut** dicatat dengan PIC dan tenggat. Rapat yang sudah **Selesai** menjadi rekaman wajib dan tidak bisa dihapus.

![Gambar 28 — Tinjauan Manajemen beserta data input otomatis.](images/panduan/29c-tinjauan-manajemen.png)
*Gambar 28. Tinjauan Manajemen beserta data input otomatis.*


### 4.15 Knowledge Base & Discovery

Satu kotak pencarian untuk **seluruh modul**: dokumen, rekaman, risiko, temuan, peraturan, audit, proyek penyusunan, dan klausul standar. Hasilnya selalu sesuai hak akses Anda. Halaman ini juga menampilkan:

- **Jelajahi Dokumen Berlaku** (per standar, fungsi, dan jenis);
- **Paling Sering Diakses**;
- **Baru Berlaku**;
- **Tinjau Ulang ≤ 60 Hari**.

> Pencarian mencakup metadata dan ringkasan isi. Teks di **dalam** berkas PDF belum ikut diindeks.

![Gambar 29 — Knowledge Base & Discovery dengan contoh pencarian "K3".](images/panduan/30-knowledge-base.png)
*Gambar 29. Knowledge Base & Discovery dengan contoh pencarian "K3".*


### 4.16 Asisten AI

Ada tiga tab:

- **Pencarian & Regulasi**: memeriksa apakah dokumen serupa sudah ada dan merekomendasikan standar, klausul, atau regulasi.
- **Rancang Dokumen Baru**: membuat rancangan awal dokumen yang bisa langsung diajukan sebagai permintaan penyusunan.
- **Riwayat**: hasil AI sebelumnya.

> Fitur AI memerlukan **Anthropic API Key** yang diisi admin di **Integration & API**. Selama belum dikonfigurasi, muncul label "AI belum aktif". Pencarian dokumen serupa tetap berjalan, tetapi tanpa jawaban AI. Ada batas 20 permintaan per pengguna per jam.

![Gambar 30 — Asisten AI.](images/panduan/31-asisten-ai.png)
*Gambar 30. Asisten AI.*


### 4.17 Comment & Discussion

Kotak masuk semua utas diskusi pada dokumen yang boleh Anda lihat. Tab-tabnya:

- **Utas Terbuka**;
- **Menyebut Saya**;
- **Utas & Dokumen Saya**;
- **Selesai**.

Diskusi **dimulai dari halaman detail dokumen**. Ketik **@nama** agar rekan mendapat notifikasi.

![Gambar 31 — Diskusi di halaman detail dokumen.](images/panduan/13-diskusi-dokumen.png)
*Gambar 31. Diskusi di halaman detail dokumen.*


![Gambar 32 — Halaman Comment & Discussion.](images/panduan/32-diskusi.png)
*Gambar 32. Halaman Comment & Discussion.*


### 4.18 Reporting & KPI

KPI pengelolaan dokumen dan sistem manajemen, dihitung langsung dari data seluruh modul. KPI yang datanya belum ada ditandai **"Belum terukur"**, bukan diisi perkiraan. Isinya:

- pilih **Periode** (tahun);
- KPI Pengelolaan Dokumen;
- KPI Governance, Risiko & Audit;
- tren bulanan;
- waktu siklus per standar;
- dokumen paling sering diakses.

Tombol **Ekspor CSV** mengunduh data untuk Excel.

![Gambar 33 — Reporting & KPI.](images/panduan/33-reporting.png)
*Gambar 33. Reporting & KPI.*


### 4.19 Manajemen Pengguna & Hak Akses (System Administrator)

Fungsi halaman ini:

- Daftar akun beserta peran, fungsi, status (Aktif/Nonaktif), login terakhir, dan penanda *Belum ganti password awal*.
- Tombol **Pengguna Baru**, **Ubah**, **Reset password**, dan **Hapus akun**.
- **Matriks Akses Klasifikasi Dokumen** per peran.

![Gambar 34 — Manajemen Pengguna & Hak Akses.](images/panduan/34-pengguna.png)
*Gambar 34. Manajemen Pengguna & Hak Akses.*


### 4.20 Master Data (System Administrator)

Master Data mengelola data acuan:

- **Fungsi & Departemen**;
- **Standar** dan **Klausul** per standar (klausul inilah baris Compliance Matrix).

Data yang sudah dipakai dokumen tidak bisa dihapus sembarangan.

![Gambar 35 — Master Data.](images/panduan/36-master-data.png)
*Gambar 35. Master Data.*


### 4.21 Pengaturan Perusahaan & Pengaturan Penomoran (System Administrator)

- **Pengaturan Perusahaan**: **Logo Halaman Login** dan **Logo Sidebar**. Nama dan alamat perusahaan mengikuti data lisensi.
- **Pengaturan Penomoran Dokumen**: **Formula Penomoran** dengan token `{type}` (kode jenis), `{function}` (kode fungsi), `{year}` (4 digit tahun), `{yy}` (2 digit tahun), dan `{seq}` (nomor urut, **wajib di posisi terakhir**). Atur juga **Digit Nomor Urut**; **Contoh Hasil** tampil langsung saat Anda mengetik.

![Gambar 36 — Pengaturan Perusahaan (logo).](images/panduan/37-pengaturan-perusahaan.png)
*Gambar 36. Pengaturan Perusahaan (logo).*


![Gambar 37 — Pengaturan Penomoran Dokumen.](images/panduan/38-penomoran.png)
*Gambar 37. Pengaturan Penomoran Dokumen.*


### 4.22 Integration & API (System Administrator)

Integration & API menyimpan konfigurasi integrasi:

- **Email (SMTP)**, untuk notifikasi email. Gunakan tombol *Kirim Email Uji Ke* untuk mencoba.
- **Asisten AI (Claude)**, dengan Anthropic API Key.
- **LDAP**, **DocuSign**, dan **Google Drive**.

Status tiap integrasi: Terhubung, Belum Diuji, atau Gagal Terakhir Diuji.

![Gambar 38 — Integration & API.](images/panduan/39-integrasi.png)
*Gambar 38. Integration & API.*


### 4.23 System Administration (System Administrator)

Kesehatan server:

- versi PHP/Laravel dan database;
- zona waktu;
- cache/sesi/antrean;
- ukuran log dan penyimpanan dokumen;
- kecocokan jumlah berkas terdaftar dengan berkas di penyimpanan;
- versi aplikasi.

Setiap item bertanda **OK / Perhatian / Kritis**. Tersedia tombol **bersihkan cache**.

![Gambar 39 — System Administration (contoh dari server uji; daftar peringatan di server Anda bisa berbeda).](images/panduan/40-system-admin.png)
*Gambar 39. System Administration (contoh dari server uji; daftar peringatan di server Anda bisa berbeda).*


### 4.24 Audit Trail (System Administrator, Auditor)

Catatan **permanen dan tidak bisa diubah** atas semua aktivitas:

- login (berhasil/gagal);
- pembuatan dan perubahan data;
- perpindahan status beserta alasannya;
- unduhan berkas, dan sebagainya.

Bisa difilter per pengguna, jenis aksi, modul, dan tanggal.

![Gambar 40 — Audit Trail.](images/panduan/41-audit-trail.png)
*Gambar 40. Audit Trail.*


---

## 5. Panduan Penginputan (Langkah demi Langkah)

> Kolom bertanda wajib harus diisi; tombol simpan menolak jika ada yang kosong dan menampilkan pesan di bawah kolom. Semua penyimpanan tercatat di Audit Trail.

### 5.1 Membuat dokumen baru di register *(Document Drafter / Document Controller)*

1. Buka **Register Dokumen** lalu klik **Dokumen Baru**.
2. Isi formulir:

| Kolom | Isi | Wajib |
|---|---|---|
| **Judul** | Judul lengkap dokumen, mis. *Prosedur Tanggap Darurat* | Ya |
| **Jenis** | Kebijakan / Manual / SOP / Work Instruction / Formulir | Ya |
| **Fungsi/Departemen** | Fungsi pemilik dokumen (menentukan kode, mis. HSSE) | Ya |
| **Klasifikasi** | Public s.d. Top Secret (lihat 3.3) | Ya |
| **Standar Terkait** | Klik satu atau beberapa chip standar (boleh lebih dari satu) | Tidak |

3. Klik **Buat Dokumen**. Nomor (mis. SOP-HSSE-002) dibuat otomatis dan status awal adalah **Draft**.

![Gambar 41 — Formulir Dokumen Baru. Chip standar yang dipilih tampak tersorot.](images/panduan/09-form-dokumen-baru.png)
*Gambar 41. Formulir Dokumen Baru. Chip standar yang dipilih tampak tersorot.*


> Untuk dokumen yang **benar-benar baru** dan perlu rapat pembahasan, gunakan jalur **Tracking Penyusunan** (5.6–5.7). Jalur itu menghasilkan dokumen Released Rev 0 secara otomatis setelah disahkan.

### 5.2 Mengunggah berkas & mendorong dokumen sampai Released

1. Buka detail dokumen (klik barisnya di Register).
2. Di bagian **Berkas Dokumen**, klik **Choose File**, pilih berkas, lalu klik **Unggah**.
   - Berkas pertama otomatis menjadi **berkas utama**.
   - Untuk bisa dirilis, berkas utama **wajib PDF**, karena tanda air *UNCONTROLLED COPY* hanya bisa ditempel pada PDF.
3. Klik **Dorong ke: review**. Peran berikutnya otomatis mendapat notifikasi.
4. **Reviewer** membuka dokumen, meninjau, memberi catatan di **Diskusi** bila perlu, lalu klik **Dorong ke: approval**.
5. **Approver** klik **Dorong ke: released**. Tanggal berlaku dan tanggal tinjau ulang (+1 tahun) terisi otomatis.
6. Pendorongan juga bisa dilakukan dari **Papan Approval** dengan tombol di setiap kartu.

> Dokumen **Released** tidak bisa disunting diam-diam. Perubahan isi dilakukan lewat revisi oleh Document Controller. Hanya dokumen **Draft** yang boleh dihapus; selebihnya gunakan **Batalkan** atau **Cabut**.

### 5.3 Membekukan, mencabut, membatalkan, atau menandai dokumen digantikan *(Document Controller / System Administrator)*

1. Buka detail dokumen, lalu klik **Bekukan**, **Cabut**, **Batalkan**, atau **Tandai Digantikan**.
2. Pada jendela konfirmasi:
   - Isi **Alasan** (minimal 10 karakter).
   - Untuk **Tandai Digantikan**, isi juga **Kode Dokumen Pengganti** (mis. SOP-QA-002). Kode ini harus sudah ada di register.
3. Klik tombol konfirmasi. Status berubah, validitas menjadi *Tidak Berlaku*, dan alasan tercatat permanen.

![Gambar 42 — Jendela konfirmasi "Tandai Digantikan": wajib kode pengganti dan alasan.](images/panduan/12-aksi-siklus-hidup.png)
*Gambar 42. Jendela konfirmasi "Tandai Digantikan": wajib kode pengganti dan alasan.*


### 5.4 Berdiskusi pada dokumen

1. Buka detail dokumen dan gulir ke **Diskusi**.
2. Ketik komentar. Ketik **@** lalu nama rekan untuk menyebutnya; rekan tersebut mendapat notifikasi.
3. Klik **Kirim**. Gunakan **Balas** untuk menanggapi, **Sunting/Hapus** untuk komentar sendiri, dan **Tandai selesai** bila pembahasan tuntas.

### 5.5 Mengelola folder & kategori *(Document Controller / System Administrator)*

1. Buka **Folder Virtual & Kategori**.
2. **Folder baru**: isi **Nama Folder**, pilih **Di dalam** (folder induk, bila subfolder), isi **Keterangan**, lalu klik **Simpan**.
3. **Kategori baru**: isi **Nama Kategori**, pilih **Warna**, lalu klik **Simpan**.
4. Pilih folder lalu klik **Tambah Dokumen** untuk memasukkan dokumen. Satu dokumen boleh masuk ke beberapa folder.

### 5.6 Mengajukan permintaan dokumen baru *(Requester)*

1. Buka **Tracking Penyusunan Dokumen** lalu klik **Permintaan Baru**.
2. Isi formulir:

| Kolom | Isi | Wajib |
|---|---|---|
| **Judul Dokumen yang Diminta** | mis. *Prosedur Cuti Karyawan* | Ya |
| **Jenis Dokumen** | Kebijakan / Manual / SOP / Work Instruction / Formulir | Ya |
| **Fungsi/Departemen Pengaju** | Fungsi Anda | Ya |
| **Klasifikasi Awal** | Tingkat kerahasiaan | Ya |
| **Alasan Kebutuhan** | Latar belakang/dasar kebutuhan (mis. temuan audit, regulasi baru) | Ya |
| **Standar Terkait** | Chip standar acuan | Tidak |

3. Klik **Ajukan Permintaan**. Nomor permintaan (mis. **REQ-2026-003**) dibuat otomatis dan Document Controller mendapat notifikasi.

![Gambar 43 — Formulir Permintaan Baru penyusunan dokumen.](images/panduan/16b-form-permintaan.png)
*Gambar 43. Formulir Permintaan Baru penyusunan dokumen.*


> Tip: tab **Rancang Dokumen Baru** di **Asisten AI** dapat membuat rancangan awal lalu mengajukannya sebagai permintaan.

### 5.7 Menyusun dokumen sampai disahkan *(Document Controller → Drafter → Ratifier)*

1. **Penugasan (Document Controller).** Buka proyek, pilih penyusun di **Tugaskan ke…**, lalu klik **OK**. Alternatifnya:
   - Drafter mengambil sendiri lewat **Ambil & Mulai Susun**.
   - Permintaan yang tidak layak bisa di-**Tolak** dengan alasan.
2. **Undangan rapat (Drafter).** Klik **Undangan Rapat**, isi **Agenda**, **Waktu**, dan **Tempat**, lalu klik **Jadwalkan**.
3. **Pelaksanaan rapat.** Setelah rapat berlangsung, klik **Tandai Sudah Dilaksanakan**, lalu lengkapi:
   - **Anggaran Rapat** dan **Foto** kegiatan;
   - **Notulen**: tulis ringkasan lalu klik **Simpan Notulen**, dan/atau **Unggah Bukti Notulen**;
   - **Daftar Hadir & TTD**: tambahkan peserta (nama, jabatan) lalu minta peserta **tanda tangan** di kotak tanda tangan layar (mouse/jari).
4. **Finalisasi (Drafter).** Klik **Finalisasi Dokumen**, isi **Ringkasan/Isi Final**, lalu unggah **Berkas Final (PDF)**, yang wajib PDF. Tombol finalisasi baru aktif setelah ada rapat yang dilaksanakan.
5. **Pengesahan (Ratifier).** Periksa berkas final, lalu pilih salah satu:
   - klik **Sahkan Dokumen**;
   - atau **Kembalikan** ke penyusun dengan catatan perbaikan.
6. **Masuk register.** Setelah disahkan, sistem otomatis membuat dokumen baru berstatus **Released Rev 0** dengan nomor resmi, dan berkas final menjadi berkas utamanya.

![Gambar 44 — Formulir Undangan Rapat Pembahasan: isi Agenda, Waktu, dan Tempat, lalu klik Jadwalkan.](images/panduan/18-rapat-pembahasan.png)
*Gambar 44. Formulir Undangan Rapat Pembahasan: isi Agenda, Waktu, dan Tempat, lalu klik Jadwalkan.*


### 5.8 Mendaftarkan rekaman & mengatur retensi *(Document Controller / Compliance & Risk Admin)*

**A. Membuat seri rekaman (Jadwal Retensi Arsip).** Lakukan sekali per jenis rekaman.

1. Buka **Retention & Archive** lalu klik **Tambah Seri**.
2. Isi kolom berikut:

| Kolom | Contoh |
|---|---|
| **Kode Seri** | REK-K3 (huruf besar/angka/titik/strip) |
| **Nama Seri** | Rekaman Inspeksi K3 |
| **Unit Pengolah** | HSSE |
| **Retensi Aktif (th)** | 2 |
| **Retensi Inaktif (th)** | 3 |
| **Keterangan** | Dimusnahkan / Permanen / Dinilai kembali |
| **Dasar Hukum/Alasan Retensi** | PP 50/2012 |
| **Deskripsi** | opsional |

3. Klik **Simpan**.

**B. Mendaftarkan rekaman.**

1. Buka **Records Register** lalu klik **Daftarkan Rekaman**.
2. Isi kolom berikut:
   - **Seri Rekaman (JRA)** dan **Judul Rekaman**;
   - **Tanggal Rekaman**, yang tidak boleh di masa depan;
   - **Unit**;
   - **Media**: Fisik, Elektronik, atau Hybrid;
   - **Lokasi Simpan**, mis. *Lemari arsip QA-02*;
   - **Klasifikasi** dan **Deskripsi**.
3. Klik **Daftarkan**. Jatuh tempo inaktif dan musnah dihitung otomatis dari seri.

![Gambar 45 — Formulir Daftarkan Rekaman.](images/panduan/20-form-rekaman.png)
*Gambar 45. Formulir Daftarkan Rekaman.*


**C. Aksi rekaman.** Buka detail rekaman di Records Register, atau gunakan daftar kerja di Retention & Archive:

- **Pindahkan ke Inaktif**;
- **Legal Hold** (tahan pemusnahan) dan lepaskan kembali;
- **Musnahkan**, dengan nomor berita acara pemusnahan;
- **Serahkan Permanen**.

Pemusnahan dan penyerahan permanen hanya oleh **Ratifier** atau **Compliance & Risk Admin**.

### 5.9 Menilai Compliance Matrix *(Compliance & Risk Admin)*

1. Buka **Compliance Matrix** dan pilih standar pada filter.
2. Klik sel pertemuan **klausul × dokumen**.
3. Pilih **Compliant / Partial / Gap**, isi **Catatan** (mis. bagian dokumen yang memenuhi), lalu simpan.
4. Untuk gap, gunakan **Buat Temuan** di bagian *Gap Analysis & Tindak Lanjut* agar tindak lanjutnya tercatat sebagai CAPA.

### 5.10 Menambah peraturan & evaluasi kepatuhan *(Compliance & Risk Admin)*

1. Buka **Legal Register** lalu klik **Tambah Peraturan**.
2. Isi kolom berikut:

| Kolom | Contoh |
|---|---|
| **Judul Peraturan** | Penerapan Sistem Manajemen K3 |
| **Nomor** | PP No. 50 Tahun 2012 |
| **Jenis** | UU / PP / Perpres / Permen / Perda / Keputusan / SNI / Lainnya |
| **Penerbit**, **Tanggal Terbit** | Pemerintah RI, 12-04-2012 |
| **Kategori** | Lingkungan / K3 / Ketenagakerjaan / Mutu / Keamanan Informasi / Anti Penyuapan / Umum |
| **Ringkasan**, **Pasal yang Relevan**, **Kewajiban yang Harus Dipenuhi** | teks bebas |
| **Fungsi Penanggung Jawab**, **PIC** | HSSE, Manajer HSSE |
| **Jadwal Evaluasi Pertama** | tanggal |

3. Klik simpan. Kode peraturan dibuat otomatis.
4. **Evaluasi kepatuhan**: buka peraturan dan tambahkan evaluasi.
   - Isi **Hasil** (Patuh / Patuh Sebagian / Tidak Patuh).
   - Isi **Tanggal Evaluasi** (tidak boleh di masa depan), **Bukti Pemenuhan**, **Catatan**, dan **Evaluasi Berikutnya**.

![Gambar 46 — Formulir Tambah Peraturan.](images/panduan/24-form-peraturan.png)
*Gambar 46. Formulir Tambah Peraturan.*


### 5.11 Menambah risiko & kontrol *(Function Head / Compliance & Risk Admin)*

1. Buka **Register Risiko** lalu klik **Risiko Baru**.
2. Isi kolom berikut:

| Kolom | Isi |
|---|---|
| **Judul Risiko**, **Deskripsi** | mis. *Kebocoran data pribadi karyawan* |
| **Kategori** | Strategis / Operasional / Kepatuhan / Keuangan / Keselamatan / Keamanan / Lingkungan / Reputasi |
| **Fungsi/Departemen**, **Pemilik Risiko (Owner)** | Information Security, Manajer IT |
| **Likelihood** & **Impact** *inherent* | 1–5 (sebelum kontrol) |
| **Likelihood** & **Impact** *residual* | 1–5 (setelah kontrol) |
| **Perlakuan Risiko** | Hindari / Kurangi / Alihkan / Terima |
| **Rencana Perlakuan** | langkah penanganan |
| **Status** | Teridentifikasi / Dinilai / Ditangani / Dipantau / Ditutup |
| **Standar Terkait** | chip standar |

3. Klik **Simpan**. Level (Rendah s.d. Ekstrem) dihitung otomatis dan risiko muncul di Peta Panas.
4. Buka risiko lalu tambahkan **kontrol** (mis. *Enkripsi data saat disimpan*).

![Gambar 47 — Formulir Risiko Baru.](images/panduan/26-form-risiko.png)
*Gambar 47. Formulir Risiko Baru.*


### 5.12 Menjadwalkan & melaksanakan audit *(Auditor / Compliance & Risk Admin)*

1. Buka **Audit Internal** (atau **Audit Eksternal**) lalu klik **Jadwalkan Audit**.
2. Isi formulir:
   - **Judul Audit** dan **Jenis Audit**;
   - **Tujuan** dan **Ruang Lingkup**;
   - **Fungsi/Departemen Diaudit**;
   - **Ketua Tim Audit** dan **Anggota Tim Audit**;
   - **Standar/Kriteria Audit**;
   - **Rencana Mulai** dan **Rencana Selesai**.

   Untuk audit eksternal, isi juga nama lembaga dan **No. Referensi**. Lalu simpan.
3. Saat audit dimulai, klik **Mulai Pelaksanaan**. Status berubah menjadi *Berlangsung*.
4. **Jadwal sesi**: tambahkan sesi dengan kolom berikut, lalu simpan:
   - **Mulai** dan **Selesai**;
   - **Proses / Klausul yang Diaudit**;
   - **Fungsi Auditee**, **Auditee**, dan **Auditor**;
   - **Lokasi** dan **Catatan**.
5. **Checklist**: tambahkan butir **Klausul/Kriteria** dan **Pertanyaan / Hal yang Diperiksa**, lalu isi:
   - **Hasil**: Sesuai, NC Minor, NC Mayor, OFI, Observasi, atau N/A;
   - **Bukti Objektif** dan **Catatan Auditor**.
6. Untuk butir bernilai ketidaksesuaian, klik **Jadikan temuan** agar langsung masuk Register Temuan & CAPA.
7. Setelah selesai, klik **Selesaikan Audit** dan isi **Kesimpulan**.

### 5.13 Mencatat temuan & menuntaskan CAPA *(Auditor, Document Controller, Function Head, Compliance & Risk Admin)*

1. Buka **Register Temuan & CAPA** lalu klik **Temuan Baru**. Temuan juga bisa berasal dari checklist audit atau dari Compliance Matrix.
2. Isi formulir:

| Kolom | Isi |
|---|---|
| **Jenis** | NC Mayor / NC Minor / OFI / Observasi / Strength |
| **Sumber**, **Referensi Audit** | Audit internal / eksternal / lainnya; nama audit |
| **Referensi Klausul** | mis. ISO 9001 7.2 |
| **Judul Temuan**, **Deskripsi**, **Bukti** | uraian temuan dan bukti objektif |
| **Fungsi/Departemen**, **Owner Tindak Lanjut** | fungsi dan penanggung jawab |
| **Diangkat Oleh**, **Tenggat** | nama auditor, batas waktu |
| **Standar Terkait** | chip standar |

3. Klik **Simpan**. Status awal: **Terbuka**.
4. Klik **Rincian & CAPA** lalu isi **Akar Masalah (Root Cause)**. Status menjadi *RCA*.
5. Tambahkan **tindakan** (Korektif / Preventif) dengan deskripsi, **PIC**, dan tenggat. Perbarui status tindakan sampai *Selesai*.
6. Tambahkan **verifikasi efektivitas**:
   - metode: tinjauan dokumen, wawancara, observasi, atau sampling;
   - nyatakan efektif atau tidak;
   - isi catatan.
7. **Tutup** temuan setelah verifikasi efektif, atau **Tolak Temuan** bila tidak valid. Penutupan hanya oleh **Compliance & Risk Admin**.

### 5.14 Tinjauan manajemen *(Ratifier / Compliance & Risk Admin)*

1. Buka **Tinjauan Manajemen** lalu klik **Jadwalkan Rapat**.
2. Isi **Judul Rapat**, **Tanggal Rapat**, **Pimpinan Rapat**, dan **Peserta**, lalu simpan.
3. Saat rapat, buka rapat lalu isi notulen:
   - **Input (9.3.2)**: status tindak lanjut sebelumnya, perubahan internal/eksternal, ringkasan kinerja, kecukupan sumber daya, efektivitas tindakan risiko/peluang, dan peluang perbaikan.
   - **Output (9.3.3)**: keputusan, kebutuhan sumber daya, dan perubahan sistem.

   Klik **Simpan Notulen**. Gunakan panel *Data Terkini* sebagai bahan.
4. Tambahkan **tindak lanjut** (deskripsi, PIC, tenggat).
5. Klik **Selesaikan Rapat**. Notulen terkunci sebagai rekaman.

### 5.15 Menambah pengguna & mereset password *(System Administrator)*

1. Buka **Manajemen Pengguna & Hak Akses** lalu klik **Pengguna Baru**.
2. Isi kolom berikut:
   - **Nama**;
   - **Email**, yang dipakai untuk login dan harus unik;
   - **Fungsi/Departemen**;
   - **Peran**: centang satu atau lebih (lihat Bagian 6).
3. Klik simpan. Jendela **Password Sementara** menampilkan password acak (12 karakter) **satu kali saja**.
   - Salin password itu dan sampaikan ke pengguna lewat jalur aman.
   - Pengguna wajib menggantinya saat login pertama.
4. **Reset password**: klik ikon kunci pada baris pengguna. Password sementara baru dibuat dan kunci akun (jika terkunci) dibuka.
5. **Nonaktifkan** akun lewat **Ubah**, lalu matikan status Aktif. Cara ini lebih baik daripada menghapus karena riwayat aktivitas tetap utuh.

![Gambar 48 — Formulir Pengguna Baru: nama, email, fungsi, dan peran.](images/panduan/35-form-pengguna.png)
*Gambar 48. Formulir Pengguna Baru: nama, email, fungsi, dan peran.*


### 5.16 Master data, logo & penomoran *(System Administrator)*

- **Master Data**: pilih tab **Fungsi & Departemen**, **Standar**, atau **Klausul**. Tambah atau ubah dengan mengisi **Nama** dan kode, lalu simpan.
- **Pengaturan Perusahaan**: unggah **Logo Halaman Login** dan **Logo Sidebar**.
- **Pengaturan Penomoran**:
  1. Ubah **Formula Penomoran**, mis. `{type}/{function}/{year}/{seq}`.
  2. Atur **Digit Nomor Urut**.
  3. Periksa **Contoh Hasil**, lalu simpan. Formula baru berlaku untuk dokumen berikutnya; nomor dokumen lama tidak berubah.
- **Integration & API**:
  1. Isi pengaturan SMTP agar notifikasi terkirim via email, lalu klik **Kirim Email Uji Ke** untuk mencoba.
  2. Isi API Key Anthropic untuk mengaktifkan Asisten AI.

---

## 6. Matriks Hak Akses per Peran

Singkatan: **Req** = Requester, **Drf** = Document Drafter, **Rev** = Reviewer, **Apr** = Approver, **DC** = Document Controller, **Rat** = Ratifier, **FH** = Function/Department Head, **CRA** = Compliance & Risk Admin, **SA** = System Administrator, **Aud** = Auditor, **Vw** = Viewer. Satu akun boleh memiliki **lebih dari satu peran**; hak aksesnya adalah gabungan.

| Kemampuan | Req | Drf | Rev | Apr | DC | Rat | FH | CRA | SA | Aud | Vw |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Dashboard, Register (dokumen Released), Folder, Knowledge Base, Diskusi | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Ajukan permintaan penyusunan | ✓ | | | | | | | | | | |
| Buat dokumen & susun draf |  | ✓ | | | ✓ | | | | | | |
| Dorong Draft → Review | | ✓ | | | ✓ | | | | | | |
| Dorong Review → Approval | | | ✓ | | ✓ | | | | | | |
| Dorong Approval → Released | | | | ✓ | ✓ | | | | | | |
| Dorong Released → Obsolete | | | | | ✓ | ✓ | | | | | |
| Bekukan / Cabut / Batalkan / Digantikan | | | | | ✓ | | | | ✓ | | |
| Sahkan proyek penyusunan | | | | | | ✓ | | | | | |
| Kelola folder & kategori | | | | | ✓ | | | | ✓ | | |
| Papan Approval | | ✓ | ✓ | ✓ | ✓ | ✓ | | | ✓ | ✓ | |
| Tracking Penyusunan | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | | | ✓ | ✓ | |
| Lihat Records & Retensi | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Daftarkan / kelola rekaman & seri | | | | | ✓ | | | ✓ | | | |
| Musnahkan / serahkan permanen | | | | | | ✓ | | ✓ | | | |
| Lihat Legal Register | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Kelola peraturan & evaluasi | | | | | | | | ✓ | | | |
| Lihat Register Risiko | ✓ | ✓ | ✓ | ✓ | ✓ | | ✓ | ✓ | ✓ | ✓ | ✓ |
| Kelola risiko & kontrol | | | | | | | ✓ | ✓ | | | |
| Compliance Matrix & Reporting (lihat) | | | | | ✓ | | ✓ | ✓ | | ✓ | |
| Menilai Compliance Matrix | | | | | | | | ✓ | | | |
| Lihat program audit | | | | ✓ | ✓ | ✓ | ✓ | ✓ | | ✓ | |
| Jadwalkan & laksanakan audit | | | | | | | | ✓ | | ✓ | |
| Catat temuan & kelola CAPA | | | | | ✓ | | ✓ | ✓ | | ✓ | |
| Tutup temuan | | | | | | | | ✓ | | | |
| Lihat Tinjauan Manajemen | ✓ | | | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Kelola Tinjauan Manajemen | | | | | | ✓ | | ✓ | | | |
| Asisten AI | ✓ | ✓ | | | ✓ | | ✓ | ✓ | | | |
| Pengguna, Master Data, Pengaturan, Integrasi, System Admin | | | | | | | | | ✓ | | |
| Audit Trail | | | | | | | | | ✓ | ✓ | |
| Izin klasifikasi tertinggi | Int | Rst | Rst | Conf | Sec | TS | Rst | Conf | Int | Sec | Int |

*Int = Internal, Rst = Restricted, Conf = Confidential, Sec = Secret, TS = Top Secret. Untuk dokumen milik fungsi sendiri, izin naik satu tingkat (maksimal Secret).*

---

## 7. Skenario Lengkap: Dari Permintaan sampai Dokumen Resmi

Contoh: HC membutuhkan **SOP Rekrutmen & Seleksi Karyawan**.

| # | Siapa | Menu | Langkah |
|---|---|---|---|
| 1 | Maya (Requester, HC) | Tracking Penyusunan → **Permintaan Baru** | Isi judul, jenis SOP, fungsi HC, klasifikasi Internal, dan alasan. Nomor REQ-2026-001 terbit. |
| 2 | Dewi (Document Controller) | Detail proyek → **Tugaskan ke…** | Menugaskan Budi sebagai penyusun. Budi mendapat notifikasi. |
| 3 | Budi (Drafter) | Detail proyek → **Undangan Rapat** | Menjadwalkan rapat pembahasan 15 Des, 09.00, Ruang Rapat Lt. 3. |
| 4 | Budi | Rapat → **Tandai Sudah Dilaksanakan** | Mengisi anggaran, foto, notulen, serta daftar hadir dan tanda tangan peserta. |
| 5 | Budi | **Finalisasi Dokumen** | Mengunggah PDF final dan ringkasan isi. |
| 6 | Hendra (Ratifier) | **Sahkan Dokumen** | Dokumen masuk Register sebagai **SOP-HC-001**, Released Rev 0, berlaku hari ini, tinjau ulang +1 tahun. |
| 7 | Semua karyawan | Register / Knowledge Base | Membaca SOP. Tombol **Lihat** menampilkan salinan berwatermark. |
| 8 | Agus (Auditor) | Audit Internal → checklist | Memeriksa penerapan SOP; bila ada ketidaksesuaian, klik **Jadikan temuan**. |
| 9 | Sari (Compliance Admin) | Temuan & CAPA → Compliance Matrix | Memantau CAPA sampai ditutup dan menilai klausul ISO 9001 7.1.2 sebagai *Compliant*. |
| 10 | Dewi (DC), setahun kemudian | Dashboard → *Tinjauan ≤30 Hari* | Meninjau ulang. Bila diganti versi baru, gunakan **Tandai Digantikan**. |

---

## 8. Tips, Aturan Penting & Batasan

1. **Menu abu-abu adalah hal normal.** Menu itu di luar hak akses peran Anda. Bila Anda membutuhkannya, minta System Administrator menambah peran pada akun Anda.
2. **Dokumen tidak muncul di daftar?** Kemungkinan klasifikasinya di atas izin Anda (lihat 3.3), atau dokumen masih Draft/Review milik orang lain.
3. **Rilis wajib PDF.** Konversikan Word/Excel ke PDF sebelum mengunggah berkas utama.
4. **Unduhan berkas asli** hanya untuk Document Controller. Pengguna lain memakai **Lihat**, yang menampilkan salinan bertanda air *UNCONTROLLED COPY* (termasuk saat dicetak).
5. **Semua tindakan tercatat** di Audit Trail dan tidak bisa dihapus. Isilah alasan dengan jelas.
6. **Hapus vs batalkan:** hanya Draft yang bisa dihapus. Dokumen yang sudah berjalan dibatalkan atau dicabut.
7. **Asisten AI** baru aktif setelah admin mengisi API Key. **Notifikasi email** baru terkirim setelah SMTP dikonfigurasi; notifikasi di aplikasi (lonceng) tetap berjalan tanpa itu.
8. **Pencarian** belum membaca teks di dalam PDF. Isi judul, kata kunci, dan ringkasan dokumen dengan baik agar mudah ditemukan.
9. Ukuran berkas maksimal **25 MB** per unggahan.
10. Jangan berbagi akun. Setiap tindakan tercatat atas nama pemilik akun.

---

## 9. Tanya Jawab (FAQ)

**T: Di mana alamat aplikasinya, dan apa user/password-nya?**
J: Alamatnya **https://edmsv2.semestateknologiutama.com**. Tidak ada user/password bersama. Minta akun ke System Administrator; Anda akan menerima email login dan password sementara yang wajib diganti saat login pertama.

**T: Saya lupa password.**
J: Hubungi System Administrator untuk **Reset password**. Anda akan mendapat password sementara baru.

**T: Akun saya terkunci.**
J: Setelah 5 kali salah password, akun terkunci 15 menit. Tunggu, atau minta admin mereset password (reset juga membuka kunci).

**T: Tombol "Dorong ke …" tidak muncul.**
J: Peran Anda tidak berwenang untuk tahap tersebut (lihat 3.1). Contohnya, hanya Reviewer atau Document Controller yang bisa mendorong dari Review.

**T: Muncul pesan "Dokumen terkontrol wajib berformat PDF sebelum bisa dirilis".**
J: Berkas utama masih Word/Excel. Unggah versi PDF sebagai berkas utama, lalu ulangi.

**T: Bagaimana cara merevisi dokumen yang sudah Released?**
J: Hubungi Document Controller. Dokumen Released hanya bisa diubah oleh Document Controller. Untuk versi baru yang menggantikan, buat dokumen baru lalu tandai dokumen lama **Digantikan** dengan kode penggantinya.

**T: Apa beda Register Dokumen dan Tracking Penyusunan?**
J: **Register** adalah daftar induk dokumen terkontrol. **Tracking Penyusunan** adalah jejak proses pembuatan dokumen baru (rapat, notulen, tanda tangan) sampai disahkan. Setelah disahkan, dokumen otomatis masuk Register.

**T: Apa beda Records (rekaman) dan Dokumen?**
J: **Dokumen** adalah aturan yang dipakai berulang (kebijakan, SOP). **Rekaman** adalah bukti kegiatan yang sudah terjadi (checklist inspeksi, laporan audit), dengan masa simpan (retensi) tertentu.

**T: Layar menampilkan "Lisensi tidak aktif".**
J: Lisensi aplikasi perlu diperpanjang oleh penyedia layanan. Hubungi administrator. Data Anda tetap aman.
