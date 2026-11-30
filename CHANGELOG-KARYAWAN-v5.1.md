# Kasir Karyawan — v5.1 (disamakan dengan pemilik)

Dibangun dari aplikasi pemilik v5.1 (`~/workspace/kasir-warung-v5/index.html`,
162.082 byte) dengan menerapkan persis kunci karyawan dari versi v4
(`indexkaryawan-v4-asli.html`). Diff terhadap pemilik v5.1 hanya berisi
7 perubahan kunci di bawah — tidak ada fitur lain yang diubah.

## Kunci karyawan (sama seperti v4)
- Judul: "Kasir Karyawan", tab browser: "Kasir · <nama toko>".
- Login: kalau HP belum pernah disambung (`sync_cfg` tidak ada), hanya tampil
  tombol "Sambungkan ke toko" (kode sambung dari pemilik). Tidak bisa
  dipakai mandiri / membuat data sendiri.
- Hanya pengguna non-owner yang bisa masuk; pemilik tidak bisa login di sini.
- Menu hanya Kasir. Izin ubah harga / diskon tetap mengikuti izin per
  pengguna dari pemilik.
- Kalau setelah sinkron pengguna yang masuk berubah menjadi owner,
  aplikasi langsung mengeluarkan dan kembali ke layar sambung.

## Yang ikut naik dari pemilik v5.1 (sebelumnya karyawan masih v4)
- Batas piutang kini berlaku di kasir: saat menyimpan bon yang melewati
  batas pelanggan, muncul konfirmasi "melewati batas piutang …" dan
  kasir bisa membatalkan. Batasnya diatur pemilik di aplikasi pemilik.
- Kasir memakai basis kode yang sama dengan pemilik: produk, stok, harga
  grosir/satuan, timbang kg, diskon, tahan transaksi, QRIS dinamis, struk
  thermal/Bluetooth, scan barcode/foto/otomatis, dan sinkron Supabase
  yang sama (`kasir_warung_db_v1`).
- Catatan: fitur pemilik (dashboard modern, laporan laba per produk,
  pencarian transaksi, nilai stok, data contoh, Pengaturan) ada di kode
  tapi tidak bisa dibuka kasir karena menunya dikunci — itu memang
  disengaja.

## Cara pakai
1. Ekstrak zip, buka `index.html` di Chrome Android (bersama
   `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`).
2. Ketuk "Sambungkan ke toko", tempel kode sambung dari pemilik.
3. Masuk dengan akun kasir (bukan pemilik), PIN sesuai yang dibuat pemilik.

## Pengujian
- `node --check` keempat blok `<script>`: semua lolos.
- Diff vs pemilik v5.1: hanya 7 perubahan kunci di atas.
- Cek batas piutang di kode `done()`: `lim>0 && bal(cu)+bon baru>lim`
  memunculkan konfirmasi sebelum transaksi bon disimpan.
- Belum diuji di browser sungguhan (klik, scan, cetak, sinkron) —
  coba dulu dengan kode sambung pemilik dan satu transaksi bon
  melewati batas untuk memastikan peringatan muncul.
