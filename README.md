# Arsip Accurant

Wiki lore pribadi untuk mencatat semua hal tentang dunia Accurant: folder berkode arsip, entri bergaya wiki, panel info, status, tag, tautan antarentri, riwayat catatan, dan segel kata sandi.

## Isi repo
- `index.html` — seluruh aplikasi (HTML, CSS, dan JavaScript dalam satu file).
- `assets/latar.jpg` — gambar latar untuk layar lebar.
- `assets/latar-hp.jpg` — potongan vertikal gambar latar untuk HP.
- `README.md` — catatan ini.

Buka `index.html` di browser, atau aktifkan GitHub Pages untuk repo ini supaya bisa dibuka dari mana saja.

## Cara pakai singkat
1. **Folder** = kategori (Karakter, Lokasi, Faksi, dll). Tekan "Buat struktur awal" atau "+ Folder".
2. **Entri** = satu halaman catatan. Klik folder, lalu "+ Entri di sini".
3. Isi judul, panel info, dan tulisan, lalu tekan **Simpan**. Untuk mengubah: buka entri, tekan **Sunting**.

### Format tulisan
- `== Judul Bagian ==` membuat subjudul
- `[[Nama Entri]]` menautkan entri lain (merah = belum ada, klik untuk membuat)
- `- teks` membuat daftar poin

## Riwayat catatan
- Setiap kali entri disimpan, versinya dicatat. Buka entri lalu tekan **Riwayat** untuk melihat semua versi, perbandingan baris per baris, dan isi lengkap tiap versi.
- Riwayat tidak bisa diedit atau dihapus satu per satu. **Pulihkan versi ini** membuat versi baru, jadi versi yang sekarang tetap tersimpan.
- Entri yang dihapus masuk **Sampah** lebih dulu, lengkap dengan riwayatnya. Dari Sampah bisa dipulihkan, atau dihapus selamanya dengan mengetik `HAPUS`.

## Segel folder (kunci kata sandi)
- Buka folder lalu tekan **Segel**. Isi kata sandi (minimal 4 karakter).
- Folder yang tersegel, beserta semua subfolder dan entri di dalamnya, tidak bisa dihapus, diganti nama, dipindah, ditambah isi, disunting, atau dipulihkan riwayatnya. Entri lain juga tidak bisa dipindah ke dalamnya.
- Centang **Sembunyikan juga isinya** agar isi folder tidak tampil di daftar, pencarian, maupun beranda sampai segel dibuka.
- **Buka segel** hanya berlaku untuk sesi itu. Segel menutup lagi saat halaman dimuat ulang, saat menekan **Kunci lagi**, atau setelah 15 menit tanpa aktivitas.
- Salah kata sandi 5 kali membuat percobaan berikutnya harus menunggu, makin lama makin panjang.
- Kata sandi disimpan sebagai hash PBKDF2-SHA256 dengan salt acak, bukan teks asli. Kata sandi **tidak bisa dipulihkan** kalau lupa.
- Segel ini melindungi lewat aplikasi. Orang yang bisa membuka penyimpanan browser atau database secara langsung tetap bisa melihat datanya, jadi jangan simpan rahasia sungguhan seperti kata sandi akun.

## Penyimpanan dan cadangan
- Data tersimpan di browser yang dipakai (localStorage, kunci `accurant-arsip-v1`). Bila aplikasi dijalankan di lingkungan yang menyediakan database akun, data tersinkron ke sana (koleksi `folders`, `entries`, dan `revisions`).
- **Cadangkan arsip** mengunduh semua data ke satu berkas JSON. Isi folder yang tersegel dan disembunyikan tidak ikut sampai segelnya dibuka.
- **Pulihkan dari cadangan** hanya menambahkan data yang belum ada. Data yang sudah ada tidak pernah ditimpa.

## Tema
Tampilan gelap bergaya gotik mengikuti gambar latar: kota tebing, katedral bermenara hijau tembaga, jembatan berobor, dan kabut. Ada kabut yang bergerak pelan dan bara api yang melayang; keduanya otomatis mati bila perangkat meminta gerakan dikurangi.

## Ide berikutnya
- Peta relasi antarkarakter.
- Linimasa sejarah Accurant.

## Prompt gambar latar (16:9)
Tambahkan `--ar 16:9` di Midjourney. Untuk versi HP, pakai 9:16 dan ganti `ultra wide` dengan `vertical composition`.

**Sci-fi**
```
Wide cinematic background for a video game called Accurant, vast futuristic city ruins at dusk, towering monolithic structures with glowing coral-orange lines, thin holographic grid in the sky, dark slate and deep charcoal tones, soft volumetric fog, atmospheric depth, minimal detail in the center for text overlay, no characters, no text, digital matte painting, 16:9 aspect ratio, ultra wide, 4K
```

**Fantasi**
```
Wide cinematic background for a fantasy video game called Accurant, ancient floating continents above a misty abyss, giant stone ruins carved with glowing ember-orange runes, dark stormy sky, cold blue shadows with warm orange highlights, epic scale, quiet empty space in the center for text overlay, no characters, no text, painterly concept art, 16:9 aspect ratio, 4K
```

**Arsip misterius**
```
Wide atmospheric background for a mysterious video game called Accurant, an endless dark archive hall with tall shelves fading into fog, floating fragments of maps and glowing symbols, single coral-orange light beam from above, dark charcoal palette, cinematic lighting, calm center area for website text, no characters, no text, 16:9 aspect ratio, high detail, 4K
```
