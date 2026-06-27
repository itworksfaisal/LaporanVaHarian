---
name: laporan-saldo-va-harian
description: Kirim laporan saldo VA harian ke SIPGN dengan alur paling stabil: ambil saldo terbaru dari BNIDirect, siapkan lampiran JPG yang lolos ukuran upload, login SIPGN via captcha matematika, isi laporan rekening harian, lalu verifikasi baris tanggal terbaru. Gunakan skill ini saat pengguna meminta laporan saldo VA harian, cek sisa saldo untuk laporan, atau kirim laporan VA ke SIPGN.
---

# Laporan Saldo VA Harian

Skill ini fokus hanya pada satu tugas:
1. Ambil saldo terbaru VA dari BNIDirect.
2. Kirim laporan saldo VA harian ke SIPGN.
3. Verifikasi bahwa baris tanggal baru sudah tersimpan.

## Input Yang Dibutuhkan

Pastikan data ini tersedia:
- bni.corp_id
- bni.user_id
- bni.password
- bni.account_number
- sipgn.username
- sipgn.password
- tanggal_wib format DD-MM-YYYY

## Aturan Eksekusi

- Gunakan tanggal WIB Asia/Jakarta, bukan UTC.
- Jika laporan untuk tanggal tersebut sudah ada, jangan kirim duplikat.
- Gunakan angka saldo murni tanpa pemisah ribuan untuk field nominal SIPGN.
- Terbilang harus diisi eksplisit bila sistem tidak otomatis mengisinya.
- Lampiran harus file gambar JPG/JPEG/PNG dan ukurannya harus mendekati batas SIPGN yang valid.

## Alur Cepat Yang Sudah Terbukti

### A. Ambil Saldo BNIDirect

1. Login ke https://bnidirect.bni.co.id/corp/common/login.do?action=menuRequest.
2. Isi:
- corpId
- userName
- passwordEncryption
3. Jika muncul modal sesi ganda, jalankan onStillLoginClick().
4. Buka:
https://bnidirect.bni.co.id/corp/front/balanceinquiry.do?action=balanceRequest&menuCode=MNU_GCME_040100
5. Pilih Satu Rekening.
6. Isi nomor rekening pada accountDisplay.
7. Klik Tampilkan.
8. Ambil nilai:
- Total Limit Balance

Output minimum:
- saldo_raw contoh 140,129,100.00
- saldo_clean contoh 140129100
- path_screenshot_png

### B. Siapkan Lampiran

1. Ambil screenshot halaman hasil saldo BNIDirect.
2. Jika perlu, crop seperlunya agar file tetap jelas.
3. Rekode ke JPG dengan ukuran sekitar 60 KB sampai 200 KB.
4. Simpan sebagai lampiran laporan.

Catatan:
- File yang terlalu kecil sering ditolak SIPGN.
- File yang terlalu besar juga ditolak.

### C. Login SIPGN

1. Buka https://sipgn-sipsmo-web.bgn.go.id/Sign.
2. Ambil csrf_token dari halaman login.
3. Lakukan POST /Sign/login dari konteks halaman yang sama.
4. Isi:
- username
- password
- hasil_mikir
- konci = 4zG0T8ATBjhw1jV3judG0g==
5. Jika captcha gagal, ambil captcha terbaru dan ulangi.

Captcha workflow yang stabil:
- Screenshot #TestDulu
- Baca ekspresi matematika dari gambar
- Hitung hasilnya
- Isi ke hasil_mikir

### D. Isi Laporan Rekening Harian

1. Buka:
https://sipgn-sipsmo-web.bgn.go.id/ lalu pilih laporan harian di drop down menu pilih saldo va harian 
2. Klik Tambah Laporan Rekening Harian.
3. Isi:
- #up_rek_tanggal = tanggal_wib
- #up_rek_jumlah = saldo_clean
- #up_rek_terbilang = terbilang nominal
- #up_rek_uraian = kosong
- #dataFile = lampiran JPG
4. Submit lewat tombol yang memanggil simpanData(1).

## Penanganan Field Readonly

Jika field tanggal tidak bisa diisi dengan fill(), gunakan JavaScript:

1. removeAttribute('readonly')
2. set value
3. dispatch event input
4. dispatch event change

## Verifikasi Setelah Submit

Setelah submit:
1. Tunggu notifikasi sukses.
2. Reload halaman daftar laporan rekening harian.
3. Cari baris dengan tanggal tanggal_wib.
4. Pastikan nilai saldo dan terbilang sesuai.

## Validasi Akhir Yang Wajib Dilaporkan

Kembalikan ringkasan:
- Tanggal WIB yang dipakai
- Nilai saldo VA (saldo_clean)
- Terbilang final
- Status laporan VA (sukses / ada / gagal)
- Catatan error jika ada

## Retry Ringkas

- APR-1110141 - Pengguna sedang login: ambil alih sesi dengan modal Ya.
- Captcha salah: ambil captcha baru dan hitung ulang.
- status: ada: jangan kirim ulang, cukup verifikasi data existing.
- maintenis: stop dan laporkan untuk retry terjadwal.
-
