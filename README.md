# CBT Enterprise — Versi GitHub Pages + Firebase Firestore

Paket ini sudah **terhubung langsung ke Firebase Firestore (`ethereal-elevator-bvxch`) dengan akun Admin utama `kipaskoplak@gmail.com`**, sehingga seluruh master data dan progres ujian tersimpan secara **real-time & persisten**.

## Isi Paket File (`CBT-Firebase-GitHub.zip`)

- `index.html` — Halaman **CBT Siswa** (Login NIS + Password, pilih Ruang, CBT Bank Soal & Google Form tanpa nomor soal, Alarm Anti-Curang, Scan QR Code, Lanjutkan jawaban lintas perangkat).
- `Proktor.html` — Halaman **Panel Proktor / Pengawas** (Monitoring real-time status siswa, ruang, progres jawaban, foto webcam, pelanggaran, reset kunci perangkat, force selesai, token ujian, LJK Hybrid).
- `Admin.html` — Halaman **Panel Admin CBT** (Master Siswa, Bank Soal Word/Excel/Google Form, Jadwal, Akun Proktor, Kartu Peserta, Rapor IRT, Arsip Semester, Konfigurasi Ujian).
- `firebase-cbt-bridge.js` — Penghubung database **Firebase Firestore & Firebase Authentication (Google Sign-In)** untuk Admin utama `kipaskoplak@gmail.com`, Proktor, dan Siswa.
- `firebase-applet-config.json` — Konfigurasi proyek Firebase Anda (`ethereal-elevator-bvxch`, Database ID `ai-studio-cbtenterpriseper-4c9e1892-88a8-4473-9cd1-c945b959fff6`).
- `firestore.rules` — Aturan keamanan Firebase Firestore yang sudah divalidasi (`email_verified`, pembatasan sesi siswa/proktor, proteksi anti-tamper & anti-replay).
- `firebase-blueprint.json` — Dokumentasi skema koleksi Firestore.
- `README.md` — Panduan instalasi GitHub Pages & APK Android Lockdown.

---

## Cara Upload & Aktifkan di GitHub Pages

1. **Ekstrak** file `CBT-Firebase-GitHub.zip` ke sebuah folder di komputer/HP Anda.
2. Buka repository GitHub Anda -> klik **Add file > Upload files** -> unggah **semua 8 file** hasil ekstrak ke root repository (branch `main`).
3. Aktifkan **GitHub Pages**:
   - Buka tab **Settings > Pages**.
   - Pada bagian **Build and deployment > Source**, pilih **Deploy from a branch**.
   - Pilih branch **`main`** dan folder **`/ (root)`**, lalu klik **Save**.
4. Tunggu 1–2 menit hingga GitHub memberikan link situs Anda, misalnya:
   - CBT Siswa: `https://<username>.github.io/<nama-repo>/`
   - Panel Proktor: `https://<username>.github.io/<nama-repo>/Proktor.html`
   - Panel Admin: `https://<username>.github.io/<nama-repo>/Admin.html`
5. **WAJIB — Daftarkan Domain GitHub Pages ke Firebase Auth**:
   - Buka **Firebase Console** (`console.firebase.google.com`) menggunakan akun Google **`kipaskoplak@gmail.com`** -> pilih proyek **`ethereal-elevator-bvxch`**.
   - Masuk ke **Authentication > Settings > Authorized domains > Add domain**.
   - Tambahkan domain GitHub Pages Anda: `<username>.github.io` -> klik **Add**.
   - Tanpa langkah ini, tombol **Masuk dengan Google** di GitHub Pages akan ditolak oleh Firebase (`auth/unauthorized-domain`).

---

## Cara Menghubungkan ke APK Android Exambro Lockdown

1. Unduh **`CBT-Exambro-Lockdown.apk`** (atau bangun Project APK v1.2 dari tab **APK Android (Lockdown)** agar URL GitHub Pages tertanam permanen & popup Login Google WebView aktif penuh).
2. Buat **QR Code** dari link CBT Siswa GitHub Pages Anda (contoh: `https://<username>.github.io/<nama-repo>/`) lewat tab **APK Android** atau **Firebase GitHub**.
3. Di HP Android siswa, buka **CBT Exambro Lockdown** -> tekan **Scan Barcode / QR Code CBT** (atau tempel URL GitHub Pages) -> ujian langsung terbuka dengan proteksi **Anti-Screenshot, Anti Split-Screen, & Alarm Sirine** sama seperti versi Apps Script.

---

## Keunggulan Penyimpanan Firebase Firestore

- **Tahan Reload & Ganti Perangkat**: Saat siswa me-refresh halaman atau berpindah ke HP/laptop lain lalu login ulang dengan NIS + Password yang sama, jawaban sementara (`answers`), `ruang`, dan sisa waktu (`timeLeft`) otomatis dipulihkan dari koleksi Firestore `exam_sessions`.
- **Aturan Keamanan Aktif (`firestore.rules`)**: Data siswa, soal belum terbit, kunci jawaban, serta sesi ujian hanya dapat diakses oleh akun Google terverifikasi sesuai perannya (`Admin kipaskoplak@gmail.com`, `Proktor`, atau `Siswa` pemilik sesi).
- **Jawaban Ganda ke Google Form**: Setiap jawaban mapel yang ditautkan dengan Link Google Form di `Admin.html` tetap diteruskan otomatis ke Google Formulir masing-masing mapel sekaligus dicatat ke Firestore.

