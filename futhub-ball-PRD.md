# PRD — Product Requirements Document
# FutHub Ball · Website Booking Lapangan Futsal

> **Versi:** 1.0
> **Tanggal:** April 2026
> **Status:** Final — Siap Digunakan untuk Development

---

## 1. Overview

### Latar Belakang
Pengelolaan reservasi lapangan futsal yang masih dilakukan secara manual — via pesan WhatsApp, telepon, atau pencatatan buku — menimbulkan berbagai masalah: jadwal bentrok, ghost booking (booking palsu), dan kesulitan memantau pendapatan secara real-time.

**FutHub Ball** hadir sebagai solusi digital berbasis web yang memungkinkan pemilik tempat futsal mengelola seluruh operasional penyewaan dari satu dashboard, sementara pelanggan dapat melihat ketersediaan lapangan dan melakukan booking kapan saja tanpa harus menghubungi admin secara langsung.

### Tujuan Utama
- Menghilangkan potensi double booking melalui sistem slot otomatis
- Mencegah ghost booking dengan mewajibkan akun & konfirmasi pembayaran
- Memberikan transparansi jadwal kepada pelanggan tanpa perlu login
- Mempermudah admin mengelola lapangan, booking, dan laporan dari satu tempat

### Target Pengguna
| Role | Deskripsi |
|---|---|
| **Guest** | Pengunjung tanpa akun — bisa melihat lapangan & jadwal, tidak bisa booking |
| **User** | Pelanggan terdaftar — bisa booking, bayar, dan tulis ulasan |
| **Admin** | Pemilik/pengelola — akses penuh ke dashboard manajemen |

---

## 2. Requirements

### Fungsional
- Sistem slot waktu otomatis (24 slot/hari per lapangan) berbasis jam operasional yang dapat dikonfigurasi admin
- Tiga role pengguna dengan hak akses berbeda: Guest, User, Admin
- Dua metode pembayaran: Online (upload bukti transfer) dan Offline (bayar di tempat)
- Sistem promo/diskon yang dapat dikonfigurasi penuh oleh admin
- Sistem ulasan & komentar threaded dengan voting ▲/▼
- Notifikasi otomatis via WhatsApp & Email menggunakan n8n

### Non-Fungsional
- **Aksesibilitas:** Responsif di desktop dan mobile (web browser)
- **Keamanan:** Autentikasi JWT, password di-hash bcrypt, proteksi route per role
- **Konsistensi Data:** Slot di-generate dinamis oleh backend — tidak ada slot yang disimpan statis di database
- **Skalabilitas:** Dirancang untuk 5 lapangan, arsitektur mendukung penambahan lapangan di masa depan

### Batasan Teknis
- Tidak menggunakan payment gateway otomatis (Midtrans/Xendit) — konfirmasi manual oleh admin
- Tidak ada aplikasi mobile native (Android/iOS)
- Tidak mendukung multi-tenant (hanya untuk 1 tempat futsal)
- Tidak ada sistem refund otomatis — diproses manual oleh admin

---

## 3. Core Features

### 👁️ Guest
| # | Fitur | Prioritas |
|---|---|---|
| G1 | Lihat daftar lapangan (foto, jenis, harga, rating) | 🔴 Wajib |
| G2 | Lihat detail lapangan (deskripsi, fasilitas, galeri foto) | 🔴 Wajib |
| G3 | Lihat jadwal slot 7 hari ke depan per lapangan | 🔴 Wajib |
| G4 | Lihat ulasan & komentar lapangan | 🔴 Wajib |
| G5 | Register & Login | 🔴 Wajib |
| G6 | Halaman Tentang Kami (alamat, kontak, maps) | 🔴 Wajib |

