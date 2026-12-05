# P11

### Jawaban Eksperimen
1. Muncul pesan: Koneksi gagal: Communications link failure
2. Terjadi IllegalStateException dengan pesan "File config.properties tidak ditemukan.
   Salin config.example.properties menjadi config.properties."
   yang dilempar dari method bacaKonfigurasi() di kelas KoneksiDatabase.
3. Perintah INSERT ditolak dengan pesan error Exception in thread "main"
   java.sql.SQLIntegrityConstraintViolationException: Duplicate entry 'PBO-001'
   for key 'buku.kode', karena kode "PBO-001" sudah terpakai oleh buku lain di tabel.
   Constraint yang bekerja di sini adalah UNIQUE pada kolom kode.
4. Muncul pesan: Exception in thread "main" java.sql.SQLException: No value specified for parameter 1.
