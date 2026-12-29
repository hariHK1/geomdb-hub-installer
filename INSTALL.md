# geoMDB-hub: Panduan Instalasi

Panduan ini untuk instalasi menggunakan **image yang sudah dibangun** (dari registry atau file offline).
Tidak memerlukan source code, Node.js, atau npm.

> **Branch `v1.2.x`, jalur pengembangan 1.2.x, belum untuk produksi.** Instansi memakai branch
> `main` (1.1.x). Daftar versi di `deploy.sh` branch ini hanya menampilkan rilis 1.2.x, dan mode
> registry meminta tag SHA build 1.2.x (`GEOMDB_IMAGE_TAG`) karena tag `latest` juga dipakai build
> 1.1.x. Jangan memasang aplikasi 1.1.x di atas database yang sudah 1.2.x: migrate 1.1.x akan
> mencoba menghapus tabel 1.2.x.

## Prasyarat

- Docker Engine 24+ dan Docker Compose V2
- Ubuntu 22.04 LTS / Debian 12
- 4 GB RAM minimum (8 GB jika WhatsApp aktif)
- Domain dengan DNS yang sudah mengarah ke server

```bash
# Install Docker (jika belum ada)
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker
```

---

## Cara Install

### Mode 1: Registry (butuh internet)

```bash
git clone https://github.com/hariHK1/geomdb-hub-installer.git
cd geomdb-hub-installer
bash deploy.sh
```

Saat wizard meminta cara instalasi, pilih **Registry GitHub**.
Siapkan Personal Access Token dari GitHub → Settings → Developer settings → Personal access tokens (scope: `read:packages`).

---

### Mode 2: Offline (tanpa internet)

**Download file dari halaman Rilis:**

👉 **https://github.com/hariHK1/geomdb-hub-installer/releases/latest**

| File | Keterangan | Wajib? |
| ---- | ---------- | :----: |
| `geomdb-hub-vX.Y.Z-standalone-installer.tar.gz` | App image + deployment files untuk server **mandiri** (domain root) | Pilih salah satu |
| `geomdb-hub-vX.Y.Z-geoportal-installer.tar.gz` | App image + deployment files untuk dipasang **di bawah GeoNode** (sub-path) | ↑ |
| `geomdb-hub-vX.Y.Z-infra.tar.gz` | Image infrastruktur: PostgreSQL, MinIO, Redis, pycsw, Nginx, Certbot (~800 MB) | Hanya jika server belum punya image-image ini |

> **Tips:** Unduh via browser di komputer lokal, lalu upload ke server:
> ```bash
> scp geomdb-hub-vX.Y.Z-*.tar.gz user@ip-server:/home/user/
> ```

Setelah semua file berada di server:

```bash
# (Hanya jika server baru / belum ada image infra) Load image infrastruktur dulu
docker load < geomdb-hub-vX.Y.Z-infra.tar.gz

# Ekstrak installer (ganti nama sesuai yang diunduh: standalone atau geoportal)
tar -xzf geomdb-hub-vX.Y.Z-standalone-installer.tar.gz
cd geomdb-hub-vX.Y.Z

# Jalankan wizard
bash deploy.sh
```

Saat wizard meminta cara instalasi, pilih **File installer**.

---

## Mengubah Konfigurasi (.env)

Di installer mode, image **sudah jadi (prebuilt)**: Anda tidak melakukan build di server.
Cara menerapkan perubahan `.env` tergantung jenis variabelnya.

### A. Variabel Runtime: cukup restart (TANPA rebuild)

Mayoritas variabel dibaca saat container **start**. Edit `.env`, lalu jalankan ulang:

```bash
nano .env                    # ubah nilai
docker compose up -d         # recreate container dengan env baru
```

Termasuk dalam kategori ini:
- `POSTGRES_PASSWORD`, `REDIS_PASSWORD`, `MINIO_ROOT_PASSWORD`, `EXT_SERV_API_KEY`
- `SYSTEM_CERT_P12_PATH`, `SYSTEM_CERT_PASSWORD` (auto-TTE)
- `DB_POOL_MAX`, port-port (`PORT_APP`, dll.)
- GeoServer bawaan (`GEOSERVER_*`, `GEODATA_DB_PASSWORD`, `COMPOSE_PROFILES`): **jangan diisi manual**:
  pakai `bash deploy.sh` → menu **g**, yang membuat password, URL publik, dan profile compose sekaligus
  menyiapkan database data spasial (container `migrate`).
- Konfigurasi SMTP, OTP, WhatsApp: **ini dikonfigurasi via UI Admin → Pengaturan Org.**, bukan `.env`

> Mengubah `POSTGRES_PASSWORD`/`REDIS_PASSWORD`/`MINIO_ROOT_PASSWORD` setelah data ada
> akan memutus koneksi ke data lama. Jangan ubah password storage setelah produksi
> kecuali Anda juga mereset/migrasi volume-nya.

