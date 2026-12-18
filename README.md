# Telaah

[Ruang kerja Telaah di GitHub Pages](https://sastrogandul.github.io/telaah-slr/)

Prototipe v0.1.0 untuk menyusun protokol, memeriksa hasil pencarian, mengode artikel, serta menelusuri frekuensi kategori hingga ke rekaman asal. Seluruh artikel, penulis, dan keputusan dalam proyek simulasi bersifat fiktif.

## Memulai review

1. Buka **Proyek saya → Proyek baru**. Lengkapi pertanyaan dan kriteria di **Protokol review**.
2. Buka **Strategi pencarian → Impor acuan**. Gunakan satu file berisi artikel acuan yang sudah diperiksa dan dideduplikasi. Impor ini menggantikan daftar acuan terpisah sebelumnya dan tidak menambah pustaka utama. Artikel yang ditandai sebagai acuan di pustaka ikut dihitung. Hindari memasukkan acuan yang sama dua kali.
3. Lihat frekuensi kata kunci per lima tahun. Pisahkan istilah alternatif dengan tanda `|` dan konsep wajib dengan baris baru. Uji lokal mencocokkan frasa utuh setelah normalisasi pada judul, abstrak, atau kata kunci. Periksa acuan yang luput. Gunakan kumpulan validasi terpisah dari bahan penyusunan strategi.
4. Sesuaikan draf dengan sintaks tiap platform. Jalankan pencarian secara terpisah dan ekspor hasilnya. Telaah belum terhubung langsung ke layanan database. Uji lokal tidak mengukur recall sebenarnya dan tidak meniru stemming, tesaurus, atau pemeringkatan tiap platform.
5. Pilih **Impor artikel** untuk setiap sumber. Catat tanggal dan kueri aktual. Periksa jumlah hasil dan kandidat di **Irisan & duplikat**. Hindari mengimpor file yang sama dua kali.
6. Susun **Klasifikasi** dengan dimensi, kategori, definisi dan referensi. Uji kerangka pada sampel sebelum coding penuh. Contoh dimensi yang dapat dipisahkan adalah model pembelajaran dan interaksi sosial.
7. Buka judul di **Pustaka artikel**. Tentukan status, kategori, bukti dan lokasi atau alasan eksklusi. Simpan setiap keputusan. Jika mengubah definisi kategori, tinjau ulang coding yang sudah ada.
8. Di **Analisis**, klik kategori atau sel tabulasi silang untuk memeriksa artikel penyusunnya. Ekspor CSV untuk analisis lanjutan dan JSON untuk menyimpan seluruh proyek aktif. Pulihkan JSON lewat **Proyek saya → Buka cadangan**.

## Data dan batasan

- CSV atau TSV UTF-8 dengan judul pada kolom Title, Judul, Article Title atau TI. Kolom tambahan meliputi Authors, Year, DOI, Abstract, Keywords. Untuk RIS gunakan TY, TI atau T1, AU, PY, DO, AB, KW, dan ER. Periksa hasil impor karena variasi ekspor antarplatform.
- Deduplikasi otomatis mensyaratkan DOI yang sesuai pola, judul ternormalisasi, dan tahun yang sama. Kesamaan judul atau DOI lainnya disajikan untuk pemeriksaan manual hingga 100 pasangan per tampilan. Belum ada pencocokan judul samar. Periksa variasi judul secara manual. Gabung manual mempertahankan coding artikel pertama. Cadangkan proyek sebelum menggabungkan.
- Rekaman sumber asli yang dimaksud adalah metadata yang dipetakan ketika diimpor. Simpan pula file ekspor asli di luar aplikasi. Irisan dihitung berdasarkan kombinasi sumber persis dari rekaman yang tersedia. Jumlah duplikat adalah banyaknya salinan tambahan yang digabung.
- Unit hitung adalah artikel setelah penggabungan. Kandidat duplikat yang belum diputuskan masih dihitung terpisah. Publikasi yang berbeda dari studi yang sama belum dikelompokkan pada tingkat studi. Grafik tahunan menggunakan tahun rekaman pertama dan mengecualikan tahun kosong.
- Frekuensi menghitung satu artikel sekali per kategori. Persentase memakai semua artikel inklusi. Coding multi-label memungkinkan total di atas 100%. Tabulasi silang menghitung artikel inklusi yang memiliki dua kode sekaligus.
- Aplikasi menyimpan proyek di localStorage browser tanpa akun atau sinkronisasi. Kapasitas terbatas, data tidak dienkripsi dan dapat hilang ketika data situs dihapus. Situs pada origin yang sama dapat mengakses penyimpanan itu. Gunakan satu tab, hindari materi sensitif, dan cadangkan JSON secara rutin. Hindari mengunggah data penelitian, token atau cadangan ke repositori.
- Prototipe ini belum divalidasi untuk penggunaan penelitian formal. Tinjauan manusia tetap diperlukan.

## Menjalankan secara lokal

Unduh file index.html dan buka dengan browser modern. Seluruh kode, gaya, ikon, font dan pemberitahuan lisensi pihak ketiga sudah disertakan dalam satu berkas. Aset lokal mencakup Plus Jakarta Sans, Source Serif 4, ikon Lucide, dan Papa Parse.

Untuk penyimpanan dengan alamat lokal yang konsisten, jalankan `python3 -m http.server 8673 --bind 127.0.0.1` di direktori berisi index.html, lalu buka http://127.0.0.1:8673/. Gunakan cadangan JSON untuk memindahkan proyek antara alamat lokal dan situs publik.
