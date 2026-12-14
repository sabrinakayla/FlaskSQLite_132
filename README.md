Penjelasan Struktur:

1. `app.py` File ini isinya logika utama server Python Flask sekaligus penghubung ke database SQLite (`books.db`).

- `connect_db()` & `init_db()`: Fungsi buat nyambungin aplikasi ke file database `books.db` sekaligus otomatis bikin tabel `books` (kolom `id`, `judul`, `penulis`) pas program pertama kali dijalankan.
- `@app.route("/")`: Rute halaman utama (Read) buat ngambil semua data buku dari database terus nampilinnya ke `index.html`.
- `@app.route("/add", methods=["GET", "POST"])`: Rute buat nambah data buku baru (Create) lewat form di `add.html` dan nyimpennya ke database.
- `@app.route("/edit/<int:id>", methods=["GET", "POST"])`: Rute buat ngubah data judul atau penulis buku berdasarkan `id` tertentu (Update) lewat `edit.html`.
- `@app.route("/delete/<int:id>")`: Rute buat ngehapus data buku berdasarkan `id` dari database (Delete), lalu otomatis balik ke halaman utama.
- `app.run(host="0.0.0.0", port=6001, debug=True)`: Perintah buat ngejalanin server Flask di port `6001` supaya bisa diakses dari browser lokal maupun jaringan yang sama.

2. `templates/` Folder ini berisi file-file HTML buat tampilan antarmuka web yang dirender oleh Flask.

- `index.html`: Halaman utama yang nampilin daftar semua buku dalam bentuk kartu (*card*), jumlah total buku, serta tombol navigasi buat tambah, edit, dan hapus buku.
- `add.html`: Halaman berisi form input judul dan penulis untuk menambahkan koleksi buku baru ke database.
- `edit.html`: Halaman berisi form yang sudah terisi data buku sebelumnya supaya user bisa mengubah judul atau penulis dengan mudah.

3. `static/style.css` File ini mengatur seluruh desain dan tampilan halaman web biar rapi dan estetik.

- Mengatur latar belakang berpola pastel pink, tampilan wadah utama (*container*), kartu daftar buku (*card grid*), form input, serta efek hover pada tombol aksi.

4. `books.db` File database SQLite yang otomatis terbentuk saat `app.py` dijalankan pertama kali untuk menyimpan seluruh data buku secara permanen.