### 👤 User (Login)
| # | Fitur | Prioritas |
|---|---|---|
| U1 | Booking lapangan (pilih lapangan → tanggal → slot → checkout) | 🔴 Wajib |
| U2 | Pilih metode pembayaran (Online / Offline) | 🔴 Wajib |
| U3 | Upload bukti transfer untuk pembayaran online | 🔴 Wajib |
| U4 | Input & validasi kode promo saat checkout | 🔴 Wajib |
| U5 | Lihat riwayat booking beserta status real-time | 🔴 Wajib |
| U6 | Batalkan booking via tombol redirect WhatsApp admin | 🔴 Wajib |
| U7 | Tulis ulasan & rating (hanya jika booking completed) | 🔴 Wajib |
| U8 | Reply komentar & beri vote ▲/▼ | 🔴 Wajib |
| U9 | Kelola profil (nama, foto, password, nomor HP) | 🔴 Wajib |
| U10 | Notifikasi otomatis via WhatsApp & Email | 🔴 Wajib |

### 🔧 Admin (Dashboard)
| # | Fitur | Prioritas |
|---|---|---|
| A1 | Dashboard ringkasan (statistik hari ini, grafik, alert) | 🔴 Wajib |
| A2 | CRUD lapangan + upload foto + kelola fasilitas | 🔴 Wajib |
| A3 | Atur jam operasional default & override per hari (7 hari) | 🔴 Wajib |
| A4 | Set status slot manual (maintenance / closed) | 🔴 Wajib |
| A5 | Kelola booking: approve, reject, complete | 🔴 Wajib |
| A6 | Verifikasi bukti transfer & catat refund | 🔴 Wajib |
| A7 | Kelola metode pembayaran (rekening, GoPay, Dana, dll.) | 🔴 Wajib |
| A8 | CRUD kode promo dengan semua parameternya | 🔴 Wajib |
| A9 | Moderasi ulasan & komentar | 🔴 Wajib |
| A10 | Manajemen akun user (lihat & nonaktifkan) | 🔴 Wajib |
| A11 | Laporan booking per periode + export PDF/Excel | 🟡 Opsional |

---

## 4. Aturan Bisnis

### Sistem Slot
- Setiap lapangan memiliki **24 slot/hari** (00:00–01:00 hingga 23:00–24:00)
- Jam operasional **default: 07:00–22:00** — slot di luar jam ini otomatis berstatus `closed`
- Admin dapat **override jam operasional** per hari, hingga 7 hari ke depan
- Slot di-**generate dinamis** oleh backend — tidak disimpan sebagai baris di database
- Booking **1–2 slot**: bisa Online atau Offline
- Booking **3–5 slot**: wajib Online
- Slot yang dipilih harus **berurutan** (tidak boleh loncat)
- Booking lebih dari 5 slot: **dinegosiasikan langsung dengan admin via WhatsApp**

### Status Slot
| Status | Artinya | Diset Oleh |
|---|---|---|
| `available` | Bisa dipesan | Sistem otomatis |
| `closed` | Di luar jam operasional | Sistem otomatis |
| `maintenance` | Ditutup sementara oleh admin | Admin |

### Status Booking
| Status | Artinya | Trigger |
|---|---|---|
| `pending` | Menunggu konfirmasi admin | Sistem saat booking dibuat |
| `confirmed` | Booking dikonfirmasi | Admin approve |
| `rejected` | Booking ditolak | Admin reject |
| `cancelled` | Dibatalkan customer | Via WhatsApp admin |
| `completed` | Selesai dipakai | Admin tandai selesai |

### Pembayaran
- **Online:** Upload bukti transfer → Admin verifikasi → Approve/Reject
- **Offline:** Admin approve → Customer datang & main → Bayar di kasir → Admin tandai `completed`
- Jika booking online di-reject → Admin proses refund manual & catat di sistem (`refund_noted: true`)
- **1 booking = maksimal 1 kode promo** (tidak bisa stack)

### Kode Promo
- Tipe diskon: **persentase (%)** atau **nominal flat (Rp)**
- Bisa berlaku untuk: **semua lapangan** atau **lapangan tertentu**
- Parameter yang dikonfigurasi admin: tanggal mulai, tanggal expired, batas total pakai, batas pakai per user

### Ulasan & Rating
- Hanya user dengan booking `completed` di lapangan tersebut yang bisa menulis ulasan
- **1 user = 1 ulasan per lapangan**
- Sistem komentar **2 level** — level 3+ menggunakan @mention di dalam reply level 2
- Voting **▲/▼** berlaku di ulasan utama dan reply
- Akun yang dihapus → nama tampil sebagai **"Pengguna Dihapus"**, konten tetap ada

