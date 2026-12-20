# P12

### Jawaban Eksperimen
1. Tambahkan satu buku, tutup aplikasi, lalu jalankan lagi. Bandingkan dengan perilaku aplikasi Pertemuan 10
2. Pilih buku PBO-001 lalu klik Hapus. Mengapa penghapusan ditolak, dan dari mana pesan tersebut berasal?
3. Klik Stop di Laragon, lalu klik tombol Cari. Pesan apa yang muncul? Jalankan kembali MySQL setelahnya.
4. Di HeidiSQL, jalankan UPDATE buku SET judul = 'Pro Git Edisi 2' WHERE kode = 'GIT-001',
lalu klik Cari di aplikasi. Mengapa tabel langsung berubah?
5. Ganti kembali new BukuDaoJdbc() menjadi BukuDaoMemori.denganContoh(). Apakah aplikasi masih
berjalan saat MySQL mati?

Jawaban :
1. Buku yang baru ditambah tetap ada karena tersimpan di MySQL. Kalau di P10 datanya cuma di memori, jadi hilang pas aplikasi ditutup.
2. Ditolak karena masih dipakai di tabel peminjaman (foreign key). Pesannya dibungkus jadi DataAksesException di BukuDaoJdbc.hapus, lalu dimunculkan ke layar lewat BukuController.jalankan.
3. Muncul pesan gagal baca data buku beserta detail koneksinya, tapi aplikasi tidak mati. Setelah itu nyalakan lagi MySQL.
4. Tabel ikut berubah karena tombol Cari memanggil ulang data langsung dari MySQL, bukan dari simpanan lama di memori.
5. Masih jalan, karena datanya ambil dari memori dan tidak membuka koneksi database.

Deklarasi penggunaan AI :
Saya menggunakan Gemini AI untuk Guided Learning dan bertanya tentang peletakkan foldernya.
