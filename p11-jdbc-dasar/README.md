# P11

### Eksperimen
1. Klik Stop di Laragon, lalu jalankan UjiKoneksi. Pesan apa yang muncul?
2. Ganti nama config.properties menjadi config.txt, lalu jalankan UjiKoneksi. Exception apa yang terjadi
dan dari method mana?
3. Di CrudBukuKonsol, ubah kode PBO-101 menjadi PBO-001. Mengapa INSERT ditolak? Constraint apa yang
bekerja?
4. Di method cariJudul, apa yang terjadi jika baris ps.setString(1, "%" + kata + "%") dihapus?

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

### Tangkapan layar keluaran CrudAnggotaKonsol.
<img width="959" height="539" alt="Screenshot 2026-12-06 171803" src="https://github.com/user-attachments/assets/739db38a-a74c-4cb4-926b-5854c45dc9cf" />

### Semua method wajib memakai PreparedStatement dan try-with-resources. Coba juga menghapus anggota 2410010001. Jelaskan mengapa MySQL menolaknya?
Jawab: MySQL menolak penghapusan tersebut karena anggota dengan NPM 2410010001 masih tercatat dalam riwayat transaksi di tabel peminjaman

### Deklarasi penggunaan AI :
Saya menggunakan Gemini AI dengan metode belajar Guided Learning dan untuk membantu menjawab soal praktikum 2 & 3.