### Logika Reminder n8n
```
Saat booking CONFIRMED → sistem cek jarak waktu ke slot:

Jarak > 24 jam   →  Kirim reminder H-1 (jam 08.00 pagi)
                 +  Kirim reminder 2 jam sebelum slot

Jarak 3–24 jam   →  Skip reminder H-1
                 +  Kirim reminder 2 jam sebelum slot

Jarak < 3 jam    →  Tidak ada reminder
```

---

## 5. User Flow

### 👁️ Guest Flow
```
Buka Website
      │
      ▼
Landing Page
      │
      ├──► Klik Lapangan ──► Detail Lapangan
      │                            │
      │                     Lihat slot & ulasan
      │                            │
      │                     Klik "Booking Sekarang"
      │                            │
      │                            ▼
      │                     Redirect ke Login
      │
      └──► Klik Login/Register dari Navbar
```

### 👤 User Flow — Booking
```
Login
  │
  ▼
Pilih Lapangan ──► Detail Lapangan
                         │
                   Pilih Tanggal (7 hari)
                         │
                   Pilih Slot (1–5, berurutan)
                         │
              ┌──────────┴──────────┐
          1–2 slot              3–5 slot
         Online/Offline        Wajib Online
              └──────────┬──────────┘
                         │
                   Halaman Checkout
                   (ringkasan + promo + metode bayar)
                         │
              ┌──────────┴──────────┐
           ONLINE               OFFLINE
              │                    │
       Info Rekening         Status: PENDING
       Upload Bukti          n8n → Notif Admin
              │                    │
       Status: PENDING        Admin APPROVE
       n8n → Notif Admin           │
              │              Status: CONFIRMED
       Admin Verifikasi       n8n → Notif Customer
              │                    │
      ┌───────┴───────┐       Customer Main
   APPROVE         REJECT     Bayar di Kasir
      │               │            │
   CONFIRMED       REJECTED   Admin: COMPLETED
   Notif WA+Email  Notif WA+Email
                   Admin catat refund
```

### 👤 User Flow — Ulasan
```
Booking COMPLETED
      │
      ▼
n8n kirim Email: "Bagaimana pengalamanmu?"
      │
      ▼
User buka Riwayat Booking
      │
      ▼
Klik card booking completed
      │
      ▼
Tombol "Tulis Ulasan" muncul
(hanya jika belum pernah review lapangan ini)
      │
      ▼
Isi rating bintang + teks ulasan
      │
      ▼
Ulasan tampil di halaman Detail Lapangan
```

### 🔧 Admin Flow
```
Login Dashboard Admin
      │
      ▼
Dashboard Utama
(statistik, grafik, alert pending)
      │
      ├──► Manajemen Booking ──► Filter ──► Detail ──► APPROVE/REJECT/COMPLETE
      │
      ├──► Manajemen Lapangan ──► CRUD + Foto + Fasilitas + Jam + Slot Override
      │
      ├──► Manajemen Promo ──► CRUD + Parameter Lengkap
      │
      ├──► Manajemen Pembayaran ──► Kelola Rekening & E-wallet
      │
      ├──► Manajemen Ulasan ──► Lihat & Hapus
      │
      ├──► Manajemen User ──► Lihat & Nonaktifkan
      │
      └──► Laporan ──► Filter Periode ──► Export
```

---

## 6. Architecture

### Gambaran Sistem
```
┌─────────────────────────────────────────────────────┐
│                    CLIENT LAYER                      │
│         React (Stitch) — 19 Halaman                 │
│    Public Pages │ User Pages │ Admin Dashboard       │
└─────────────────────┬───────────────────────────────┘
                      │ HTTP Request (JWT Auth)
                      │ REST API /api/v1
┌─────────────────────▼───────────────────────────────┐
│                   BACKEND LAYER                      │
│         REST API Server (AntiGravity)                │
│  Auth │ Fields │ Bookings │ Payments │ Reviews       │
│  Promos │ Reports │ Slot Generator                   │
└──────────────┬─────────────────┬────────────────────┘
               │                 │
┌──────────────▼──────┐  ┌───────▼────────────────────┐
│     DATABASE        │  │      n8n (Otomasi)          │
│  MySQL / PostgreSQL │  │  Webhook dari Backend       │
│    17 Tabel         │  │  → WA via WhatsApp Business │
└─────────────────────┘  │  → Email via Gmail SMTP     │
                         └────────────────────────────┘
```