### B. Variabel `NEXT_PUBLIC_*`, TIDAK bisa diubah via .env

Empat variabel ini **di-bake ke dalam image** saat build (di-inline ke bundle JavaScript browser):
- `NEXT_PUBLIC_APP_URL`
- `NEXT_PUBLIC_BASE_PATH`
- `NEXT_PUBLIC_PYCSW_URL`
- `NEXT_PUBLIC_WA_ENABLED`

Mengeditnya di `.env` **tidak berpengaruh** karena image sudah dikompilasi. Untuk mengubahnya:

1. **Minta image baru ke maintainer**: maintainer build ulang dengan nilai yang benar
   (`bash scripts/make-release.sh`), lalu kirim `geomdb-hub-vX.Y.Z-images.tar.gz` baru.
2. **Mode registry**: pilih varian image yang sesuai:
   - `app-standalone`, untuk domain root (`https://domain.com`)
   - `app-geoportal`, untuk sub-path `/geomdb-hub` (`https://domain.com/geomdb-hub`)

   deploy.sh memilih otomatis berdasarkan apakah `GEONODE_NETWORK` diset.

> **Ringkas:** ganti domain/base-path = butuh image baru. Ganti password/secret/cert = cukup `docker compose up -d`.

---

## Update Versi Baru

### Mode registry:
```bash
cd geomdb-hub
bash deploy.sh
# Pilih menu 4 (Deploy server) untuk update versi
```

Gunakan menu 4, bukan `r` (Start/restart): hanya menu Deploy yang menarik image terbaru; termasuk
image infrastruktur yang dibangun ulang setiap minggu dengan patch keamanan: dan memperbarui ekstensi
basis data bila image PostGIS naik versi. Perbarui berkas installer (`git pull`) lebih dulu.

Sebelum mengubah apa pun, menu 4 bertanya `Backup database sebelum deploy? (Y/n)`. Enter membuat
backup ke `BACKUP_DIR` (bawaan `/backup/geomdb`; dapat diatur di `.env`); `n` melewatinya. Bila backup gagal (misalnya ruang disk kurang) deploy berhenti dan bertanya
apakah tetap lanjut tanpa backup. Pulihkan lewat menu `b` (Backup & Restore) → 3. Backup `.env` tetap
dilakukan sendiri.

### Mode offline:
```bash
# Download installer versi baru dari halaman Rilis:
# https://github.com/hariHK1/geomdb-hub-installer/releases/latest
# (infra.tar.gz hanya diunduh jika ada perubahan versi image infrastruktur:
#  mis. v1.1.42, yang mengganti seluruh image infrastruktur)
# Lalu upload: scp geomdb-hub-vNEW-*.tar.gz user@ip-server:/home/user/

# (Jika ada infra baru) Load image infra dulu
docker load < geomdb-hub-vNEW-infra.tar.gz

# Ekstrak installer versi baru (standalone atau geoportal)
tar -xzf geomdb-hub-vNEW-standalone-installer.tar.gz

# Salin .env dari instalasi lama agar konfigurasi tidak hilang
cp ~/geomdb-hub-vOLD/.env ~/geomdb-hub-vNEW/.env

# Jalankan wizard: menu 4 (Deploy server), lalu pilih File installer saat ditanya.
# Deploy memperbarui ekstensi basis data bila perlu: jangan cukup docker compose up -d.
cd geomdb-hub-vNEW
bash deploy.sh
```

### Setelah update dari versi lama

Sebelum v1.1.37 (juga rilis 1.2.x hingga v1.2.2-dev) fitur tulis katalog CSW (pycsw) terbuka ke internet: siapa pun bisa menambah,
mengubah, dan menghapus record di katalog CSW. Update menutup celah itu, tetapi record yang sempat
ditanam pihak luar tetap tersimpan. Jalankan `bash deploy.sh` → menu `k` (Cek keamanan CSW, hanya
membaca). Bila ada record yang bukan metadata terbit, login sebagai Admin → **Pengaturan CSW** →
**Sync ke pycsw**: metadata terbit dilengkapi dan record lain dihapus.

---

## Setelah Install

1. Buka `https://yourdomain.com` di browser
2. Login dengan email dan password admin yang dikonfigurasi saat setup
3. Masuk ke **Pengaturan Org.** untuk mengonfigurasi SMTP, OTP, mode QC/QE
4. Buat akun Walidata, Pemeriksa, Produsen
5. Jalankan `bash deploy.sh` → menu `k` (Cek keamanan CSW, hanya membaca): semua pemeriksaan harus bertanda ✓

Lihat [README.md](README.md) untuk dokumentasi lengkap alur bisnis dan fitur.
Prosedur penanganan insiden (runbook) diberikan terpisah kepada operator.
