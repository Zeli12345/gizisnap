# GiziSnap

**Foto makanan, tahu gizinya.**

GiziSnap adalah aplikasi penghitung gizi berbasis web yang dibuat oleh tim SMK PPLG. Pengguna cukup memotret makanan. AI mengenali setiap item, memperkirakan porsi, lalu menghitung kalori dan zat gizinya. Hasilnya bisa dicatat sebagai log makan harian, dibahas dengan chatbot gizi, dan dirangkum dalam laporan mingguan atau bulanan.

Aplikasi ini dirancang untuk konteks Indonesia. AI mengenal masakan dan ukuran porsi rumah tangga (centong, piring, mangkuk, potong, sendok makan, gelas), dan penilaian piring mengikuti pedoman **"Isi Piringku"** dari Kemenkes RI.

> GiziSnap memberi perkiraan untuk pemantauan pribadi. Aplikasi ini tidak mendiagnosis penyakit dan tidak menggantikan saran dokter atau ahli gizi.

**Daftar isi:** [Fitur](#fitur) · [Teknologi](#teknologi) · [Cara kerja](#cara-kerja) · [Peran dan akses](#peran-dan-akses) · [Perhitungan gizi](#perhitungan-gizi) · [Batas pemakaian AI](#batas-pemakaian-ai) · [Persiapan](#persiapan) · [Instalasi](#instalasi) · [Konfigurasi](#konfigurasi) · [Menjalankan](#menjalankan) · [Tes](#tes) · [Struktur proyek](#struktur-proyek) · [Database](#database) · [Rute utama](#rute-utama) · [Keamanan dan privasi](#keamanan-dan-privasi) · [Kontribusi](#kontribusi) · [Lisensi](#lisensi)

## Fitur

- **Scan foto makanan**: mengenali makanan dan minuman dalam satu foto (maksimal 15 item), memperkirakan porsi dalam ukuran rumah tangga dan beratnya dalam gram, lalu menghitung kalori, protein, karbohidrat, lemak, serat, gula, dan natrium per item.
- **Koreksi sebelum simpan**: nama, porsi, dan angka gizi bisa diubah sebelum hasil scan disimpan sebagai catatan makan. Item yang diubah ditandai `is_edited`.
- **Pemeriksaan angka**: item yang kalorinya tidak sesuai dengan protein, karbohidrat, dan lemaknya ditandai `needs_check` agar pengguna memeriksanya lagi.
- **Penilaian kesehatan**: hasil scan dibandingkan dengan kondisi kesehatan yang diisi di profil (misalnya diabetes atau hipertensi). Hasilnya berupa tingkat `safe`, `caution`, atau `danger`, daftar yang sebaiknya dihindari, pilihan yang lebih baik, dan item yang ditandai.
- **Isi Piringku**: makanan dikelompokkan menjadi pokok, protein, sayur, dan buah untuk menilai keseimbangan piring, bukan hanya total kalori.
- **Target harian**: kalori, protein, karbohidrat, lemak, dan air dihitung dari usia, jenis kelamin, berat dan tinggi badan, aktivitas, serta tujuan. Target bisa diubah manual dan dikembalikan ke hitungan otomatis kapan saja.
- **Catatan makan**: catatan manual atau dari hasil scan, dengan jenis makan (sarapan, makan siang, makan malam, camilan). Jenis makan ditebak otomatis dari jam.
- **Berat badan dan air minum**: berat badan dicatat sekali per tanggal. Air minum dicatat dalam ml (50 sampai 2000 ml per catatan) dengan wadah opsional: gelas, mug, tumbler, botol, atau botol besar. Catatan air terakhir hari ini bisa dibatalkan.
- **Chatbot gizi**: tanya jawab dalam bahasa Indonesia dengan konteks data pengguna, misalnya sisa kalori hari ini. Percakapan bisa lebih dari satu dan disimpan per pengguna. Sepuluh pesan terakhir dikirim sebagai riwayat.
- **Laporan periodik**: ringkasan pola makan 7 atau 30 hari berisi perubahan yang terlihat, hal yang perlu dikurangi dan ditambah, serta penyemangat. Laporan AI disimpan dan dipakai ulang sampai data periodenya berubah.
- **Login**: lewat Google (Laravel Socialite) atau email dan kata sandi, lengkap dengan lupa kata sandi.
- **Panel admin**: ringkasan pengguna dan kunjungan mingguan, pemakaian AI, daftar pengguna, serta pengelolaan katalog makanan.
- **Mode tiruan (`AI_FAKE`)**: jawaban AI berupa contoh tanpa memanggil API. Dipakai untuk pengembangan dan tes.

## Teknologi

| Bagian | Teknologi |
|---|---|
| Backend | Laravel 13 (`laravel/framework` ^13.17) |
| Frontend | Blade, Tailwind CSS 4, Alpine.js, Vite 8, font Instrument Sans dan Fraunces |
| Database | MySQL (SQLite in-memory untuk tes) |
| AI | `laravel/ai`: OpenAI, atau CommandCode (DeepSeek, GPT, Claude, Gemini, Qwen, GLM, Kimi) lewat driver OpenAI-compatible |
| Login | Google OAuth (Laravel Socialite) dan email + kata sandi |
| Gambar | Intervention Image 4 |
| Tes | PHPUnit 12 dan Pest 4 |
| Format kode | Laravel Pint |

Versi PHP yang dibutuhkan: `composer.json` menulis `^8.3`, tetapi `composer.lock` memuat paket Symfony 8.1 yang membutuhkan **PHP 8.4.1 atau lebih baru**. Jadi gunakan PHP 8.4.1+ (CI juga memakai 8.4).

## Cara kerja

### Alur scan

1. Pengguna memilih foto (JPG, PNG, atau WebP, maksimal 5 MB) dan jenis makan. Jika tidak dipilih, jenis makan ditebak dari jam: 04.00 sampai 09.59 sarapan, 10.00 sampai 15.59 makan siang, 16.00 sampai 20.59 makan malam, dan selain itu camilan.
2. Foto diputar sesuai orientasinya, diperkecil (sisi terpanjang maksimal 1024 px), dan disimpan sebagai JPEG kualitas 82 di disk privat `local` (`storage/app/private/scans/{user_id}/`).
3. Foto dikirim ke agent **FoodScanner** dengan skema JSON yang ketat. Jawabannya dinormalisasi di `ScanService::normalize()`: teks dipotong sesuai batas panjang, item dibatasi 15, dan nilai dibatasi ke rentang wajar. Total gizi tidak diminta dari AI. Total dihitung dari item.
4. Status scan menjadi salah satu dari berikut:
   - `completed`: hasil lengkap dan siap dikoreksi.
   - `not_food`: foto bukan makanan atau minuman, atau tidak ada item yang terbaca.
   - `failed`: panggilan AI gagal. Pesan galatnya disimpan dan scan bisa dicoba lagi.
5. Pengguna mengoreksi hasil bila perlu, lalu menyimpannya sebagai catatan makan. Satu scan hanya bisa menjadi satu catatan makan.
6. Nama dan angka gizi item yang belum ada di katalog ditambahkan ke tabel `foods` dengan kategori "Hasil scan" dan sumber "Scan pengguna". Gagalnya langkah ini tidak menggagalkan scan.

### Alur chat

- Pesan pengguna disimpan lebih dulu. Jika AI gagal, pesan itu tetap tersimpan dan bisa dikirim ulang.
- Konteks pengguna (profil, target, dan asupan hari ini) disusun oleh `DailySummaryService` lalu dimasukkan ke instruksi sebagai data, bukan perintah.
- Jawaban diminta sekitar 150 kata dengan batas token dari `AI_CHAT_MAX_TOKENS`.

### Alur laporan

- `ReportService` mengumpulkan data periode 7 atau 30 hari dan menghitung sidik jari (*fingerprint*) dari data itu.
- Laporan AI disimpan per pengguna, periode, dan tanggal. Halaman laporan membaca laporan yang sudah ada dan tidak memanggil AI sendiri.
- Laporan baru dibuat hanya saat pengguna menekan tombol buat laporan. Laporan dibuat ulang bila data berubah atau hari sudah berganti.

## Peran dan akses

| Peran | Cara mendapatkan | Yang bisa diakses |
|---|---|---|
| Tamu | Belum login | Halaman depan, privasi, masuk, daftar, lupa kata sandi |
| Pengguna | Daftar atau login Google | Onboarding, lalu dashboard, scan, catatan makan, chat, laporan, berat badan, air, dan profil |
| Admin | Email sama dengan `ADMIN_EMAIL` saat daftar atau login Google | Panel admin di `/admin`. Admin tidak mengisi onboarding |

- Pengguna wajib menyelesaikan onboarding (profil kesehatan dan target awal) sebelum membuka halaman utama.
- Data milik pengguna hanya bisa dibuka pemiliknya. Ini berlaku untuk hasil scan dan foto (`ScanPolicy`), catatan makan, dan percakapan chat.

## Perhitungan gizi

Semua rumus ada di `App\Services\NutritionCalculator` agar bisa dites tanpa browser. Angka acuannya ada di `config/gizisnap.php`. Angka tersebut adalah nilai awal yang perlu diperiksa guru atau tenaga gizi.

### Target harian

1. **Energi istirahat (BMR)** memakai rumus Mifflin-St Jeor:
   - Laki-laki: `10 × berat (kg) + 6,25 × tinggi (cm) − 5 × usia + 5`
   - Perempuan: `10 × berat (kg) + 6,25 × tinggi (cm) − 5 × usia − 161`
2. **Kebutuhan energi harian (TDEE)** = BMR × faktor aktivitas:

   | Aktivitas | Faktor |
   |---|---|
   | Sedentary | 1,2 |
   | Light | 1,375 |
   | Moderate | 1,55 |
   | Active | 1,725 |
   | Very active | 1,9 |

3. **Target kalori** = `max(BMR, TDEE × (1 + penyesuaian tujuan))`. Penyesuaian: menurunkan −15%, menjaga 0%, menaikkan +10%.
4. Pengguna di bawah 18 tahun tidak dikurangi kalorinya walaupun tujuannya menurunkan berat badan.
5. **Makro** dihitung dari target kalori: protein 20%, lemak 25%, dan karbohidrat 55%. Gram protein dan karbohidrat dibagi 4 kkal per gram, lemak dibagi 9 kkal per gram.
6. **Air minum** bawaan 2000 ml per hari.

### IMT (kategori Kemenkes)

Kategori hanya diberikan untuk usia 18 tahun ke atas:

| IMT | Kategori |
|---|---|
| < 18,5 | Kurus |
| 18,5 sampai 25,0 | Normal |
| 25,1 sampai 27,0 | Berat badan lebih |
| > 27,0 | Obesitas |

### Isi Piringku

Komposisi piring dihitung dari **berat**, bukan kalori, karena acuannya adalah porsi makan:

| Kelompok | Bagian piring |
|---|---|
| Pokok | 35% |
| Protein | 20% |
| Sayur | 30% |
| Buah | 15% |

Komposisi dihitung dari semua catatan makan dalam satu hari. Hasilnya menunjukkan kelompok yang sudah ada dan kelompok yang belum.

### Pemeriksaan konsistensi kalori

Kalori seharusnya mendekati `4 × protein + 4 × karbohidrat + 9 × lemak`. Jika selisihnya lebih dari 30%, item diberi tanda `needs_check`. Jika kalori dan hasil hitungannya sama-sama di bawah 20 kkal, item dianggap konsisten.

## Batas pemakaian AI

Batas dihitung per pengguna dan melindungi biaya API.

| Fitur | Batas | Variabel `.env` |
|---|---|---|
| Scan foto | 10 per hari | `AI_DAILY_SCAN_LIMIT` |
| Chat | 30 per hari | `AI_DAILY_CHAT_LIMIT` |
| Laporan AI | 3 per hari | `AI_DAILY_REPORT_LIMIT` |
| Semua rute AI (scan, chat, laporan) | 5 per menit | `AI_PER_MINUTE_LIMIT` |

- Hanya panggilan yang **berhasil** yang dihitung ke kuota harian. Panggilan yang gagal tidak mengurangi kuota.
- Hitungan harian mulai pukul 00.00 menurut `APP_TIMEZONE`.
- Saat kuota habis, pengguna mendapat pesan yang ramah. Permintaan yang melebihi batas per menit dijawab dengan HTTP 429.
- Galat koneksi ke penyedia AI dicoba maksimal dua kali (total, termasuk percobaan pertama), dengan jeda 500 ms.
- Batas waktu AI diatur `AI_TIMEOUT`. Bawaan kode 30 detik, sedangkan `.env.example` mengisi 120 detik.
- Setiap panggilan dicatat di tabel `ai_usage_logs`, lengkap dengan token, durasi, dan status. Data ini ditampilkan di panel admin.

## Persiapan

- **PHP 8.4.1 atau lebih baru** dengan ekstensi standar Laravel (`mbstring`, `pdo_mysql`, `openssl`, `fileinfo`, `ctype`, `tokenizer`) dan `gd` atau `imagick` untuk pengolahan foto
- **Composer 2**
- **Node.js 22** dan npm (versi yang dipakai di CI)
- **MySQL** berjalan (Laragon atau XAMPP), dengan database `gizisnap` sudah dibuat
- Opsional: proyek Google Cloud dengan OAuth Client ID tipe *Web application* untuk login Google
- Opsional: kunci API OpenAI atau CommandCode untuk memakai AI sungguhan

## Instalasi

Buat database kosong bernama `gizisnap` di MySQL terlebih dulu. Setelah itu, ada dua cara.

**Cara cepat** (install dependensi, salin `.env`, generate kunci, migrasi, dan build aset):

```bash
composer setup
```

**Cara manual:**

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan db:seed
npm install
npm run build
```

Perintah `db:seed` wajib dijalankan sekali agar katalog makanan awal (`FoodSeeder`) terisi. Tanpa ini, pencarian makanan untuk input manual akan kosong.

### Isi `.env`

Minimal yang perlu diisi:

- `DB_*`: sesuaikan dengan MySQL di komputer Anda. Bawaan `DB_DATABASE=gizisnap`.
- `GOOGLE_CLIENT_ID` dan `GOOGLE_CLIENT_SECRET`: untuk login Google. Jika kosong, login Google tidak berfungsi dan pengguna mendapat pesan bahwa login belum disiapkan.
- `ADMIN_EMAIL`: akun dengan email ini otomatis menjadi admin.
- `AI_PROVIDER` dan kunci API yang sesuai (`OPENAI_API_KEY` atau `COMMANDCODE_API_KEY`). Detailnya ada di bagian [Konfigurasi](#konfigurasi).

Untuk login Google, daftarkan redirect URI `http://localhost:8000/auth/google/callback` di Google Cloud Console. URI itu mengikuti nilai `APP_URL`.

## Konfigurasi

Daftar lengkap variabel `.env` yang dipakai aplikasi. Nilai pertama adalah bawaan kode.

| Variabel | Bawaan | Keterangan |
|---|---|---|
| `APP_URL` | `http://localhost:8000` | Dasar tautan dan redirect Google |
| `APP_TIMEZONE` | `Asia/Makassar` | Menentukan batas "hari ini" dan reset kuota |
| `APP_DEBUG` | `true` | Harus `false` di produksi |
| `ADMIN_EMAIL` | kosong | Email yang otomatis menjadi admin |
| `AI_FAKE` | `true` | Jawaban contoh tanpa API. Dipaksa `false` jika `APP_ENV=production` |
| `AI_PROVIDER` | `openai` (kode), `commandcode` (`.env.example`) | `openai` atau `commandcode` |
| `OPENAI_API_KEY` | kosong | Dipakai jika `AI_PROVIDER=openai` |
| `COMMANDCODE_API_KEY` | kosong | Dipakai jika `AI_PROVIDER=commandcode` |
| `COMMANDCODE_URL` | `https://api.commandcode.ai/provider/v1` | Endpoint CommandCode |
| `AI_SCAN_MODEL` | `gpt-6-luna` (kode) | Model untuk scan foto |
| `AI_CHAT_MODEL` | `gpt-6-luna` (kode) | Model untuk chatbot |
| `AI_REPORT_MODEL` | mengikuti `AI_CHAT_MODEL` | Model untuk laporan |
| `AI_REASONING_EFFORT` | `max` | `off`, `low`, `medium`, `high`, `xhigh`, atau `max`. Hanya dikirim ke CommandCode |
| `AI_TIMEOUT` | `30` (kode), `120` (`.env.example`) | Batas waktu panggilan AI, dalam detik |
| `AI_SCAN_MAX_TOKENS` | `4096` | Batas token jawaban scan |
| `AI_CHAT_MAX_TOKENS` | `1500` | Batas token jawaban chat |
| `AI_REPORT_MAX_TOKENS` | `1800` | Batas token laporan |
| `AI_DAILY_SCAN_LIMIT` | `10` | Kuota scan per hari |
| `AI_DAILY_CHAT_LIMIT` | `30` | Kuota chat per hari |
| `AI_DAILY_REPORT_LIMIT` | `3` | Kuota laporan AI per hari |
| `AI_PER_MINUTE_LIMIT` | `5` | Permintaan AI per menit per pengguna |

Angka lain yang tidak lewat `.env` ada di `config/gizisnap.php`: ukuran foto (5 MB upload, sisi 1024 px), jumlah riwayat chat (10 pesan), dan ambang keyakinan AI.

## Menjalankan

```bash
composer dev        # server Laravel dan Vite sekaligus
```

Atau jalankan terpisah di dua terminal:

```bash
php artisan serve
npm run dev
```

Buka `http://localhost:8000`. Masuk dengan akun yang emailnya sama dengan `ADMIN_EMAIL` untuk membuka panel admin di `/admin`.

Untuk mencoba alur tanpa API AI, biarkan `AI_FAKE=true` dan beri nama berkas foto dengan pola berikut:

- Nama berkas berisi `error`: scan dianggap gagal. Berguna untuk menguji pesan galat.
- Nama berkas berisi `bukan-makanan`: foto dianggap bukan makanan.
- Nama lain: hasil contoh nasi goreng telur dengan tiga item.

## Tes

```bash
composer test
```

- Tes memakai SQLite in-memory, `AI_FAKE=true`, cache dan session berbasis array, serta antrean sinkron. Jadi tidak butuh MySQL atau kunci API. Pengaturannya ada di `phpunit.xml`.
- Ada 41 berkas tes: 18 di `tests/Unit` dan 23 di `tests/Feature`.
- Tes mencakup alur autentikasi, onboarding, batas pemakaian AI, kebijakan akses data, validasi input, dan rumus gizi.
- Workflow `.github/workflows/tests.yml` berjalan saat push ke `develop` dan `main`, serta setiap pull request. Isinya: PHP 8.4, Node 22, build aset, lalu `php artisan test --compact`.

## Struktur proyek

```
app/
├── Ai/
│   ├── Agents/              FoodScanner, NutritionCoach, ReportAnalyst
│   ├── Concerns/            HasReasoningEffort (trait untuk tingkat penalaran)
│   └── FakeResponses.php    jawaban contoh untuk AI_FAKE
├── Enums/                   ActivityLevel, FoodGroup, Gender, Goal, MealType, ScanStatus, Role
├── Exceptions/AiFailure.php kegagalan AI dengan pesan ramah dan kode alasan
├── Http/
│   ├── Controllers/         termasuk Admin/ dan Auth/
│   ├── Middleware/          EnsureOnboarded, EnsureNotOnboarded, EnsureAdmin
│   └── Requests/            validasi formulir dan unggahan
├── Models/                  14 model Eloquent
├── Policies/                kepemilikan data: scan, catatan makan, percakapan
└── Services/                logika utama (lihat daftar di bawah)
config/gizisnap.php          semua angka khusus aplikasi: target gizi, batas AI, ukuran foto
database/
├── migrations/              skema tabel, berurutan
├── seeders/FoodSeeder.php   katalog makanan awal (angka perkiraan)
└── factories/               data palsu untuk tes
resources/
├── views/                   Blade: dashboard, scan, meals, chat, reports, weight, profile, admin, auth, onboarding, errors
└── js/components/           komponen Alpine.js per fitur
routes/web.php               semua rute, dikelompokkan per fitur
tests/                       Unit dan Feature
```

Layanan di `app/Services/`:

| Layanan | Tugas |
|---|---|
| `ScanService` | Simpan foto, panggil FoodScanner, normalisasi hasil, simpan sebagai catatan makan |
| `ChatService` | Kirim pesan ke NutritionCoach dan simpan riwayat percakapan |
| `ReportService` | Kumpulkan data periode, buat dan simpan laporan AI |
| `DailySummaryService` | Ringkasan harian (total, sisa kalori, air), rangkuman periode, hitungan streak mencatat, dan konteks untuk chat |
| `NutritionCalculator` | Rumus BMR, TDEE, target, IMT, dan pemeriksaan kalori |
| `PlateBalance` | Komposisi Isi Piringku per hari atau per periode |
| `AiUsageLimiter` | Kuota harian dan pencatatan pemakaian AI |
| `FoodCatalog` | Menambahkan makanan hasil scan ke katalog |
| `MealService` | Membuat dan mengubah catatan makan beserta itemnya, lalu menghitung ulang total di server |
| `MealTimeline` | Menyusun makanan satu hari menjadi urutan waktu, bukan empat kotak tetap |

## Database

| Tabel | Isi |
|---|---|
| `users` | Akun, peran (`user` atau `admin`), `google_id`, dan waktu selesai onboarding |
| `health_profiles` | Satu profil per pengguna: jenis kelamin, tanggal lahir, tinggi, berat, aktivitas, tujuan, alergi, preferensi diet, dan kondisi kesehatan |
| `daily_targets` | Target harian berlaku mulai tanggal tertentu, sumbernya `auto` atau `manual`. Unik per pengguna dan tanggal |
| `meals` | Catatan makan dengan total gizi tersimpan. Memakai soft delete. Kolom `scan_id` unik |
| `meal_items` | Item dalam catatan. `food_id` opsional, dan ada penanda `is_edited` |
| `scans` | Path foto, status, hasil AI dalam JSON, dan pesan galat |
| `foods` | Katalog makanan dari admin dan dari hasil scan |
| `water_logs` | Catatan air minum: jumlah ml, wadah, dan waktu |
| `weight_logs` | Berat badan per tanggal. Unik per pengguna dan tanggal |
| `chat_conversations`, `chat_messages` | Percakapan dengan chatbot dan isinya |
| `nutrition_reports` | Laporan AI per pengguna, periode, dan tanggal, beserta status dan kontennya |
| `ai_usage_logs` | Setiap panggilan AI: fitur, model, token, durasi, dan status |
| `user_visits` | Satu catatan kunjungan dashboard per hari |
| `password_reset_tokens`, `sessions`, `cache`, `jobs` | Bawaan Laravel |

## Rute utama

| Rute | Fungsi | Akses |
|---|---|---|
| `/` | Halaman depan | Publik |
| `/privasi` | Kebijakan privasi | Publik |
| `/masuk`, `/daftar` | Masuk dan daftar dengan email | Tamu |
| `/lupa-sandi`, `/atur-sandi/{token}` | Atur ulang kata sandi | Tamu |
| `/auth/google/redirect`, `/auth/google/callback` | Login Google | Tamu |
| `/onboarding` | Isi profil dan target awal | Login, belum onboarding |
| `/dashboard` | Ringkasan hari ini | Pengguna onboarded |
| `/scan`, `/scan/{scan}` | Unggah foto dan lihat hasil. Hasil bisa dikoreksi dan disimpan | Pengguna onboarded |
| `/meals` | Daftar dan pengelolaan catatan makan | Pengguna onboarded |
| `/foods/search` | Pencarian katalog makanan untuk input manual | Pengguna onboarded |
| `/chat` | Chatbot gizi | Pengguna onboarded |
| `/reports` | Laporan 7 atau 30 hari | Pengguna onboarded |
| `/weight`, `/water` | Pencatatan berat badan dan air minum | Pengguna onboarded |
| `/profile` | Profil, kondisi kesehatan, dan target | Pengguna onboarded |
| `/admin`, `/admin/users`, `/admin/ai-usage`, `/admin/foods` | Dashboard, pengguna, pemakaian AI, dan katalog | Admin |

## Keamanan dan privasi

- Jangan pernah meng-commit `.env`. Semua kunci API bersifat rahasia dan dibagikan lewat chat pribadi.
- Foto disimpan di disk privat, bukan di folder publik. Foto hanya bisa diakses pemiliknya lewat rute yang memeriksa kepemilikan.
- Nama dan angka gizi hasil scan masuk ke katalog makanan, tetapi foto tidak. Setiap makanan hasil scan ditandai sumbernya agar admin bisa memeriksanya.
- Batas pemakaian AI per pengguna mencegah biaya API membengkak. Ada batas harian dan batas per menit.
- Teks di dalam foto dan isi pesan pengguna diperlakukan sebagai data, bukan perintah. Ini melindungi prompt dari injeksi.
- Kata sandi minimal 8 karakter. Aturan simbol sengaja tidak dipaksakan agar pengguna tidak lupa.
- Sesi disimpan di database.
- Di produksi, set `APP_ENV=production` dan `APP_DEBUG=false`. Mode tiruan otomatis dimatikan pada `APP_ENV=production`.
- Aplikasi tidak mendiagnosis penyakit dan tidak menyarankan diet ekstrem. Saran medis selalu diarahkan ke dokter atau ahli gizi.

## Kontribusi

Kerjakan setiap perubahan di branch terpisah, lalu buka pull request ke `main`.

Sebelum membuka pull request:

```bash
./vendor/bin/pint   # format kode
composer test       # jalankan semua tes
```