### Sequence Diagram — Alur Booking Online

```mermaid
sequenceDiagram
    participant C as Customer (Browser)
    participant FE as Frontend (React)
    participant API as Backend API
    participant DB as Database
    participant N8N as n8n Automation

    Note over C, N8N: Proses Booking Online

    C->>FE: Pilih lapangan, tanggal, slot
    FE->>API: GET /fields/:id/slots?date=...
    API->>DB: Query jam operasional + overrides + booking existing
    DB-->>API: Data mentah
    API-->>FE: Array slot dengan status (available/closed/booked)
    FE-->>C: Tampilkan grid slot

    C->>FE: Pilih slot & konfirmasi checkout
    FE->>API: POST /promos/check (jika ada kode promo)
    API->>DB: Validasi promo (expired? kuota? per user?)
    DB-->>API: Valid + nilai diskon
    API-->>FE: { valid: true, discount_amount, final_price }

    C->>FE: Klik "Konfirmasi Booking"
    FE->>API: POST /bookings
    API->>DB: Cek slot masih available (race condition check)
    DB-->>API: Konfirmasi slot aman
    API->>DB: Simpan booking (status: pending)
    DB-->>API: Booking ID
    API->>N8N: Webhook → "booking_created"
    N8N-->>C: WA + Email ke Admin: "Ada booking baru!"
    API-->>FE: { success: true, booking_id }
    FE-->>C: Redirect ke halaman Upload Bukti

    C->>FE: Upload foto bukti transfer
    FE->>API: POST /bookings/:id/payment (multipart/form-data)
    API->>DB: Simpan URL foto bukti transfer
    DB-->>API: OK
    API-->>FE: { success: true }
    FE-->>C: Redirect ke Riwayat Booking (status: PENDING)
```

### Sequence Diagram — Admin Approve Booking

```mermaid
sequenceDiagram
    participant A as Admin (Browser)
    participant FE as Frontend (React)
    participant API as Backend API
    participant DB as Database
    participant N8N as n8n Automation

    Note over A, N8N: Proses Approve Booking oleh Admin

    A->>FE: Buka halaman Manajemen Booking
    FE->>API: GET /admin/bookings?status=pending
    API->>DB: Query booking pending
    DB-->>API: List booking
    API-->>FE: Data booking
    FE-->>A: Tampilkan tabel booking + bukti transfer

    A->>FE: Klik "Approve"
    FE->>API: PUT /admin/bookings/:id/approve
    API->>DB: Update status booking → confirmed
    DB-->>API: OK
    API->>N8N: Webhook → "booking_confirmed"
    N8N-->>A: WA + Email ke Customer: "Booking dikonfirmasi!"
    API-->>FE: { success: true }
    FE-->>A: Status booking berubah → CONFIRMED
```

---

## 7. Database Schema

### Entity Relationship Diagram

