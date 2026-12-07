# SPMB E-Kanisius — Docker Compose

Repository ini berisi konfigurasi Docker untuk menjalankan aplikasi **SPMB E-Kanisius** berbasis Laravel menggunakan Docker Compose.

Image aplikasi Laravel dibangun secara lokal menggunakan Dockerfile. Database menggunakan image resmi MySQL 8.0.

## Tech Stack

| Komponen | Teknologi |
|---|---|
| Framework | Laravel 12 |
| Runtime | PHP 8.2 |
| Web Server | Apache |
| Database | MySQL 8.0 |
| Containerization | Docker |
| Orchestration | Docker Compose |

## Project Structure

```text
SPMB-Docker-Compose/
├── app/
├── bootstrap/
├── config/
├── database/
├── docker/
│   ├── entrypoint.sh
│   └── php.ini
├── public/
├── resources/
├── routes/
├── storage/
├── Dockerfile
├── compose.yaml
├── .dockerignore
├── .env.example
├── composer.json
└── composer.lock
```

### Docker Configuration

| File | Description |
|---|---|
| `Dockerfile` | Instruksi untuk membangun image Laravel berbasis PHP 8.2 dan Apache. |
| `compose.yaml` | Mengatur service aplikasi dan database. |
| `docker/entrypoint.sh` | Menjalankan persiapan aplikasi, migration, seeder, dan Apache. |
| `docker/php.ini` | Konfigurasi PHP. |
| `.dockerignore` | Menentukan file dan direktori yang tidak disertakan dalam Docker build context. |
| `.env.example` | Template konfigurasi environment aplikasi. |

## Architecture

Docker Compose menjalankan dua service utama:

```text
                Browser
                   |
                   v
             Port 8081 (Host)
                   |
                   v
          +-------------------+
          |   Laravel (app)   |
          |   PHP 8.2         |
          |   Apache          |
          +-------------------+
                   |
             Docker Network
                   |
                   v
          +-------------------+
          |    MySQL (db)     |
          |    MySQL 8.0      |
          +-------------------+
                   |
                   v
               db_data
```

**Service `app`:**
- Dibangun dari Dockerfile lokal.
- Menjalankan Laravel menggunakan Apache.
- Mengakses database melalui hostname `db`.
- Menggunakan port internal 8080.

**Service `db`:**
- Menggunakan image `mysql:8.0`.
- Menyediakan database untuk aplikasi Laravel.
- Menggunakan named volume `db_data` untuk persistensi data.

## Requirements

Pastikan perangkat sudah memiliki:

- Docker Engine
- Docker Compose V2
- Git (apabila menggunakan repository GitHub)

PHP, Composer, Apache, dan MySQL tidak perlu diinstal secara manual pada host karena kebutuhan runtime aplikasi disediakan melalui Docker image.

## Installation & Setup

### 1. Clone Repository

```bash
git clone <URL_REPOSITORY_DOCKER>
cd SPMB-Docker-Compose
```

### 2. Prepare Environment

Salin template environment:

```bash
cp .env.example .env
```

Edit file `.env`:

```bash
nano .env
```

Sesuaikan konfigurasi aplikasi dan database berdasarkan environment yang digunakan.

Contoh konfigurasi:

```env
APP_NAME="SPMB E-Kanisius"
APP_ENV=local
APP_DEBUG=true
APP_KEY=
APP_URL=http://localhost:8081
APP_TIMEZONE=Asia/Jakarta

APP_PORT=8081

DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=db_spmb
DB_USERNAME=root
DB_PASSWORD=your_database_password
```

Pastikan `DB_USERNAME` dan `DB_PASSWORD` sesuai dengan akun yang dikonfigurasi pada service MySQL di `compose.yaml`.

### 3. Generate Application Key

Jalankan:

```bash
docker compose run --rm --no-deps --entrypoint php app artisan key:generate --show
```

Salin key yang dihasilkan ke dalam `.env`:

```env
APP_KEY=base64:generated_application_key
```

Application key digunakan Laravel untuk kebutuhan enkripsi aplikasi.

### 4. Build Docker Image

Jalankan:

```bash
docker compose build
```

Docker akan membangun image aplikasi berdasarkan instruksi di Dockerfile, termasuk:
- Instalasi PHP extensions.
- Instalasi Composer.
- Instalasi dependency Laravel.
- Penyalinan source code aplikasi.
- Konfigurasi Apache.

Image MySQL akan diunduh dari Docker registry apabila belum tersedia secara lokal.

### 5. Start Containers

Jalankan:

```bash
docker compose up -d
```

Perintah ini menjalankan service aplikasi dan database di background.

