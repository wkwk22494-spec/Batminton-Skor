# Badminton AI Score

Papan skor badminton dengan input manual dan perintah suara bahasa Indonesia.

## Publikasi menggunakan GitHub Pages

1. Masuk ke https://github.com dan buat repository baru, misalnya `badminton-ai-score`.
2. Pilih **Public** agar GitHub Pages dapat digunakan pada konfigurasi standar akun gratis.
3. Buat repository tanpa template tambahan, lalu pilih **Create repository**.
4. Pada halaman repository, pilih **Add file → Upload files**.
5. Unggah `index.html` dari paket ini ke direktori utama repository (root).
6. Pilih **Commit changes**.
7. Buka **Settings → Pages**.
8. Pada **Build and deployment**, pilih **Deploy from a branch**.
9. Pilih branch **main** dan folder **/(root)**, lalu tekan **Save**.
10. Tunggu proses deployment. Alamat situs biasanya berbentuk `https://USERNAME.github.io/NAMA-REPOSITORY/`.
11. Buka alamat itu di Chrome Android, izinkan mikrofon, lalu uji ucapan “poin A” dan “poin B”.

## Catatan

- GitHub Pages menyediakan HTTPS, yang diperlukan untuk akses mikrofon pada browser.
- Web Speech API tidak dijamin tersedia di semua versi Chrome/perangkat atau wilayah. HTTPS tidak otomatis menjamin layanan pengenalan suara aktif.
- Jika muncul `not-allowed`, periksa izin mikrofon situs di Chrome Android dan izin mikrofon aplikasi Chrome di pengaturan Android.
