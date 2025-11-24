# MODUL PRAKTIKUM MOBILE PROGRAMMING
## Integrasi Flutter & Firebase (Project Based)
## Live Notes

### Nama: Yossy Fira Rosdiana
### NIM: 362458302022
### Kelas: TRPL 2B

## Tugas Praktikum (Challenge)
Untuk memvalidasi pemahaman Anda, kerjakan tantangan berikut di sisa waktu praktikum:
1. Update Feature: Tambahkan fitur edit. Ketika ListTile ditekan (onTap), munculkan formulir yang sudah terisi data lama, dan update data tersebut di Firebase menggunakan perintah .update().

  <img width="1202" height="144" alt="image" src="https://github.com/user-attachments/assets/4759b2cc-373e-4267-bdff-cad2836c34f9" />
  
  Penjelasan: Kode ini digunakan untuk menangani event ketika pengguna menekan salah satu ListTile yang menampilkan catatan. Fungsi _showForm dipanggil dengan parameter document, yang berisi data catatan
  yang dipilih. Tujuannya adalah agar form input dapat terbuka untuk mengedit catatan tersebut. Dengan kata lain, menekan ListTile akan memicu form yang sudah terisi dengan data lama sehingga pengguna
  bisa melakukan perubahan.

  <img width="1058" height="54" alt="image" src="https://github.com/user-attachments/assets/77fbba0b-531e-4844-a92d-908cffa8310b" />
  
  Penjelasan: Fungsi ini bertugas menampilkan form input catatan, baik untuk menambah catatan baru maupun mengedit catatan lama. Parameter opsional doc digunakan untuk menandai apakah form akan diisi
  dengan data lama atau kosong. Jika doc tidak diberikan (null), form akan kosong untuk menambah catatan baru. Fungsi ini juga menangani layout form menggunakan showModalBottomSheet agar tampil sebagai   panel bawah layar.

  <img width="1224" height="314" alt="image" src="https://github.com/user-attachments/assets/9c8c83e5-fcbf-42a6-8a19-e96dadf91da4" />

  Penjelasan: Blok kode ini memastikan bahwa ketika pengguna ingin mengedit catatan lama, form akan otomatis terisi dengan judul dan isi catatan yang sudah ada. Sebaliknya, jika doc null, artinya form    digunakan untuk menambah catatan baru, sehingga semua field dikosongkan. Mekanisme ini membuat pengalaman pengguna lebih intuitif dan memudahkan proses edit data.

  <img width="1232" height="742" alt="image" src="https://github.com/user-attachments/assets/30c54001-f98e-408a-a3e8-3350666cfc80" />

  Penjelasan: Bagian ini menangani aksi ketika tombol “Simpan Catatan” ditekan. Jika doc null, maka catatan baru akan ditambahkan ke Firestore menggunakan perintah .add(). Jika doc tidak null, berarti
  pengguna sedang mengedit catatan lama, sehingga data di Firestore diperbarui menggunakan perintah .update(). Setelah penyimpanan atau pembaruan berhasil, form akan dibersihkan dan ditutup, memastikan
  bahwa aplikasi selalu siap untuk catatan berikutnya dan data langsung tersinkronisasi ke semua device.
  
2. Testing: Jalankan aplikasi di 2 device berbeda (Emulator HP Fisik atau 2 Emulator). Buktikan bahwa data tersinkronisasi secara otomatis.
   Hasil:

   * Tampilan Awal Aplikasi (Belum Ada Catatan)
   
   ![WhatsApp Image 2025-11-24 at 16 28 52_050d36ea](https://github.com/user-attachments/assets/b6b00c8d-9888-4f0d-bd85-45e041e0c7d6)

   Menunjukkan halaman utama ketika belum ada data catatan yang tersimpan.

   * Tampilan Form Tambah Catatan (Modal Bottom Sheet)

   ![WhatsApp Image 2025-11-24 at 16 28 52_4cea2d06](https://github.com/user-attachments/assets/bfb0bed9-d710-4d64-8d44-24af88c2e203)

   Form untuk menambahkan judul dan isi catatan baru.

   * Tampilan Daftar Catatan Setelah Menambah Catatan
    
   ![WhatsApp Image 2025-11-24 at 16 28 52_02a509d7](https://github.com/user-attachments/assets/b358310a-5e87-4e4e-b929-bf893b510e30)

   Menampilkan catatan yang sudah berhasil disimpan ke Firebase, lengkap dengan tombol hapus.

   * Tampilan Form Edit Catatan

   ![WhatsApp Image 2025-11-24 at 16 28 53_4d3096ec](https://github.com/user-attachments/assets/5d0f8257-3754-4b7b-a792-c459498d6fe0)

   Form yang terbuka ketika pengguna menekan card catatan untuk mengedit isi catatan.

   * Tampilan Data Catatan pada Firebase Firestore

   ![WhatsApp Image 2025-11-24 at 16 27 49_ce62d552](https://github.com/user-attachments/assets/f3a8e251-40bd-47b7-9180-16a218530483)

   Menampilkan struktur koleksi notes, dokumen catatan, serta field seperti title, content, dan timestamp yang berhasil tersimpan secara real-time.

