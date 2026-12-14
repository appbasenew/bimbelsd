# 📚 Sistem Informasi & Pre-Test Bimbel TKA SD Kota Manado

Aplikasi web terintegrasi berbasis **Cloud** untuk pengelolaan pendaftaran Calon Pengajar serta pelaksanaan Pre-Test serentak bagi siswa Sekolah Dasar se-Kota Manado.

---

## 🏗️ Arsitektur & Performa Tinggi (10.000+ Akses Serentak)

Untuk memastikan sistem tetap stabil, cepat, dan bebas *bottleneck* saat diakses oleh hingga **10.000 siswa secara bersamaan**, aplikasi ini menggunakan arsitektur *decoupled* (terpisah):

1. **Frontend (GitHub Pages CDN):** Seluruh antarmuka pengguna, bank soal Pre-Test, kunci jawaban, dan *timer* ujian berjalan sepenuhnya di sisi klien (*browser* siswa). Pengiriman konten melalui jaringan CDN GitHub menjamin akses super cepat tanpa membebani server basis data selama siswa mengerjakan soal.
2. **Backend API (Google Apps Script):**
   * **`CacheService`:** Menyimpan data konfigurasi, daftar sekolah, dan rekapitulasi hasil ke dalam memori *cache* selama 2 menit untuk meredam lonjakan permintaan baca (`GET`).
   * **`LockService`:** Mengatur antrean penulisan data (`POST`) secara berurutan (hingga 30 detik masa tunggu antrean) untuk mencegah tabrakan baris (*race condition*) saat ribuan siswa menekan tombol kirim secara bersamaan.
3. **Database (Google Spreadsheet):** Menyimpan seluruh data master, pendaftar pengajar, peserta siswa, hasil tes, dan pengaturan sistem secara *real-time*.

---

## 📋 Fitur Utama Aplikasi

### 1. Menu Publik & Peserta
* **Dashboard:** Menampilkan status pendaftaran (Buka/Tutup), statistik jumlah sekolah, pendaftar pengajar, peserta siswa, serta informasi jadwal dan durasi tes serentak.
* **Pendaftaran Calon Pengajar:** Formulir registrasi pengajar dengan validasi NIK (16 digit), NIP (opsional), pilihan asal sekolah (terhubung otomatis dengan *Sheet Data*), dan mata pelajaran (Matematika / Bahasa Indonesia).
* **Pendaftaran Calon Siswa & Pre-Test (CBT):**
  * Form identitas siswa sebelum memulai ujian.
  * Lembar ujian berbasis komputer dengan *countdown timer* otomatis.
  * Mendukung tipe soal Pilihan Ganda Tunggal maupun Pilihan Ganda Kompleks (lebih dari 1 jawaban benar).
  * Penilaian instan dan penetapan status **Rekomendasi Ikut Bimbel** secara otomatis bagi siswa dengan nilai di bawah batas KKM.
* **Hasil Pendaftaran:** Tabel rekapitulasi seluruh calon pengajar dan calon siswa beserta filter pencarian sekolah/nama dan filter status rekomendasi.
* **Hasil Tes Pengajar:** Halaman publikasi nilai dan status kelulusan seleksi calon pengajar.

### 2. Menu Kontrol Master (Dilindungi Password)
* **Password Default:** `MANADO_BIMBEL_2026`
* **Kontrol Pendaftaran Serentak:** Membuka atau menutup akses pendaftaran dan ujian siswa secara instan.
* **Konfigurasi Ujian:** Mengatur durasi pengerjaan tes (menit), batas nilai KKM rekomendasi bimbel, dan keterangan sesi jadwal.
* **Upload Hasil Tes Pengajar:** Mendukung input satuan maupun unggah massal menggunakan file `.csv`.

---

## 🗄️ Struktur Google Spreadsheet

Pastikan Google Spreadsheet Anda (`ID: 16L7S_Yld711_-EWLACoE2z9BjrlriC3nCr1f9MkRXUg`) memiliki *sheet* berikut (dapat dibuat otomatis menggunakan fungsi `setupSpreadsheet()`):

| Nama Sheet | Kolom Header | Keterangan |
| :--- | :--- | :--- |
| **Data** | `Satuan Pendidikan`, `Mata Pelajaran` | Referensi daftar 226 SD di Kota Manado & Mapel |
| **Calon Pengajar** | `Timestamp`, `Nama Lengkap`, `NIK`, `NIP`, `Asal Sekolah`, `Mata Pelajaran` | Data pendaftar pengajar |
| **Peserta** | `Timestamp`, `Nama Lengkap`, `Asal Sekolah`, `Mata Pelajaran`, `Skor`, `Status Rekomendasi` | Ringkasan hasil Pre-Test siswa |
| **Hasil Tes Siswa** | `Timestamp`, `Nama Lengkap`, `Asal Sekolah`, `Mata Pelajaran`, `Skor`, `Rekomendasi`, `Jawaban` | Log detail jawaban per nomor soal |
| **Hasil Tes Pengajar** | `Timestamp`, `Nama Lengkap`, `NIK`, `Asal Sekolah`, `Mata Pelajaran`, `Nilai Tes`, `Status` | Hasil seleksi pengajar (diunggah via Master) |
| **Pengaturan** | `Kunci`, `Nilai` | Konfigurasi `status_pendaftaran`, `durasi_menit`, `kkm_rekomendasi`, `jadwal_info` |

---

## ⚙️ Panduan Instalasi & Deployment

### Langkah 1: Setup Google Apps Script (Backend)
1. Buka Google Spreadsheet Anda.
2. Pilih menu **Ekstensi (Extensions)** $\rightarrow$ **Apps Script**.
3. Hapus kode bawaan dan tempelkan kode `Code.gs` di bawah ini.
4. Pilih fungsi **`setupSpreadsheet`** pada bilah alat atas, lalu klik **Run** (jalankan sekali untuk membuat seluruh *sheet* dan *header* otomatis).
5. Klik tombol **Deploy** $\rightarrow$ **New deployment**.
6. Pada *Select type*, pilih **Web app**.
7. Isi konfigurasi berikut:
   * **Description:** `API Bimbel SD Manado v1`
   * **Execute as:** `Me` (Email Anda)
   * **Who has access:** `Anyone` (Siapa saja)
8. Klik **Deploy**, berikan izin akses (*Authorize access*), lalu salin **Web App URL** yang dihasilkan.

### Langkah 2: Publikasi di GitHub Pages (Frontend)
1. Buat repositori baru di GitHub (contoh: `bimbel-sd-manado`).
2. Buat file baru bernama `index.html` dan tempelkan kode *Frontend* di bawah ini.
3. Cari baris `const GAS_WEB_APP_URL = 'PASTE_URL_WEB_APP_APPS_SCRIPT_ANDA_DI_SINI';` dan ganti dengan **Web App URL** yang Anda salin pada Langkah 1.
4. Simpan (*Commit*) file `index.html`.
5. Buka tab **Settings** $\rightarrow$ **Pages** pada repositori GitHub Anda.
6. Pada bagian **Build and deployment** $\rightarrow$ **Branch**, pilih `main` dan folder `/ (root)`, lalu klik **Save**.
7. Tunggu 1–2 menit hingga tautan aplikasi publik Anda aktif.

---

## 💻 Kode Lengkap Backend (`Code.gs`)

