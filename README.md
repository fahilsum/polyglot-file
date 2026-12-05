# Polyglot File Generator

Aplikasi web client-side untuk menggabungkan file media (gambar atau audio) dengan arsip ZIP menjadi satu file polyglot, sekaligus menyediakan fitur inspeksi struktur biner langsung di browser.

## Fitur

- **Pemrosesan Lokal (Client-Side):** Seluruh pembacaan header, penyesuaian offset, dan penggabungan file berjalan di memori browser menggunakan File dan Blob API tanpa mengunggah data ke server.
- **Validasi Format & Magic Bytes:** Memeriksa ekstensi serta signature biner awal file (JPEG, PNG, MP3, dan struktur EOCD pada ZIP).
- **Penyesuaian Offset ZIP (Offset Rebasing):** Secara otomatis menggeser nilai offset pada *Central Directory* dan *End of Central Directory* sebesar ukuran file host sehingga arsip tetap terbaca dengan baik oleh parser ZIP standar maupun parser yang ketat.
- **Pratinjau Tata Letak Biner:** Menampilkan rentang offset heksadesimal untuk bagian host, payload ZIP, dan ukuran akhir sebelum file diunduh.
- **Inspector Bawaan:** Memeriksa file polyglot yang sudah ada untuk mendeteksi format host, status penyesuaian offset ZIP, daftar entri arsip di dalamnya, serta mengekstrak kembali arsip ZIP secara terpisah.

## Format yang Didukung

| Peran | Ekstensi | Keterangan |
| :--- | :--- | :--- |
| Host | `.jpg`, `.jpeg`, `.png`, `.mp3` | Media pembungkus utama (tetap dapat dibuka atau diputar normal) |
| Guest | `.zip` | Arsip ZIP32 standar (ZIP64 atau total di atas 4 GiB digabungkan dalam mode raw) |

## Cara Kerja Singkat

Format media seperti JPEG, PNG, dan MP3 memiliki penanda akhir atau struktur frame yang membuat pembaca media berhenti memproses setelah data media selesai (misalnya marker `EOI` pada JPEG atau chunk `IEND` pada PNG). Di sisi lain, format ZIP membaca indeks arsip (*End of Central Directory*) dari bagian akhir file.

Dengan menempatkan file ZIP setelah akhir data media dan menggeser nilai offset di dalam *Central Directory* sebesar ukuran file host, satu file dapat dibaca secara valid baik sebagai file media maupun sebagai arsip ZIP.

## Penggunaan

1. Buka file `index.html` menggunakan browser modern.
2. Pada tab **Generator**, pilih atau seret file **Host** (`.jpg`, `.jpeg`, `.png`, atau `.mp3`) dan file **Guest** (`.zip`).
3. Atur nama file output jika diperlukan (ekstensi otomatis mengikuti file host).
4. Pastikan opsi **Sesuaikan offset ZIP otomatis** aktif bila menginginkan kompatibilitas penuh dengan parser ZIP ketat.
5. Klik **Gabungkan & Unduh Polyglot** untuk menyimpan file hasil.

### Membuka & Memverifikasi Hasil

- **Sebagai media:** Buka file hasil secara langsung melalui penampil gambar atau pemutar audio bawaan sistem.
- **Sebagai arsip ZIP:** Buka langsung menggunakan aplikasi pengelola arsip (seperti 7-Zip atau WinRAR), atau gunakan tab **Inspector** pada aplikasi ini untuk melihat isi arsip dan mengekstraknya kembali ke file `.zip`.

## Lisensi

Proyek ini dirilis di bawah lisensi [MIT](LICENSE).

## Disclaimer

Proyek ini dibuat hanya untuk kebutuhan edukasi dan pembelajaran mengenai struktur format file biner semata. Segala risiko penggunaan alat ini sepenuhnya berada di tangan pengguna — *do with your own risk*.
