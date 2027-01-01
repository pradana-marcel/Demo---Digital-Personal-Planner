# Personal Digital Daily Planner

Website perencana harian pribadi (**Personal Digital Daily Planner**) yang membantu mengatur jadwal, tugas, kebiasaan, dan catatan harian dalam satu tempat yang rapi, cepat, dan mudah diakses lewat HP maupun laptop.

Aplikasi ini dibangun dengan arsitektur ringan **2 file** (**Google Apps Script**: `Code.gs` + `Index.html`) dan menggunakan **Google Sheets** sebagai basis data otomatis.

## Demo Langsung
- https://pradana-marcel.github.io/Demo---Digital-Personal-Planner/

## Kenapa Website Ini Dibuat?
Banyak orang mencatat jadwal di tempat yang terpisah-pisah—tugas di aplikasi notes, rutinitas di kalender, dan kebiasaan di kertas. Website ini menyatukan semuanya dalam satu tampilan modern yang tetap sederhana, responsif, dan datanya tersimpan aman di akun Google pengguna sendiri.

## Fitur Utama

- **Beranda (Dashboard)**
  - Ringkasan cepat: tugas hari ini, tugas selesai, kebiasaan harian, dan tugas terlambat (tampil `2 × 2` di layar HP agar lebih ringkas).
  - Bar progres produktivitas harian dan daftar **Tugas Prioritas & Mendesak**.
  - **Pengingat Deadline** otomatis jika ada tugas yang terlambat atau jatuh tempo hari ini/besok.
  - Mini kalender dan jadwal aktivitas hari ini.
- **Agenda Harian (Daily Planner)**
  - Navigasi tanggal yang simpel (`‹ tanggal ›`, `Hari Ini`, `+`).
  - Linimasa aktivitas harian berurutan sesuai jam.
  - Tombol `+` terpadu untuk menambah Aktivitas, Tugas, Kebiasaan, atau Catatan.
- **Kalender Bulanan**
  - Melihat seluruh jadwal dan tugas dalam satu tampilan bulan penuh.
  - Klik tanggal mana saja untuk melihat detail agenda dan menambah item langsung.
- **Daftar Tugas (Task Manager)**
  - Pencarian cepat dan filter berdasarkan status, prioritas, kategori, serta waktu.
  - Urutan prioritas konsisten: **Mendesak → Tinggi → Sedang → Rendah**.
  - **Tugas Berulang Otomatis** (Harian, Mingguan, Bulanan) yang otomatis membuat jadwal berikutnya saat dicentang selesai.
- **Pelacak Kebiasaan (Habit Tracker)**
  - Matriks centang 7 hari terakhir dengan format tanggal yang seragam.
  - Perhitungan persentase skor mingguan otomatis.
- **Catatan (Notes)**
  - Menyimpan ide dan informasi penting dengan warna aksen, filter kategori, pencarian, dan fitur sematkan (*pin*).
- **Analitik (Analytics)**
  - Evaluasi produktivitas dalam rentang **7, 14, atau 30 hari**: tren tugas selesai harian, distribusi kategori, distribusi prioritas, dan rangkaian (*streak*) kebiasaan terbaik.
- **Panduan & Pengaturan**
  - Panduan penggunaan langsung di dalam aplikasi, termasuk cara memasang pintasan ke layar utama HP.
  - Pilihan tema **Terang / Gelap**, bahasa **Indonesia / Inggris**, foto profil (DP), zona waktu, dan kelola kategori.

## Teknologi yang Digunakan
- **Frontend:** HTML, CSS (glassmorphism, responsif desktop & mobile, dark mode), JavaScript vanilla.
- **Backend:** Google Apps Script (`Code.gs`).
- **Database:** Google Sheets (terhubung dan diinisialisasi otomatis).
- **Hosting Demo:** GitHub Pages (menampilkan Web App Apps Script melalui `<iframe>`).

## Pembaruan Versi 2.0
- Tombol buka & reset Google Sheets disembunyikan otomatis saat `DEMO_MODE` aktif.
- Form tambah/edit di HP lebih nyaman karena tombol **Simpan/Batal** tetap menempel di bawah.
- Ikon kalender dan jam tetap terlihat jelas pada **Dark Mode**.
- Tata letak kartu Dashboard `2 × 2` di layar HP dan toolbar Agenda Harian lebih ringkas.
- Bahasa Indonesia & Inggris lebih konsisten, urutan prioritas seragam, dan format tanggal Habit Tracker diseragamkan.
- Penambahan **pengingat deadline** dan **tugas berulang otomatis**.

## Keamanan Data
- Data pribadi tersimpan di Google Sheets masing-masing pengguna, bukan di server pihak ketiga.
- Untuk mode demo publik, aktifkan `DEMO_MODE: true` pada `Code.gs` agar tombol akses dan reset Google Sheets disembunyikan.
- Jangan mengunggah `SPREADSHEET_ID`, token, atau data sensitif ke repository publik.