```mermaid
erDiagram
    users {
        bigint id PK
        string name
        string email
        string phone
        string password
        string avatar
        enum role
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    fields {
        bigint id PK
        int number
        string name
        enum type
        text description
        int price_per_slot
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    field_photos {
        bigint id PK
        bigint field_id FK
        string photo_url
        boolean is_primary
        timestamp created_at
    }

    facilities {
        bigint id PK
        string name
        string icon
        timestamp created_at
    }

    field_facilities {
        bigint id PK
        bigint field_id FK
        bigint facility_id FK
    }

    operational_hours {
        bigint id PK
        bigint field_id FK
        time open_time
        time close_time
    }

    operational_overrides {
        bigint id PK
        bigint field_id FK
        date date
        time open_time
        time close_time
        boolean is_closed
        timestamp created_at
    }

    slot_overrides {
        bigint id PK
        bigint field_id FK
        date date
        time slot_time
        enum status
        string note
        timestamp created_at
    }

    bookings {
        bigint id PK
        bigint user_id FK
        bigint field_id FK
        bigint promo_id FK
        date date
        time start_time
        time end_time
        int total_slots
        int base_price
        int discount_amount
        int final_price
        enum payment_type
        enum status
        boolean refund_noted
        timestamp created_at
        timestamp updated_at
    }

    payments {
        bigint id PK
        bigint booking_id FK
        bigint payment_method_id FK
        string proof_image_url
        enum status
        timestamp verified_at
        timestamp created_at
        timestamp updated_at
    }

    payment_methods {
        bigint id PK
        enum type
        string name
        string account_number
        string account_name
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    promos {
        bigint id PK
        string code
        enum type
        int value
        enum applicable_to
        date start_date
        date end_date
        int max_usage
        int max_usage_per_user
        int current_usage
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    promo_fields {
        bigint id PK
        bigint promo_id FK
        bigint field_id FK
    }

    promo_usages {
        bigint id PK
        bigint promo_id FK
        bigint user_id FK
        bigint booking_id FK
        timestamp used_at
    }

    reviews {
        bigint id PK
        bigint user_id FK
        bigint field_id FK
        bigint booking_id FK
        int rating
        text content
        timestamp created_at
        timestamp updated_at
    }

    review_replies {
        bigint id PK
        bigint review_id FK
        bigint user_id FK
        bigint parent_id FK
        text content
        timestamp created_at
        timestamp updated_at
    }

    review_votes {
        bigint id PK
        bigint user_id FK
        enum voteable_type
        bigint voteable_id
        enum vote_type
        timestamp created_at
    }

    users ||--o{ bookings : "membuat"
    users ||--o{ reviews : "menulis"
    users ||--o{ review_replies : "membalas"
    users ||--o{ review_votes : "memberi vote"
    users ||--o{ promo_usages : "memakai"

    fields ||--o{ field_photos : "punya"
    fields ||--o{ field_facilities : "memiliki"
    fields ||--o{ operational_hours : "punya"
    fields ||--o{ operational_overrides : "punya"
    fields ||--o{ slot_overrides : "punya"
    fields ||--o{ bookings : "dibooking"
    fields ||--o{ reviews : "diulas"
    fields ||--o{ promo_fields : "berlaku"

    facilities ||--o{ field_facilities : "dipakai"

    bookings ||--o| payments : "memiliki"
    bookings ||--o{ promo_usages : "menggunakan"

    payment_methods ||--o{ payments : "digunakan"

    promos ||--o{ promo_fields : "berlaku untuk"
    promos ||--o{ promo_usages : "dipakai di"

    reviews ||--o{ review_replies : "dibalas"
    review_replies ||--o{ review_replies : "dibalas lagi"
```

### Deskripsi Tabel

| Tabel | Deskripsi |
|---|---|
| **users** | Akun semua role (user & admin), password di-hash bcrypt |
| **fields** | Master data 5 lapangan futsal (bernomor, indoor/outdoor) |
| **field_photos** | Galeri foto per lapangan, satu foto ditandai sebagai primary |
| **facilities** | Master list fasilitas (AC, Parkir, Toilet, dll.) |
| **field_facilities** | Pivot — fasilitas apa saja yang dimiliki tiap lapangan |
| **operational_hours** | Jam buka-tutup default per lapangan (default 07:00–22:00) |
| **operational_overrides** | Override jam operasional untuk hari tertentu (maks 7 hari ke depan) |
| **slot_overrides** | Status khusus slot tertentu yang di-set manual admin (maintenance/closed) |
| **bookings** | Inti sistem — setiap transaksi booking beserta harga & status |
| **payments** | Bukti transfer untuk booking online, diverifikasi admin |
| **payment_methods** | Daftar rekening & e-wallet yang dikonfigurasi admin di dashboard |
| **promos** | Kode promo dengan semua parameter (tipe, nilai, batas, periode) |
| **promo_fields** | Pivot — promo mana yang berlaku untuk lapangan tertentu |
| **promo_usages** | Tracking siapa & berapa kali memakai promo (untuk cek batas per user) |
| **reviews** | Ulasan + rating 1–5 bintang, hanya dari booking completed |
| **review_replies** | Balasan komentar (2 level + @mention untuk level 3+) |
| **review_votes** | Voting ▲/▼ untuk ulasan dan reply (1 vote per user per item) |

