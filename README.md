<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## About Laravel

Laravel is a web application framework with expressive, elegant syntax. We believe development must be an enjoyable and creative experience to be truly fulfilling. Laravel takes the pain out of development by easing common tasks used in many web projects, such as:

- [Simple, fast routing engine](https://laravel.com/docs/routing).
- [Powerful dependency injection container](https://laravel.com/docs/container).
- Multiple back-ends for [session](https://laravel.com/docs/session) and [cache](https://laravel.com/docs/cache) storage.
- Expressive, intuitive [database ORM](https://laravel.com/docs/eloquent).
- Database agnostic [schema migrations](https://laravel.com/docs/migrations).
- [Robust background job processing](https://laravel.com/docs/queues).
- [Real-time event broadcasting](https://laravel.com/docs/broadcasting).

Laravel is accessible, powerful, and provides tools required for large, robust applications.

## Learning Laravel

Laravel has the most extensive and thorough [documentation](https://laravel.com/docs) and video tutorial library of all modern web application frameworks, making it a breeze to get started with the framework.

In addition, [Laracasts](https://laracasts.com) contains thousands of video tutorials on a range of topics including Laravel, modern PHP, unit testing, and JavaScript. Boost your skills by digging into our comprehensive video library.

You can also watch bite-sized lessons with real-world projects on [Laravel Learn](https://laravel.com/learn), where you will be guided through building a Laravel application from scratch while learning PHP fundamentals.

## Agentic Development

Laravel's predictable structure and conventions make it ideal for AI coding agents like Claude Code, Cursor, and GitHub Copilot. Install [Laravel Boost](https://laravel.com/docs/ai) to supercharge your AI workflow:

```bash
composer require laravel/boost --dev

php artisan boost:install
```

Boost provides your agent 15+ tools and skills that help agents build Laravel applications while following best practices.

## Contributing

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

Blade = restoran tradisional (semua langsung disajikan)
Vue + API = aplikasi GoFood (order lewat sistem digital)
Axios = driver yang antar data
Pinia = catatan pesanan di aplikasi
Sanctum = kartu akses supaya aman masuk dapur

Ini penjelasan sederhana tapi jelas supaya kamu benar-benar paham konteksnya dalam dunia Laravel + frontend modern:

1. API (Application Programming Interface)

API itu jembatan komunikasi antara frontend dan backend.

Kalau di sistem modern:

Frontend (Vue / React) → minta data
Backend (Laravel) → kirim data JSON

Contoh:

Frontend minta:

GET /api/products

Backend jawab:

[
{ "id": 1, "name": "Nasi Goreng", "price": 20000 }
]
Intinya:

API = cara aplikasi “ngobrol” lewat data JSON, bukan halaman HTML.

2. Vue.js

Vue adalah frontend framework JavaScript.

Fungsinya:

bikin UI jadi interaktif tanpa reload halaman
bikin aplikasi seperti “apps”, bukan website biasa

Contoh:

klik tombol “Tambah ke Keranjang” → langsung update tanpa refresh
Tanpa Vue:

Harus reload halaman / pakai Blade saja

Dengan Vue:

Real-time UI (lebih modern)

3. Axios

Axios adalah alat untuk mengambil data dari API.

Kalau Vue itu “tampilan”, Axios itu “pengambil data”.

Contoh:

axios.get('/api/products')
.then(response => {
console.log(response.data)
})
Fungsi utama:
GET data
POST data
PUT / DELETE data
Intinya:

Axios = “kurir” yang ambil & kirim data ke backend API

4. Pinia

Pinia adalah state management untuk Vue.

State = data global aplikasi

Contoh data:

user login
cart (keranjang belanja)
total harga
Masalah tanpa Pinia:

Setiap komponen punya data sendiri → ribet sinkronisasi

Dengan Pinia:

Semua komponen pakai 1 sumber data

Contoh:

Tambah produk di halaman A
langsung muncul di halaman B
Intinya:

Pinia = “otak pusat data frontend”

5. Sanctum

Sanctum adalah sistem keamanan login untuk API Laravel.

Fungsinya:

login user via API
menjaga endpoint API tetap aman
pakai token (bukan session Blade biasa)
Contoh flow:
User login

Laravel kasih token:

1|x9k2j3k9sj...
Vue simpan token
Setiap request kirim token
Laravel verifikasi
Intinya:

Sanctum = “security guard API Laravel”

HUBUNGAN SEMUANYA (biar kebayang)

Kalau full modern stack:

Vue (UI)
↓
Axios (request data)
↓
API Laravel
↓
Sanctum (security)
↓
Database

Pinia = penyimpanan data di Vue
