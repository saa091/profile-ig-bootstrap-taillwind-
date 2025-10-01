## struktur file
📦bootstrap
 ┣ 📂assets
 ┃ ┣ 📂css
 ┃ ┃ ┗ 📜costum.css
 ┃ ┗ 📂img
 ┃ ┃ ┣ 📜bird.jpeg
 ┃ ┃ ┣ 📜birthday.jpeg
 ┃ ┃ ┣ 📜cat.jpeg
 ┃ ┃ ┣ 📜dcofe.jpeg
 ┃ ┃ ┣ 📜fun.jpeg
 ┃ ┃ ┣ 📜kerang.jpeg
 ┃ ┃ ┣ 📜pantai.jpeg
 ┃ ┃ ┣ 📜reading.jpeg
 ┃ ┃ ┣ 📜sasa luqman.jpeg
 ┃ ┃ ┣ 📜sasa w elak.jpeg
 ┃ ┃ ┣ 📜sasa.jpeg
 ┃ ┃ ┣ 📜sasa2.jpeg
 ┃ ┃ ┗ 📜they.jpeg
 ┣ 📜index.html
 ┗ 📜README.md

### Dependensi 
Project ini tuh full pake HTML + CSS + Bootstrap 5.
Nah ini ada eberapa tools pendukung yaitu :
- Bootstrap 5.3 (CDN) → buat sistem grid, layout responsif, dan styling komponen
- Font Awesome 6 (CDN) → buat ikon (home, like, message, dll)
- Custom CSS (assets/css/costum.css) → buat nyamain style biar vibes nya Instagram

### Cara menjalankan
- Download/clone folder project
- Pastikan folder assets/ (isi css & img) ada di tempatnya
- Klik index.html → langsung kebuka di browser
- Udah bisa jalan, tampilan otomatis responsif di HP atapun laptop

### Build/Run
Website ini tuh modelnya statis, jadi nggak ribet harus build atau kompilasi segala macem. Tinggal buka aja, langsung jalan tanpa proses aneh-aneh.

### 1. Mengapa memilih konfigurasi col- tertentu untuk tiap breakpoint?
Karena setiap ukuran layar butuh tata letak berbeda agar tetap nyaman dilihat:
- col-12 → di layar kecil (hp) foto/postingan ditampilkan 1 kolom penuh biar jelas
- col-sm-6 → di layar menengah (tablet) jadi 2 kolom agar lebih efisien
- col-md-4 → di layar besar (laptop) jadi 3 kolom
- col-lg-3 → di layar lebar (desktop) bisa 4 kolom
Nah intinya tuh biar tampilannya tetep rapi & enak dilihat di semua ukuran layar

### 2. Bagaimana memastikan tombol Follow/Edit Profile tetap mudah dijangkau di mobile?
Tombol kayak Follow atau Edit Profile sengaja dibikin biar tetep gampang dipencet di HP. Caranya pake fitur order dari Bootstrap biar posisi tombolnya pas kalau dibuka di layar kecil. Ukuran tombolnya juga dibikin agak gede dengan padding, jadi jempol nggak susah buat neken. Terus antar tombol dikasih jarak pake margin, biar nggak mepet-mepet dan keliatan lebih enak dipakai.

### 3. Jika postingan bertambah jadi 50, apa potensi masalah dan solusinya?
Potensi masalah:
- Halaman jadi panjang, berat saat scroll.
- Loading gambar bisa lama.
- Grid bisa terlihat monoton tanpa pagination/infinite scroll.

Solusi:
- Gunakan grid Bootstrap yang fleksibel (sudah dipakai, jadi meski 50+ postingan, layout tetap rapi).
- Bisa tambahkan lazy loading gambar (loading="lazy") agar performa lebih baik.
- Bisa implementasi pagination atau infinite scroll jika postingan sangat banyak.
