# Telaah

[Ruang kerja Telaah di GitHub Pages](https://sastrogandul.github.io/telaah-slr/)

Prototipe v0.3.0 untuk menyusun protokol, memeriksa hasil pencarian, mengode artikel, serta menelusuri frekuensi kategori hingga ke rekaman asal. Seluruh artikel, penulis, dan keputusan dalam proyek simulasi bersifat fiktif.

## Mulai dari tema

1. Pilih **Mulai review**, masukkan tema, lalu klik **Jelaskan tema**. Contoh yang bisa dicoba adalah “Evolusi pendekatan pedagogis”. Gunakan **Lihat simulasi** untuk menjelajahi proyek fiktif atau **Proyek saya** untuk membuka pekerjaan lama.
2. Pilih aspek yang cocok atau gunakan **Tulis aspek sendiri**. Untuk aspek baru, jelaskan apa yang ingin diperiksa. Jika sudah memiliki kategori, sertakan sumbernya dan tulis satu pasangan `Kategori | Definisi` per baris.
3. Klik **Tinjau klasifikasi**. Periksa artikel sumber lewat DOI, definisi, bukti yang dicari dan batas penerapan. Misalnya, metode berbasis proyek dan keterlibatan kognitif siswa berada di dimensi berbeda. Kerja kelompok saja belum menunjukkan interaksi yang membangun penalaran bersama.
4. Centang kategori yang kamu setujui, lalu klik **Buat proyek review**. Hanya kategori yang dicentang yang masuk ke klasifikasi. Aspek tanpa kategori tetap dicatat dalam protokol.

## Asal saran dan batas AI

Pencocokan lokal menggunakan istilah kunci dan model k-NN dengan contoh tema berbahasa Indonesia dan Inggris. Panduan ditulis sebagai adaptasi awal untuk membantu penelaah memilih kerangka. Koleksi ini berfokus pada pendidikan dan tidak menambahkan kerangka baru secara otomatis dari hasil penelusuran atau menilai peringkat jurnal. Bila tidak ada kerangka khusus yang cocok, periksa desain studi atau masukkan rujukan sendiri. Selalu periksa kecocokan dengan artikel asli.

Opsi **AI generatif** memakai WebLLM dan Qwen 2.5 1.5B di browser. Draf penjelasan memakai panduan dari kerangka terkait jika tersedia. Pengunduhan awal sekitar 1 GB memerlukan WebGPU, HTTPS atau localhost, memori yang memadai dan akses ke jsDelivr, GitHub dan Hugging Face. Tema dan aspek diproses di perangkat. Jika unduhan gagal, panduan dan klasifikasi tetap dapat dipakai. Tinjau draf AI secara kritis.

### Artikel rujukan

- **Metode pengajaran induktif** — Prince & Felder (2006). [Inductive Teaching and Learning Methods: Definitions, Comparisons, and Research Bases](https://doi.org/10.1002/j.2168-9830.2006.tb00884.x) · *Journal of Engineering Education*
- **Keterlibatan kognitif** — Chi & Wylie (2014). [The ICAP Framework: Linking Cognitive Engagement to Active Learning Outcomes](https://doi.org/10.1080/00461520.2014.965823) · *Educational Psychologist*
- **Proses kognitif** — Krathwohl (2002). [A Revision of Bloom’s Taxonomy: An Overview](https://doi.org/10.1207/s15430421tip4104_2) · *Theory Into Practice*
- **Fungsi AI dalam pendidikan** — Zawacki-Richter dkk. (2019). [Systematic review of research on artificial intelligence applications in higher education – where are the educators?](https://doi.org/10.1186/s41239-019-0171-0) · *International Journal of Educational Technology in Higher Education*
- **Ciri kreativitas ilmiah** — Hu & Adey (2002). [A scientific creativity test for secondary school students](https://doi.org/10.1080/09500690110098912) · *International Journal of Science Education*
- **Fase pembelajaran inkuiri** — Pedaste dkk. (2015). [Phases of inquiry-based learning: Definitions and the inquiry cycle](https://doi.org/10.1016/j.edurev.2015.02.003) · *Educational Research Review*
- **Desain studi empiris** — Hong dkk. (2018). [The Mixed Methods Appraisal Tool (MMAT) version 2018 for information professionals and researchers](https://doi.org/10.3233/EFI-180221) · *Education for Information*

## Melanjutkan review

1. Lengkapi pertanyaan dan kriteria di **Protokol review**.
2. Buka **Strategi pencarian → Impor acuan**. Gunakan satu file berisi artikel acuan yang sudah diperiksa dan dideduplikasi. Impor ini menggantikan daftar acuan terpisah sebelumnya dan tidak menambah pustaka utama. Artikel yang ditandai sebagai acuan di pustaka ikut dihitung. Hindari memasukkan acuan yang sama dua kali.
3. Lihat frekuensi kata kunci per lima tahun. Pisahkan istilah alternatif dengan tanda `|` dan konsep wajib dengan baris baru. Uji lokal mencocokkan frasa utuh setelah normalisasi pada judul, abstrak, atau kata kunci. Periksa acuan yang luput. Gunakan kumpulan validasi terpisah dari bahan penyusunan strategi.
4. Sesuaikan draf di setiap tab database, lalu pilih **Simpan strategi**. Perubahan kelompok istilah membuat ulang semua draf. **Unduh semua kueri** memuat draf dan suntingan. Uji lokal tidak mengukur recall sebenarnya dan tidak meniru tesaurus atau pemeringkatan tiap platform.
5. Gunakan **Strategi pencarian** untuk mencari dan mengunduh metadata. Verifikasi di sumber asli, lalu buka **Irisan & duplikat**. Pilih impor file, tempel tabel beserta header atau tambah artikel manual. Jangan mengimpor kembali rekaman yang sudah dimasukkan langsung.
6. Susun **Klasifikasi** dengan dimensi, kategori, definisi dan referensi. Uji kerangka pada sampel sebelum coding penuh. Contoh dimensi yang dapat dipisahkan adalah model pembelajaran dan interaksi sosial.
7. Buka judul di **Pustaka artikel**. Tentukan status, kategori, bukti dan lokasi atau alasan eksklusi. Simpan setiap keputusan. Jika mengubah definisi kategori, tinjau ulang coding yang sudah ada.
8. Di **Analisis**, klik kategori atau sel tabulasi silang untuk memeriksa artikel penyusunnya. Ekspor CSV untuk analisis lanjutan dan JSON untuk menyimpan seluruh proyek aktif. Pulihkan JSON lewat **Proyek saya → Buka cadangan**.

## Pencarian dan pemeriksaan metadata

Kamus istilah awal berfokus pada pendidikan. Sesuaikan istilah untuk setiap tema, cek sinonim dan uji kembali dengan artikel acuan sebelum memakai draf. Catat tanggal, platform, filter dan batas penelusuran.

- [OpenAlex](https://help.openalex.org/api/searching/) mendukung kueri Boolean. [Crossref](https://www.crossref.org/documentation/retrieve-metadata/rest-api/) menggunakan pencarian bibliografis dengan peringkat relevansi. Draf Crossref menggunakan istilah pertama setiap kelompok. Hasil kedua sumber dapat berbeda. Saat menekan tombol pencarian, browser mengirim kueri dan parameter halaman ke sumber yang dipilih. Akses mengikuti kuota publik.
- Jalankan draf Scopus dan Web of Science di pencarian lanjutan masing-masing. Uji deskriptor ERIC. Google Scholar menggunakan kombinasi singkat dan perlu diperiksa manual. Tautan ERIC dan Scholar membawa kueri saat dibuka. Telaah tidak mengunduh massal dari platform ini.
- Untuk pencarian langsung, pilih hingga 100 hasil per halaman dalam batas 10.000 hasil teratas. Klik **Unduh pilihan · CSV**, periksa pratinjau, lalu **Simpan CSV** atau salin tabel ke spreadsheet. Unduh pilihan sebelum mengganti halaman. Angka hasil dari API berbeda dari jumlah rekaman yang benar-benar dikumpulkan.
- Data mencakup judul, penulis, tahun, DOI, URL, abstrak, jurnal, volume, nomor, halaman, nomor artikel, kata kunci, afiliasi, negara institusi, hubungan penulis dan afiliasi, ORCID, ISSN, penerbit atau organisasi, bahasa, jenis dokumen, tanggal terbit, ID sumber, database, tanggal pencarian, kueri, posisi hasil, asal rekaman dan catatan verifikasi. Ketersediaan bergantung pada sumber. Negara adalah negara afiliasi. Periksa data yang belum lengkap dan hubungan penulis dengan institusi melalui publikasi asli.
- Periksa DOI dan URL sebelum membuka tautan dari impor pihak ketiga. CSV **Rekaman asli** memuat satu baris per rekaman. CSV **Pustaka dan coding** mengambil metadata dari rekaman pertama dan mencantumkan semua database yang tergabung.

## Data dan batasan

- CSV atau TSV UTF-8 dengan judul pada kolom Title, Judul, Article Title atau TI. Kolom tambahan meliputi Authors, Year, DOI, Abstract, Keywords. Untuk RIS gunakan TY, TI atau T1, AU, PY, DO, AB, KW, dan ER. Periksa hasil impor karena variasi ekspor antarplatform.
- Rekaman baru selalu masuk terpisah. Penggabungan versi lama tetap dipertahankan. Periksa hingga 100 kandidat per tampilan berdasarkan DOI yang sama, judul ternormalisasi yang sama, atau kemiripan judul. Pencocokan mirip mensyaratkan tahun sama, minimal tujuh kata, tiga kata awal sama dan sedikitnya 80% kata unik sama dibanding himpunan yang lebih besar. Variasi lain bisa terlewat. Pilih **Bandingkan manual** untuk memasangkan dua artikel. Keputusan **Berbeda** dapat diperiksa lagi lewat fitur ini. Penggabungan mempertahankan coding artikel pertama dan semua rekaman asal. Cadangkan proyek sebelum menggabungkan.
- Rekaman sumber asli yang dimaksud adalah metadata yang dipetakan ketika diimpor. Simpan pula file ekspor asli di luar aplikasi. Irisan dihitung berdasarkan kombinasi sumber persis dari rekaman yang tersedia. Jumlah duplikat adalah banyaknya salinan tambahan yang digabung.
- Unit hitung adalah artikel setelah penggabungan. Kandidat duplikat yang belum diputuskan masih dihitung terpisah. Publikasi yang berbeda dari studi yang sama belum dikelompokkan pada tingkat studi. Grafik tahunan menggunakan tahun rekaman pertama dan mengecualikan tahun kosong.
- Frekuensi menghitung satu artikel sekali per kategori. Persentase memakai semua artikel inklusi. Coding multi-label memungkinkan total di atas 100%. Tabulasi silang menghitung artikel inklusi yang memiliki dua kode sekaligus.
- Aplikasi menyimpan proyek di localStorage browser tanpa akun atau sinkronisasi. Kapasitas terbatas, data tidak dienkripsi dan dapat hilang ketika data situs dihapus. Situs pada origin yang sama dapat mengakses penyimpanan itu. Gunakan satu tab, hindari materi sensitif, dan cadangkan JSON secara rutin. Hindari mengunggah data penelitian, token atau cadangan ke repositori.
- Prototipe ini belum divalidasi untuk penggunaan penelitian formal. Tinjauan manusia tetap diperlukan.

## Menjalankan secara lokal

Unduh file index.html dan buka dengan browser modern. Seluruh kode, gaya, ikon, font dan pemberitahuan lisensi pihak ketiga sudah disertakan dalam satu berkas. Aset lokal mencakup Plus Jakarta Sans, Source Serif 4, ikon Lucide, dan Papa Parse.

Untuk penyimpanan dengan alamat lokal yang konsisten, jalankan `python3 -m http.server 8673 --bind 127.0.0.1` di direktori berisi index.html, lalu buka http://127.0.0.1:8673/. Gunakan cadangan JSON untuk memindahkan proyek antara alamat lokal dan situs publik.
