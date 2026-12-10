# Toko Buku Mobile (Expo)

Aplikasi Android pembeli untuk sistem toko buku berbasis Laravel API. Dibangun dengan **Expo (React Native)**, memakai endpoint yang sama dengan dashboard admin.

## 📱 Fitur
- **Login** pembeli (`budi@toko.test`)
- **Katalog buku** dengan pencarian & filter kategori
- **Pemesanan** dengan stepper qty (tidak bisa melebihi stok)
- **Riwayat Pesanan** (tab "Pesanan Saya") — auto-refresh 15 detik / pull-to-refresh
- **Sinkron real-time** dengan dashboard admin: pesanan dari HP langsung muncul di admin, ubah status admin terlihat di HP

## 🚀 Cara Menjalankan

### Prasyarat
- Node.js ≥ 18
- Expo Go di HP (Play Store / App Store)
- Laravel API jalan (`php artisan serve` di folder `toko-buku`)
- Cloudflare Tunnel aktif untuk expose API ke internet

### 1. Clone & Install
```bash
git clone <repo-url>
cd toko-buku-mobile
npm install
```

### 2. Konfigurasi API
Buka `App.js` baris 9, ganti dengan URL tunnel **aktif** (diakhiri `/api`, tanpa spasi):
```js
const API = 'https://xxx.trycloudflare.com/api';
```
> ⚠️ URL tunnel berubah setiap restart `cloudflared`. Update baris ini tiap kali tunnel dinyalakan ulang.

### 3. Jalankan Server API & Tunnel (di laptop, 2 terminal terpisah)
```bash
# Terminal 1: Laravel API
cd ~/toko-buku && php artisan serve

# Terminal 2: Cloudflare Tunnel
cloudflared tunnel --url http://127.0.0.1:8000
```
Salin URL `https://xxx.trycloudflare.com` → paste ke `App.js` baris 9.

### 4. Jalankan Expo
```bash
npx expo start
```
Scan QR code dengan **Expo Go** di HP.
- HP & laptop **harus satu Wi-Fi** (LAN mode, default)
- Kalau gagal connect: `npx expo start --tunnel` (relay internet, lebih lambat)

### 5. Login & Uji Coba
- Email: `budi@toko.test` / Password: `password` (atau password seeder)
- Cari buku, filter kategori
- Tekan `+` untuk tambah qty (maksimal = stok)
- Klik **Pesan** → stok berkurang, pesanan masuk tab **Pesanan Saya**
- Buka dashboard admin (`http://127.0.0.1:8000/admin.html` atau via tunnel) → ubah status → cek HP update otomatis

## 📸 Tampilan Aplikasi

| Login | Katalog | Detail & Pesan | Pesanan Saya |
|-------|---------|----------------|--------------|
| ![Login](screenshots/login.png) | ![Katalog](screenshots/katalog.png) | ![Pesan](screenshots/pesan.png) | ![Riwayat](screenshots/riwayat.png) |

> **Tambahkan screenshot Anda di folder `screenshots/`** lalu commit.

## 🔧 Troubleshooting

| Gejala | Penyebab | Solusi |
|--------|----------|--------|
| `The route api%20/login could not be found` | Spasi di URL `App.js` baris 9 | Hapus spasi, simpan, tekan `r` di terminal Expo |
| `ConfigError: package.json does not exist` | `npx expo start` di luar folder proyek | `cd toko-buku-mobile` dulu |
| Expo nyangkut "Stopping server" | Proses lama belum mati | `Ctrl+C` lagi, jawab `Y` untuk port lain |
| HP tidak bisa connect (LAN) | Wi-Fi isolasi / beda subnet | Pakai `npx expo start --tunnel` |
| App gagal connect setelah tunnel restart | URL tunnel berubah | Update `App.js` baris 9 dengan URL baru |
| Error 422 saat pesan | Qty > stok / data tidak valid | Cek stok, pastikan JSON valid |
| Error 401/403 | Token kadaluarsa / bukan admin | Login ulang, pastikan pakai akun pembeli |

## 📂 Struktur Penting
```
toko-buku-mobile/
├── App.js          # Kode utama (login, katalog, pesan, riwayat)
├── app.json        # Konfigurasi Expo
├── package.json    # Dependencies
└── assets/         # Ikon, splash screen
```

## 🔗 Integrasi dengan Laravel API
Endpoint yang dipakai (sama dengan dashboard admin):
| Fitur | Endpoint | Method |
|-------|----------|--------|
| Login | `/api/login` | POST |
| Profil user | `/api/me` | GET |
| Logout | `/api/logout` | POST |
| Katalog buku | `/api/books` | GET |
| Kategori | `/api/categories` | GET |
| Pesan buku | `/api/orders` | POST |
| Riwayat pesanan | `/api/orders` | GET |
| Detail pesanan | `/api/orders/{id}` | GET |

Header wajib: `Accept: application/json`, `Content-Type: application/json`, `Authorization: Bearer <token>`

## 📝 Tugas (Pertemuan 12)
- [x] Login, katalog, pencarian, filter, pemesanan, riwayat
- [ ] **Tambahan (dinilai 20%):** Layar profil (`GET /api/me`) + konfirmasi sebelum memesan
- Kumpulkan: repo GitHub, video demo ≤ 2 menit, tangkapan layar

## 📄 Lisensi
MIT — bebas dipakai untuk pembelajaran.

---

**Catatan:** URL `trycloudflare.com` bersifat *ephemeral* (berubah tiap restart). Untuk demo jangka panjang, gunakan Cloudflare Tunnel terkelola (named tunnel) atau hosting API ke VPS.