---

## 8. API Endpoint Reference

```
Base URL  : /api/v1
Auth      : Bearer Token (JWT)
Format    : JSON

🔓 Public  — siapapun bisa akses
🔐 User    — harus login sebagai user
🔑 Admin   — harus login sebagai admin
```

### Auth
| Method | Endpoint | Akses | Deskripsi |
|---|---|---|---|
| POST | `/auth/register` | 🔓 | Daftar akun baru |
| POST | `/auth/login` | 🔓 | Login user, return JWT |
| POST | `/auth/logout` | 🔐 | Logout |
| GET | `/auth/me` | 🔐 | Data user yang sedang login |
| PUT | `/auth/profile` | 🔐 | Update profil |
| PUT | `/auth/password` | 🔐 | Ganti password |
| POST | `/auth/admin/login` | 🔓 | Login khusus admin |

### Fields (Lapangan)
| Method | Endpoint | Akses | Deskripsi |
|---|---|---|---|
| GET | `/fields` | 🔓 | List semua lapangan |
| GET | `/fields/:id` | 🔓 | Detail lapangan |
| GET | `/fields/:id/slots?date=` | 🔓 | List slot dengan status (dinamis) |
| POST | `/fields` | 🔑 | Tambah lapangan |
| PUT | `/fields/:id` | 🔑 | Edit lapangan |
| DELETE | `/fields/:id` | 🔑 | Hapus lapangan |
| POST | `/fields/:id/photos` | 🔑 | Upload foto |
| DELETE | `/fields/:id/photos/:photoId` | 🔑 | Hapus foto |
| PUT | `/fields/:id/photos/:photoId/primary` | 🔑 | Set foto utama |
| PUT | `/fields/:id/facilities` | 🔑 | Update fasilitas lapangan |
| GET | `/fields/:id/hours` | 🔓 | Jam operasional default |
| PUT | `/fields/:id/hours` | 🔑 | Update jam default |
| GET | `/fields/:id/overrides` | 🔑 | List override 7 hari |
| POST | `/fields/:id/overrides` | 🔑 | Tambah/update override hari |
| DELETE | `/fields/:id/overrides/:date` | 🔑 | Hapus override hari |
| POST | `/fields/:id/slot-overrides` | 🔑 | Set status slot manual |
| DELETE | `/fields/:id/slot-overrides/:id` | 🔑 | Reset slot ke normal |

### Bookings
| Method | Endpoint | Akses | Deskripsi |
|---|---|---|---|
| GET | `/bookings` | 🔐 | Riwayat booking user sendiri |
| POST | `/bookings` | 🔐 | Buat booking baru |
| GET | `/bookings/:id` | 🔐 | Detail booking |
| POST | `/bookings/:id/payment` | 🔐 | Upload bukti transfer |
| GET | `/admin/bookings` | 🔑 | Semua booking (+ filter) |
| GET | `/admin/bookings/:id` | 🔑 | Detail booking + data customer |
| PUT | `/admin/bookings/:id/approve` | 🔑 | Approve booking |
| PUT | `/admin/bookings/:id/reject` | 🔑 | Reject booking |
| PUT | `/admin/bookings/:id/complete` | 🔑 | Tandai completed |
| PUT | `/admin/bookings/:id/refund` | 🔑 | Catat refund sudah dikirim |

### Payment Methods
| Method | Endpoint | Akses | Deskripsi |
|---|---|---|---|
| GET | `/payment-methods` | 🔓 | List metode aktif (untuk checkout) |
| GET | `/admin/payment-methods` | 🔑 | List semua metode |
| POST | `/admin/payment-methods` | 🔑 | Tambah metode |
| PUT | `/admin/payment-methods/:id` | 🔑 | Edit metode |
| DELETE | `/admin/payment-methods/:id` | 🔑 | Hapus metode |

### Promos
| Method | Endpoint | Akses | Deskripsi |
|---|---|---|---|
| POST | `/promos/check` | 🔐 | Validasi kode promo |
| GET | `/admin/promos` | 🔑 | List semua promo |
| POST | `/admin/promos` | 🔑 | Buat promo baru |
| PUT | `/admin/promos/:id` | 🔑 | Edit promo |
| DELETE | `/admin/promos/:id` | 🔑 | Hapus promo |

