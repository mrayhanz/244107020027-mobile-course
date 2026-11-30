# Release Report - Week 14

## Ringkasan

| Field              | Status                          |
| ------------------ | ------------------------------- |
| Kandidat           | `campus_notify` `1.0.0+2`       |
| Commit             | c41b400 + perubahan lokal        |
| AAB                | `build/app/outputs/bundle/release/app-release.aab` (44.8 MB) |
| APK                | `build/app/outputs/flutter-apk/app-release.apk` |
| Distribusi         | Firebase App Distribution, 1 tester |
| Crashlytics        | [BELUM / SUDAH]                 |
| Analytics event    | `beta_feedback_sent`            |
| Keputusan          | BELUM                           |

## 1. Kandidat rilis

- Versi: `1.0.0+2`.
- Build number naik dari `1.0.0+1`.
- Commit: `c41b400` + perubahan lokal (belum di-commit).
- AAB: `build/app/outputs/bundle/release/app-release.aab`.
- Catatan rilis: menambah Firebase Core, Crashlytics, Analytics, dan tombol masukan beta.

## 2. Hasil pemeriksaan

| Perintah             | Hasil                          |
| -------------------- | ------------------------------ |
| `dart format`        | Berhasil, 0 perubahan          |
| `flutter analyze`    | No issues found                |
| `flutter test`       | 2 tests passed                 |
| `flutter build appbundle --release` | Berhasil, AAB 44.8 MB |

## 3. Distribusi

- Metode: Firebase App Distribution
- Release: 1.0.0 (2)
- Tanggal: 30 November 2026, 23:26:57 UTC+7
- Release notes: Rilis beta pertama, 1.0.0+2
- Grup tester: beta-testers (1 tester)
- Invited: 1
- Accepted: 1
- Downloaded: 1
- Feedback: 0
- Status: Terdistribusi
- Bukti: screenshot App Distribution, release 1.0.0 (2)

## 4. Monitoring

- Event Analytics: `beta_feedback_sent`, parameter `screen_name=home`.
- Crash uji: [BELUM / SUDAH].
- Dashboard: [LINK].
- Crash-free users/sessions: [DATA].
- Issue baru: [DATA].

Data yang tidak dikirim: email, token, ID pengguna, URL privat, isi formulir.

## 5. Triage

- Masalah ditemukan: [ISI].
- Dampak: [ISI].
- Reproduksi: [ISI].
- Keputusan: [TAHAN / LANJUT].
- Alasan: [ISI].
- Penanggung jawab: [ISI].
- Versi perbaikan: [ISI].

## 6. Catatan Build Windows (Troubleshooting)
- Mengalami error `different roots` pada Kotlin Gradle Plugin karena `PUB_CACHE` di C: dan project di D:.
- Solusi: Atur `PUB_CACHE` ke drive D (`$env:PUB_CACHE='D:\...\.pub-cache'`) dan matikan `kotlin.incremental=false` di `gradle.properties`.
- Build AAB berhasil (`app-release.aab`, 44.8 MB).

## 7. Langkah berikutnya

1. Verifikasi event `beta_feedback_sent` di Firebase Analytics.
2. Kirim satu error uji ke Crashlytics.
3. Isi hasil monitoring dan keputusan rilis.

## 8. Bukti AI

Lihat `docs/ai-log.md`.