```javascript
const SPREADSHEET_ID = '16L7S_Yld711_-EWLACoE2z9BjrlriC3nCr1f9MkRXUg';
const MASTER_PASSWORD = 'MANADO_BIMBEL_2026'; // Ubah password Master di sini

// Jalankan fungsi ini SEKALI di editor Apps Script untuk menyiapkan header sheet otomatis
function setupSpreadsheet() {
  const ss = SpreadsheetApp.openById(SPREADSHEET_ID);
  
  const schemas = {
    'Calon Pengajar': ['Timestamp', 'Nama Lengkap', 'NIK', 'NIP', 'Asal Sekolah', 'Mata Pelajaran'],
    'Peserta': ['Timestamp', 'Nama Lengkap', 'Asal Sekolah', 'Mata Pelajaran', 'Skor', 'Status Rekomendasi'],
    'Hasil Tes Siswa': ['Timestamp', 'Nama Lengkap', 'Asal Sekolah', 'Mata Pelajaran', 'Skor', 'Rekomendasi', 'Jawaban'],
    'Hasil Tes Pengajar': ['Timestamp', 'Nama Lengkap', 'NIK', 'Asal Sekolah', 'Mata Pelajaran', 'Nilai Tes', 'Status'],
    'Pengaturan': ['Kunci', 'Nilai']
  };

  for (let sheetName in schemas) {
    let sheet = ss.getSheetByName(sheetName);
    if (!sheet) sheet = ss.insertSheet(sheetName);
    if (sheet.getLastRow() === 0) {
      sheet.appendRow(schemas[sheetName]);
      sheet.getRange(1, 1, 1, schemas[sheetName].length).setFontWeight('bold').setBackground('#e0f2fe');
    }
  }

  const settingSheet = ss.getSheetByName('Pengaturan');
  if (settingSheet.getLastRow() <= 1) {
    settingSheet.appendRow(['status_pendaftaran', 'BUKA']);
    settingSheet.appendRow(['durasi_menit', '60']);
    settingSheet.appendRow(['kkm_rekomendasi', '70']);
    settingSheet.appendRow(['jadwal_info', 'Gelombang 1 - Serentak Kota Manado']);
  }
}

// Endpoint GET (Dengan Caching agar kuat 10.000+ user serentak)
function doGet(e) {
  const action = e.parameter.action || 'init';
  const cache = CacheService.getScriptCache();
  const cacheKey = 'bimbel_data_' + action;
  
  const cached = cache.get(cacheKey);
  if (cached && !e.parameter.nocache) {
    return jsonResponse(JSON.parse(cached));
  }

  const ss = SpreadsheetApp.openById(SPREADSHEET_ID);
  let result = {};

  if (action === 'init') {
    const dataSheet = ss.getSheetByName('Data');
    const dataValues = dataSheet.getRange(2, 1, dataSheet.getLastRow() - 1, 2).getValues();
    const sekolahList = [...new Set(dataValues.map(r => r[0]).filter(Boolean))];
    const mapelList = [...new Set(dataValues.map(r => r[1]).filter(Boolean))];

    const setSheet = ss.getSheetByName('Pengaturan');
    const setValues = setSheet.getRange(2, 1, setSheet.getLastRow() - 1, 2).getValues();
    const settings = {};
    setValues.forEach(r => { if (r[0]) settings[r[0]] = r[1]; });

    const pengajarCount = Math.max(0, ss.getSheetByName('Calon Pengajar').getLastRow() - 1);
    const siswaCount = Math.max(0, ss.getSheetByName('Peserta').getLastRow() - 1);

    result = {
      status: 'success',
      sekolah: sekolahList,
      mapel: mapelList.length ? mapelList : ['Matematika', 'Bahasa Indonesia'],
      settings: settings,
      stats: { pengajar: pengajarCount, siswa: siswaCount }
    };
  } 
  else if (action === 'results') {
    const pengajarSheet = ss.getSheetByName('Calon Pengajar');
    const pengajarData = pengajarSheet.getLastRow() > 1 
      ? pengajarSheet.getRange(2, 1, pengajarSheet.getLastRow() - 1, 6).getValues() 
      : [];

    const siswaSheet = ss.getSheetByName('Peserta');
    const siswaData = siswaSheet.getLastRow() > 1 
      ? siswaSheet.getRange(2, 1, siswaSheet.getLastRow() - 1, 6).getValues() 
      : [];

    const hasilPengajarSheet = ss.getSheetByName('Hasil Tes Pengajar');
    const hasilPengajarData = hasilPengajarSheet.getLastRow() > 1 
      ? hasilPengajarSheet.getRange(2, 1, hasilPengajarSheet.getLastRow() - 1, 7).getValues() 
      : [];

    result = {
      status: 'success',
      pengajar: pengajarData.map(r => ({
        nama: r[1], nik: maskNIK(r[2]), nip: r[3] || '-', sekolah: r[4], mapel: r[5]
      })),
      siswa: siswaData.map(r => ({
        nama: r[1], sekolah: r[2], mapel: r[3], skor: r[4], rekomendasi: r[5]
      })),
      hasilTesPengajar: hasilPengajarData.map(r => ({
        nama: r[1], nik: maskNIK(r[2]), sekolah: r[3], mapel: r[4], nilai: r[5], status: r[6]
      }))
    };
  }

  cache.put(cacheKey, JSON.stringify(result), 120);
  return jsonResponse(result);
}

// Endpoint POST (Dengan LockService untuk mencegah tabrakan data saat submit massal)
function doPost(e) {
  const lock = LockService.getScriptLock();
  try {
    lock.waitLock(30000);
    
    const payload = JSON.parse(e.postData.contents);
    const action = payload.action;
    const ss = SpreadsheetApp.openById(SPREADSHEET_ID);
    const cache = CacheService.getScriptCache();

    if (action === 'daftar_pengajar') {
      const sheet = ss.getSheetByName('Calon Pengajar');
      sheet.appendRow([
        new Date(),
        payload.nama,
        "'" + payload.nik,
        payload.nip ? "'" + payload.nip : '-',
        payload.sekolah,
        payload.mapel
      ]);
      cache.remove('bimbel_data_init');
      cache.remove('bimbel_data_results');
      return jsonResponse({ status: 'success', message: 'Pendaftaran Calon Pengajar berhasil disimpan!' });
    }

    if (action === 'submit_tes_siswa') {
      const setSheet = ss.getSheetByName('Pengaturan');
      const setValues = setSheet.getRange(2, 1, setSheet.getLastRow() - 1, 2).getValues();
      const settings = {};
      setValues.forEach(r => { if (r[0]) settings[r[0]] = r[1]; });

      if (settings.status_pendaftaran !== 'BUKA') {
        return jsonResponse({ status: 'error', message: 'Maaf, pendaftaran dan tes siswa saat ini sedang DITUTUP oleh Admin.' });
      }

      const kkm = Number(settings.kkm_rekomendasi || 70);
      const skor = Number(payload.skor);
      const rekomendasi = skor < kkm 
        ? 'DIREKOMENDASIKAN IKUT BIMBEL (Prioritas)' 
        : 'Tuntas / Cadangan Bimbel';

      const pesertaSheet = ss.getSheetByName('Peserta');
      pesertaSheet.appendRow([
        new Date(),
        payload.nama,
        payload.sekolah,
        payload.mapel,
        skor,
        rekomendasi
      ]);

      const hasilSheet = ss.getSheetByName('Hasil Tes Siswa');
      hasilSheet.appendRow([
        new Date(),
        payload.nama,
        payload.sekolah,
        payload.mapel,
        skor,
        rekomendasi,
        JSON.stringify(payload.jawaban)
      ]);

      cache.remove('bimbel_data_init');
      cache.remove('bimbel_data_results');
      return jsonResponse({ 
        status: 'success', 
        skor: skor, 
        rekomendasi: rekomendasi,
        message: 'Tes selesai! Nilai dan status rekomendasi Anda telah tercatat.' 
      });
    }

    if (action === 'verify_master') {
      if (payload.password === MASTER_PASSWORD) {
        return jsonResponse({ status: 'success', message: 'Akses Master Diterima' });
      }
      return jsonResponse({ status: 'error', message: 'Password Master Salah!' });
    }

    if (action === 'update_settings') {
      if (payload.password !== MASTER_PASSWORD) {
        return jsonResponse({ status: 'error', message: 'Akses ditolak!' });
      }
      const setSheet = ss.getSheetByName('Pengaturan');
      const rows = setSheet.getDataRange().getValues();
      for (let i = 1; i < rows.length; i++) {
        if (rows[i][0] === 'status_pendaftaran') setSheet.getRange(i + 1, 2).setValue(payload.status_pendaftaran);
        if (rows[i][0] === 'durasi_menit') setSheet.getRange(i + 1, 2).setValue(payload.durasi_menit);
        if (rows[i][0] === 'kkm_rekomendasi') setSheet.getRange(i + 1, 2).setValue(payload.kkm_rekomendasi);
        if (rows[i][0] === 'jadwal_info') setSheet.getRange(i + 1, 2).setValue(payload.jadwal_info);
      }
      cache.remove('bimbel_data_init');
      return jsonResponse({ status: 'success', message: 'Pengaturan Pendaftaran Serentak berhasil diperbarui!' });
    }

    if (action === 'upload_hasil_pengajar') {
      if (payload.password !== MASTER_PASSWORD) {
        return jsonResponse({ status: 'error', message: 'Akses ditolak!' });
      }
      const sheet = ss.getSheetByName('Hasil Tes Pengajar');
      const items = Array.isArray(payload.data) ? payload.data : [payload.data];
      items.forEach(item => {
        sheet.appendRow([
          new Date(),
          item.nama,
          "'" + item.nik,
          item.sekolah,
          item.mapel,
          item.nilai,
          item.status
        ]);
      });
      cache.remove('bimbel_data_results');
      return jsonResponse({ status: 'success', message: `${items.length} data Hasil Tes Pengajar berhasil diunggah!` });
    }

  } catch (err) {
    return jsonResponse({ status: 'error', message: 'Server sibuk: ' + err.toString() });
  } finally {
    lock.releaseLock();
  }
}

function maskNIK(nik) {
  const s = String(nik || '').replace(/^'/, '');
  if (s.length < 8) return s;
  return s.substring(0, 6) + '******' + s.substring(s.length - 4);
}

function jsonResponse(obj) {
  return ContentService.createTextOutput(JSON.stringify(obj))
    .setMimeType(ContentService.MimeType.JSON);
}
```

---

