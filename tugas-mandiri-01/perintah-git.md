1. git commit -m: Digunakan untuk menyimpan perubahan yang sudah berada di Staging Area ke dalam riwayat repository.
   Contoh :
   git commit -m "docs: Menambahkan halaman utama"
2. git log --oneline: Digunakan untuk melihat daftar riwayat commit dalam bentuk singkat.
   Contoh :
   git log --oneline
3. git diff: Digunakan untuk membandingkan perubahan file yang belum dimasukkan ke Staging Area dengan versi sebelumnya.
   Contoh :
   git diff
4. git switch -c: Digunakan untuk membuat cabang baru sekaligus langsung berpindah ke cabang tersebut.
   Contoh :
   git switch -c fitur-login
5. git marge: Digunakan untuk menggabungkan perubahan dari satu branch ke branch yang sedang aktif.
   Contoh :
   git switch main
   git merge fitur-login
6. git branch -d: Digunakan untuk menghapus branch lokal yang sudah tidak diperlukan.
   Contoh :
   git branch -d fitur-login
7. git remote add origin link & git remote -v: Digunakan untuk menghubungkan repository lokal dengan repository yang berada di GitHub.
   Contoh :
   git remote add origin https://github.com/username/belajar-git.git
8. git push -u origin main: Digunakan untuk mengirim commit dari branch lokal ke repository GitHub.
   Contoh :
   git push -u origin main
9. git pull: Digunakan untuk mengambil perubahan terbaru dari repository GitHub sekaligus menggabungkannya ke branch lokal yang sedang aktif.
   Contoh :
   git pull origin main
10. git clone: Digunakan untuk menyalin repository GitHub ke komputer lokal, termasuk riwayat commit-nya.
    Contoh :
    git clone https://github.com/username/belajar-git.git
