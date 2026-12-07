# RESERV SAWAH 🌾

Aplikasi reservasi ruang rapat berbasis Cloudflare Workers dan D1.

## Fitur
- Login admin dan pengguna memakai kode akses.
- Admin mengelola pengguna, kode akses, ruang rapat, dan reservasi.
- Pengguna membuat reservasi dan melihat riwayat.
- Pemeriksaan bentrok jadwal.
- Penyimpanan permanen di Cloudflare D1.
- Tampilan responsif desktop dan ponsel.

## Deploy ke Cloudflare

Repository: https://github.com/cfhdigitalind/reserv-sawah

1. Di Cloudflare Dashboard buka **Workers & Pages → Create → Import a repository**.
2. Hubungkan GitHub dan pilih **cfhdigitalind/reserv-sawah**.
3. Gunakan root directory kosong (root repo).
4. Build command biarkan kosong.
5. Deploy command: `npx wrangler deploy`.
6. Pastikan database D1 bernama `reserv-sawah-db` tersedia di akun Cloudflare yang sama dengan Worker. Binding di `wrangler.toml` memakai nama `DB` dan database ID yang sudah tercantum di file tersebut.
7. Jika database itu belum ada di akun Cloudflare Anda, buat D1 bernama `reserv-sawah-db`, salin ID-nya, lalu ubah `database_id` di `wrangler.toml` agar cocok. Jalankan isi `schema.sql` satu kali di D1 Console sebelum deployment digunakan.
8. Deploy. Setiap commit ke branch `main` akan memicu deploy otomatis jika build integration aktif.

## Perhatian login
Aplikasi menjalankan seed/migrasi akun pada startup pertama. Kode akses awal yang ditetapkan migrasi di `src/index.js` adalah:
- Admin: `03`
- Sekretariat: `04`
- Tanaman Pangan: `05`
- Hortikultura: `06`
- Perkebunan: `07`
- PSPF: `08`
- Kepala Dinas / Sekretaris: `01`

**Segera ganti kode akses admin menjadi kode yang kuat dan unik setelah berhasil masuk.** Jangan gunakan kode contoh untuk produksi.

## Keamanan
- Jangan memasukkan Cloudflare API token atau secret ke repository.
- Secret integrasi (misalnya `KIRIMA_CLIENT_SECRET` dan `VAPID_PRIVATE_KEY`) harus diatur melalui **Worker Settings → Variables and Secrets** sebagai secret, bukan di Git.
- Database D1 terpisah dari repository GitHub; transfer repo tidak memindahkan data D1.
- Gambar hero menggunakan Unsplash; fungsi reservasi tidak bergantung pada gambar tersebut.
