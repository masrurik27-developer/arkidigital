# Super Estimator RAB - ArkiDigital

Aplikasi estimasi RAB (Rencana Anggaran Biaya) berbasis Android dengan koefisien SNI 2024.

## Build Otomatis via GitHub Actions

Setiap push ke branch `main` akan otomatis build APK + AAB.

### Setup Sekali (Sebelum Push ke GitHub)

#### 1. Buat Repository GitHub
- Buka github.com → New repository
- Nama: `arki-estimator-rab` (bebas)
- Private atau Public (terserah)
- Jangan centang apapun → Create repository

#### 2. Tambah GitHub Secret (WAJIB)
GitHub Secret digunakan untuk menyimpan keystore secara aman.

- Buka repository → **Settings** → **Secrets and variables** → **Actions**
- Klik **New repository secret**
- Name: `KEYSTORE_BASE64`
- Value: copy-paste seluruh isi file `KEYSTORE_BASE64.txt` yang ada di ZIP ini
- Klik **Add secret**

#### 3. Push Project ke GitHub
Buka CMD di folder ini, jalankan:
```
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/USERNAME/NAMA_REPO.git
git push -u origin main
```
Ganti USERNAME dan NAMA_REPO sesuai repo Anda.

#### 4. Lihat Hasil Build
- Buka tab **Actions** di repository GitHub
- Tunggu build selesai (~5-10 menit)
- Klik workflow yang berjalan → scroll bawah → **Artifacts**
- Download **ArkiDigital-RAB-APK** atau **ArkiDigital-RAB-AAB**

---

## Login Aplikasi
- Username: `kontraktor`
- Password: `arkidigital`

Untuk ganti username/password, edit file:
`app/src/main/assets/www/index.html`
Cari baris: `const CREDS = { kontraktor: "arkidigital" }`

---

## Keystore Info
- File: `app/arkidigital.jks`
- Store password: `arkidigital2025`
- Key alias: `arkidigitalkey`
- Key password: `arkidigital2025`

---

## Fitur Aplikasi
- Estimasi RAB lengkap SNI 2024
- 20 komponen material bangunan
- Koefisien pekerjaan struktur, dinding, MEP, atap
- Generate RAB otomatis
- AI Denah (perlu API key)
- Cetak/export hasil

