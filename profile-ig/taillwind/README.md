### Penjelasan Desain
Header
- Avatar: Pada kode, avatar memiliki kelas w-28 h-28 rounded-full object-cover border, yang berfungsi untuk menjaga bentuk lingkaran (karena rounded-full), menjaga ketajaman gambar (karena object-cover), dan memberikan border putih di sekelilingnya.
- Identitas: Nama profil (catiezbrry_) disertakan dengan tombol action untuk Follow. Tombol Follow berfungsi dengan checkbox tersembunyi (follow-checkbox) untuk mengubah status menjadi Following atau Follow. Tombol pengaturan (gear icon) ada di kanan untuk aksi lebih lanjut, sesuai dengan hierarki visual left to right.
- Statistik: Penggunaan grid grid-cols-3 gap-4 menata statistik jumlah posts, followers, dan following secara horizontal, dengan jarak antar elemen menggunakan gap-6 agar mudah dipindai.
- Bio: Teks bio yang singkat disusun dengan ukuran teks text-sm untuk menjaga agar tidak mengalihkan perhatian dari elemen utama, seperti foto atau grid galeri.

Grid Galeri
- Grid responsif: Grid menggunakan kelas grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-1, yang memastikan kolom berubah jumlahnya tergantung pada ukuran layar (1 kolom di mobile, 2 di tablet, 3 di desktop, dan 4 di layar besar).
- Konsistensi rasio 1:1: Kelas aspect-square dan object-cover digunakan untuk menjaga gambar dalam rasio 1:1, agar gambar tidak terdistorsi saat ditampilkan dalam kotak persegi. Kelas ini memastikan foto tetap proporsional dan tidak mengubah ukuran saat ditampilkan.
- Prioritas konten visual: Gap kecil pada grid (gap-1) memberikan nuansa padat dan minimalis yang mirip dengan tampilan Instagram, tanpa terlalu memberi ruang kosong antar gambar.

Warna & Tipografi
- Latar belakang berwarna putih (bg-white) untuk memberi kesan bersih dan terang, sementara teks menggunakan warna abu-abu gelap (text-gray-900) agar tetap mudah dibaca dan memiliki kontras yang baik.
- Ukuran teks: Ukuran teks untuk nama profil menggunakan text-xl, sedangkan meta (seperti posts, followers, following) menggunakan text-sm untuk membantu menciptakan hierarki visual yang jelas.

Aksesibilitas & Semantik
- Setiap gambar memiliki atribut alt untuk memastikan bahwa gambar dapat diakses oleh pembaca layar bagi pengguna dengan gangguan penglihatan.
- Semua tombol diberi label deskriptif yang jelas, seperti untuk tombol follow (follow-btn dan following-btn), sehingga pengguna dapat memahami fungsi tombol tersebut dengan mudah.
- Struktur semantik: struktur HTML dibagi dengan menggunakan elemen semantik seperti <header>, <main>, dan <footer> untuk mempermudah pembaca layar dan meningkatkan SEO dasar.

### 1. Keputusan grid-cols/gap di tiap breakpoint - kenapa begitu?
Penggunaan grid-cols dan gap di tiap breakpoint dimaksudkan untuk menyesuaikan tampilan elemen-elemen dengan ukuran layar. Pada perangkat kecil seperti ponsel, grid akan tampil satu kolom, sedangkan pada layar besar seperti desktop, grid akan membentuk lebih banyak kolom untuk mengoptimalkan penggunaan ruang. Gap diatur untuk memberikan jarak antar elemen, memastikan tampilan tidak terlalu rapat.

### 2. Bagaimana memanfaatkan utility responsive Tailwind untuk memecahkan masalah layout di mobile?
Tailwind memungkinkan penggunaan kelas utility responsif yang dapat mengubah tampilan layout berdasarkan ukuran layar. Misalnya, dapat menggunakan kelas seperti sm:grid-cols-2, md:grid-cols-3, dan seterusnya untuk mengubah jumlah kolom berdasarkan lebar layar. Hal ini memastikan tampilan website tetap responsif di perangkat apapun, termasuk ponsel.

### 3. Jelaskan trade-off antara memakai banyak utility classes vs membuat component CSS sendiri.
- Utility classes: Keuntungannya adalah kecepatan pengembangan dan kontrol granular terhadap elemen tanpa harus menulis CSS kustom. Namun, kelemahannya adalah kode bisa menjadi panjang dan tidak terstruktur dengan baik jika terlalu banyak kelas utility yang digunakan.
- Component CSS: Keuntungannya adalah kode lebih terstruktur dan terorganisir dengan baik. Namun, kelemahannya adalah membutuhkan lebih banyak waktu untuk menulis dan memelihara kode. Jika tidak hati-hati, dapat mengarah pada penggunaan kode yang berulang.