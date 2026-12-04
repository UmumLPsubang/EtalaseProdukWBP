# Etalase Produk WBP Jawa Barat

Portal etalase daring untuk produk hasil karya Warga Binaan Pemasyarakatan (WBP)
dari **33 Lapas dan Rutan se-Jawa Barat**, di bawah Kantor Wilayah Direktorat
Jenderal Pemasyarakatan Jawa Barat.

**Live:** https://www.produkwbp-pasjabar.com

![Beranda portal](docs/screenshots/01-beranda.jpg)

![Katalog produk](docs/screenshots/02-katalog.jpg)

---

## Masalah yang diselesaikan

Setiap Lapas dan Rutan menghasilkan produk pembinaan — kriya, tekstil, olahan
pangan, mebel — tetapi penjualannya berjalan sendiri-sendiri. Tidak ada satu
tempat bagi publik untuk melihat apa saja yang dijual, dan tidak ada rekap
penjualan yang bisa dipakai Kanwil untuk memantau 33 UPT sekaligus.

Portal ini menyatukan keduanya:

- **Untuk publik** — satu katalog berisi produk seluruh UPT, bisa disaring dan
  dipesan langsung ke UPT yang bersangkutan lewat WhatsApp atau marketplace.
- **Untuk UPT** — satu dashboard untuk mengelola produknya sendiri dan mencatat
  penjualan, tanpa bisa menyentuh data UPT lain.
- **Untuk Kanwil** — pemantauan lintas UPT dan kemampuan mengelola seluruh akun.

---

## Arsitektur

Situs statis tanpa *build step*, berbicara langsung ke Supabase dari peramban.
Keamanannya bertumpu pada **Row Level Security** di basis data, bukan pada
penyembunyian apa pun di sisi klien.

| Lapisan | Teknologi |
|---|---|
| Antarmuka | HTML + Tailwind CSS (CDN), JavaScript tanpa framework |
| Basis data & autentikasi | Supabase (PostgreSQL, Auth, Storage, RLS) |
| Fungsi tepercaya | Supabase Edge Function (Deno) |
| Hosting | Vercel |

Tidak ada *bundler*, tidak ada *dependency* di sisi klien selain pustaka CDN.
Satu berkas HTML per halaman, logika bersama dipisah ke `assets/js/`.

### Kenapa tanpa framework

Portal ini dikelola petugas, bukan tim pengembang. Tanpa *build step*, satu
berkas bisa diperbaiki langsung dan hasilnya terlihat setelah *push* — tidak ada
rantai perkakas yang harus dipasang ulang saat penanggung jawabnya berganti.

---

## Tiga peran pengguna

| Peran | Masuk lewat | Bisa apa |
|---|---|---|
| **Publik** | — | Melihat katalog, menyaring, memesan ke UPT |
| **UPT** (33 akun) | `/login` | Kelola produk & penjualan miliknya sendiri |
| **Super Admin** (Kanwil) | `/admin-login` | Seluruh UPT: produk, transaksi, akun, analitik |

Pemisahannya ditegakkan di basis data lewat RLS, bukan hanya di tampilan. UPT
yang memanggil API secara langsung tetap tidak bisa membaca atau menulis data
UPT lain.

---

## Halaman

| Berkas | Alamat | Untuk siapa |
|---|---|---|
| `index.html` | `/` | Publik — katalog produk, pencarian, filter, paginasi |
| `monitoring.html` | `/monitoring` | Internal — rekap penjualan 33 UPT (wajib login) |
| `login.html` | `/login` | UPT |
| `admin-login.html` | `/admin-login` | Super Admin |
| `dashboard.html` | `/dashboard` | UPT — ringkasan |
| `dashboard-produk.html` | `/dashboard-produk` | UPT — kelola produk, unggah massal ZIP |
| `dashboard-penjualan.html` | `/dashboard-penjualan` | UPT — catat & koreksi penjualan, ekspor |
| `dashboard-profil.html` | `/dashboard-profil` | UPT — profil & ganti kata sandi |
| `super-admin-dashboard.html` | `/super-admin-dashboard` | Kanwil — 5 tab |

---

## Isi repositori

