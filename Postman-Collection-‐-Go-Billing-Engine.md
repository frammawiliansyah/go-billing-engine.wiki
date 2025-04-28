
# Postman Collection - Go Billing Engine

Selamat datang di dokumentasi **Postman Collection** untuk proyek **Go Billing Engine**. Halaman ini menyediakan **Postman Collection** yang dapat digunakan untuk menguji API-API yang ada dalam aplikasi **Go Billing Engine**.

## Menggunakan Postman Collection

Untuk memulai, kamu dapat mengimpor **Postman Collection** berikut ke dalam Postman dan mulai menguji API.

### 1. **Impor Postman Collection**

1. Buka aplikasi **Postman** di komputer kamu.
2. Klik tombol **Import** di pojok kiri atas.
3. Pilih **Link** atau **File** untuk mengimpor collection.
4. Jika menggunakan **File**, unduh **Postman Collection** dari link di bawah ini.
5. Pilih file `.json` yang telah diunduh dan klik **Open**.
6. Collection akan muncul di Postman kamu dan siap digunakan.

### 2. **Link ke Postman Collection**

Kamu dapat mengunduh **Postman Collection** dari link di bawah ini:

- **[Download Postman Collection](https://github.com/frammawiliansyah/go-billing-engine/blob/master/documents/go-billing-engine.postman_collection.json)**

**Catatan**: Pastikan untuk mengganti URL di atas dengan **URL yang sesuai di repositori kamu** jika sudah di-upload ke dalam repository.

### 3. **Menjalankan Tes dengan Postman**

Setelah koleksi diimpor, kamu dapat melakukan **tes** pada endpoint berikut:

#### Endpoint-Endpoint API yang Tersedia:

1. **POST /register**: Melakukan registrasi user baru.
2. **POST /login**: Melakukan login untuk mendapatkan JWT Token.
3. **POST /loans**: Membuat pinjaman baru.
4. **POST /loans/payment/:loan_id**: Melakukan pembayaran cicilan.
5. **GET /loans/delinquent/:loan_id**: Mengecek cicilan overdue dan menghitung total pembayaran minimum.

Setiap endpoint di atas sudah terkonfigurasi dalam Postman Collection. Kamu cukup menyesuaikan **Bearer Token** di bagian Authorization untuk mengakses endpoint yang memerlukan autentikasi.

Dengan **Postman Collection** ini, kamu dapat dengan mudah menguji dan berinteraksi dengan API yang ada di dalam **Go Billing Engine**.
