# Praktikum 1 SDI: CI, Artifact, Versioning, Checksum

Nama: Fathur Rahman | NIM: 2314000027
Mata kuliah: Software Deployment and Implementation (Agus Barlianto, M.Kom)

Isi repo:
- `app.py`: fungsi `biaya(amount)` (1% dibulatkan ke bawah, maksimum Rp5.000, input harus integer nonnegatif).
- `test_app.py`: 4 unit test (normal, cap, zero, invalid).
- `VERSION`: versi aplikasi (SemVer).
- `package.py`: membuat ZIP kandidat + manifest.json + file .sha256.
- `verify.py`: memeriksa checksum ZIP kandidat (MATCH/MISMATCH).
- `.github/workflows/ci.yml`: pipeline GitHub Actions "SDI CI".

Tiga percobaan: baseline hijau, bug sengaja (`amount // 10`) merah, perbaikan + VERSION 1.0.1 hijau.
