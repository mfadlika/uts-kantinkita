# Acceptance Criteria

## Issue: Kasir dapat mencatat transaksi

- Kasir dapat menambahkan satu atau lebih menu yang tersedia beserta kuantitasnya.
- Sistem menampilkan subtotal setiap item dan total transaksi sebelum transaksi disimpan.
- Transaksi yang tersimpan memiliki waktu, daftar item, kuantitas, dan total yang dapat ditinjau kembali.
- Kuantitas nol atau negatif dan menu yang tidak tersedia ditolak dengan pesan yang jelas.

## Issue: Mahasiswa dapat membuat preorder

- Mahasiswa dapat memilih minimal satu menu yang tersedia dan jumlah untuk setiap menu.
- Mahasiswa harus memilih waktu pengambilan yang masih tersedia sebelum mengirim preorder.
- Sistem menampilkan ringkasan item, total, dan waktu pengambilan sebelum pesanan dikonfirmasi.
- Jika stok berubah menjadi habis sebelum konfirmasi, sistem menolak item tersebut dan memberi tahu mahasiswa.

## Issue: Pemilik stan dapat memperbarui stok

- Pemilik stan yang berwenang dapat menyimpan jumlah stok berupa bilangan bulat nol atau lebih untuk menu miliknya.
- Sistem menampilkan stok terbaru setelah perubahan berhasil disimpan.
- Stok nol menandai menu habis dan pesanan baru untuk menu itu ditolak.
- Nilai stok negatif atau masukan bukan bilangan bulat ditolak tanpa mengubah stok sebelumnya.

## Issue: Pengelola dapat melihat laporan penjualan harian

- Pengelola dapat memilih tanggal dan melihat transaksi yang masuk pada tanggal tersebut.
- Ringkasan menampilkan jumlah transaksi dan total nilai penjualan.
- Total ringkasan sama dengan penjumlahan transaksi yang ditampilkan.
- Pengguna tanpa peran pengelola tidak dapat membuka laporan.
