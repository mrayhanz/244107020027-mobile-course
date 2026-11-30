# WEEK 14 - Deployment & Monitoring

|            | Pemrograman Mobile                                                                                            |
| ---------- | ------------------------------------------------------------------------------------------------------------- |
| NIM        | 244107020027                                                                                                  |
| Nama       | Muhammad Rayhan Zamzami                                                                                       |
| Kelas      | TI - 3G                                                                                                       |
| Repository | [link](https://github.com/mrayhanz/244107020027-mobile-course/tree/main/14-week-14-deployment-monitoring) |

Tujuan: siapkan kandidat rilis beta, distribusikan ke tester terbatas, lalu pantau crash dan penggunaan fitur.

## 1. Kandidat rilis

| Item           | Nilai                                   |
| -------------- | --------------------------------------- |
| Versi          | `1.0.0+2` (`pubspec.yaml`)              |
| Commit rilis   | `c41b400` + perubahan lokal             |
| AAB            | `build/app/outputs/bundle/release/app-release.aab` (44.8 MB) |
| Status build   | Berhasil lokal, terdistribusi via App Distribution |

Pemeriksaan wajib sebelum unggah:

```bash
flutter pub get
dart format --output=none --set-exit-if-changed .
flutter analyze
flutter test
flutter build appbundle --release
```

Catatan Windows: jika `PUB_CACHE` di drive lain, set ke drive project dan biarkan `kotlin.incremental=false` di `android/gradle.properties`.

## 2. Firebase

Dependensi: `firebase_core`, `firebase_crashlytics`, `firebase_analytics`.

`lib/main.dart`:

- `Firebase.initializeApp()` sebelum `runApp`.
- `FlutterError.onError` ke `FirebaseCrashlytics`.
- `PlatformDispatcher.onError` ke `FirebaseCrashlytics`.
- Event: `beta_feedback_sent`, parameter `screen_name: home`.
- Tanpa Firebase config, app tetap jalan dan telemetry dilewati.

Sisa manual:

1. Pastikan `google-services.json` ada di `android/app/`.
2. Verifikasi event `beta_feedback_sent` di Firebase Analytics.
3. Kirim satu error uji dan cek Crashlytics.

## 3. Distribusi

Status: Sudah didistribusikan via Firebase App Distribution.

- Release: 1.0.0 (2)
- Tanggal: 30 November 2026, 23:26:57 UTC+7
- Release notes: Rilis beta pertama, 1.0.0+2
- Grup tester: beta-testers (1 tester)
- Invited: 1
- Accepted: 1
- Downloaded: 1
- Feedback: 0

Jangan bagikan AAB, APK, keystore, password, atau token secara publik.

## 4. Bukti yang dikumpulkan

- Versi/build, jenis perangkat, OS.
- Langkah reproduksi, hasil diharapkan, hasil aktual.
- Screenshot yang sudah disamarkan.
- Catatan tester dan versi build.

## 5. Keputusan rilis

[TAHAN / LANJUT] perluasan distribusi.

Alasan dan bukti: [ISI_SETELAH_TRIAGE].

## Refleksi

1. Bukti sebelum perluas beta: instalasi nyata, event Analytics, crash-free, laporan tester.
2. Tahan rilis jika alur utama gagal atau data pribadi bocor ke log.
3. Jangan kirim email, token, ID pengguna, URL privat, isi formulir.

## Catatan AI

Lihat `docs/ai-log.md`.