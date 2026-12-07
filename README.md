# Finora

Dibuat oleh **Nikaael**.

Pencatat keuangan harian: pemasukan, pengeluaran, anggaran, tagihan, utang, target tabungan, kalender keuangan, analisis, batas pengeluaran, lampiran bukti transaksi, pengingat otomatis, serta cadangan dan pemulihan data.
Gratis, open source (MIT), jalan offline, tanpa akun, tanpa iklan, tanpa pelacak.
Semua data disimpan di HP masing-masing pengguna (tidak dikirim ke server mana pun).

## Pasang (pengguna)
Unduh `Finora.apk` dari halaman **Releases**, buka file-nya, izinkan "instal dari sumber ini", lalu pasang.
Aplikasi mulai dari kosong. Pindah HP atau reset: Setelan > Simpan cadangan lengkap (termasuk lampiran), lalu Pulihkan dari file di HP baru.
Izinkan notifikasi saat diminta agar pengingat tagihan dan catatan harian muncul.

## Cara menerbitkan APK sendiri (tanpa laptop)
1. Buat akun GitHub, buat repository baru (Public), unggah isi folder ini (termasuk folder `.github`).
   Kalau folder `.github` tidak bisa diunggah dari HP, buat file `.github/workflows/build-apk.yml` lewat "Add file > Create new file" dan tempel isinya.
2. Buka tab **Actions** > **Build APK** > **Run workflow**. Tunggu sekitar 5-10 menit, lalu unduh APK dari bagian Artifacts.
3. Untuk rilis publik: buat tag, misalnya `v1.0.0` (Releases > Draft a new release > buat tag baru). APK otomatis terlampir di rilis itu.

### Tanda tangan tetap (disarankan agar pengguna bisa update)
Tanpa langkah ini APK memakai kunci debug yang berganti tiap build, sehingga versi baru tidak bisa menimpa versi lama.
Buat keystore sekali (Android Studio atau `keytool`), lalu simpan di Settings > Secrets and variables > Actions:
`KEYSTORE_BASE64` (isi file .jks di-base64), `KEYSTORE_PASSWORD`, `KEY_ALIAS`. Simpan keystore-nya baik-baik dan jangan di-commit.

## Pengembangan
Seluruh aplikasi ada di `www/index.html` (HTML, CSS, JS murni). Rumus ada di bagian "logika". Plugin native: local-notifications (pengingat), filesystem + share (simpan cadangan).
Uji cepat: buka `www/index.html` di browser. Build lokal: `npm install && npx cap add android && npx cap sync android`, lalu buka folder `android` di Android Studio.

## Catatan
Workflow ini belum diuji di sini. Jika build gagal, buka log di tab Actions dan kirim pesan galatnya.
