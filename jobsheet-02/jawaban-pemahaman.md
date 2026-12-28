1. Apa itu HTML? Mengapa HTML disebut bahasa markup dan bukan bahasa pemrograman?
   HTML (HyperText Markup Language) adalah bahasa yang digunakan untuk membuat struktur sebuah halaman website.

HTML disebut bahasa markup karena berfungsi untuk mengatur dan memberikan tanda pada konten website, seperti judul, paragraf, gambar, dan tautan. HTML bukan bahasa pemrograman karena tidak memiliki logika pemrograman seperti percabangan dan perulangan.

2. Apa perbedaan isi <head> dan <body>? Apa yang terjadi pada tab browser jika <title> dihapus?

<head> berisi informasi tentang halaman website yang tidak ditampilkan langsung sebagai konten utama, seperti judul halaman, metadata, dan link CSS.

<body> berisi seluruh konten yang ditampilkan kepada pengunjung, seperti teks, gambar, tabel, dan tombol.

Jika <title> dihapus, browser biasanya akan menampilkan nama file atau alamat halaman sebagai pengganti judul pada tab browser.

3. Jelaskan perbedaan alamat relatif dan alamat absolut pada href atau src. Mengapa gambar milik proyek harus memakai alamat relatif?
   Alamat relatif adalah alamat file berdasarkan lokasi file HTML saat ini. Contoh: images/foto.jpg.

Alamat absolut adalah alamat lengkap yang menunjukkan lokasi suatu file atau halaman, biasanya menggunakan URL. Contoh: https://example.com/images/foto.jpg.

Gambar milik proyek sebaiknya menggunakan alamat relatif agar tetap bisa ditemukan ketika seluruh folder proyek dipindahkan ke komputer lain atau diunggah ke hosting.

4. Mengapa atribut alt pada gambar penting? Tuliskan satu contoh alt yang baik dan satu yang buruk untuk foto Anda.
   Atribut alt digunakan untuk memberikan deskripsi teks pada gambar jika gambar gagal dimuat. Atribut ini juga membantu pengguna tunanetra memahami gambar melalui screen reader.

- Contoh baik: alt="Foto Rehan sedang menggunakan laptop di meja belajar"
- Contoh buruk: alt="Foto"
  Alasannya, contoh yang baik menjelaskan isi gambar secara spesifik, sedangkan contoh buruk terlalu umum.

5. Kapan memakai <ul> dan kapan memakai <ol>? Berikan satu contoh nyata untuk masing-masing dari kehidupan sehari-hari.
<ul> (Unordered List) digunakan untuk membuat daftar yang tidak memiliki urutan tertentu.

Contoh: Daftar belanja.

- Beras
- Telur
- Minyak goreng
<ol> (Ordered List) digunakan untuk membuat daftar yang memiliki urutan atau tahapan.

Contoh: Cara membuat mi instan.

1. Rebus air.
2. Masukkan mi.
3. Tambahkan bumbu.
4. Sajikan.

Atau contoh lain seperti Teks Prosedur

6. Mengapa tabel tidak boleh dipakai untuk mengatur tata letak halaman? Apa fungsi <th> dan <thead>?
   Tabel tidak boleh digunakan untuk mengatur tata letak halaman karena tabel dibuat khusus untuk menyajikan data dalam bentuk baris dan kolom. Penggunaan tabel untuk layout membuat struktur HTML kurang rapi, sulit disesuaikan dengan berbagai ukuran layar, dan kurang baik dari sisi aksesibilitas.

Fungsi:

- <th> digunakan untuk membuat sel judul atau kepala kolom pada tabel.
- <thead> digunakan untuk mengelompokkan bagian kepala tabel.

7. Bagaimana <label> dan <input> dihubungkan? Apa manfaatnya, dan apa bedanya atribut id dengan name pada isian formulir?
   <label> dan <input> dihubungkan menggunakan atribut for pada label yang nilainya sama dengan atribut id pada input.

Contoh:
<label for="nama">Nama:</label>
<input type="text" id="nama" name="nama">

Manfaatnya adalah pengguna dapat mengklik tulisan label untuk mengaktifkan atau memfokuskan kolom input.

Perbedaan:

- id digunakan sebagai identitas unik elemen HTML.
- name digunakan sebagai nama data yang dikirim ketika formulir disubmit.

8. Apa bedanya <div> dengan <section> atau <article>? Sebutkan tiga alasan HTML semantik penting.
<div> adalah elemen umum yang digunakan untuk mengelompokkan elemen HTML tanpa memberikan makna khusus.

<section> digunakan untuk mengelompokkan konten berdasarkan tema atau bagian tertentu.

<article> digunakan untuk konten mandiri yang dapat berdiri sendiri, seperti artikel berita atau postingan blog.

Tiga alasan HTML semantik penting:

1. Memudahkan mesin pencari memahami struktur dan isi website (SEO).
2. Membantu pengguna disabilitas memahami halaman melalui teknologi pembaca layar.
3. Membuat kode HTML lebih terstruktur, rapi, dan mudah dipahami developer lain.
