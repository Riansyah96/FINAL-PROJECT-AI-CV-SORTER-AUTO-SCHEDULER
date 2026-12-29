# AI CV Sorter & Auto-Scheduler RAPI

Otomasi rekrutmen end-to-end berbasis **n8n** untuk menerima lamaran, mengevaluasi CV menggunakan Google Gemini, mengelola persetujuan HRD, menjadwalkan interview melalui Google Calendar, serta memproses keputusan akhir kandidat pasca-interview.

Folder ini berisi dua workflow n8n dalam format JSON:

1. `AI_CV_Sorter_Auto-Scheduler_RAPI.json` — penerimaan, evaluasi, persetujuan, dan penjadwalan interview.
2. `Post-Interview_Decision_RAPI.json` — pemeriksaan kandidat setelah interview dan keputusan final HIRED/NOT HIRED.

> Contoh identitas yang digunakan: **PAUL JAYA GROUP**, email HRD `ai03fp2026@gmail.com`, dan Spreadsheet ID `1vBDm1Sl7Ehv_qNQpkWRkXOKK7u1VAe6iJcRv974TvZU`. Pastikan nilai-nilai ini diganti sebelum deployment produksi.

## Ringkasan Fitur

- Form lamaran untuk Full-Time atau Magang.
- Upload CV PDF ke Google Drive.
- Ekstraksi teks otomatis dari CV PDF.
- Pemeriksaan kuota/headcount per divisi.
- Evaluasi CV terhadap Job Description menggunakan Gemini.
- Skor kandidat 0–100, ringkasan, kelebihan, kekurangan, dan rekomendasi AI.
- Pembuatan tiga pertanyaan wawancara teknis.
- Penyimpanan seluruh data kandidat pada Google Sheets.
- Persetujuan HRD melalui email interaktif `sendAndWait`.
- Penjadwalan interview otomatis dengan pencarian slot kosong.
- Pembuatan Google Meet dan undangan email kepada kandidat.
- Pemeriksaan kandidat yang interview-nya sudah selesai, setiap satu jam.
- Keputusan akhir HRD melalui email interaktif.
- Pembaruan kuota divisi untuk kandidat yang diterima.
- Notifikasi Telegram untuk top-tier candidate, keputusan, dan error.
- Logging analitik dan penanganan error workflow.

## Arsitektur Sistem

```mermaid
flowchart TD
    A[Candidate membuka Form n8n] --> B[Upload CV ke Google Drive]
    B --> C[Ekstraksi teks PDF]
    C --> D[Siapkan data pelamar]
    D --> E{Kuota divisi tersedia?}
    E -->|Tidak| F[Email kuota penuh]
    E -->|Ya| G[Ambil Job Description]
    G --> H[Gemini evaluasi CV]
    H --> I[Skor, ringkasan, kekuatan, kekurangan]
    I --> J[Gemini membuat 3 pertanyaan interview]
    J --> K[Simpan ke sheet Pelamar]
    K --> L[Notifikasi Telegram jika skor >= 90]
    K --> M[Email review interaktif ke HRD]
    M --> N{HRD menyetujui?}
    N -->|Tidak| O[Generate dan kirim email penolakan]
    N -->|Ya| P[Cari slot kosong 14 hari]
    P --> Q[Buat event Google Calendar/Meet]
    Q --> R[Kirim undangan interview]
    R --> S[Status Interview Scheduled]

    S --> T[Schedule Trigger tiap 1 jam]
    T --> U[Ambil kandidat dengan status Interview Scheduled]
    U --> V{Interview sudah selesai?}
    V -->|Ya| W[Tandai Awaiting Final Decision]
    W --> X[Email keputusan final ke HRD]
    X --> Y{Diterima atau tidak diterima?}
    Y -->|Diterima| Z[Email penerimaan + tambah Terisi divisi]
    Y -->|Tidak| AA[Email penolakan pasca-interview]
    Z --> AB[Status Hired]
    AA --> AC[Status Not Hired]
    AB --> AD[Log Analytics dan Telegram]
    AC --> AD
```

## Workflow 1: Penerimaan dan Penjadwalan

File: `AI_CV_Sorter_Auto-Scheduler_RAPI.json`

### Pemicu

Workflow dimulai dari `Form Trigger (Candidate Submission)` dengan field:

- Nama Lengkap
- Email
- Jalur Pendaftaran: `Full-Time` atau `Magang`
- Divisi: Engineering, Marketing, Finance, Human Resources, Operations
- CV PDF

### Tahapan utama

1. **Simpan CV** ke folder Google Drive yang dikonfigurasi.
2. **Ekstrak teks PDF** menggunakan node `Extract from File`.
3. **Gabungkan data** dari formulir, nama file, link CV, dan teks CV.
4. **Buat ID pelamar** dengan format `APL-<timestamp>-<angka acak>`.
5. **Cek kuota divisi** pada sheet `Divisi_Kuota`.
6. Jika kuota penuh, kirim email pemberitahuan dan hentikan proses pelamar.
7. Jika kuota tersedia, ambil Job Description dari sheet `Job_Description` berdasarkan divisi.
8. Gemini mengevaluasi CV dan menghasilkan JSON:
   - `score`
   - `track`
   - `summary`
   - `strengths`
   - `weaknesses`
   - `hiring_recommendation` (`YES`, `NO`, atau `MAYBE`)