### Reviews & Replies
| Method | Endpoint | Akses | Deskripsi |
|---|---|---|---|
| GET | `/fields/:id/reviews` | 🔓 | List ulasan lapangan |
| POST | `/fields/:id/reviews` | 🔐 | Tulis ulasan |
| POST | `/reviews/:id/replies` | 🔐 | Balas ulasan (level 1) |
| POST | `/replies/:id/replies` | 🔐 | Balas reply (level 2) |
| POST | `/reviews/:id/vote` | 🔐 | Vote ulasan ▲/▼ |
| POST | `/replies/:id/vote` | 🔐 | Vote reply ▲/▼ |
| DELETE | `/admin/reviews/:id` | 🔑 | Hapus ulasan |
| DELETE | `/admin/replies/:id` | 🔑 | Hapus reply |

### Facilities & Reports
| Method | Endpoint | Akses | Deskripsi |
|---|---|---|---|
| GET | `/facilities` | 🔓 | List semua fasilitas |
| POST | `/admin/facilities` | 🔑 | Tambah fasilitas |
| PUT | `/admin/facilities/:id` | 🔑 | Edit fasilitas |
| DELETE | `/admin/facilities/:id` | 🔑 | Hapus fasilitas |
| GET | `/admin/users` | 🔑 | List semua user |
| PUT | `/admin/users/:id/toggle` | 🔑 | Aktifkan/nonaktifkan user |
| GET | `/admin/dashboard` | 🔑 | Statistik dashboard |
| GET | `/admin/reports?from=&to=` | 🔑 | Laporan per periode |
| GET | `/admin/reports/export` | 🔑 | Export laporan PDF/Excel |

**Total: 63 endpoint**

---

## 9. Frontend Page Structure

### Public Pages

| Kode | Halaman | Path | Role |
|---|---|---|---|
| P1 | Landing Page | `/` | Guest, User |
| P2 | Daftar Lapangan | `/lapangan` | Guest, User |
| P3 | Detail Lapangan | `/lapangan/:id` | Guest, User |
| P4 | Checkout | `/booking/checkout` | User |
| P5 | Upload Bukti Transfer | `/booking/payment/:id` | User |
| P6 | Riwayat Booking | `/riwayat` | User |
| P7 | Profil User | `/profil` | User |
| P8 | Login | `/login` | Guest |
| P9 | Register | `/register` | Guest |
| P10 | Tentang Kami | `/tentang` | Guest, User |
| P11 | 404 Not Found | `/*` | Semua |

### Admin Pages

| Kode | Halaman | Path |
|---|---|---|
| A1 | Login Admin | `/admin/login` |
| A2 | Dashboard Utama | `/admin/dashboard` |
| A3 | Manajemen Booking | `/admin/booking` |
| A4 | Manajemen Lapangan | `/admin/lapangan` |
| A5 | Manajemen Promo | `/admin/promo` |
| A6 | Manajemen Pembayaran | `/admin/pembayaran` |
| A7 | Manajemen Ulasan | `/admin/ulasan` |
| A8 | Laporan | `/admin/laporan` |
| A9 | Manajemen User | `/admin/user` |

**Total: 19 halaman + 1 error page**

---

## 10. Integration Notes (Frontend ↔ Backend)

### Standard Response Format
Seluruh endpoint menggunakan format yang sama — frontend cukup cek field `success`:

```json
// ✅ Sukses
{
  "success": true,
  "message": "Booking berhasil dibuat",
  "data": { }
}

// ❌ Gagal
{
  "success": false,
  "message": "Slot sudah dipesan",
  "errors": { }
}
```

### JWT Authentication Flow
```
1. Login → Backend return JWT token
2. Frontend simpan di localStorage
3. Setiap request 🔐/🔑 → Header: Authorization: Bearer <token>
4. Token expired → Frontend redirect ke /login
```