## 🌐 Kode Lengkap Frontend (`index.html`)

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>BIMBEL TKA SD - Kota Manado</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <script src="https://unpkg.com/lucide@latest"></script>
  <style>
    body { font-family: 'Plus Jakarta Sans', sans-serif; background-color: #f8fafc; }
    .glass { background: rgba(255, 255, 255, 0.9); backdrop-filter: blur(12px); }
    .tab-active { background: linear-gradient(135deg, #2563eb, #1d4ed8); color: white; box-shadow: 0 4px 14px rgba(37, 99, 235, 0.3); }
  </style>
</head>
<body class="text-slate-800 antialiased min-h-screen flex flex-col">

  <!-- NAVBAR -->
  <header class="sticky top-0 z-40 glass border-b border-slate-200">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3 flex flex-wrap items-center justify-between gap-4">
      <div class="flex items-center gap-3">
        <div class="w-11 h-11 rounded-xl bg-blue-600 text-white flex items-center justify-center font-extrabold text-xl shadow-md">
          SD
        </div>
        <div>
          <h1 class="font-extrabold text-lg sm:text-xl text-slate-900 leading-tight">BIMBEL TKA SD KOTA MANADO</h1>
          <p class="text-xs text-slate-500 font-medium">Dinas Pendidikan & Kebudayaan Kota Manado</p>
        </div>
      </div>

      <!-- MENU NAVIGASI -->
      <nav class="flex flex-wrap gap-1.5 bg-slate-100 p-1.5 rounded-xl border border-slate-200">
        <button onclick="switchTab('dashboard')" id="nav-dashboard" class="nav-btn tab-active px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition flex items-center gap-1.5">
          <i data-lucide="layout-dashboard" class="w-4 h-4"></i> Dashboard
        </button>
        <button onclick="switchTab('pengajar')" id="nav-pengajar" class="nav-btn text-slate-600 hover:bg-white px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition flex items-center gap-1.5">
          <i data-lucide="user-check" class="w-4 h-4"></i> Calon Pengajar
        </button>
        <button onclick="switchTab('siswa')" id="nav-siswa" class="nav-btn text-slate-600 hover:bg-white px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition flex items-center gap-1.5">
          <i data-lucide="graduation-cap" class="w-4 h-4"></i> Calon Siswa & Pre-Tes
        </button>
        <button onclick="switchTab('hasil')" id="nav-hasil" class="nav-btn text-slate-600 hover:bg-white px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition flex items-center gap-1.5">
          <i data-lucide="clipboard-list" class="w-4 h-4"></i> Hasil Pendaftaran
        </button>
        <button onclick="switchTab('hasil-pengajar')" id="nav-hasil-pengajar" class="nav-btn text-slate-600 hover:bg-white px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition flex items-center gap-1.5">
          <i data-lucide="award" class="w-4 h-4"></i> Hasil Tes Pengajar
        </button>
        <button onclick="switchTab('master')" id="nav-master" class="nav-btn text-amber-700 bg-amber-50 hover:bg-amber-100 border border-amber-200 px-3.5 py-2 rounded-lg text-xs sm:text-sm font-semibold transition flex items-center gap-1.5">
          <i data-lucide="shield-lock" class="w-4 h-4"></i> Master
        </button>
      </nav>
    </div>
  </header>

  <!-- MAIN CONTENT -->
  <main class="flex-grow max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-8">

    <!-- A. DASHBOARD -->
    <section id="tab-dashboard" class="tab-content space-y-6">
      <div class="bg-gradient-to-r from-blue-700 via-blue-600 to-indigo-700 rounded-3xl p-6 sm:p-10 text-white shadow-xl relative overflow-hidden">
        <div class="max-w-3xl relative z-10">
          <span id="badge-status-pendaftaran" class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-bold bg-white/20 backdrop-blur-md mb-4">
            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-ping"></span> MEMUAT STATUS...
          </span>
          <h2 class="text-2xl sm:text-4xl font-extrabold mb-3 leading-tight">Portal Bimbingan Belajar & Pre-Test TKA Sekolah Dasar Kota Manado</h2>
          <p class="text-blue-100 text-sm sm:text-base mb-6">Sistem terintegrasi berbasis Cloud untuk pendaftaran Calon Pengajar dan pelaksanaan Pre-Test serentak bagi seluruh siswa SD se-Kota Manado.</p>
          <div class="flex flex-wrap gap-3">
            <button onclick="switchTab('siswa')" class="bg-white text-blue-700 hover:bg-blue-50 font-bold px-5 py-3 rounded-xl text-sm shadow-md transition flex items-center gap-2">
              <i data-lucide="pen-tool" class="w-4 h-4"></i> Mulai Pre-Test Siswa
            </button>
            <button onclick="switchTab('pengajar')" class="bg-blue-800/60 hover:bg-blue-800 text-white border border-blue-400/30 font-semibold px-5 py-3 rounded-xl text-sm transition flex items-center gap-2">
              <i data-lucide="user-plus" class="w-4 h-4"></i> Daftar Calon Pengajar
            </button>
          </div>
        </div>
      </div>

      <!-- STATISTIK CARDS -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
          <div class="text-slate-500 text-xs font-bold uppercase tracking-wider mb-1">Total Satuan Pendidikan</div>
          <div id="stat-sekolah" class="text-3xl font-extrabold text-slate-900">226</div>
          <div class="text-xs text-emerald-600 font-medium mt-1">SD Negeri & Swasta Kota Manado</div>
        </div>
        <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
          <div class="text-slate-500 text-xs font-bold uppercase tracking-wider mb-1">Calon Pengajar Terdaftar</div>
          <div id="stat-pengajar" class="text-3xl font-extrabold text-blue-600">-</div>
          <div class="text-xs text-slate-500 mt-1">Matematika & Bahasa Indonesia</div>
        </div>
        <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
          <div class="text-slate-500 text-xs font-bold uppercase tracking-wider mb-1">Peserta Pre-Test Siswa</div>
          <div id="stat-siswa" class="text-3xl font-extrabold text-indigo-600">-</div>
          <div class="text-xs text-slate-500 mt-1">Kapasitas 10.000+ Akses Serentak</div>
        </div>
        <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
          <div class="text-slate-500 text-xs font-bold uppercase tracking-wider mb-1">Jadwal & Durasi Tes</div>
          <div id="stat-durasi" class="text-xl font-extrabold text-amber-600">60 Menit</div>
          <div id="stat-jadwal" class="text-xs text-slate-500 mt-1">Gelombang Serentak</div>
        </div>
      </div>
    </section>

    <!-- B. PENDAFTARAN CALON PENGAJAR -->
    <section id="tab-pengajar" class="tab-content hidden max-w-2xl mx-auto">
      <div class="bg-white rounded-3xl border border-slate-200 shadow-sm p-6 sm:p-8">
        <div class="mb-6">
          <h2 class="text-2xl font-extrabold text-slate-900">Pendaftaran Calon Pengajar</h2>
          <p class="text-sm text-slate-500">Lengkapi biodata pengajar Bimbingan Belajar TKA SD Kota Manado.</p>
        </div>

        <form id="form-pengajar" onsubmit="submitPengajar(event)" class="space-y-4">
          <div>
            <label class="block text-sm font-bold text-slate-700 mb-1">Nama Lengkap (Beserta Gelar) <span class="text-red-500">*</span></label>
            <input type="text" id="p-nama" required placeholder="Contoh: Drs. Budi Santoso, M.Pd" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none text-sm">
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-sm font-bold text-slate-700 mb-1">NIK (16 Digit) <span class="text-red-500">*</span></label>
              <input type="text" id="p-nik" required pattern="[0-9]{16}" maxlength="16" placeholder="7171xxxxxxxxxxxx" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-blue-500 outline-none text-sm">
            </div>
            <div>
              <label class="block text-sm font-bold text-slate-700 mb-1">NIP (Wajib diisi jika ada)</label>
              <input type="text" id="p-nip" placeholder="Kosongkan jika non-ASN" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-blue-500 outline-none text-sm">
            </div>
          </div>

          <div>
            <label class="block text-sm font-bold text-slate-700 mb-1">Asal Sekolah (Satuan Pendidikan) <span class="text-red-500">*</span></label>
            <input list="list-sekolah" id="p-sekolah" required placeholder="Ketik atau pilih nama SD..." class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-blue-500 outline-none text-sm">
          </div>

          <div>
            <label class="block text-sm font-bold text-slate-700 mb-1">Mata Pelajaran yang Diampu <span class="text-red-500">*</span></label>
            <select id="p-mapel" required class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-blue-500 outline-none text-sm bg-white">
              <option value="">-- Pilih Mata Pelajaran --</option>
              <option value="Matematika">Matematika</option>
              <option value="Bahasa Indonesia">Bahasa Indonesia</option>
            </select>
          </div>

          <button type="submit" id="btn-submit-pengajar" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 rounded-xl shadow-md transition flex items-center justify-center gap-2">
            <i data-lucide="send" class="w-4 h-4"></i> Kirim Pendaftaran Pengajar
          </button>
        </form>
      </div>
    </section>

    <!-- C. PENDAFTARAN CALON SISWA & PRE-TEST -->
    <section id="tab-siswa" class="tab-content hidden">
      <!-- PANEL STATUS TUTUP -->
      <div id="siswa-closed-alert" class="hidden max-w-xl mx-auto bg-red-50 border border-red-200 rounded-3xl p-8 text-center">
        <div class="w-14 h-14 bg-red-100 text-red-600 rounded-2xl flex items-center justify-center mx-auto mb-4">
          <i data-lucide="lock" class="w-7 h-7"></i>
        </div>
        <h3 class="text-xl font-extrabold text-red-900 mb-2">Pendaftaran & Pre-Test Sedang Ditutup</h3>
        <p class="text-sm text-red-700">Pelaksanaan Pre-Test dilakukan secara serentak sesuai jadwal dari Panitia Bimbel TKA Kota Manado. Silakan hubungi operator sekolah Anda.</p>
      </div>

      <!-- STEP 1: IDENTITAS SISWA -->
      <div id="siswa-step-1" class="max-w-2xl mx-auto bg-white rounded-3xl border border-slate-200 shadow-sm p-6 sm:p-8">
        <div class="mb-6">
          <span class="px-3 py-1 bg-blue-50 text-blue-700 text-xs font-bold rounded-full">LANGKAH 1 DARI 2</span>
          <h2 class="text-2xl font-extrabold text-slate-900 mt-2">Pendaftaran Calon Siswa & Pre-Test</h2>
          <p class="text-sm text-slate-500">Isi identitas Anda sebelum mengerjakan soal Pre-Test TKA.</p>
        </div>

        <form onsubmit="mulaiTesSiswa(event)" class="space-y-4">
          <div>
            <label class="block text-sm font-bold text-slate-700 mb-1">Nama Lengkap Siswa <span class="text-red-500">*</span></label>
            <input type="text" id="s-nama" required placeholder="Masukkan nama lengkap sesuai rapor" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-blue-500 outline-none text-sm">
          </div>

          <div>
            <label class="block text-sm font-bold text-slate-700 mb-1">Asal Sekolah <span class="text-red-500">*</span></label>
            <input list="list-sekolah" id="s-sekolah" required placeholder="Ketik atau pilih SD asal..." class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-blue-500 outline-none text-sm">
          </div>

          <div>
            <label class="block text-sm font-bold text-slate-700 mb-1">Pilih Mata Pelajaran Pre-Test <span class="text-red-500">*</span></label>
            <select id="s-mapel" required class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-blue-500 outline-none text-sm bg-white">
              <option value="">-- Pilih Mata Pelajaran --</option>
              <option value="Matematika">Matematika (20 Soal - 60 Menit)</option>
              <option value="Bahasa Indonesia">Bahasa Indonesia (20 Soal - 60 Menit)</option>
            </select>
          </div>

          <div class="bg-amber-50 border border-amber-200 rounded-xl p-4 text-xs text-amber-800 space-y-1">
            <div class="font-bold">Petunjuk Pengerjaan:</div>
            <ul class="list-disc pl-4 space-y-0.5">
              <li>Waktu pengerjaan otomatis berjalan saat tombol <b>Mulai Kerjakan Tes</b> ditekan.</li>
              <li>Siswa dengan nilai di bawah batas standar akan otomatis masuk dalam daftar <b>Rekomendasi Peserta Bimbel</b>.</li>
            </ul>
          </div>

          <button type="submit" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3.5 rounded-xl shadow-md transition flex items-center justify-center gap-2">
            <i data-lucide="play-circle" class="w-5 h-5"></i> Mulai Kerjakan Pre-Test Sekarang
          </button>
        </form>
      </div>

      <!-- STEP 2: LEMBAR UJIAN CBT -->
      <div id="siswa-step-2" class="hidden max-w-4xl mx-auto space-y-6">
        <div class="sticky top-20 z-30 bg-slate-900 text-white rounded-2xl p-4 shadow-lg flex flex-wrap items-center justify-between gap-4">
          <div>
            <div id="ujian-header-nama" class="font-bold text-sm sm:text-base">Nama Siswa</div>
            <div id="ujian-header-info" class="text-xs text-slate-300">Asal Sekolah • Mata Pelajaran</div>
          </div>
          <div class="flex items-center gap-3">
            <div class="bg-slate-800 px-4 py-2 rounded-xl border border-slate-700 flex items-center gap-2">
              <i data-lucide="clock" class="w-4 h-4 text-amber-400"></i>
              <span id="ujian-timer" class="font-mono font-extrabold text-lg text-amber-400">60:00</span>
            </div>
          </div>
        </div>

        <div id="soal-container" class="space-y-6"></div>

        <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm flex flex-col sm:flex-row items-center justify-between gap-4">
          <p class="text-xs text-slate-500">Pastikan seluruh nomor soal telah dijawab sebelum menekan tombol kirim.</p>
          <button onclick="kumpulkanTesSiswa()" id="btn-kumpulkan-tes" class="w-full sm:w-auto bg-emerald-600 hover:bg-emerald-700 text-white font-bold px-8 py-3.5 rounded-xl shadow-md transition flex items-center justify-center gap-2">
            <i data-lucide="check-circle-2" class="w-5 h-5"></i> Selesai & Kirim Jawaban
          </button>
        </div>
      </div>

      <!-- STEP 3: HASIL LANGSUNG SISWA -->
      <div id="siswa-step-3" class="hidden max-w-xl mx-auto bg-white rounded-3xl border border-slate-200 shadow-lg p-8 text-center space-y-4">
        <div class="w-16 h-16 bg-emerald-100 text-emerald-600 rounded-full flex items-center justify-center mx-auto">
          <i data-lucide="award" class="w-9 h-9"></i>
        </div>
        <h3 class="text-2xl font-extrabold text-slate-900">Pre-Test Berhasil Dikirim!</h3>
        <p id="hasil-siswa-nama" class="text-sm text-slate-600 font-medium"></p>
        <div class="bg-slate-50 rounded-2xl p-6 border border-slate-200">
          <div class="text-xs font-bold text-slate-400 uppercase">Skor Akhir Anda</div>
          <div id="hasil-siswa-skor" class="text-5xl font-extrabold text-blue-600 my-1">0</div>
          <div id="hasil-siswa-rekomendasi" class="inline-block mt-2 px-4 py-1.5 rounded-full text-xs font-bold bg-amber-100 text-amber-800"></div>
        </div>
        <button onclick="resetUjianSiswa()" class="bg-slate-900 text-white px-6 py-2.5 rounded-xl text-sm font-semibold hover:bg-slate-800 transition">
          Kembali ke Halaman Utama
        </button>
      </div>
    </section>

    <!-- D. HASIL PENDAFTARAN (PENGAJAR & SISWA) -->
    <section id="tab-hasil" class="tab-content hidden space-y-6">
      <div class="flex flex-wrap items-center justify-between gap-4">
        <div>
          <h2 class="text-2xl font-extrabold text-slate-900">Hasil Pendaftaran & Rekomendasi Bimbel</h2>
          <p class="text-sm text-slate-500">Menampilkan seluruh peserta terdaftar beserta status rekomendasi bimbingan belajar.</p>
        </div>
        <button onclick="loadResults(true)" class="bg-white border border-slate-300 hover:bg-slate-50 px-4 py-2 rounded-xl text-xs font-bold flex items-center gap-2 shadow-sm">
          <i data-lucide="refresh-cw" class="w-4 h-4"></i> Segarkan Data
        </button>
      </div>

      <!-- SUB-TABS HASIL -->
      <div class="flex gap-2 border-b border-slate-200 pb-3">
        <button onclick="switchSubHasil('siswa')" id="sub-btn-siswa" class="px-4 py-2 rounded-xl text-xs font-bold bg-blue-600 text-white">
          Hasil Pre-Test Calon Siswa
        </button>
        <button onclick="switchSubHasil('pengajar')" id="sub-btn-pengajar" class="px-4 py-2 rounded-xl text-xs font-bold bg-slate-200 text-slate-700">
          Daftar Calon Pengajar
        </button>
      </div>

      <!-- TABEL HASIL SISWA -->
      <div id="sub-hasil-siswa" class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="p-4 border-b border-slate-200 flex flex-wrap gap-3 justify-between items-center bg-slate-50">
          <input type="text" id="filter-siswa-search" onkeyup="renderTabelSiswa()" placeholder="Cari nama siswa atau asal sekolah..." class="px-3.5 py-2 rounded-xl border border-slate-300 text-xs w-full sm:w-72 outline-none">
          <select id="filter-siswa-status" onchange="renderTabelSiswa()" class="px-3.5 py-2 rounded-xl border border-slate-300 text-xs bg-white outline-none">
            <option value="ALL">Semua Hasil Siswa</option>
            <option value="REKOMENDASI">Hanya Rekomendasi Ikut Bimbel</option>
            <option value="TUNTAS">Tuntas / Cadangan</option>
          </select>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse text-xs sm:text-sm">
            <thead>
              <tr class="bg-slate-100 text-slate-600 uppercase text-xs font-bold border-b border-slate-200">
                <th class="p-3.5">No</th>
                <th class="p-3.5">Nama Siswa</th>
                <th class="p-3.5">Asal Sekolah</th>
                <th class="p-3.5">Mata Pelajaran</th>
                <th class="p-3.5 text-center">Skor</th>
                <th class="p-3.5">Status Rekomendasi</th>
              </tr>
            </thead>
            <tbody id="tbody-hasil-siswa" class="divide-y divide-slate-100">
              <tr><td colspan="6" class="p-6 text-center text-slate-400">Memuat data peserta...</td></tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- TABEL CALON PENGAJAR -->
      <div id="sub-hasil-pengajar" class="hidden bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse text-xs sm:text-sm">
            <thead>
              <tr class="bg-slate-100 text-slate-600 uppercase text-xs font-bold border-b border-slate-200">
                <th class="p-3.5">No</th>
                <th class="p-3.5">Nama Pengajar</th>
                <th class="p-3.5">NIK</th>
                <th class="p-3.5">NIP</th>
                <th class="p-3.5">Asal Sekolah</th>
                <th class="p-3.5">Mata Pelajaran</th>
              </tr>
            </thead>
            <tbody id="tbody-hasil-pengajar" class="divide-y divide-slate-100">
              <tr><td colspan="6" class="p-6 text-center text-slate-400">Memuat data pengajar...</td></tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- E. HASIL TES PENGAJAR -->
    <section id="tab-hasil-pengajar" class="tab-content hidden space-y-6">
      <div>
        <h2 class="text-2xl font-extrabold text-slate-900">Pengumuman Hasil Tes Calon Pengajar</h2>
        <p class="text-sm text-slate-500">Hasil seleksi kompetensi pengajar Bimbingan Belajar SD Kota Manado.</p>
      </div>

      <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse text-xs sm:text-sm">
            <thead>
              <tr class="bg-slate-100 text-slate-600 uppercase text-xs font-bold border-b border-slate-200">
                <th class="p-3.5">No</th>
                <th class="p-3.5">Nama Lengkap</th>
                <th class="p-3.5">NIK</th>
                <th class="p-3.5">Asal Sekolah</th>
                <th class="p-3.5">Mata Pelajaran</th>
                <th class="p-3.5 text-center">Nilai Tes</th>
                <th class="p-3.5">Status</th>
              </tr>
            </thead>
            <tbody id="tbody-tes-pengajar" class="divide-y divide-slate-100">
              <tr><td colspan="7" class="p-6 text-center text-slate-400">Belum ada data hasil tes pengajar yang dipublikasikan.</td></tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- F. AKSES MASTER (DILINDUNGI PASSWORD) -->
    <section id="tab-master" class="tab-content hidden max-w-4xl mx-auto">
      <!-- LOGIN GATE -->
      <div id="master-login-box" class="max-w-md mx-auto bg-white rounded-3xl border border-slate-200 shadow-md p-8 text-center">
        <div class="w-14 h-14 bg-amber-100 text-amber-600 rounded-2xl flex items-center justify-center mx-auto mb-4">
          <i data-lucide="key-round" class="w-7 h-7"></i>
        </div>
        <h2 class="text-xl font-extrabold text-slate-900 mb-1">Akses Kontrol Master</h2>
        <p class="text-xs text-slate-500 mb-6">Masukkan Password Administrator Dinas untuk mengatur jadwal serentak & nilai pengajar.</p>
        <form onsubmit="loginMaster(event)" class="space-y-4">
          <input type="password" id="master-pwd-input" required placeholder="Masukkan Password Master..." class="w-full px-4 py-3 rounded-xl border border-slate-300 text-center font-bold tracking-widest outline-none focus:ring-2 focus:ring-amber-500">
          <button type="submit" class="w-full bg-slate-900 hover:bg-slate-800 text-white font-bold py-3 rounded-xl transition">
            Buka Panel Master
          </button>
        </form>
      </div>

      <!-- MASTER DASHBOARD -->
      <div id="master-panel" class="hidden space-y-6">
        <div class="bg-amber-50 border border-amber-200 rounded-2xl p-4 flex items-center justify-between">
          <div class="flex items-center gap-3">
            <i data-lucide="shield-check" class="w-6 h-6 text-amber-600"></i>
            <div>
              <div class="font-bold text-sm text-amber-900">Mode Administrator Master Aktif</div>
              <div class="text-xs text-amber-700">Perubahan akan langsung tersinkronisasi ke seluruh peserta.</div>
            </div>
          </div>
          <button onclick="logoutMaster()" class="text-xs font-bold text-red-600 hover:underline">Keluar</button>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <!-- PENGATURAN BUKA TUTUP & JADWAL SERENTAK -->
          <div class="bg-white rounded-3xl border border-slate-200 p-6 shadow-sm space-y-4">
            <h3 class="font-extrabold text-lg text-slate-900 flex items-center gap-2">
              <i data-lucide="sliders" class="w-5 h-5 text-blue-600"></i> Pengaturan Pendaftaran Serentak
            </h3>
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Status Pendaftaran & Tes Siswa</label>
              <select id="m-status" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-bold bg-white">
                <option value="BUKA">🟢 BUKA (Siswa Dapat Mendaftar & Tes)</option>
                <option value="TUTUP">🔴 TUTUP (Akses Tes Dikunci)</option>
              </select>
            </div>
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Durasi Tes (Menit)</label>
                <input type="number" id="m-durasi" value="60" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm">
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Batas Nilai Rekomendasi (&lt; Nilai Ini)</label>
                <input type="number" id="m-kkm" value="70" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm">
              </div>
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Keterangan Jadwal / Sesi Serentak</label>
              <input type="text" id="m-jadwal" placeholder="Contoh: Sesi 1 - Pukul 09.00 WITA" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm">
            </div>
            <button onclick="saveMasterSettings()" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 rounded-xl text-sm shadow transition">
              Simpan Pengaturan Serentak
            </button>
          </div>

          <!-- UPLOAD HASIL TES PENGAJAR -->
          <div class="bg-white rounded-3xl border border-slate-200 p-6 shadow-sm space-y-4">
            <h3 class="font-extrabold text-lg text-slate-900 flex items-center gap-2">
              <i data-lucide="upload-cloud" class="w-5 h-5 text-emerald-600"></i> Upload Hasil Tes Pengajar
            </h3>
            <p class="text-xs text-slate-500">Input hasil seleksi pengajar secara langsung atau unggah file CSV (Format: Nama,NIK,Asal Sekolah,Mapel,Nilai,Status).</p>
            
            <div class="space-y-3 border-b border-slate-100 pb-4">
              <input type="text" id="mp-nama" placeholder="Nama Pengajar" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
              <div class="grid grid-cols-2 gap-2">
                <input type="text" id="mp-nik" placeholder="NIK" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
                <input list="list-sekolah" id="mp-sekolah" placeholder="Asal Sekolah" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs">
              </div>
              <div class="grid grid-cols-3 gap-2">
                <select id="mp-mapel" class="px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white">
                  <option value="Matematika">Matematika</option>
                  <option value="Bahasa Indonesia">Bahasa Indonesia</option>
                </select>
                <input type="number" id="mp-nilai" placeholder="Nilai (0-100)" class="px-3 py-2 rounded-xl border border-slate-300 text-xs">
                <select id="mp-status" class="px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white">
                  <option value="LULUS SELEKSI">LULUS</option>
                  <option value="CADANGAN">CADANGAN</option>
                  <option value="TIDAK LULUS">TIDAK LULUS</option>
                </select>
              </div>
              <button onclick="uploadSinglePengajar()" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-bold py-2.5 rounded-xl text-xs transition">
                + Tambah Hasil Tes Pengajar
              </button>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Atau Upload Massal via CSV:</label>
              <input type="file" id="csv-pengajar" accept=".csv" onchange="handleCSVUpload(event)" class="text-xs text-slate-500 file:mr-3 file:py-2 file:px-4 file:rounded-xl file:border-0 file:text-xs file:font-bold file:bg-slate-100 file:text-slate-700 hover:file:bg-slate-200">
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- DATALIST SEKOLAH DARI SHEET DATA -->
  <datalist id="list-sekolah"></datalist>

  <footer class="bg-white border-t border-slate-200 py-5 text-center text-xs text-slate-500">
    &copy; 2026 Sistem Bimbingan Belajar Sekolah Dasar Kota Manado • Terintegrasi Google Workspace & GitHub
  </footer>

<script>
  const GAS_WEB_APP_URL = 'PASTE_URL_WEB_APP_APPS_SCRIPT_ANDA_DI_SINI';

  let appState = {
    sekolah: [],
    settings: { status_pendaftaran: 'BUKA', durasi_menit: 60, kkm_rekomendasi: 70, jadwal_info: 'Serentak Kota Manado' },
    results: { pengajar: [], siswa: [], hasilTesPengajar: [] },
    masterPassword: ''
  };

  let timerInterval = null;
  let currentSiswa = null;

  const BANK_SOAL = {
    "Matematika": [
      { no: 1, q: "Hasil dari 4.512 + 2.174 – 895 adalah . . . .", opts: { A: "3.233", B: "5.781", C: "5.791", D: "6.323" }, ans: ["C"] },
      { no: 2, q: "SD Karya Bersama mengadakan acara pengumpulan buku tulis untuk disumbangkan ke panti asuhan. Dalam acara tersebut terkumpul 27 paket dengan masing-masing paket berisi 25 buku. Buku-buku tersebut akan diberikan dengan jumlah yang sama kepada 15 panti asuhan. Berapa banyak buku yang diterima setiap panti asuhan?", opts: { A: "660 buku", B: "45 buku", C: "43 buku", D: "37 buku" }, ans: ["B"] },
      { no: 3, q: "Pak Anton mendapat tugas membersihkan selokan setiap 4 hari sekali, Pak Deni setiap 5 hari sekali, dan Pak Aldi setiap 10 hari sekali. Jika pada tanggal 15 Januari 2026 mereka membersihkan selokan bersama-sama untuk pertama kali, maka tugas membersihkan selokan berikutnya adalah ….", opts: { A: "3 Februari 2026", B: "4 Februari 2026", C: "5 Februari 2026", D: "6 Februari 2026" }, ans: ["B"] },
      { no: 4, q: "Seorang pedagang akan membuat beberapa parsel dari 40 kaleng biskuit dan 48 dus makanan ringan. Setiap biskuit dan makanan ringan sama banyak untuk setiap parsel. Jika pedagang tersebut ingin membuat parsel sebanyak-banyaknya, maka banyak biskuit yang ada di setiap parsel adalah . . . kaleng", opts: { A: "5", B: "6", C: "8", D: "10" }, ans: ["A"] },
      { no: 5, type: "multi", q: "Berilah tanda centang (✓) pada jawaban yang tepat! (Jawaban dapat lebih dari satu).<br>Pecahan berikut yang senilai dengan <b>12/15</b> adalah ….", opts: { A: "4/5", B: "16/20", C: "20/30" }, ans: ["A", "B"] },
      { no: 6, q: "Bentuk persen dari <b>5/8</b> adalah ....", opts: { A: "58%", B: "62,5%", C: "67%", D: "67,5%" }, ans: ["B"] },
      { no: 7, q: "Urutan <b>0,5 ; 2/3 ; 3/5</b> dari yang terkecil adalah ….", opts: { A: "2/3 ; 3/5 ; 0,5", B: "3/5 ; 0,5 ; 2/3", C: "0,5 ; 3/5 ; 2/3", D: "3/5 ; 2/3 ; 0,5" }, ans: ["C"] },
      { no: 8, q: "Ibu membeli 2 liter minyak goreng. Sebanyak 500 ml digunakan untuk menggoreng kerupuk. Berapa ml sisa minyak goreng Ibu?", opts: { A: "2.500 ml", B: "1.500 ml", C: "1.000 ml", D: "500 ml" }, ans: ["B"] },
      { no: 9, q: "Sebuah segitiga memiliki panjang alas 16 cm dan tinggi 8 cm. Berapakah luas segitiga tersebut?", opts: { A: "24 cm²", B: "32 cm²", C: "64 cm²", D: "128 cm²" }, ans: ["C"] },
      { no: 10, q: "Pak Musa menempuh jarak 240 km dengan mengendarai mobil berkecepatan rata-rata 75 km/jam. Jika Pak Musa berangkat pada pukul 07.15, maka ia akan tiba di tempat tujuan pukul ….", opts: { A: "10.12", B: "10.17", C: "10.27", D: "10.37" }, ans: ["C"] },
      { no: 11, q: "Bu Lisa mempunyai persediaan tepung terigu sebanyak 4,5 kg. Sebanyak 2 ½ kg digunakan untuk membuat kue donat dan sebanyak 1 ¼ kg untuk membuat kue lapis. Sisa tepung terigu Bu Lisa adalah ....", opts: { A: "3 ¾ kg", B: "2 ½ kg", C: "1 ¼ kg", D: "¾ kg" }, ans: ["D"] },
      { no: 12, q: "Pak Roni mempunyai 2 gulungan tali dengan panjang masing-masing 6 m dan 50 dm. Jika tali tersebut digunakan 750 cm untuk mengikat sayuran, maka sisa tali Pak Roni adalah . . . .", opts: { A: "1.400 cm", B: "650 cm", C: "450 cm", D: "350 cm" }, ans: ["D"] },
      { no: 13, q: "Sebidang kebun berbentuk persegi panjang. Panjang kebun 50 meter dan lebar 35 meter. Di sekeliling kebun tersebut akan ditanami pohon lantoro dengan jarak setiap pohon 5 meter. Banyaknya pohon lantoro yang ditanam di sekeliling kebun tersebut adalah….", opts: { A: "17 pohon", B: "34 pohon", C: "35 pohon", D: "85 pohon" }, ans: ["B"] },
      { no: 14, q: "Pak Faiz mempunyai sepetak sawah berbentuk persegi panjang. Jika panjang sawah 15 m dan lebarnya 8 m, berapa luas sawah tersebut?", opts: { A: "23 m²", B: "46 m²", C: "60 m²", D: "120 m²" }, ans: ["D"] },
      { no: 15, q: "Perhatikan gambar berikut!<br><svg viewBox='0 0 360 75' class='w-full max-w-md my-3 bg-slate-50 p-2 rounded-xl border'><path d='M20 55 L50 15 L80 55' fill='none' stroke='#1e293b' stroke-width='2.5'/><text x='42' y='70' font-size='12'>(a)</text><path d='M115 55 Q140 10 165 55' fill='none' stroke='#1e293b' stroke-width='2.5'/><text x='132' y='70' font-size='12'>(b)</text><path d='M200 55 L200 15 L245 55' fill='none' stroke='#1e293b' stroke-width='2.5'/><text x='212' y='70' font-size='12'>(c)</text><circle cx='305' cy='35' r='20' fill='none' stroke='#1e293b' stroke-width='2.5'/><text x='297' y='70' font-size='12'>(d)</text></svg>Gambar manakah yang membentuk sudut?", opts: { A: "(a), (b)", B: "(a), (d)", C: "(a), (c)", D: "(b), (c)" }, ans: ["C"] },
      { no: 16, q: "Perhatikan pernyataan berikut!<br>• Sisi-sisi yang berhadapan sejajar dan sama panjang<br>• Semua sudutnya siku-siku<br>• Diagonalnya membagi menjadi dua segitiga<br>• Kedua diagonalnya sama panjang<br>Pernyataan di atas merupakan sifat-sifat bangun ... .", opts: { A: "persegi", B: "segitiga", C: "trapesium", D: "persegi panjang" }, ans: ["D"] },
      { no: 17, q: "Perhatikan data Piktogram Jumlah buku bacaan siswa kelas 5 (Keterangan: 1 gambar buku = 5 buku):<br><div class='my-2 p-3 bg-slate-50 rounded-xl border text-xs space-y-1'><div>• Anton : 📕 (1 gambar)</div><div>• Riska : 📕📕📕📕📕 (5 gambar)</div><div>• Dimas : 📕📕 (2 gambar)</div><div>• Kevin : 📕📕📕📕 (4 gambar)</div><div>• Ayu : 📕📕📕 (3 gambar)</div></div>Banyak buku bacaan yang dimiliki Ayu adalah ... .", opts: { A: "3", B: "9", C: "15", D: "20" }, ans: ["C"] },
      { no: 18, q: "Perhatikan tabel Data tinggi badan siswa kelas VI berikut:<br><table class='my-2 text-xs border border-slate-300'><thead><tr class='bg-slate-100'><th class='border px-3 py-1'>Tinggi Badan (cm)</th><th class='border px-3 py-1'>Banyak Siswa</th></tr></thead><tbody><tr><td class='border px-3 py-1'>160</td><td class='border px-3 py-1'>6</td></tr><tr><td class='border px-3 py-1'>150</td><td class='border px-3 py-1'>12</td></tr><tr><td class='border px-3 py-1'>140</td><td class='border px-3 py-1'>10</td></tr><tr><td class='border px-3 py-1'>130</td><td class='border px-3 py-1'>6</td></tr><tr><td class='border px-3 py-1'>125</td><td class='border px-3 py-1'>1</td></tr></tbody></table>Selisih banyaknya siswa tertinggi dan terendah adalah….", opts: { A: "35 siswa", B: "12 siswa", C: "7 siswa", D: "5 siswa" }, ans: ["D"] },
      { no: 19, q: "Hendra membuat sebuah bangun balok dengan ukuran panjang 5 kubus satuan, lebar 3 kubus satuan, dan tinggi 4 kubus satuan (total 60 kubus satuan). Sebagian kubus satuan sudah disusun seperti pada gambar (terpasang 5 ke kanan + 3 ke atas + 2 ke depan = 10 kubus satuan). Berapa banyak kubus satuan lagi yang diperlukan Hendra untuk membuat bangun balok tersebut?", opts: { A: "24 kubus satuan", B: "50 kubus satuan", C: "60 kubus satuan", D: "94 kubus satuan" }, ans: ["B"] },
      { no: 20, q: "Tabel berikut menunjukkan pekerjaan orang tua siswa di SD Mekar Sari:<br>• Pegawai Negeri: 65 siswa<br>• Petani: 35 siswa<br>• Swasta: 20 siswa<br>• Pengusaha: 10 siswa<br>• TNI: 15 siswa<br>Manakah ciri diagram batang yang tepat untuk menyajikan data di atas?", opts: { A: "Batang tertinggi adalah Petani (65) dan terendah TNI (10)", B: "Batang tertinggi Pegawai Negeri (65), diikuti Petani (35), Swasta (20), TNI (15), dan terendah Pengusaha (10)", C: "Batang Pegawai Negeri dan Petani sama tinggi di angka 50", D: "Batang Pengusaha lebih tinggi daripada TNI" }, ans: ["B"] }
    ],
    "Bahasa Indonesia": [
      { no: 1, q: "Bacalah teks berikut!<br><i>Hutan Mangrove memiliki tiga fungsi utama, yaitu fungsi fisik, fungsi biologis, dan fungsi sosial ekonomi. Secara fungsi fisik mangrove tak hanya melindungi pantai dari abrasi saja, melainkan juga menjaga garis pantai agar tetap stabil dan mengurangi resiko akibat dampak tsunami. Secara biologis, mangrove sebagai habitat organisme biota laut yang hidup di terumbu karang. Selain itu, mangrove berperan sebagai sumber keanekaragaman bagi hewan, tumbuhan, dan mikroorganisme. Dalam hal sosial ekonomi, mangrove berfungsi sebagai sumber mata pencaharian, tempat wisata alam, serta objek pendidikan dan penelitian.</i><br>Ide pokok paragraf di atas adalah … .", opts: { A: "mangrove dapat dijadikan tempat wisata", B: "mangrove sebagai sumber ekonomi warga", C: "mangrove memiliki fungsi sebagai habitat organisme biota laut", D: "fungsi mangrove meliputi fungsi fisik, biologis, dan sosial ekonomi" }, ans: ["D"] },
      { no: 2, q: "Bacalah teks berikut!<br><i>Pada era globalisasi semua orang menginginkan produk HP yang berkualitas dan menggunakan teknologi canggih pastinya. Di toko elektronik online ini contohnya, di sini kami menyediakan dan menjual berbagai macam tipe HP. HP yang kami jual memiliki fitur-fitur canggih yang banyak manfaatnya untuk masa kini. Dengan berbagai macam pilihan HP, anda jangan bingung untuk memilihnya. Oleh karena itu anda jangan canggung untuk sekadar mencari informasi HP yang kami tawarkan ini, anda bisa langsung komen saja nanti anda tunggu balasan dari kami.</i><br>Pernyataan yang sesuai dengan isi teks iklan tersebut adalah ... .", opts: { A: "HP ini hanya dijual di toko elektronik kami", B: "anda dapat menawar harga HP secara online", C: "HP yang disediakan adalah HP yang terbaru", D: "toko kami melayani penjualan HP secara online" }, ans: ["D"] },
      { no: 3, q: "Perhatikan teks berikut!<br><i>Pada umumnya anjing aman untuk dipelihara manusia. Hewan ini rambutnya sangat lucu. Namun tidak menutup kemungkinan hewan ini bisa menularkan penyakit. Penyakit yang mungkin dapat ditularkan diantaranya rabies akibat gigitan dan gangguan pernapasan oleh rambutnya.</i><br>Informasi tersurat yang terdapat dalam kutipan teks tersebut adalah … .", opts: { A: "bulu anjing yang lucu membuat orang menyukainya", B: "anjing merupakan hewan yang banyak dipelihara manusia", C: "penyakit yang bisa ditularkan anjing diantaranya adalah rabies", D: "anjing dapat menyebabkan penyakit rabies dan gangguan pernapasan" }, ans: ["D"] },
      { no: 4, q: "Bacalah teks berikut!<br><i>(1)Maengket adalah tarian tradisional terkenal dari Minahasa. (2)Tarian tersebut sering dipentaskan pada acara-acara formal. (3)Menggunakan pakaian adat minahasa lengkap dengan aksesorisnya. (4)Lentik gemulai penarinya dengan iringan suara musik tambur dapat memanjakan setiap pasang mata yang menyaksikan tarian ini.</i><br>Kalimat utama pada teks di atas ditunjukkan oleh nomor ….", opts: { A: "(1)", B: "(2)", C: "(3)", D: "(4)" }, ans: ["A"] },
      { no: 5, q: "Perhatikan cerita 'Penyanyi Kamar Mandi' berikut:<br><i>Di kelas VI Anita, Meiti, dan Faiza sangat akrab. Mereka menjadi idola di kelas. Meiti memang anak yang sangat pemalu. Kadang-kadang, dia bersedih kalau gurunya menyuruh menyanyi. Dia akan menolak. ”Malu,” Itulah kata Meiti selalu. ”Wah, aku akan sulit jadi penyanyi kalau aku menjadi anak pemalu,” kata Meiti dalam hati. Dia pun bertekad untuk membuang rasa malunya. Sejak saat itu, Meiti senang menyanyi. Saat mandi, dia menyanyi di kamar mandi dengan suara keras sambil berkaca menirukan gaya penyanyi pujaannya.</i><br>Latar tempat cerita di atas adalah … .", opts: { A: "taman", B: "pantai", C: "rumah", D: "sekolah" }, ans: ["C"] },
      { no: 6, q: "Berdasarkan cerita 'Penyanyi Kamar Mandi' di atas, tokoh utama dalam cerita adalah … .", opts: { A: "guru", B: "Anita", C: "Meiti", D: "Faiza" }, ans: ["C"] },
      { no: 7, q: "Berdasarkan cerita 'Penyanyi Kamar Mandi' di atas, watak tokoh Meiti pada cerita adalah … .", opts: { A: "pemalu", B: "periang", C: "penyendiri", D: "pemberani" }, ans: ["A"] },
      { no: 8, q: "Perhatikan teks berikut!<br><i>Bunga mawar ini benar-benar indah. Warna kelopaknya merah menawan. Bentuknya bulat sempurna. Semakin memukau karena mawar menebarkan bau harum semerbak.</i><br>Paragraf tersebut termasuk jenis … .", opts: { A: "narasi", B: "persuasi", C: "deskripsi", D: "eksposisi" }, ans: ["C"] },
      { no: 9, q: "Bacalah teks berikut dengan saksama!<br><i>Ayah Donny sakit keras, ia kedinginan. Sang ibu pun meminta Donny untuk membelikan obat di warung. Donny berangkat dengan penuh semangat. Akhirnya Donny berhasil mendapatkan obat itu. Ia pun bergegas untuk pulang. Dalam perjalanan pulang ia melihat teman-temanya bermain, ia pun tertarik dan ikut bermain. Saking asyiknya bermain, Donny lupa akan perintah ibunya. Akhirnya hari mulai sore, ia bergegas pulang ke rumahnya tanpa membawa obat yang dibelinya. Ibunya sangat marah karena sikapnya yang keterlaluan.</i><br>Simpulan teks tersebut adalah … .", opts: { A: "Donny hanya mementingkan dirinya sendiri", B: "Ibunya marah karena ia lupa dengan tugasnya", C: "Donny menyesal karena tidak membawa obat", D: "Donny adalah anak yang tidak berbakti pada orang tua" }, ans: ["B"] },
      { no: 10, q: "Perhatikan teks berikut!<br><i>Kuning telur adalah satu bagian dari telur dan merupakan makanan dari embrio. Kuning telur mengandung beberapa vitamin, seperti A, D, E, dan K serta mineral. Selain itu, kuning telur baik untuk pertumbuhan rambut. Kuning telur juga mengandung kolesterol tinggi untuk membentuk sel dalam tubuh. Meski demikian kita perlu membatasi asupan kolesterol yang dikonsumsi agar tidak menimbulkan penyakit.</i><br>Tanggapan yang tepat berdasarkan isi paragraf tersebut adalah … .", opts: { A: "sebaiknya memilah kuning telur dari putih telur", B: "sebaiknya mengonsumsi kuning telur dengan tepat", C: "sebaiknya memperhatikan cara pengolahan kuning telur", D: "sebaiknya mengonsumsi kuning telur dalam jumlah banyak" }, ans: ["B"] },
      { no: 11, q: "Bacalah kisah Sintia dan Langit yang meminjam buku perpustakaan (Sintia bermain dahulu sebelum mengembalikan buku sehingga satu bukunya terbawa oleh Langit yang bukunya hilang).<br>Simpulan cerita tersebut adalah ... .", opts: { A: "ketidaktelitian akan menyusahkan kita", B: "ketidakpatuhan dapat menimbulkan kesulitan", C: "pengakuan bersalah akan merusak persahabatan", D: "sering-sering memaafkan akan membuat hidup tak nyaman" }, ans: ["B"] },
      { no: 12, q: "Peristiwa yang akan terjadi jika Sintia mematuhi nasihat ibunya (langsung mengembalikan buku setibanya di sekolah) adalah ... .", opts: { A: "tidak bisa bermain bersama teman", B: "bukunya tetap tersimpan di dalam rak buku", C: "buku Bahasa Indonesia-nya tidak akan hilang", D: "dipuji oleh Bu Warih karena mengembalikan buku" }, ans: ["C"] },
      { no: 13, q: "Keteladanan yang ditunjukkan tokoh Langit pada cerita tersebut adalah ... .", opts: { A: "tidak memilih-milih teman dalam bergaul", B: "suka membantu teman yang kehilangan buku", C: "bersedia bergaul dengan siapapun di kelasnya", D: "mau mengakui kesalahannya dan meminta maaf" }, ans: ["D"] },
      { no: 14, q: "Bacalah kutipan wawancara antara Pewawancara dan Petani jagung (membahas ulat tanah, ulat grayak, cara menyemprot pestisida, serta penyakit bulai, bercak daun, gosong bengkak, dan busuk biji).<br>Topik teks wawancara tersebut adalah … .", opts: { A: "pekerjaan petani jagung", B: "pengalaman menanam jagung", C: "membasmi hama tanaman jagung", D: "hama dan penyakit tanaman jagung" }, ans: ["D"] },
      { no: 15, q: "Bacalah teks berikut!<br><i>Penyakit difteri disebabkan karena bakteri Corynebacterium Diphtheria. Bakteri ini masuk ke tubuh manusia melalui percikan udara ketika seseorang batuk, bersin, atau berbicara. Penyakit ini menyerang saluran pernapasan. Gejala penyakit ini berupa sakit tenggorokan, kurang nafsu makan, sesak nafas, dan leher membengkak.</i><br>Informasi tersurat yang terdapat dalam kutipan teks di atas adalah … .", opts: { A: "penyakit difteri ditularkan ketika seseorang sedang sakit tenggorokan", B: "penyakit difteri ditularkan ketika bersinggungan dengan penderita melalui kontak fisik", C: "penyakit difteri ditularkan ketika seseorang sedang sesak napas atau leher membengkak", D: "penyakit difteri ditularkan melalui percikan udara ketika seseorang batuk, bersin, atau berbicara" }, ans: ["D"] },
      { no: 16, q: "Bacalah teks 'Diplomasi Lunak, Indonesia dan Tiongkok Gelar Pertunjukan Budaya' di Jakarta.<br>Dua negara yang menjalin kerja sama bilateral adalah ... .", opts: { A: "Indonesia dan Cina", B: "Indonesia dan Malaysia", C: "Indonesia dan Tiongkok", D: "Indonesia dan Singapura" }, ans: ["C"] },
      { no: 17, q: "Berdasarkan teks pertunjukan budaya tersebut, jenis-jenis kesenian yang ditampilkan dalam pergelaran tersebut adalah ... .", opts: { A: "pencak silat, debus, wushu", B: "tari Saman, pencak silat, debus, wushu", C: "tari Jaipong, tari Saman, tari Kabasaran", D: "tari Saman, pencak silat, tari Pendet, wushu" }, ans: ["B"] },
      { no: 18, q: "Cermati petunjuk penggunaan oven yang diacak berikut!<br>(1) Masukkan loyang berisi adonan yang akan dibakar ke dalam oven, kemudian tutup lalu tunggu sampai kue matang.<br>(2) Setelah itu, matikan kompor dan tunggu oven hingga dingin.<br>(3) Letakkan oven di atas kompor, lalu nyalakan kompor.<br>(4) Buka tutup oven, kemudian keluarkan kue yang telah matang dari dalam oven.<br>(5) Tunggu beberapa saat hingga petunjuk temperatur menunjukkan derajat panas sesuai yang diinginkan.<br>Urutan tepat petunjuk penggunaan oven adalah … .", opts: { A: "(1), (3), (5), (4), (2)", B: "(3), (1), (4), (5), (2)", C: "(3), (5), (1), (2), (4)", D: "(4), (3), (5), (2), (1)" }, ans: ["C"] },
      { no: 19, q: "Perhatikan kalimat berikut!<br><i>Janganlah menjadi orang yang … karena semua sama di mata Tuhan.</i><br>Ungkapan yang tepat untuk melengkapi kalimat di atas adalah … .", opts: { A: "tinggi hati", B: "tebal muka", C: "kepala batu", D: "tangan panjang" }, ans: ["A"] },
      { no: 20, q: "Bacalah kutipan puisi 'Jejak Langkah Sang Pahlawan':<br><i>Di bawah terik mentari kau melangkah / Membawa bambu runcing penuh keberanian / Tak gentar menghadapi peluru yang membelah / Demi merah putih berkibar di awan / Darah dan keringat membasahi bumi pertiwi / Namun semangatmu tak pernah padam...</i><br>Suasana yang tergambar pada bait pertama dan kedua puisi tersebut adalah ... .", opts: { A: "gembira dan sangat santai", B: "sepi dan cukup mencekam", C: "sedih dan hampir putus asa", D: "tegang dan penuh semangat" }, ans: ["D"] }
    ]
  };

  document.addEventListener('DOMContentLoaded', () => {
    lucide.createIcons();
    initApp();
  });

  async function initApp() {
    if (GAS_WEB_APP_URL.includes('PASTE_URL')) {
      console.warn('URL GAS belum diisi. Menggunakan mode simulasi lokal.');
      updateDashboardUI();
      return;
    }
    try {
      const res = await fetch(`${GAS_WEB_APP_URL}?action=init`);
      const data = await res.json();
      if (data.status === 'success') {
        appState.sekolah = data.sekolah || [];
        appState.settings = data.settings || appState.settings;
        document.getElementById('stat-sekolah').innerText = appState.sekolah.length || 226;
        document.getElementById('stat-pengajar').innerText = data.stats.pengajar;
        document.getElementById('stat-siswa').innerText = data.stats.siswa;

        const datalist = document.getElementById('list-sekolah');
        datalist.innerHTML = appState.sekolah.map(s => `<option value="${s}">`).join('');
        updateDashboardUI();
      }
    } catch (e) {
      console.error('Gagal memuat init:', e);
    }
  }

  function updateDashboardUI() {
    const isOpen = appState.settings.status_pendaftaran === 'BUKA';
    const badge = document.getElementById('badge-status-pendaftaran');
    badge.innerHTML = isOpen
      ? `<span class="w-2 h-2 rounded-full bg-emerald-400 animate-ping"></span> PENDAFTARAN & TES DIBUKA SERENTAK`
      : `<span class="w-2 h-2 rounded-full bg-red-400"></span> PENDAFTARAN & TES DITUTUP`;

    document.getElementById('stat-durasi').innerText = `${appState.settings.durasi_menit || 60} Menit`;
    document.getElementById('stat-jadwal').innerText = appState.settings.jadwal_info || 'Serentak Kota Manado';

    if (!isOpen) {
      document.getElementById('siswa-closed-alert').classList.remove('hidden');
      document.getElementById('siswa-step-1').classList.add('hidden');
    } else {
      document.getElementById('siswa-closed-alert').classList.add('hidden');
      if (!currentSiswa) document.getElementById('siswa-step-1').classList.remove('hidden');
    }
  }

  function switchTab(tabId) {
    document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
    document.getElementById('tab-' + tabId).classList.remove('hidden');

    document.querySelectorAll('.nav-btn').forEach(btn => {
      btn.classList.remove('tab-active');
      if (btn.id !== 'nav-master') btn.classList.add('text-slate-600');
    });
    const activeBtn = document.getElementById('nav-' + tabId);
    activeBtn.classList.add('tab-active');
    activeBtn.classList.remove('text-slate-600');

    if (tabId === 'hasil' || tabId === 'hasil-pengajar') {
      loadResults(false);
    }
  }

  async function submitPengajar(e) {
    e.preventDefault();
    const btn = document.getElementById('btn-submit-pengajar');
    btn.disabled = true;
    btn.innerText = 'Menyimpan Data...';

    const payload = {
      action: 'daftar_pengajar',
      nama: document.getElementById('p-nama').value.trim(),
      nik: document.getElementById('p-nik').value.trim(),
      nip: document.getElementById('p-nip').value.trim(),
      sekolah: document.getElementById('p-sekolah').value.trim(),
      mapel: document.getElementById('p-mapel').value
    };

    try {
      const res = await fetch(GAS_WEB_APP_URL, {
        method: 'POST',
        body: JSON.stringify(payload)
      });
      const data = await res.json();
      alert(data.message || 'Pendaftaran berhasil!');
      document.getElementById('form-pengajar').reset();
      initApp();
    } catch (err) {
      alert('Terjadi kesalahan koneksi. Silakan coba lagi.');
    } finally {
      btn.disabled = false;
      btn.innerHTML = `<i data-lucide="send" class="w-4 h-4"></i> Kirim Pendaftaran Pengajar`;
      lucide.createIcons();
    }
  }

  function mulaiTesSiswa(e) {
    e.preventDefault();
    const nama = document.getElementById('s-nama').value.trim();
    const sekolah = document.getElementById('s-sekolah').value.trim();
    const mapel = document.getElementById('s-mapel').value;

    currentSiswa = { nama, sekolah, mapel };
    document.getElementById('ujian-header-nama').innerText = nama;
    document.getElementById('ujian-header-info').innerText = `${sekolah} • Pre-Test ${mapel}`;

    renderSoal(mapel);

    document.getElementById('siswa-step-1').classList.add('hidden');
    document.getElementById('siswa-step-2').classList.remove('hidden');
    window.scrollTo({ top: 0, behavior: 'smooth' });

    let totalSeconds = Number(appState.settings.durasi_menit || 60) * 60;
    clearInterval(timerInterval);
    timerInterval = setInterval(() => {
      totalSeconds--;
      const m = String(Math.floor(totalSeconds / 60)).padStart(2, '0');
      const s = String(totalSeconds % 60).padStart(2, '0');
      document.getElementById('ujian-timer').innerText = `${m}:${s}`;
      if (totalSeconds <= 0) {
        clearInterval(timerInterval);
        alert('Waktu habis! Jawaban Anda akan dikirim otomatis.');
        kumpulkanTesSiswa(true);
      }
    }, 1000);
  }

  function renderSoal(mapel) {
    const soalList = BANK_SOAL[mapel] || [];
    const container = document.getElementById('soal-container');
    container.innerHTML = soalList.map(item => {
      const inputType = item.type === 'multi' ? 'checkbox' : 'radio';
      const optsHtml = Object.entries(item.opts).map(([key, val]) => `
        <label class="flex items-start gap-3 p-3.5 rounded-xl border border-slate-200 hover:bg-blue-50/60 hover:border-blue-300 cursor-pointer transition">
          <input type="${inputType}" name="soal_${item.no}" value="${key}" class="mt-1 w-4 h-4 text-blue-600">
          <span class="text-sm text-slate-700"><b class="text-slate-900">${key}.</b> ${val}</span>
        </label>
      `).join('');

      return `
        <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm">
          <div class="flex items-start gap-3 mb-4">
            <span class="w-8 h-8 rounded-lg bg-blue-600 text-white font-bold text-sm flex items-center justify-center shrink-0">${item.no}</span>
            <div class="text-sm sm:text-base text-slate-800 leading-relaxed">${item.q}</div>
          </div>
          <div class="space-y-2 pl-0 sm:pl-11">${optsHtml}</div>
        </div>
      `;
    }).join('');
  }

  async function kumpulkanTesSiswa(autoSubmit = false) {
    if (!autoSubmit && !confirm('Apakah Anda yakin ingin mengakhiri tes dan mengirim jawaban sekarang?')) return;

    clearInterval(timerInterval);
    const btn = document.getElementById('btn-kumpulkan-tes');
    btn.disabled = true;
    btn.innerText = 'Menghitung & Mengirim Nilai...';

    const soalList = BANK_SOAL[currentSiswa.mapel] || [];
    let benar = 0;
    const jawabanUser = {};

    soalList.forEach(item => {
      const checked = Array.from(document.querySelectorAll(`input[name="soal_${item.no}"]:checked`)).map(el => el.value).sort();
      jawabanUser[item.no] = checked.join(',');
      const kunci = [...item.ans].sort().join(',');
      if (checked.join(',') === kunci) benar++;
    });

    const skor = Math.round((benar / soalList.length) * 100);

    try {
      const res = await fetch(GAS_WEB_APP_URL, {
        method: 'POST',
        body: JSON.stringify({
          action: 'submit_tes_siswa',
          nama: currentSiswa.nama,
          sekolah: currentSiswa.sekolah,
          mapel: currentSiswa.mapel,
          skor: skor,
          jawaban: jawabanUser
        })
      });
      const data = await res.json();
      
      document.getElementById('siswa-step-2').classList.add('hidden');
      document.getElementById('siswa-step-3').classList.remove('hidden');
      document.getElementById('hasil-siswa-nama').innerText = `${currentSiswa.nama} — ${currentSiswa.sekolah} (${currentSiswa.mapel})`;
      document.getElementById('hasil-siswa-skor').innerText = skor;
      document.getElementById('hasil-siswa-rekomendasi').innerText = data.rekomendasi || (skor < 70 ? 'DIREKOMENDASIKAN IKUT BIMBEL' : 'Tuntas');
      initApp();
    } catch (err) {
      alert('Gagal mengirim ke server. Pastikan koneksi internet stabil.');
      btn.disabled = false;
      btn.innerText = 'Selesai & Kirim Jawaban';
    }
  }

  function resetUjianSiswa() {
    currentSiswa = null;
    document.getElementById('siswa-step-3').classList.add('hidden');
    document.getElementById('siswa-step-1').classList.remove('hidden');
    switchTab('dashboard');
  }

  async function loadResults(forceRefresh = false) {
    if (GAS_WEB_APP_URL.includes('PASTE_URL')) return;
    try {
      const url = `${GAS_WEB_APP_URL}?action=results${forceRefresh ? '&nocache=1' : ''}`;
      const res = await fetch(url);
      const data = await res.json();
      if (data.status === 'success') {
        appState.results = data;
        renderTabelSiswa();
        renderTabelPengajar();
        renderTabelTesPengajar();
      }
    } catch (e) {
      console.error(e);
    }
  }

  function switchSubHasil(sub) {
    document.getElementById('sub-hasil-siswa').classList.toggle('hidden', sub !== 'siswa');
    document.getElementById('sub-hasil-pengajar').classList.toggle('hidden', sub !== 'pengajar');
    document.getElementById('sub-btn-siswa').className = sub === 'siswa' ? 'px-4 py-2 rounded-xl text-xs font-bold bg-blue-600 text-white' : 'px-4 py-2 rounded-xl text-xs font-bold bg-slate-200 text-slate-700';
    document.getElementById('sub-btn-pengajar').className = sub === 'pengajar' ? 'px-4 py-2 rounded-xl text-xs font-bold bg-blue-600 text-white' : 'px-4 py-2 rounded-xl text-xs font-bold bg-slate-200 text-slate-700';
  }

  function renderTabelSiswa() {
    const q = document.getElementById('filter-siswa-search').value.toLowerCase();
    const statusFilter = document.getElementById('filter-siswa-status').value;
    const list = (appState.results.siswa || []).filter(item => {
      const matchText = item.nama.toLowerCase().includes(q) || item.sekolah.toLowerCase().includes(q);
      const isRekom = String(item.rekomendasi).includes('DIREKOMENDASIKAN');
      if (statusFilter === 'REKOMENDASI') return matchText && isRekom;
      if (statusFilter === 'TUNTAS') return matchText && !isRekom;
      return matchText;
    });

    const tbody = document.getElementById('tbody-hasil-siswa');
    if (!list.length) {
      tbody.innerHTML = `<tr><td colspan="6" class="p-6 text-center text-slate-400">Tidak ada data siswa ditemukan.</td></tr>`;
      return;
    }

    tbody.innerHTML = list.map((s, idx) => {
      const isRekom = String(s.rekomendasi).includes('DIREKOMENDASIKAN');
      const badge = isRekom
        ? `<span class="px-2.5 py-1 rounded-full text-xs font-bold bg-amber-100 text-amber-800">⭐ ${s.rekomendasi}</span>`
        : `<span class="px-2.5 py-1 rounded-full text-xs font-bold bg-emerald-100 text-emerald-800">✓ ${s.rekomendasi}</span>`;
      return `
        <tr class="hover:bg-slate-50">
          <td class="p-3.5 text-slate-500">${idx + 1}</td>
          <td class="p-3.5 font-bold text-slate-900">${s.nama}</td>
          <td class="p-3.5 text-slate-600">${s.sekolah}</td>
          <td class="p-3.5 text-slate-600">${s.mapel}</td>
          <td class="p-3.5 text-center font-extrabold text-blue-600">${s.skor}</td>
          <td class="p-3.5">${badge}</td>
        </tr>
      `;
    }).join('');
  }

  function renderTabelPengajar() {
    const list = appState.results.pengajar || [];
    const tbody = document.getElementById('tbody-hasil-pengajar');
    if (!list.length) {
      tbody.innerHTML = `<tr><td colspan="6" class="p-6 text-center text-slate-400">Belum ada calon pengajar terdaftar.</td></tr>`;
      return;
    }
    tbody.innerHTML = list.map((p, idx) => `
      <tr class="hover:bg-slate-50">
        <td class="p-3.5 text-slate-500">${idx + 1}</td>
        <td class="p-3.5 font-bold text-slate-900">${p.nama}</td>
        <td class="p-3.5 font-mono text-xs text-slate-500">${p.nik}</td>
        <td class="p-3.5 text-slate-600">${p.nip}</td>
        <td class="p-3.5 text-slate-600">${p.sekolah}</td>
        <td class="p-3.5 font-semibold text-blue-700">${p.mapel}</td>
      </tr>
    `).join('');
  }

  function renderTabelTesPengajar() {
    const list = appState.results.hasilTesPengajar || [];
    const tbody = document.getElementById('tbody-tes-pengajar');
    if (!list.length) return;
    tbody.innerHTML = list.map((p, idx) => `
      <tr class="hover:bg-slate-50">
        <td class="p-3.5 text-slate-500">${idx + 1}</td>
        <td class="p-3.5 font-bold text-slate-900">${p.nama}</td>
        <td class="p-3.5 font-mono text-xs text-slate-500">${p.nik}</td>
        <td class="p-3.5 text-slate-600">${p.sekolah}</td>
        <td class="p-3.5 text-slate-600">${p.mapel}</td>
        <td class="p-3.5 text-center font-extrabold text-blue-600">${p.nilai}</td>
        <td class="p-3.5"><span class="px-2.5 py-1 rounded-full text-xs font-bold bg-blue-100 text-blue-800">${p.status}</span></td>
      </tr>
    `).join('');
  }

  async function loginMaster(e) {
    e.preventDefault();
    const pwd = document.getElementById('master-pwd-input').value;
    try {
      const res = await fetch(GAS_WEB_APP_URL, {
        method: 'POST',
        body: JSON.stringify({ action: 'verify_master', password: pwd })
      });
      const data = await res.json();
      if (data.status === 'success') {
        appState.masterPassword = pwd;
        document.getElementById('master-login-box').classList.add('hidden');
        document.getElementById('master-panel').classList.remove('hidden');
        document.getElementById('m-status').value = appState.settings.status_pendaftaran || 'BUKA';
        document.getElementById('m-durasi').value = appState.settings.durasi_menit || 60;
        document.getElementById('m-kkm').value = appState.settings.kkm_rekomendasi || 70;
        document.getElementById('m-jadwal').value = appState.settings.jadwal_info || '';
      } else {
        alert(data.message);
      }
    } catch (err) {
      alert('Gagal verifikasi ke server.');
    }
  }

  function logoutMaster() {
    appState.masterPassword = '';
    document.getElementById('master-pwd-input').value = '';
    document.getElementById('master-panel').classList.add('hidden');
    document.getElementById('master-login-box').classList.remove('hidden');
  }

  async function saveMasterSettings() {
    const payload = {
      action: 'update_settings',
      password: appState.masterPassword,
      status_pendaftaran: document.getElementById('m-status').value,
      durasi_menit: document.getElementById('m-durasi').value,
      kkm_rekomendasi: document.getElementById('m-kkm').value,
      jadwal_info: document.getElementById('m-jadwal').value
    };
    const res = await fetch(GAS_WEB_APP_URL, { method: 'POST', body: JSON.stringify(payload) });
    const data = await res.json();
    alert(data.message);
    initApp();
  }

  async function uploadSinglePengajar() {
    const item = {
      nama: document.getElementById('mp-nama').value,
      nik: document.getElementById('mp-nik').value,
      sekolah: document.getElementById('mp-sekolah').value,
      mapel: document.getElementById('mp-mapel').value,
      nilai: document.getElementById('mp-nilai').value,
      status: document.getElementById('mp-status').value
    };
    if (!item.nama || !item.nilai) return alert('Nama dan Nilai wajib diisi!');

    const res = await fetch(GAS_WEB_APP_URL, {
      method: 'POST',
      body: JSON.stringify({ action: 'upload_hasil_pengajar', password: appState.masterPassword, data: item })
    });
    const data = await res.json();
    alert(data.message);
    loadResults(true);
  }

  function handleCSVUpload(event) {
    const file = event.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = async function(e) {
      const lines = e.target.result.split('\n').slice(1).filter(l => l.trim());
      const items = lines.map(line => {
        const cols = line.split(',');
        return {
          nama: (cols[0] || '').trim(),
          nik: (cols[1] || '').trim(),
          sekolah: (cols[2] || '').trim(),
          mapel: (cols[3] || '').trim(),
          nilai: (cols[4] || '').trim(),
          status: (cols[5] || 'LULUS SELEKSI').trim()
        };
      });
      const res = await fetch(GAS_WEB_APP_URL, {
        method: 'POST',
        body: JSON.stringify({ action: 'upload_hasil_pengajar', password: appState.masterPassword, data: items })
      });
      const data = await res.json();
      alert(data.message);
      loadResults(true);
    };
    reader.readAsText(file);
  }
</script>
</body>
</html>
```