```
assets/
  js/                    Logika bersama antar halaman
    supabase-client.js     Klien Supabase (kunci publik, aman di peramban)
    upt-dashboard.js       Penjaga sesi & kerangka dashboard UPT
    require-login.js       Penjaga halaman khusus pengguna terautentikasi
    produk-bulk-upload.js  Pembaca ZIP+CSV & validasi, dipakai UPT dan Kanwil
    korwil.js              Pengelompokan 33 UPT ke 6 wilayah koordinasi
    monitoring-aggregates.js, wilayah-distribusi.js
    super-admin-*.js       Satu berkas per tab dashboard Kanwil
  img/                   Logo, gambar hero, ikon situs, gambar pratinjau tautan

docs/
  supabase-*.sql         Migrasi basis data, dijalankan berurutan
  decisions/             Catatan keputusan teknis beserta alasannya
  panduan-pasang-domain.md
  superpowers/           Spesifikasi & rencana kerja tiap fitur

scripts/
  create-upt-accounts.mjs  Pembuatan 33 akun UPT sekali jalan (service-role)

supabase/
  functions/reset-upt-password/   Edge Function: reset kata sandi oleh Kanwil

vercel.json              Konfigurasi routing Vercel
```

---

## Fitur utama

**Katalog publik** — pencarian, filter jenis produk, filter per UPT yang
dikelompokkan per wilayah koordinasi, filter rentang harga dengan aturan
bersinggungan, paginasi 18 produk per halaman, dan penanda produk terlaris.

**Unggah massal** — UPT mengunggah satu berkas ZIP berisi `produk.csv` dan
foto-fotonya; Kanwil bisa melakukan hal yang sama atas nama UPT mana pun.
Validasinya berbagi satu kode dengan formulir manual agar aturannya tidak
pernah berbeda antar jalur.

**Harga berentang** — produk kerajinan yang harganya bergantung ukuran disimpan
sebagai rentang dan ditampilkan apa adanya (`Rp 500.000 – Rp 800.000`), bukan
dipaksa menjadi satu angka.

**Pencatatan penjualan** — manual atau massal lewat CSV, total harga terhitung
otomatis, dapat dikoreksi dan dihapus oleh UPT pemiliknya, dan bisa diekspor ke
Excel.

---

## Keputusan yang didokumentasikan

Beberapa keputusan teknis dicatat beserta alasan dan konsekuensinya di
`docs/decisions/`. Yang paling berpengaruh:

**Data penjualan tidak terbuka untuk publik.** Semula dapat dibaca siapa saja
demi transparansi; sejak November 2026 dibatasi hanya untuk pengguna yang login.
Katalog produk tetap publik — yang ditutup hanya angka penjualannya.

**Penulisan istimewa lewat fungsi `SECURITY DEFINER`.** Kemampuan Kanwil
mengubah data UPT tidak diberikan dengan memperluas *policy* pada tabel, karena
perluasan itu berlaku untuk seluruh peran `authenticated` tanpa pandang baris —
celah yang pernah terjadi dan diperbaiki.

---

## Menjalankan dari nol

1. Buat proyek Supabase baru.
2. Jalankan migrasi di `docs/` secara berurutan, dimulai dari
   `supabase-schema.sql` lalu `supabase-seed.sql`.
3. Salin URL proyek dan *publishable key* ke `assets/js/supabase-client.js`.
4. Buat akun UPT: isi `scripts/.env.local` dengan `SUPABASE_URL` dan
   `SUPABASE_SERVICE_ROLE_KEY`, lalu jalankan `node scripts/create-upt-accounts.mjs`.
5. Terapkan Edge Function `reset-upt-password`.
6. Hubungkan repositori ke Vercel; tidak ada konfigurasi *build* yang diperlukan.

---

## Catatan keamanan

Alamat proyek Supabase dan *publishable key* memang terlihat di kode halaman —
begitulah Supabase dirancang untuk dipakai dari peramban. Yang melindungi data
adalah RLS: tanpa login, pembacaan tabel transaksi, profil, dan log aktivitas
mengembalikan hasil kosong, dan upaya penulisan ditolak.

Yang **tidak pernah** masuk repositori ini: *service-role key* (hanya ada di
`scripts/.env.local` yang ter-*gitignore* dan di dalam Edge Function sebagai
variabel lingkungan), dan daftar kredensial 33 akun UPT.

---

Dibuat untuk Kantor Wilayah Ditjenpas Jawa Barat.
