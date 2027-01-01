1. Sebutkan tiga cara menambahkan CSS ke HTML. Mengapa cara eksternal dipilih di dunia kerja?
   Tiga cara menambahkan CSS ke HTML:

- Inline CSS: Menambahkan CSS langsung pada atribut style di elemen HTML.
- Internal CSS: Menambahkan CSS menggunakan tag <style> di dalam bagian <head>.
- External CSS: Menambahkan CSS melalui file terpisah dengan ekstensi .css, kemudian menghubungkannya ke HTML menggunakan tag <link>.
Contoh External CSS:
<link rel="stylesheet" href="style.css">

External CSS lebih sering digunakan di dunia kerja karena kode HTML dan CSS terpisah, lebih mudah dikelola, dapat digunakan oleh banyak halaman, dan membuat kode lebih rapi.

2. Gambarkan bagian-bagian sebuah aturan CSS (selector, deklarasi, property, value) dengan satu contoh dari style.css Anda.
   Aturan CSS terdiri dari empat bagian:

Contoh:
h2 {
font-size: 1.5rem;
}

Penjelasan:

- Selector: h2, menentukan elemen yang akan diberikan gaya.
- Deklarasi: font-size: 1.5rem;, perintah untuk mengatur tampilan.
- Property: font-size, menentukan bagian yang ingin diubah.
- Value: 1.5rem, menentukan nilai atau hasil yang diberikan.

3. Pada eksperimen specificity, warna apa yang menang, dan mengapa? Urutkan kekuatan selector elemen, class, id, dan inline style:

Warna yang menang adalah warna dari aturan CSS dengan tingkat specificity paling tinggi, selama tidak ada aturan lain seperti !important yang mengubah prioritas.

Urutan kekuatan selector dari yang paling rendah:

1. Selector elemen (p, h1)
2. Selector class (.judul)
3. Selector ID (#header)
4. Inline style (style="color: red;")
   Contoh:
   p {
   color: blue;
   }

.judul {
color: green;
}

#judul {
color: red;
}

Jika ketiga selector diterapkan pada elemen yang sama, warna merah menang karena selector ID memiliki specificity lebih tinggi.

4. Apa perbedaan class dan id, dan mengapa untuk tampilan lebih dianjurkan memakai class:

Class adalah atribut yang digunakan untuk memberikan identitas atau gaya pada beberapa elemen HTML sekaligus.
ID adalah atribut yang digunakan untuk memberikan identitas unik pada satu elemen HTML.

Contoh:

<p class="teks">Belajar HTML</p>
<p class="teks">Belajar CSS</p>

<h1 id="judul">Website Saya</h1>

Class lebih dianjurkan untuk mengatur tampilan karena dapat digunakan berulang kali pada banyak elemen, sehingga kode CSS lebih mudah digunakan kembali dan dikelola.

5. Sebutkan empat lapisan box model dari dalam ke luar. Apa bedanya margin dan padding? Hitung lebar total kotak (width 300px, padding 20px di setiap sisi, border 2px) pada content-box dan border-box:

Empat lapisan Box Model dari dalam ke luar:

1. Content: Bagian yang berisi teks, gambar, atau konten lainnya.
2. Padding: Jarak antara konten dengan border.
3. Border: Garis tepi yang mengelilingi elemen.
4. Margin: Jarak antara elemen dengan elemen lainnya.
   Perbedaan:

- Padding adalah jarak di dalam elemen.
- Margin adalah jarak di luar elemen.
  Perhitungan content-box:

Rumus:

Lebar total = width + padding kiri/kanan + border kiri/kanan

= 300 + 40 + 4

= 344px

Perhitungan border-box:

Pada border-box, ukuran width sudah mencakup content, padding, dan border.

= 300px

Contoh CSS:
.kotak {
width: 300px;
padding: 20px;
border: 2px solid black;
box-sizing: border-box;
}

6. Apa bedanya satuan px, em, rem, dan %? Mengapa rem dianjurkan untuk ukuran font?

- px: Satuan ukuran tetap dalam CSS yang tidak bergantung pada ukuran font induk.
- em: Satuan relatif terhadap ukuran font elemen induk (dalam banyak penggunaan).
- rem: Satuan relatif terhadap ukuran font elemen root (html).
- %: Satuan persentase yang nilainya bergantung pada ukuran atau properti elemen acuan.
  Contoh:
  html {
  font-size: 16px;
  }

h1 {
font-size: 2rem;
}

Ukuran font h1 menjadi 32px karena 2 × 16px.

rem dianjurkan untuk ukuran font karena lebih konsisten, mudah diatur secara menyeluruh, dan mendukung penyesuaian ukuran teks sesuai pengaturan pengguna.

7. Jelaskan perbedaan display block, inline, dan inline-block, dengan satu contoh elemen untuk masing-masing.
   Block: Elemen yang secara default menggunakan satu baris penuh dan dimulai pada baris baru:

Contoh: <div>, <p>, dan <h1>.

Inline: Elemen yang hanya menggunakan ruang sesuai isi kontennya dan tidak dimulai pada baris baru.

Contoh: <span>, <a>, dan <strong>.

Inline-block: Elemen yang tetap berada dalam satu baris seperti inline, tetapi dapat diatur ukuran width dan height seperti block.

Contoh:
.kotak {
display: inline-block;
width: 100px;
height: 100px;
}

8. Jelaskan perbedaan position relative, absolute, fixed, dan sticky. Mengapa .kartu pada percobaan Anda diberi position: relative?

- Relative: Menggeser posisi elemen dari posisi normalnya tanpa menghilangkan ruang awalnya.
- Absolute: Memposisikan elemen berdasarkan ancestor terdekat yang memiliki positioning selain static.
- Fixed: Memposisikan elemen berdasarkan viewport sehingga tetap berada di posisi tertentu saat halaman digulir.
- Sticky: Membuat elemen berperilaku seperti relative, kemudian menempel pada posisi tertentu ketika batas scroll tercapai.
  Contoh:
  .kartu {
  position: relative;
  }

.lencana {
position: absolute;
top: 10px;
right: 10px;
}

.kartu diberi position: relative agar menjadi acuan posisi bagi elemen .label yang menggunakan position: absolute.

9. Apa itu rasio kontras warna, berapa batas minimalnya untuk teks biasa, dan bagaimana cara memeriksanya?
   Rasio kontras warna adalah perbandingan tingkat kecerahan antara warna teks dengan warna latar belakang:

Rasio kontras penting agar tulisan mudah dibaca, termasuk oleh pengguna yang memiliki gangguan penglihatan.

Berdasarkan standar WCAG:

- Teks biasa: minimal 4.5:1.
- Teks besar: minimal 3:1.
  Cara memeriksanya:

1. Buka website WebAIM Contrast Checker.
2. Masukkan kode warna teks (Foreground).
3. Masukkan kode warna latar belakang (Background).
4. Periksa hasil rasio kontras yang ditampilkan.
   Website: https://webaim.org/resources/contrastchecker/
