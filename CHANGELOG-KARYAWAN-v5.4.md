# Kasir Karyawan — v5.4 (30 Nov 2026)

Dibangun dari karyawan v5.3 (yang sama dengan pemilik v5.3 + 7 kunci
karyawan). Kunci karyawan tidak berubah: wajib sambung pakai kode pemilik,
pemilik tidak bisa masuk, menu hanya Kasir.

## Dihapus: simpan gambar struk

- Setelah Bayar & Cetak, struk **tidak lagi diubah jadi gambar** dan tidak
  lagi dikirim ke HP pemilik. Yang tetap jalan: transaksi tersimpan dan
  struk otomatis tercetak (printer Bluetooth yang sudah dipasangkan, atau
  dialog cetak sistem).
- Galeri "Gambar struk dari kasir" di HP pemilik dihapus; koleksi `struks`
  tidak lagi disinkronkan. Gambar struk lama dibersihkan otomatis begitu
  aplikasi dibuka.
- Struk tiap transaksi tetap bisa dibuka pemilik dari tombol **Struk** di
  Riwayat Transaksi, dan hapus catatan transaksi tetap ada untuk pemilik.
