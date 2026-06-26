# KIA Cerdas - Sistem Kesehatan Ibu dan Anak
Aplikasi terintegrasi untuk manajemen kesehatan ibu dan anak berbasis web, mobile, dan machine learning.
Repository ini merupakan repository cloning dari repository besar KIA Cerdas. 
Karena bersifat rahasia, repository ini bertujuan untuk submission Proyek Akhir II - TRPL - VOKASI - IT Del

## 📁 Struktur Project

# Arsitektur Sistem

KIA Cerdas terdiri dari tiga komponen utama:

* **Backend:** Golang
* **Mobile:** Flutter

Backend menyediakan API yang digunakan oleh aplikasi web dan mobile untuk mengakses serta mengelola data secara terpusat.

## Dokumentasi Arsitektur Backend (Clean Architecture)

Backend KIA Cerdas mengadopsi pola **Clean Architecture** untuk memisahkan *concern* dan memastikan aplikasi mudah diskalakan serta dikelola.

> Diagram arsitektur secara komprehensif terdapat di dalam dokumen laporan Bab 2/3. Pola interaksi antar layer (`Controller` - `Usecase` - `Repository`) juga telah digambarkan di dalam **Sequence Diagram**.
> Penjelasan detail tiap layer beserta contoh kode dapat Anda pelajari lebih lanjut di sini:
> 👉 [Dokumentasi Arsitektur Layer Lengkap](docs/img/architecture%20layer.jpeg)

**Alur Layer Sistem:**
`Router` → `Controller` → `Usecase` → `Repository` → `Models/DB`

* **Router**: Mendefinisikan endpoint API dan meneruskan permintaan ke Controller yang sesuai.
* **Controller**: Menerima HTTP request, melakukan validasi dasar, dan meneruskannya ke Usecase.
* **Usecase**: Menyimpan inti dari aturan bisnis (business logic) aplikasi tanpa bergantung pada antarmuka luar.
* **Repository**: Berfungsi sebagai jembatan antara aplikasi dan database (akses data, operasi CRUD).
* **Models/DB**: Sistem manajemen basis data tempat menyimpan data persisten.


---

# Struktur Repository

```text
backend/
mobile/
docs/

.
├── backend_go/           # Backend API (Go/Fiber)
├── mobile/kia_app/       # Mobile App (Flutter)
└── docs/                 # Documentation

## 🚀 Quick Start

### Prerequisites

- **Backend**: Go 1.21+
- **Web**: Node.js 18+ & npm/yarn
- **Mobile**: Flutter 3.0+
- **ML Services**: Python 3.9+

### 1. Clone Repository

```bash
git clone https://github.com/kia-cerdas/kia-cerdas.git
cd kia-cerdas
```

### 2. Setup Backend (Go)

```bash
cd backend_go

# Copy environment template
cp .env.example .env

# Edit .env with your database credentials
# You need:
# - Supabase/PostgreSQL connection string
# - JWT secret key

# Install dependencies
go mod download

# Run migrations (if needed)
go run cmd/migrate/main.go

# Run server
go run cmd/main.go
```

Backend will run on `http://localhost:8080`

### Akun Demo

Gunakan akun berikut untuk mencoba aplikasi:

| Role | Email | Password |
| --- | --- | --- |
| Ibu | `dame@gmail.com` | `dame@ibu2026` |
| Kader | `siska@gmail.com` | `siska@kader2026` |

### 3. Setup Mobile App (Flutter)

```bash
cd mobile/kia_app

# Get dependencies
flutter pub get

# Run on your device/emulator
flutter run

# Or build APK
flutter build apk --release
```

## ⚙️ Configuration

### Environment Variables

#### Backend (`backend_go/.env`)
```env
DB_POSTGRES_DSN=your_database_connection_string
JWT_SECRET=your_jwt_secret_key
APP_PORT=8080
```

## 🔒 Security Notes

**IMPORTANT**: 
- Never commit `.env` files with real credentials
- Change default JWT secrets in production
- Use environment-specific configuration
- Rotate database passwords if exposed

## 📱 Mobile App Configuration

Update API endpoint in `mobile/kia_app/lib/core/constants/api_constants.dart`:

```dart
static const String baseUrl = 'http://YOUR_BACKEND_URL';
```

## 🧪 Testing

```bash
# Backend tests
cd backend_go
go test ./...

# Mobile tests
cd mobile/kia_app
flutter test
```

## 📦 Building for Production

### Backend
```bash
cd backend_go
go build -o main cmd/main.go
```

### Mobile
```bash
cd mobile/kia_app
flutter build apk --release
# Output: build/app/outputs/flutter-apk/app-release.apk
```

## 📚 Documentation

- Backend API docs: `http://localhost:8080/swagger` (Swagger enabled)
- Database schema: See `docs/` folder

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request


## 👥 Team

Andika Purba (barthms)
Galde Rylin Hutasoit
Paulus C.K Manurung
Shinta Eldo Marpaung
Andrey

## 🐛 Issues & Support

Report issues at: https://github.com/barthms/Kesehatan-Ibu-Dan-Anak-PA02-02/issues
