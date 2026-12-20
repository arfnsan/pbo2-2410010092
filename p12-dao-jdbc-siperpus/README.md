# P10

### Jawaban Praktikum 6
1. Di AplikasiBuku, ganti BukuDaoMemori.denganContoh() menjadi new BukuDaoMemori(). Apa yang tampil saat aplikasi dibuka, 
dan kelas mana saja yang perlu diubah?
2. Tambahkan buku berkode PBO-001. Perhatikan isi dialog yang muncul kembali setelah pesan kesalahan.
3. Coba pindahkan pemanggilan dao.hapus ke dalam PanelBuku. Kelas apa yang sekarang harus diimpor oleh PanelBuku, 
dan mengapa hal ini melanggar pola MVC?
4. Tambahkan method List<Buku> stokHabis(); pada interface BukuDao. Kelas mana yang langsung gagal dikompilasi, dan mengapa?
5. Di tab Design PanelBuku, tambahkan tombol Cetak ke tombolPanel tanpa membuat event. 
Kelas mana yang perlu diubah agar tombol itu melakukan sesuatu, dan mengapa bukan PanelBuku?

Jawaban :
1. Isi data table menjadi kosong dan kelas yang perlu dirumah hanya satu baris di AplikasiBuku itu saja.
2. Terdapat pesan dialog "Kode PBO-001 sudah dipakai buku lain". karena di table memang terdapat buku berkode itu. Lalu Ketika klik tombol oke, program akan mengulang menampilkan tampilan DaialogBuku agar user bisa memperbaikinya Kembali.
3. PanelBuku harus mengimpor BukuDao. Ini melanggar MVC karena view jadi ikut mengurus penyimpanan data, padahal tugasnya hanya menampilkan. Kalau penyimpanan diganti, view nya harus ikut diubah.
4. Terlihat di output, terdapat pesan error kalau kelas BukuDaoMemori gagal dikompilasi. Karena kelas yang implements interface itu wajib mengimplementasikan semua methodnya.
5. Kelas yang perlu diubah adalah BukuController yang memasang listener dan menjalankan aksinya. PanelBuku hanya perlu getter untuk tombolnya. Karena logika aksi adalah tugas controller.

Deklarasi penggunaan AI :
Saya menggunakan Claude AI untuk Guided Learning 
