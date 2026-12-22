# Laporan kerentanan: subjek-satuuu

Dibuat: 2026-12-22T04:26:37Z  
Cabang: master  
Pemindaian terakhir: #11 (selesai), mesin: Heuristik source-sink (cadangan) [cadangan]  

Temuan aktif: **1** (Kritis 0, Tinggi 0, Sedang 1, Rendah 0)

> Keluaran model adalah indikasi untuk ditinjau manusia, bukan bukti kerentanan.

| # | Berkas | Unit | Baris | Jenis | Keyakinan | Risiko | Status | Penugasan |
|---|---|---|---|---|---|---|---|---|
| 1 | vite.config.js | (berkas) | 1 | SQL injection (CWE-89) | 0.66 | Sedang | False positive | MA[Samaran] |
| 2 | postcss.config.js | (berkas) | 1 | SQL injection (CWE-89) | 0.60 | Sedang | False positive | MA[Samaran] |
| 3 | public/index.php | (berkas) | 1 | SQL injection (CWE-89) | 0.70 | Sedang | False positive | MA[Samaran] |
| 4 | bootstrap/app.php | (berkas) | 1 | SQL injection (CWE-89) | 0.52 | Sedang | False positive | MA[Samaran] |
| 5 | resources/views/loading.blade.php | (templat) loading.blade.php | 1 | SQL injection (CWE-89) | 0.76 | Tinggi | False positive | [MA]Samaran |
| 6 | resources/views/blog/searchAndRecent.blade.php | (templat) searchAndRecent.blade.php | 1 | SQL injection (CWE-89) | 0.42 | Sedang | False positive | MA[Samaran] |
| 7 | resources/views/tentangKami/kegiatan.blade.php | (templat) kegiatan.blade.php | 1 | SQL injection (CWE-89) | 0.72 | Tinggi | False positive | MA[Samaran] |
| 8 | resources/views/produk/filterKategori.blade.php | (templat) filterKategori.blade.php | 62 | SQL injection (CWE-89) | 0.68 | Sedang | False positive | MA[Samaran] |
| 9 | resources/views/produk/produk-mobile.blade.php | (templat) produk-mobile.blade.php | 1 | SQL injection (CWE-89) | 0.87 | Tinggi | False positive | MA[Samaran] |
| 10 | resources/views/produk/filter-kategori-mobile.blade.php | (templat) filter-kategori-mobile.blade.php | 73 | SQL injection (CWE-89) | 0.52 | Sedang | Risiko diterima | MA[Samaran] |
| 11 | resources/views/produk/produk.blade.php | (templat) produk.blade.php | 1 | SQL injection (CWE-89) | 0.91 | Kritis | False positive | MA[Samaran] |
| 12 | resources/views/FaQ/FaQ.blade.php | (templat) FaQ.blade.php | 1 | SQL injection (CWE-89) | 0.74 | Tinggi | False positive | MA[Samaran] |
| 13 | resources/views/landingPage/content/slider.blade.php | (templat) slider.blade.php | 1 | SQL injection (CWE-89) | 0.66 | Sedang | False positive | MA[Samaran] |
| 14 | resources/views/landingPage/content/blogTerbaru.blade.php | (templat) blogTerbaru.blade.php | 1 | SQL injection (CWE-89) | 0.51 | Sedang | False positive | MA[Samaran] |
| 15 | resources/views/landingPage/content/paketInternet.blade.php | (templat) paketInternet.blade.php | 340 | SQL injection (CWE-89) | 0.47 | Sedang | False positive | MA[Samaran] |
| 16 | resources/views/landingPage/content/kategoriProduk.blade.php | (templat) kategoriProduk.blade.php | 1 | SQL injection (CWE-89) | 0.45 | Sedang | False positive | MA[Samaran] |
| 17 | resources/views/dashboard/layoutDashboard.blade.php | (templat) layoutDashboard.blade.php | 1 | SQL injection (CWE-89) | 0.45 | Sedang | False positive | MA[Samaran] |
| 18 | resources/views/dashboard/blog/perbaruiBlog.blade.php | (templat) perbaruiBlog.blade.php | 53 | XSS (CWE-79) | 0.55 | Rendah | Risiko diterima | MA[Samaran] |
| 19 | resources/views/dashboard/blog/insertBlog.blade.php | (templat) insertBlog.blade.php | 1 | XSS (CWE-79) | 0.50 | Rendah | False positive | MA[Samaran] |
| 20 | resources/views/dashboard/tentangKami/deskripsiPerusahaan.blade.php | (templat) deskripsiPerusahaan.blade.php | 1 | XSS (CWE-79) | 0.50 | Rendah | False positive | MA[Samaran] |
| 21 | resources/views/dashboard/dataPaket/searchBar.blade.php | (templat) searchBar.blade.php | 1 | XSS (CWE-79) | 0.49 | Rendah | False positive | MA[Samaran] |
| 22 | resources/views/dashboard/FaQ/FaQ.blade.php | (templat) FaQ.blade.php | 1 | SQL injection (CWE-89) | 0.42 | Sedang | False positive | MA[Samaran] |
| 23 | resources/views/dashboard/dashboard/tabelJumlahProduk.blade.php | (templat) tabelJumlahProduk.blade.php | 1 | SQL injection (CWE-89) | 0.80 | Tinggi | False positive | MA[Samaran] |
| 24 | resources/views/dashboard/dashboard/cardWelcome.blade.php | (templat) cardWelcome.blade.php | 1 | SQL injection (CWE-89) | 0.64 | Sedang | False positive | MA[Samaran] |
| 25 | resources/views/dashboard/dashboard/tabelStatusCustomer.blade.php | (templat) tabelStatusCustomer.blade.php | 1 | SQL injection (CWE-89) | 0.80 | Tinggi | False positive | MA[Samaran] |
| 26 | resources/js/app.js | (berkas) | 1 | SQL injection (CWE-89) | 0.89 | Tinggi | False positive | MA[Samaran] |
| 27 | database/factories/UserFactory.php | definition | 24 | SQL injection (CWE-89) | 0.49 | Sedang | False positive | MA[Samaran] |
| 28 | database/seeders/AdminSeeder.php | run | 16 | SQL injection (CWE-89) | 0.74 | Tinggi | False positive | MA[Samaran] |
| 29 | app/Http/Controllers/KegiatanController.php | destroy | 102 | XSS (CWE-79) | 0.51 | Rendah | False positive | MA[Samaran] |
| 30 | app/Http/Controllers/BlogLandingPage.php | index | 9 | XSS (CWE-79) | 0.51 | Rendah | False positive | MA[Samaran] |
| 31 | app/Http/Controllers/TentangKamiController.php | update | 59 | XSS (CWE-79) | 0.51 | Rendah | False positive | MA[Samaran] |
| 32 | app/Http/Controllers/TentangKamiController.php | destroy | 115 | XSS (CWE-79) | 0.48 | Rendah | False positive | MA[Samaran] |
| 33 | app/Http/Controllers/Controller.php | (berkas) | 1 | SQL injection (CWE-89) | 0.83 | Tinggi | False positive | MA[Samaran] |
| 34 | app/Http/Controllers/PesanProdukController.php | pesanProduk | 90 | XSS (CWE-79) | 0.49 | Rendah | False positive | MA[Samaran] |
| 35 | app/Http/Controllers/PesanProdukController.php | isiDataDiri | 107 | XSS (CWE-79) | 0.47 | Rendah | False positive | MA[Samaran] |
| 36 | app/Http/Controllers/LandingPageController.php | index | 16 | SQL injection (CWE-89) | 0.55 | Sedang | False positive | MA[Samaran] |
| 37 | app/Http/Controllers/ProdukController.php | index | 11 | SQL injection (CWE-89) | 0.50 | Sedang | False positive | MA[Samaran] |
| 38 | app/Http/Controllers/LoginController.php | logout | 70 | SQL injection (CWE-89) | 0.73 | Tinggi | False positive | MA[Samaran] |
| 39 | app/Http/Controllers/Dashboard.php | index | 30 | SQL injection (CWE-89) | 0.51 | Sedang | False positive | MA[Samaran] |
| 40 | app/Http/Controllers/OTPController.php | sendOTP | 58 | XSS (CWE-79) | 0.54 | Rendah | False positive | MA[Samaran] |
| 41 | app/Http/Controllers/OTPController.php | sendEmailWithBrevo | 82 | XSS (CWE-79) | 0.50 | Rendah | False positive | MA[Samaran] |
| 42 | app/Http/Controllers/PaketController.php | store | 45 | XSS (CWE-79) | 0.53 | Rendah | False positive | MA[Samaran] |
| 43 | app/Http/Controllers/PaketController.php | destroy | 66 | XSS (CWE-79) | 0.51 | Rendah | False positive | MA[Samaran] |
| 44 | app/Http/Controllers/PaketController.php | update | 88 | XSS (CWE-79) | 0.52 | Rendah | False positive | MA[Samaran] |
| 45 | app/Http/Controllers/PelangganController.php | index | 54 | SQL injection (CWE-89) | 0.57 | Sedang | False positive | MA[Samaran] |
| 46 | app/Http/Controllers/PelangganController.php | updateStatus | 71 | XSS (CWE-79) | 0.53 | Rendah | False positive | MA[Samaran] |
| 47 | app/Http/Controllers/FaQController.php | store | 45 | XSS (CWE-79) | 0.53 | Rendah | False positive | MA[Samaran] |
| 48 | app/Http/Controllers/FaQController.php | update | 85 | XSS (CWE-79) | 0.50 | Rendah | False positive | MA[Samaran] |
| 49 | app/Http/Controllers/DataUser.php | index | 18 | SQL injection (CWE-89) | 0.64 | Sedang | False positive | MA[Samaran] |
| 50 | app/Http/Controllers/DataUser.php | updateProfile | 189 | XSS (CWE-79) | 0.46 | Rendah | False positive | MA[Samaran] |
| 51 | app/Http/Controllers/KategoriController.php | update | 87 | XSS (CWE-79) | 0.49 | Rendah | False positive | MA[Samaran] |
| 52 | app/Http/Controllers/KategoriController.php | destroy | 146 | XSS (CWE-79) | 0.51 | Rendah | False positive | MA[Samaran] |
| 53 | app/Http/Controllers/InventoryController.php | insertInventoryMasuk | 76 | XSS (CWE-79) | 0.50 | Rendah | False positive | MA{Samaran] |
| 54 | app/Http/Controllers/BlogController.php | index | 11 | SQL injection (CWE-89) | 0.52 | Sedang | False positive | MA[Samaran] |
| 55 | app/Http/Controllers/BlogController.php | store | 39 | XSS (CWE-79) | 0.45 | Rendah | False positive | MA[Samaran] |
| 56 | app/Http/Controllers/BlogController.php | update | 89 | XSS (CWE-79) | 0.49 | Rendah | False positive | MA[Samaran[ |
| 57 | app/Http/Controllers/Auth/ResetPasswordController.php | showLinkRequestForm | 17 | XSS (CWE-79) | 0.53 | Rendah | False positive | MA[Samaran] |
| 58 | app/Http/Controllers/Auth/ResetPasswordController.php | sendResetLinkEmail | 23 | XSS (CWE-79) | 0.48 | Rendah | False positive | MA[Samaran] |
| 59 | app/Http/Controllers/Auth/ResetPasswordController.php | sendEmailWithBrevoApi | 45 | XSS (CWE-79) | 0.49 | Rendah | False positive | MA[Samaran] |
| 60 | app/Http/Controllers/Auth/ResetPasswordController.php | showResetForm | 84 | XSS (CWE-79) | 0.48 | Rendah | False positive | MA[Samaran] |
| 61 | app/Http/Middleware/ThrottleRequests.php | handle | 11 | SQL injection (CWE-89) | 0.43 | Sedang | False positive | MA[Samaran] |
| 62 | app/Http/Middleware/SavePreviousUrl.php | handle | 10 | SQL injection (CWE-89) | 0.55 | Sedang | False positive | MA[Samaran] |
| 63 | app/Http/Middleware/PreventBackHistory.php | handle | 10 | SQL injection (CWE-89) | 0.57 | Sedang | False positive | MA[Samaran] |
| 64 | app/Listeners/UpdateUserStatusInactive.php | handle | 16 | SQL injection (CWE-89) | 0.67 | Sedang | False positive | MA[Samaran] |
| 65 | app/Exports/CustomerExport.php | collection | 40 | SQL injection (CWE-89) | 0.88 | Tinggi | False positive | MA[Samaran] |
| 66 | app/Models/Promo.php | (berkas) | 1 | SQL injection (CWE-89) | 0.61 | Sedang | False positive | MA[Samaran] |
| 67 | app/Models/FaQ.php | (berkas) | 1 | SQL injection (CWE-89) | 0.52 | Sedang | False positive | MA[Samaran] |
| 68 | app/Models/Admin.php | (berkas) | 1 | SQL injection (CWE-89) | 0.82 | Tinggi | False positive | MA[Samaran] |
| 69 | app/Models/Kegiatan.php | (berkas) | 1 | SQL injection (CWE-89) | 0.73 | Tinggi | False positive | MA[Samaran] |
| 70 | config/app.php | (berkas) | 1 | SQL injection (CWE-89) | 0.81 | Tinggi | False positive | MA[Samaran] |
| 71 | config/filesystems.php | (berkas) | 1 | SQL injection (CWE-89) | 0.54 | Sedang | False positive | MA{Samaran] |
| 72 | config/services.php | (berkas) | 1 | SQL injection (CWE-89) | 0.77 | Tinggi | False positive | MA[Samaran] |
| 73 | config/logging.php | (berkas) | 1 | SQL injection (CWE-89) | 0.70 | Sedang | False positive | MA[Samaran] |
| 74 | config/auth.php | (berkas) | 1 | SQL injection (CWE-89) | 0.74 | Tinggi | False positive | MA[Samaran] |
| 75 | config/database.php | (berkas) | 1 | SQL injection (CWE-89) | 0.54 | Sedang | False positive | MA{Samaran] |
| 76 | config/queue.php | (berkas) | 1 | SQL injection (CWE-89) | 0.75 | Tinggi | False positive | MA[Samaran] |
| 77 | config/session.php | (berkas) | 1 | SQL injection (CWE-89) | 0.58 | Sedang | False positive | MA[Samaran] |
| 78 | config/mail.php | (berkas) | 1 | SQL injection (CWE-89) | 0.75 | Tinggi | False positive | MA[Samaran] |
| 79 | config/cache.php | (berkas) | 1 | SQL injection (CWE-89) | 0.76 | Tinggi | False positive | MA[Samaran] |
| 80 | resources/views/tentangKami/baganOrganisasi.blade.php | (templat) baganOrganisasi.blade.php | 44 | XSS (CWE-79) | 0.74 | Sedang | Risiko diterima | MA[Samaran] |
