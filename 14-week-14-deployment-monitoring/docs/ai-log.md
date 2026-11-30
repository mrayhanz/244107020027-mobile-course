# AI Log - Week 14

## Konteks

- Tugas: deployment beta dan monitoring.
- Data sensitif tidak dimasukkan ke prompt.
- Log yang dibagikan sudah disamarkan.

## Permintaan

1. Bantu siapkan kandidat rilis dan konfigurasi Firebase.
2. Bantu susun laporan rilis dari bukti nyata.

## Saran AI

- Naikkan build number.
- Tambah Crashlytics dan satu event Analytics non-sensitif.
- Jangan kirim data pribadi ke monitoring.
- Tahan distribusi jika alur utama gagal.

## Verifikasi

- Kode diperiksa dengan `flutter analyze`.
- Test dijalankan dengan `flutter test`.
- Build AAB dijalankan lokal.
- Klaim dashboard hanya diisi setelah bukti asli ada.

## Status

Dipakai untuk setup Firebase, perbaikan build Windows, dan penyusunan laporan. Saran diverifikasi dengan `flutter analyze`, `flutter test`, dan build AAB lokal.