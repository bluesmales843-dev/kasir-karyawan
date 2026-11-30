# Kasir Karyawan — v5.5 (30 Nov 2026)

Dibangun dari karyawan v5.4 (yang sama dengan pemilik v5.4 + 7 kunci
karyawan). Kunci karyawan tidak berubah: wajib sambung pakai kode pemilik,
pemilik tidak bisa masuk, menu hanya Kasir.

## Perapian (sama persis dengan pemilik v5.5)

- **Tidak ada fitur yang berubah** — murni perapian kode dan tampilan.
- Dihapus 3 fungsi JavaScript yang terbukti tidak pernah dipakai
  (`idc`, `pu`, `pw`) dan 40 aturan CSS mati dari dashboard lama,
  plus deklarasi CSS yang tertimpa aturan lain.
- **Tidak ada perubahan visual** (deklarasi CSS efektif sebelum/sesudah
  identik).
- Ukuran file: 164.302 → 157.418 byte (−6.884 byte).
- `node --check` ke-4 blok script lolos; selisih dengan aplikasi pemilik
  tetap hanya 7 perbedaan lockdown.