Untuk membangun image sekaligus menjalankan seluruh service dalam satu langkah, gunakan:

```bash
docker compose up --build -d
```

### 6. Verify Containers

Periksa status container:

```bash
docker compose ps
```

Periksa log aplikasi:

```bash
docker compose logs app
```

Periksa log database:

```bash
docker compose logs db
```

Pastikan service aplikasi berjalan dan database memiliki status healthy.

## Automatic Initialization

Proyek ini menggunakan `docker/entrypoint.sh` sebagai script inisialisasi aplikasi.

Ketika container `app` dijalankan, entrypoint melakukan beberapa proses:

1. Mengatur konfigurasi port Apache.
2. Membuat direktori storage dan cache yang diperlukan.
3. Mengatur permission direktori aplikasi.
4. Membuat symbolic link storage.
5. Menjalankan Laravel database migration.
6. Menjalankan `PameranSeeder` apabila demo seeding diaktifkan.
7. Melakukan configuration, route, dan view caching.
8. Menjalankan Apache sebagai proses utama container.

Migration dan demo seeding dikendalikan melalui environment variable:

```env
AUTO_MIGRATE=true
RUN_DEMO_SEED=true
```

Dengan konfigurasi tersebut, migration dan seeder dapat berjalan otomatis ketika container aplikasi dimulai.

Untuk menjalankan migration secara manual:

```bash
docker compose exec app php artisan migrate
```

Untuk menjalankan seeder secara manual:

```bash
docker compose exec app php artisan db:seed --class=PameranSeeder
```

## Access Application

Setelah container berjalan, aplikasi dapat diakses melalui:

```text
http://localhost:8081
```

Port host dapat disesuaikan melalui variabel `APP_PORT` pada `.env`.

## Database Access

Database menggunakan MySQL 8.0 dengan port internal `3306`.

Untuk masuk ke MySQL CLI melalui container:

```bash
docker compose exec db sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" "$MYSQL_DATABASE"'
```

Perintah SQL yang dapat digunakan:

```sql
SHOW DATABASES;

USE db_spmb;

SHOW TABLES;
```

Database menggunakan named volume agar data tetap tersedia setelah container dihentikan atau dibuat ulang.

## Useful Docker Commands

| Command | Function |
|---|---|
| `docker compose build` | Build Docker image. |
| `docker compose up -d` | Menjalankan seluruh service. |
| `docker compose down` | Menghentikan dan menghapus container beserta network Compose. |
| `docker compose ps` | Melihat status container. |
| `docker compose logs app` | Melihat log aplikasi. |
| `docker compose logs db` | Melihat log database. |
| `docker compose restart` | Restart service. |
| `docker image ls` | Melihat daftar image. |
| `docker ps -a` | Melihat seluruh container. |
| `docker compose exec app bash` | Masuk ke shell container aplikasi. |

**Catatan:** `docker compose down -v` akan menghapus named volume sehingga data database dapat hilang. Gunakan dengan hati-hati.

## Troubleshooting

**1. Database Connection Error**

Pastikan konfigurasi berikut sesuai:

```env
DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
```

Jangan menggunakan `127.0.0.1` sebagai `DB_HOST` karena database berada di container berbeda.

**2. APP_KEY is missing**

Generate application key menggunakan perintah `key:generate --show`, lalu masukkan hasilnya ke `.env`.

**3. Container Database Belum Healthy**

Periksa log database:

```bash
docker compose logs db
```

**4. Laravel Storage Permission Error**

Periksa konfigurasi direktori `storage` dan `bootstrap/cache`. Script entrypoint sudah menyediakan pengaturan permission untuk kedua direktori tersebut.

**5. Database Credentials Changed**

MySQL menggunakan konfigurasi inisialisasi ketika data directory pertama kali dibuat. Perubahan username atau password pada `.env` tidak otomatis mengubah akun pada database yang sudah memiliki data.

Perbarui akun database sesuai kebutuhan tanpa menghapus volume yang sudah digunakan.

## Important Notes

- File `.env` tidak disertakan dalam repository. Gunakan `.env.example` sebagai template.
- Jangan mengunggah password, application key, atau kredensial pribadi ke repository publik.
- Image aplikasi Laravel dibangun secara lokal dari Dockerfile, bukan mengambil custom Laravel image dari Docker Hub.
- Image MySQL menggunakan image resmi `mysql:8.0`.
- Data database disimpan menggunakan Docker named volume.

## Source Code

Original application repository:

https://github.com/Nuelll20/SPMB_Project

---

**SPMB E-Kanisius — Docker Compose Implementation**