### Format Tanggal & Waktu (Wajib Konsisten)
```
Tanggal   →  "YYYY-MM-DD"           contoh: "2026-04-10"
Waktu     →  "HH:mm"                contoh: "09:00"
Timestamp →  ISO 8601               contoh: "2026-04-10T09:00:00Z"
```

### Upload File
```
Format request  : multipart/form-data (bukan JSON)
Berlaku untuk   : foto lapangan & bukti transfer
Backend return  : URL file yang sudah tersimpan
```

### Slot Generation (Penting!)
Slot **tidak dihitung di frontend** — sepenuhnya tanggung jawab backend:

```json
Request:  GET /fields/1/slots?date=2026-04-10

Response:
[
  { "time": "07:00", "status": "available",    "price": 80000 },
  { "time": "08:00", "status": "booked",       "price": 80000 },
  { "time": "09:00", "status": "maintenance",  "price": 80000 },
  { "time": "10:00", "status": "closed",       "price": 80000 }
]
```

### Validasi Promo
Kalkulasi diskon **tidak dilakukan di frontend** — backend yang menghitung:

```json
Request:
{ "code": "FUTSAL10", "field_id": 2, "total_slots": 2, "base_price": 160000 }

Response sukses:
{ "valid": true, "discount_amount": 16000, "final_price": 144000 }

Response gagal:
{ "valid": false, "message": "Kode promo sudah expired" }
```

### n8n Webhook Events
Backend mengirim webhook ke n8n — bukan frontend:

| Event | Penerima | Channel |
|---|---|---|
| Booking dibuat (pending) | Admin | WA + Email |
| Booking confirmed | Customer | WA + Email |
| Booking rejected | Customer | WA + Email |
| Reminder H-1 (jam 08.00) | Customer | WA + Email |
| Reminder 2 jam sebelum main | Customer | WA + Email |
| Booking completed | Customer | Email (ajakan review) |

---

## 11. Design & Technical Constraints

### Stack Teknologi
| Layer | Teknologi |
|---|---|
| Frontend | HTML, CSS, React |
| Backend | REST API (AntiGravity) |
| Database | MySQL / PostgreSQL |
| Auth | JWT (JSON Web Token) |
| File Storage | Local / Cloud Storage (URL-based) |
| Otomasi | n8n (self-hosted) |
| Notifikasi | WhatsApp Business API + Gmail SMTP |

### Typography
Gunakan konfigurasi font berikut untuk konsistensi visual:
- **Primary (UI):** `Inter, ui-sans-serif, system-ui, sans-serif`
- **Mono (Kode/ID):** `JetBrains Mono, ui-monospace, monospace`

### Konvensi Penamaan
```
Backend response  : snake_case  →  field_id, start_time, is_active
Frontend (JS/JSX) : camelCase   →  fieldId, startTime, isActive
```

### Keamanan
- Password di-hash menggunakan **bcrypt**
- JWT token di-validasi di setiap request ke endpoint 🔐 dan 🔑
- Route admin dilindungi middleware — jika bukan admin, return `403 Forbidden`
- Upload file: validasi tipe (hanya gambar) dan ukuran maksimal di backend

### Scope Akhir Project

| | Yang Masuk Scope |
|---|---|
| ✅ | Booking lapangan dengan sistem slot otomatis |
| ✅ | Pembayaran online (manual) dan offline |
| ✅ | Dashboard admin lengkap + laporan |
| ✅ | Ulasan & komentar threaded dengan voting |
| ✅ | Kode promo dengan parameter lengkap |
| ✅ | Notifikasi WA & Email via n8n |

| | Yang TIDAK Masuk Scope |
|---|---|
| ❌ | Payment gateway otomatis (Midtrans, Xendit) |
| ❌ | Aplikasi mobile native (Android/iOS) |
| ❌ | Multi-tenant (lebih dari 1 venue) |
| ❌ | Live chat admin-customer |
| ❌ | Refund otomatis |
| ❌ | Recurring/repeating booking |
| ❌ | Integrasi Google Calendar |

---

*FutHub Ball PRD v1.0 — April 2026*
*Dokumen ini adalah panduan tunggal untuk pengembangan frontend (Stitch) dan backend (AntiGravity).*
*Pastikan kedua sisi mengacu pada dokumen ini agar tidak terjadi konflik.*
