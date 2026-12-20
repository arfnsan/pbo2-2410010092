# P13

### Eksperimen
1. Ubah DENDA_PER_HARI menjadi 2000.
2. Pada hitungDenda, ganti Math.max(0, hariTerlambat) * DENDA_PER_HARI menjadi hariTerlambat * DENDA_PER_HARI.
3. Pada kembalikan, jadikan pemeriksaan sudahKembali() sebagai komentar.
4. Hapus anotasi @BeforeEach pada PeminjamanServiceTest.

Jawaban :
1. DENDA_PER_HARI jadi 2000: 3 test gagal (kembaliTerlambatDikenaiDenda dan 2 kasus hitungDendaSesuaiHariTerlambat).
   Pesan: expected 3000 but was 6000. Artinya tarif denda berubah dan test langsung mendeteksinya.
2. Math.max dihapus: 1 test gagal (hitungDendaSesuaiHariTerlambat kasus -2 hari).
   Pesan: expected 0 but was -2000. Artinya buku yang dikembalikan lebih awal kena denda negatif.
3. Pemeriksaan sudahKembali() dikomentari: 1 test gagal (kembalikanDuaKaliDitolak).
   Pesan: Expected AturanPeminjamanException to be thrown, but nothing was thrown. Artinya buku bisa dikembalikan dua kali dan stok bertambah ganda.
4. @BeforeEach dihapus: 8 test error, 4 test denda tetap lulus. Pesan: NullPointerException.
   Artinya data tidak disiapkan sehingga service bernilai null.

### Test Results yang menunjukkan 33 test lulus.
<img width="959" height="539" alt="Screenshot 2026-12-20 151255" src="https://github.com/user-attachments/assets/442cbe83-8408-47c0-8dc4-b368f150f289" />

### Deklarasi AI
Saya menggunakan Claude untuk membantu saya pada langkah Test Packages dan pembelajaran secara Guided Learning.
