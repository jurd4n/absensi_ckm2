# Absensi Digital CKM2 (Versi GitHub Pages)

Aplikasi absensi kelas berbasis web statis yang siap langsung di-hosting di **GitHub Pages** tanpa error `405 Method Not Allowed`.

## Mengapa Versi Ini Berbeda dari Versi InfinityFree?
GitHub Pages adalah hosting **statis** (hanya menjalankan HTML, CSS, dan JavaScript). GitHub Pages **tidak dapat** menjalankan file PHP (`api.php`, `config.php`) atau database MySQL (`.sql`).
Oleh karena itu, pada paket ini:
- File `api.php`, `config.php`, `.htaccess`, dan `.sql` dihapus agar tidak memicu error `405 Method Not Allowed`.
- Semua fitur (Login, Ganti Password, Lupa Password khusus Admin, Data Kelas, Data Murid, Absensi, Barcode Scanner, Rekap Mingguan/Bulanan, dan Export PDF/CSV) berjalan penuh di browser menggunakan `localStorage`.

## Cara Upload & Aktifkan di GitHub Pages
1. Buka [GitHub](https://github.com) dan buat repository baru (misalnya: `absensi-ckm2`), pilih **Public**.
2. Klik **Add file** > **Upload files**.
3. Upload seluruh isi folder ini ke root repository:
   - `index.html`
   - `.nojekyll`
   - `README.md`
4. Klik **Commit changes**.
5. Masuk ke menu **Settings** > **Pages**.
6. Pada bagian **Build and deployment**:
   - **Source**: pilih `Deploy from a branch`
   - **Branch**: pilih `main` dan folder `/ (root)`, lalu klik **Save**.
7. Tunggu 1–2 menit, lalu buka link `https://<username>.github.io/<nama-repository>/`.

## Catatan Penting
- Karena berjalan di `localStorage` browser, data tersimpan di masing-masing perangkat/browser yang digunakan. Untuk memindahkan rekap ke perangkat lain, gunakan fitur **Export CSV** atau **Unduh PDF**.
- Jika suatu saat ingin sinkronisasi database terpusat antar banyak perangkat sekaligus, gunakan paket PHP + MySQL di hosting seperti InfinityFree/cPanel (bukan GitHub Pages).
