# Laporan Saldo VA Harian

Skill ini dipakai untuk membuat dan mengirim laporan saldo VA harian ke SIPGN.

## Entry Point

- SKILL.md adalah file utama yang dibaca Codex saat skill di-load.

## Fungsi

Skill ini membantu alur berikut:
1. Ambil saldo terbaru VA dari BNIDirect.
2. Siapkan lampiran screenshot yang sesuai ukuran upload SIPGN.
3. Login SIPGN.
4. Isi laporan rekening harian.
5. Verifikasi bahwa baris tanggal baru sudah tersimpan.

## Input Yang Dibutuhkan

- bni.corp_id
- bni.user_id
- bni.password
- bni.account_number
- sipgn.username
- sipgn.password
- tanggal_wib format DD-MM-YYYY

## Catatan Operasional

- Gunakan tanggal WIB Asia/Jakarta.
- Jangan kirim duplikat jika tanggal yang sama sudah ada.
- Gunakan angka saldo murni tanpa pemisah ribuan untuk field nominal.
- Isi Terbilang secara eksplisit bila perlu.
- Lampiran harus file gambar JPG/JPEG/PNG dengan ukuran yang lolos batas SIPGN.

## File Dalam Folder

- SKILL.md - instruksi skill untuk Codex
- README.md - ringkasan penggunaan
