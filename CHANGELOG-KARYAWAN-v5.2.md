# Kasir Karyawan — v5.2 (30 Nov 2026)

Dibangun dari karyawan v5.1 (yang sama dengan pemilik v5.1 + 7 kunci
karyawan). Kunci karyawan tidak berubah: wajib sambung pakai kode pemilik,
pemilik tidak bisa masuk, menu hanya Kasir.

## Baru: satu tombol "Bayar & Cetak"

- Layar pembayaran kini hanya punya satu tombol aksi: **Bayar & Cetak**
  (menggantikan "Simpan transaksi"). Tombol "Kembali" tetap ada.
- Setelah ditekan, dalam satu langkah:
  1. Transaksi disimpan seperti biasa (stok berkurang, piutang tercatat,
     batas piutang pemilik tetap dicek dan memberi peringatan bila bon
     melewati batas).
  2. **Gambar struk otomatis tersimpan ke akun pemilik** — struk diubah
     jadi gambar JPG dan ikut tersinkron lewat Supabase ke HP pemilik.
     Kalau sinkron belum tersambung, gambar menunggu di HP kasir dan
     terkirim otomatis begitu sinkron aktif. Statusnya terlihat di layar
     struk.
  3. **Struk otomatis tercetak** — kalau printer Bluetooth sudah
     dipasangkan di Pengaturan, struk langsung dikirim ke printer itu.
     Kalau belum ada printer Bluetooth, dialog cetak sistem langsung
     terbuka (pilih printer thermal / "Simpan sebagai PDF").
- Layar struk setelah bayar kini hanya berisi pratinjau struk, status
  penyimpanan, tombol **Selesai**, dan tombol kecil **Cetak ulang**
  (jaga-jaga kalau cetakan pertama gagal).

## Yang dilihat pemilik

- Di HP pemilik, menu Transaksi menampilkan kartu **"Gambar struk dari
  kasir"**: 20 struk terbaru sebagai thumbnail. Ketuk gambar untuk
  melihat ukuran penuh dan mengunduhnya.

## Batasan yang perlu diketahui

- Hanya **50 gambar struk terbaru** yang disimpan di tiap HP. Struk yang
  lebih lama tetap tercatat sebagai transaksi biasa.
- Gambar struk sampai ke pemilik **lewat sinkronisasi Supabase** — HP
  kasir harus tetap terhubung (kode sambung pemilik).
- Cetak Bluetooth otomatis hanya jalan untuk printer Bluetooth LE yang
  sudah dipasangkan.
- Belum diuji di browser sungguhan — coba dulu satu transaksi kecil,
  periksa struk tercetak dan galeri struk di HP pemilik.
