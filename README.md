# 📱 MyFirebase - Aplikasi Manajemen Data Siswa

Aplikasi Android berbasis **Jetpack Compose** yang terintegrasi dengan **Firebase Cloud Firestore** untuk melakukan pengelolaan data siswa secara realtime.

---

## 🛠️ Teknologi & Arsitektur

- **Bahasa Pemrograman:** Kotlin
- **UI Toolkit:** Jetpack Compose & Material 3
- **Arsitektur:** MVVM (Model-View-ViewModel) + Repository Pattern
- **Database / Backend:** Firebase Cloud Firestore
- **Navigasi:** Jetpack Navigation Compose
- **Dependency Injection:** Manual DI (`ContainerApp`)

---

## 📸 Dokumentasi Hasil Running Aplikasi

Berikut adalah alur penggunaan serta bukti integrasi aplikasi **MyFirebase** dengan **Firebase Cloud Firestore**:

### 1. Fitur Tambah dan Tampil Data Siswa

<table>
  <tr>
    <th align="center">Home Screen (Data Kosong)</th>
    <th align="center">Form Tambah Siswa</th>
    <th align="center">Validasi & Pengisian Form</th>
    <th align="center">Data Berhasil Tersimpan</th>
  </tr>
  <tr>
    <td align="center">
      <img width="200" alt="Home Screen Data Kosong" src="https://github.com/user-attachments/assets/d43dbfcd-6aa1-46d8-a359-c075bf05ac89" />
    </td>
    <td align="center">
      <img width="200" alt="Form Tambah Siswa" src="https://github.com/user-attachments/assets/594d772b-e1b8-4cbe-ba01-4ea1b5af4757" />
    </td>
    <td align="center">
      <img width="200" alt="Validasi dan Pengisian Form" src="https://github.com/user-attachments/assets/7e08e9dc-1669-4e5e-b571-f12ca01c3b83" />
    </td>
    <td align="center">
      <img width="200" alt="Data Berhasil Tersimpan" src="https://github.com/user-attachments/assets/b43dedce-60f6-47c3-8abd-7c613c95aadf" />
    </td>
  </tr>
</table>

Alur penambahan dan penampilan data siswa:
- Saat data masih kosong, **Home Screen** menampilkan **TopAppBar** `MyFirebase` dan tombol **FAB (`+`)**.
- Form input berisi `Nama Siswa*`, `Alamat Siswa*`, dan `Telpon Siswa*` dengan tombol **Submit** yang otomatis aktif setelah seluruh input terisi.
- Setelah ditekan **Submit**, data tersimpan ke Firestore dan langsung tampil dalam bentuk kartu (**Card**) pada halaman utama.

#### Verifikasi Realtime di Firebase Cloud Firestore Console

<img width="1600" height="940" alt="Verifikasi Firestore Console" src="https://github.com/user-attachments/assets/e3960edd-0a64-45ba-a026-601416f2d336" />

Bukti bahwa data berhasil masuk dan tersimpan secara *realtime* pada koleksi `siswa` di database **Firebase Cloud Firestore**.

---

### 2. Fitur Detail dan Edit Data Siswa

<table>
  <tr>
    <th align="center">Daftar Data Siswa</th>
    <th align="center">Detail Data Siswa</th>
    <th align="center">Edit Data Siswa</th>
    <th align="center">Hasil Perubahan Data</th>
  </tr>
  <tr>
    <td align="center">
      <img width="200" alt="Daftar Data Siswa" src="https://github.com/user-attachments/assets/d96630e9-d3ed-47a7-b93e-76dd41cfbd01" />
    </td>
    <td align="center">
      <img width="200" alt="Detail Data Siswa" src="https://github.com/user-attachments/assets/5e51789e-10ef-4e33-ad6c-2c1dad6e140c" />
    </td>
    <td align="center">
      <img width="200" alt="Edit Data Siswa" src="https://github.com/user-attachments/assets/cd0aca01-8e8a-4d59-8c4f-20bfbbccd673" />
    </td>
    <td align="center">
      <img width="200" alt="Hasil Perubahan Data" src="https://github.com/user-attachments/assets/b7f30623-c4f3-4e9b-9dc5-12c99896c36e" />
    </td>
  </tr>
</table>

Alur melihat detail dan memperbarui data siswa yang tersimpan di Firestore:
- Menekan salah satu kartu siswa pada halaman utama untuk membuka **Detail Siswa**.
- Menekan tombol **Edit** (ikon pensil) untuk mengubah data pada form **Edit Siswa**, lalu menekan **Submit**.
- Perubahan data otomatis tersimpan ke **Firebase Cloud Firestore** dan langsung diperbarui pada daftar siswa.

---

### 3. Fitur Hapus Data Siswa

<table>
  <tr>
    <th align="center">Data Sebelum Dihapus</th>
    <th align="center">Detail Data Siswa</th>
    <th align="center">Konfirmasi Penghapusan Data</th>
    <th align="center">Hasil Penghapusan Data</th>
  </tr>
  <tr>
    <td align="center">
      <img width="200" alt="Data Sebelum Dihapus" src="https://github.com/user-attachments/assets/94b8198e-adbb-4143-af37-43ae9a11803a" />
    </td>
    <td align="center">
      <img width="200" alt="Detail Data Siswa" src="https://github.com/user-attachments/assets/51c81738-458f-495f-b370-a605e8e09280" />
    </td>
    <td align="center">
      <img width="200" alt="Konfirmasi Penghapusan Data" src="https://github.com/user-attachments/assets/f6d5c67a-29f7-465f-a564-ff6895f16683" />
    </td>
    <td align="center">
      <img width="200" alt="Hasil Penghapusan Data" src="https://github.com/user-attachments/assets/95c92a4b-a9c4-4222-a109-2fb31500f9b1" />
    </td>
  </tr>
</table>

Alur penghapusan data siswa secara *realtime*:
- Membuka halaman **Detail Siswa** dari data yang ingin dihapus lalu menekan tombol **Hapus**.
- Muncul dialog konfirmasi **Perhatian** untuk memastikan penghapusan data (`Tidak` / `Ya`).
- Setelah memilih **Ya**, data terhapus dari **Firebase Cloud Firestore** dan halaman kembali ke **Home Screen** dengan daftar terbaru.
