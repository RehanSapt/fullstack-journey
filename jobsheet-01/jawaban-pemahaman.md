Jawaban Pemahaman :

1. Git adalah sistem version control yang digunakan untuk mencatat setiap perubahan pada kode atau file proyek di komputer lokal.
   GitHub adalah platform online yang digunakan untuk menyimpan repository Git, berbagi kode, dan bekerja sama dengan developer lain.
2. Working Directory: Tempat kamu mengerjakan proyek.
   Staging Area: Tempat memilih perubahan mana yang ingin disimpan.
   Repository: Tempat menyimpan catatan perubahan secara permanen dalam riwayat Git.
3. git add Memasukkan perubahan ke Staging Area.
   git commit Menyimpan perubahan dari Staging Area ke Repository.
   Mengapa tidak langsung commit?
   Karena Git memberikan kesempatan kepada developer untuk memilih perubahan mana yang ingin disimpan.
4. Jika berpindah dari branch catatan-terminal ke main sebelum melakukan merge, perubahan yang sudah di-commit pada branch tersebut tidak akan otomatis masuk ke branch main. Karena setiap branch memiliki riwayat commit masing-masing. Perubahan baru akan digabungkan ke branch lain jika dilakukan proses merge.
5. Keduanya dimasukkan ke .gitignore karena alasan keamanan dan efisiensi penyimpanan repository.
   A. File .env

File .env biasanya berisi informasi konfigurasi rahasia, seperti:

- Password database.
- API Key.
- Database URL.
- Secret Key.
  Jika file ini diunggah ke GitHub secara publik, orang lain berpotensi mendapatkan akses ke informasi rahasia tersebut.

B. Folder node_modules

Folder node_modules berisi kumpulan library atau package yang dibutuhkan oleh proyek Node.js.

Alasan tidak perlu mengunggahnya:

- Ukuran folder biasanya sangat besar.
- Isinya bisa diunduh kembali menggunakan npm install.
- Package yang dibutuhkan sudah tercatat dalam package.json dan biasanya dikunci versinya melalui package-lock.json.

6. git push Mengirim commit dari komputer lokal ke GitHub.
   git pull Mengambil dan menggabungkan perubahan terbaru dari GitHub ke komputer lokal.
   git clone Mengunduh salinan repository dari GitHub ke komputer lokal untuk pertama kali.
7. Contoh commit yang benar:

- feat: Menambahkan halaman login.
  Alasan: Pesan menjelaskan perubahan secara spesifik, yaitu penambahan halaman login.
- fix: Memperbaiki bug pada fitur registrasi.
  Alasan: Pesan menjelaskan bagian yang diperbaiki dan tujuan perubahan.
  Contoh commit yang salah:
- Update.
  Alasan: Pesan terlalu umum dan tidak menjelaskan perubahan yang dilakukan.
- Fix.
  Alasan: Pesan tidak menjelaskan masalah apa yang diperbaiki.
