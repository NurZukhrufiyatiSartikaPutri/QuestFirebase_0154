# 📱 MyFirebase - Aplikasi Manajemen Data Siswa

Aplikasi Android berbasis **Jetpack Compose** yang terintegrasi dengan **Firebase Cloud Firestore** untuk melakukan pengelolaan data siswa secara realtime.

---

## 🛠️ Teknologi & Arsitektur

* **Bahasa Pemrograman:** Kotlin
* **UI Toolkit:** Jetpack Compose & Material 3
* **Arsitektur:** MVVM (Model-View-ViewModel) + Repository Pattern
* **Database / Backend:** Firebase Cloud Firestore
* **Navigasi:** Jetpack Navigation Compose
* **Dependency Injection:** Manual DI (`ContainerApp`)

## 📸 Dokumentasi Hasil Running Aplikasi

Berikut adalah alur penggunaan serta bukti integrasi aplikasi **MyFirebase** dengan **Firebase Cloud Firestore**:

### 1. Halaman Utama (Home Screen – Data Kosong)

<img width="376" height="811" alt="image" src="https://github.com/user-attachments/assets/d43dbfcd-6aa1-46d8-a359-c075bf05ac89" />

Tampilan awal saat aplikasi dijalankan ketika belum ada data siswa yang tersimpan di Firestore.
- Menampilkan **TopAppBar** `MyFirebase`.
- Menampilkan **Floating Action Button (`+`)** untuk menambah data.

### 2. Halaman Form Tambah Siswa (Entry Screen)

<img width="387" height="814" alt="image" src="https://github.com/user-attachments/assets/594d772b-e1b8-4cbe-ba01-4ea1b5af4757" />

Formulir input untuk menambahkan data siswa baru.
- Terdiri dari field: `Nama Siswa*`, `Alamat Siswa*`, dan `Telpon Siswa*`.
- Tombol **Submit** masih dalam keadaan non-aktif (*disabled*) sebelum seluruh input terisi.

### 3. Validasi & Pengisian Form

<img width="382" height="820" alt="image" src="https://github.com/user-attachments/assets/7e08e9dc-1669-4e5e-b571-f12ca01c3b83" />

- Tombol **Submit** berubah menjadi aktif (*enabled*) setelah validasi input terpenuhi.

### 4. Halaman Utama Setelah Data Tersimpan

<img width="385" height="819" alt="image" src="https://github.com/user-attachments/assets/b43dedce-60f6-47c3-8abd-7c613c95aadf" />


Setelah tombol **Submit** ditekan, data berhasil dikirim ke Firebase dan halaman otomatis kembali ke **Home Screen**.
- Menampilkan kartu (**Card**) data siswa yang berisi **Nama**, **Alamat**, dan **Nomor Telpon**.

### 5. Verifikasi Realtime di Firebase Cloud Firestore Console

<img width="1600" height="940" alt="image" src="https://github.com/user-attachments/assets/8238f932-5a71-48f1-958f-6505d6ddbfd8" />


Bukti bahwa data berhasil masuk dan tersimpan secara *realtime* pada koleksi `siswa` di database **Firebase Cloud Firestore**.
