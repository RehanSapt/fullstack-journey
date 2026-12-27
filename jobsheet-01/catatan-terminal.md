# ISTILAH GIT

1. cd: Digunakan untuk berpindah dari satu folder ke folder lainnya. cd .. digunakan untuk kembali satu folder sebelumnya.
   Contoh :
   cd Documents
   cd ..
   cd "Belajar Java"
2. pwd: Digunakan untuk mengetahui lokasi folder yang sedang dibuka di terminal.
   Contoh :
   pwd
3. ls: Digunakan untuk menampilkan daftar file dan folder yang ada di direktori saat ini.
   Contoh :
   ls
4. mkdir: Digunakan untuk membuat folder baru.
   Contoh :
   mkdir belajar-git
5. New-Item: Digunakan untuk membuat file baru melalui PowerShell.
   Contoh :
   New-Item index.html
6. cp, mv, rm: untuk menyalin, memindah atau mengganti nama, menghapus.
   Contoh :
   cp index.html backup.html
   mv index.html halaman.html
   mv halaman.html Documents/
   rm backup.html
7. cat nama: Digunakan untuk membaca isi suatu file langsung melalui terminal.
   contoh :
   cat README.md
8. git init: Digunakan untuk mengubah folder proyek menjadi repository Git agar setiap perubahan bisa dilacak.
   Contoh :
   git init
9. git status: Digunakan untuk mengetahui apakah ada file baru, file yang berubah, atau perubahan yang belum di-commit.
   Contoh :
   git status
10. git add: Digunakan untuk memilih perubahan yang akan disimpan ke dalam commit.
    Contoh :
    git add ./git add README.md
11. git commit -m: Digunakan untuk menyimpan perubahan yang sudah berada di Staging Area ke dalam riwayat repository.
    Contoh :
    git commit -m "docs: Menambahkan halaman utama"
12. git log --oneline: Digunakan untuk melihat daftar riwayat commit dalam bentuk singkat.
    Contoh :
    git log --oneline
13. git diff: Digunakan untuk membandingkan perubahan file yang belum dimasukkan ke Staging Area dengan versi sebelumnya.
    Contoh :
    git diff
14. git switch -c: Digunakan untuk membuat cabang baru sekaligus langsung berpindah ke cabang tersebut.
    Contoh :
    git switch -c fitur-login
15. git marge: Digunakan untuk menggabungkan perubahan dari satu branch ke branch yang sedang aktif.
    Contoh :
    git switch main
    git merge fitur-login
16. git branch -d: Digunakan untuk menghapus branch lokal yang sudah tidak diperlukan.
    Contoh :
    git branch -d fitur-login
17. git remote add origin link & git remote -v: Digunakan untuk menghubungkan repository lokal dengan repository yang berada di GitHub.
    Contoh :
    git remote add origin https://github.com/username/belajar-git.git
18. git push -u origin main: Digunakan untuk mengirim commit dari branch lokal ke repository GitHub.
    Contoh :
    git push -u origin main
19. git pull: Digunakan untuk mengambil perubahan terbaru dari repository GitHub sekaligus menggabungkannya ke branch lokal yang sedang aktif.
    Contoh :
    git pull origin main
20. git clone: Digunakan untuk menyalin repository GitHub ke komputer lokal, termasuk riwayat commit-nya.
    Contoh :
    git clone https://github.com/username/belajar-git.git