9. Gemini menghasilkan tiga pertanyaan wawancara dalam Bahasa Indonesia.
10. Data kandidat disimpan ke sheet `Pelamar`.
11. Kandidat dengan skor 90–100 dikirim sebagai Top Tier melalui Telegram.
12. Konfirmasi lamaran dikirim kepada kandidat.
13. Ringkasan pelamar dikirim ke HRD melalui Gmail/Telegram.
14. HRD menyetujui atau menolak dari email interaktif.

### Keputusan HRD tahap awal

- **Setujui:** sistem mencari slot interview pada 14 hari kerja ke depan, membangun Google Meet, mengirim undangan, dan mengubah status menjadi `Interview Scheduled`.
- **Tolak:** Gemini membuat email penolakan, Gmail mengirimkannya, dan status sheet menjadi `Rejected`.

### Penjadwalan

Slot tersedia dicari pada:

- Hari kerja Senin–Jumat.
- Jam 10.00 WIB dan 14.00 WIB.
- Durasi satu jam.
- Dalam rentang maksimal 14 hari ke depan.

Sistem memeriksa event pada Google Calendar dan memilih slot yang tidak bentrok.

### Status pelamar workflow pertama

| Status | Arti |
|---|---|
| `Menunggu Review HRD` | Data tersimpan dan menunggu keputusan HRD awal |
| `Interview Scheduled` | Disetujui dan memiliki jadwal interview |
| `Rejected` | Ditolak pada tahap review CV |
| `Menunggu Keputusan Final` | Hasil interview selesai dan menunggu keputusan akhir HRD |
| `Hired` | Diterima pada keputusan final |
| `Not Hired (Post-Interview)` | Tidak diterima pada keputusan final |

## Workflow 2: Keputusan Pasca-Interview

File: `Post-Interview_Decision_RAPI.json`

### Pemicu

- Schedule Trigger setiap satu jam.
- Manual Trigger untuk testing semua kandidat berstatus `Interview Scheduled`.

### Tahapan utama

1. Ambil baris kandidat berstatus `Interview Scheduled` dari sheet `Pelamar`.
2. Parse jadwal interview berbahasa Indonesia dengan pola contoh:
   `Jumat, 20 November 2026 pukul 10.00 WIB`.
3. Tambah durasi satu jam untuk mendapatkan perkiraan waktu selesai.
4. Pada mode schedule, proses hanya kandidat yang waktu intervieenya sudah lewat.
5. Pada mode manual, proses semua kandidat `Interview Scheduled` untuk pengujian.
6. Ubah status menjadi `Awaiting Final Decision`.
7. Kirim pengingat Telegram.
8. Kirim email interaktif kepada HRD berisi:
   - Keputusan Akhir: Diterima atau Tidak Diterima.
   - Catatan Interviewer.
   - Tanggal mulai/onboarding, bersifat opsional.
9. Update data dan kirim email hasil akhir kepada kandidat.

### Jalur Diterima

- Membuat email penerimaan/welcome dengan Gemini.
- Mengirim email penerimaan ke kandidat.
- Mengubah status pelamar menjadi `Hired`.
- Mengisi `Keputusan Final`, `Catatan Interview`, dan `Tanggal Keputusan Final`.
- Menambah nilai `Terisi` pada sheet `Divisi_Kuota`.
- Menambah record ke sheet `Analytics`.

### Jalur Tidak Diterima

- Membuat email penolakan pasca-interview yang empatik.
- Mengirim email penolakan.
- Mengubah status menjadi `Not Hired (Post-Interview)`.
- Mengisi keputusan dan catatan interview.
- Menambah record ke sheet `Analytics`.

## Integrasi yang Digunakan

| Integrasi | Fungsi |
|---|---|
| n8n Form Trigger | Menerima data lamaran |
| Google Drive | Penyimpanan CV PDF |
| Extract from File | Ekstraksi teks PDF |
| Google Sheets | Master kandidat, kuota, Job Description, dan analytics |
| Google Gemini | Evaluasi CV, pertanyaan interview, dan pembuatan email |
| Gmail | Konfirmasi, undangan, keputusan, dan penolakan |
| Google Calendar | Pengecekan slot dan pembuatan event/Meet |
| Telegram | Alert top-tier, keputusan final, pengingat, dan error |
| n8n Send-and-Wait | Persetujuan HRD dan keputusan akhir lewat email |

## Struktur Google Sheets yang Diharapkan

Workflow menggunakan satu spreadsheet dengan kemungkinan sheet berikut:

### `Pelamar`

Kolom yang direferensikan oleh workflow:

- `ID Pelamar`
- `Tanggal Daftar`
- `Nama`
- `Email`
- `Divisi`
- `Jalur`
- `Skor`
- `Ringkasan`
- `Kekuatan`
- `Kekurangan`
- `Pertanyaan Wawancara`
- `Link CV`
- `Status`
- `Rekomendasi AI`
- `Keputusan HRD`
- `Tanggal Keputusan`
- `Jadwal Interview`
- `Keputusan Final`
- `Catatan Interview`
- `Tanggal Keputusan Final`

### `Divisi_Kuota`

- `Divisi`
- `Kuota`
- `Terisi`

Divisi yang tersedia saat ini mengikuti pilihan formulir: Engineering, Marketing, Finance, Human Resources, dan Operations.

### `Job_Description`

- `Divisi`
- Kolom deskripsi/job requirements sesuai kebutuhan. Semua kolom teks non-kosong pada baris divisi yang cocok akan dikirim sebagai konteks kepada Gemini.

### `Analytics`

Kolom minimum:

- `Tanggal`
- `Nama`
- `Email`
- `Divisi`
- `Jalur`
- `Skor`
- `Status`

## Konfigurasi sebelum Deploy

1. Import kedua file JSON ke n8n.
2. Buat kredensial:
   - Google Drive OAuth2.
   - Google Sheets OAuth2.
   - Gmail OAuth2.
   - Google Calendar OAuth2.
   - Google Gemini/Google PaLM API.
   - Telegram Bot API.
3. Ganti Google Spreadsheet ID pada seluruh node Sheets.
4. Pastikan `Pelamar`, `Divisi_Kuota`, `Job_Description`, dan `Analytics` tersedia.
5. Sesuaikan nama sheet atau gid sesuai spreadsheet Anda.
6. Ganti folder Google Drive ID pada node upload CV.
7. Ganti email HRD pada kode berikut:
   - `Code (Prepare Applicant Data)`
   - `Code (Filter Interview yang Sudah Selesai)`
8. Ganti nama perusahaan dan zona waktu bila diperlukan.
9. Ganti Chat ID Telegram.
10. Ganti akun kalender yang digunakan sebagai kalender interview.
11. Aktifkan Error Trigger pada setiap workflow.
12. Jalankan Manual Trigger untuk pengujian pasca-interview.

## Penanganan Error

Setiap workflow memiliki `Error Trigger Handler` yang mengirim pesan ke Telegram berisi:

- Nama workflow.
- Node terakhir yang dieksekusi.
- Pesan error.

Karena Telegram dan kredensial adalah konfigurasi eksternal, kegagalan koneksi atau pergantian akun dapat menghentikan pengiriman notifikasi. Setiap node Gemini memiliki retry up to tiga kali dengan jeda tiga detik.

## Batasan dan Pertimbangan

- Hanya CV berbasis teks/PDF yang dapat diekstrak dengan baik; CV hasil scan/gambar perlu OCR tambahan.
- Teks CV dibatasi maksimum 15.000 karakter pada tahap persiapan.
- Gemini dapat menghasilkan format yang tidak tepat, meskipun workflow berusaha mengambil JSON dari output.
- Penjadwalan menganggap semua hari Senin–Jumat sebagai hari kerja dan tidak membaca kalender libur perusahaan.
- Parsing jadwal Indonesia mengharapkan format tanggal yang konsisten.
- Durasi interview diasumsikan satu jam.
- Workflow belum memiliki lock/atomic update untuk perubahan kuota dan bisa mengalami race condition bila lamaran diproses bersamaan.
- Tidak ada mekanisme verifikasi ulang token persetujuan pada README ini; keamanan email approval bergantung pada fitur n8n `sendAndWait` dan konfigurasi instance.
- Credential IDs yang tersimpan di JSON merupakan referensi instance n8n dan tidak boleh dipublikasikan tanpa audit keamanan.

## Cara Import dan Menjalankan

1. Buka dashboard n8n.
2. Pilih **Import from File**.
3. Import `AI_CV_Sorter_Auto-Scheduler_RAPI.json`.
4. Hubungkan semua kredensial.
5. Sesuaikan Spreadsheet, Drive, dan Calendar.
6. Aktifkan workflow penerimaan.
7. Import `Post-Interview_Decision_RAPI.json`.
8. Aktifkan workflow pasca-interview atau gunakan Manual Trigger untuk test.

## Urutan Testing yang Disarankan

1. Pastikan semua sheet dan kolom tersedia.
2. Isi satu baris contoh pada `Job_Description` dan `Divisi_Kuota`.
3. Submit form dengan PDF berbasis teks.
4. Pastikan file masuk ke Drive dan record masuk ke sheet `Pelamar`.
5. Cek respons evaluasi Gemini dan skor.
6. Setujui atau tolak melalui email HRD.
7. Pastikan event Google Meet terbentuk dan status berubah menjadi `Interview Scheduled`.
8. Jalankan Manual Trigger pada workflow pasca-interview.
9. Pilih HIRED atau NOT HIRED pada email keputusan final.
10. Verifikasi status, analytics, kuota divisi, dan notifikasi Telegram.
