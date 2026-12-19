# Telaah

[Ruang kerja Telaah di GitHub Pages](https://sastrogandul.github.io/telaah-slr/)

Prototipe v0.6.0 untuk menyusun protokol, memeriksa hasil pencarian, mengode artikel, serta menelusuri frekuensi kategori hingga ke rekaman asal. Seluruh artikel, penulis, dan keputusan dalam proyek simulasi bersifat fiktif.

## Perencanaan sebelum identifikasi

1. Pilih **Mulai review**. Ketik tema dan tekan **Diskusikan tema**, atau pilih contoh **Computational notebook** atau **Scientific creativity**. Perencanaan belum menjalankan pencarian database.
2. Tulis pesan di **Diskusikan fokus review**. Untuk notebook, coba “Saya ingin melihat perubahan kode oleh siswa”. Pilih **Aktivitas pengguna notebook** sebagai aspek utama. Kamu bisa melanjutkan dengan satu aspek.
3. Bila perlu, tanyakan “Bisa dipasangkan dengan scientific creativity?” lalu pilih **Ciri kreativitas ilmiah**. Periksa pertanyaan review dan cara menghubungkan bukti. Perubahan kode perlu dipasangkan dengan rubrik atau respons siswa pada tugas yang sama sebelum menarik kesimpulan tentang kreativitas.
4. Untuk tema **Scientific creativity**, coba membandingkan ciri respons dengan bentuk tugas. Pertanyaan yang berbeda dapat mengarahkan perhatian ke komponen asesmen. Jika usulan belum sesuai, pilih **Tulis aspek sendiri**. Cantumkan sumber sebelum membuat kategori sendiri. Pakai format `Kategori | Definisi` per baris.
5. Pilih **Tinjau kriteria**. Baca rujukan lewat DOI, periksa batas penerapan dan sunting kriteria telaah untuk tiap aspek. Kriteria telaah menjelaskan bukti yang hendak dicatat dari artikel. Kriteria untuk memasukkan atau mengeluarkan artikel diisi terpisah dalam protokol.
6. Centang kategori yang disetujui lalu pilih **Buat proyek review**. Protokol menyimpan aspek, pertanyaan dan kriteria. Cadangan JSON mencakup percakapan yang disimpan. Hindari memasukkan informasi sensitif. Hanya kategori yang disetujui yang ditambahkan ke klasifikasi.
7. Untuk melanjutkan proyek, pilih **Proyek saya → Protokol review → Diskusikan aspek**. Perubahan diterapkan setelah **Simpan rencana**. Penelusuran, artikel, coding, dan kategori yang sudah ada dipertahankan. Tinjau kembali kesesuaiannya jika fokus berubah.

## Seleksi artikel dan laporan

1. Isi **Protokol review**. Tuliskan kriteria inklusi dan satu alasan eksklusi per baris. Setelah menyimpan, lanjutkan ke **Strategi pencarian**. Crossref menjadi pilihan awal proyek baru. Kueri tema di Crossref bekerja berdasarkan relevansi dan bisa menghasilkan jutaan rekaman. Periksa sampel hasil awal. Untuk pencarian tepat satu DOI, tempel DOI atau tautan doi.org di kolom kueri Crossref. DOI dengan tanda koma perlu diimpor manual. Filter pencarian baru membatasi hasil Crossref pada artikel jurnal dan OpenAlex pada artikel jurnal dengan DOI. Periksa cakupan sumber dan uji apakah artikel acuan dapat ditemukan. Satu sumber bisa melewatkan studi yang relevan.
2. Pindahkan rekaman dari **Datasheet artikel** atau impor data sendiri. Periksa pasangan di **Irisan & duplikat**. Gabungkan hanya rekaman untuk publikasi yang sama. Simpan publikasi yang berbeda dari studi yang sama secara terpisah.
3. Di **Skrining metadata**, buka judul, periksa DOI, judul, abstrak dan kriteria. Isi nama penelaah. Pilih **Include**, **Exclude** disertai satu alasan utama, atau **Pending**. DOI berformat valid diperlukan untuk inklusi artikel nyata. Verifikasi DOI dengan membuka tautannya. Jika abstrak kosong, periksa sumber asli atau lanjutkan ke teks lengkap bila relevansinya masih mungkin.
4. Di **Perolehan full text**, buka DOI, cek akses institusi, atau pilih **Cari akses terbuka**. Tombol ini mengirim DOI ke OpenAlex. Akses bergantung pada ketersediaan layanan dan hak akses peneliti. Setelah memperoleh dokumen, unggah PDF atau tulis lokasi naskah lalu pilih **Diperoleh**. Pilih **Dalam pencarian** jika masih berupaya. Bila upaya berakhir tanpa dokumen, pilih **Tidak diperoleh** dan tulis alasan serta upaya yang dilakukan.
5. Di **Skrining full text**, baca dan verifikasi naskah, lalu putuskan kelayakan berdasarkan protokol. Catat bukti dan halaman. Untuk **Include**, tinjau ID studi yang diusulkan. Gunakan ID yang sama untuk beberapa publikasi tentang satu studi. Pisahkan beberapa ID dengan titik koma bila satu publikasi memuat beberapa studi. **Siap direview** memuat publikasi yang lolos tahap ini.
6. Buka **Laporan PRISMA** untuk memeriksa rekaman di balik angka, alasan eksklusi, dan pekerjaan yang tersisa. Pilih format ekspor lalu simpan dari pratinjau. Cetak diagram atau protokol ke PDF melalui browser. Jejak keputusan mencakup log aktivitas dan rincian keputusan. Gunakan daftar tahap untuk menghitung status saat ini.

Diagram mengadaptasi [PRISMA 2020 untuk database dan register](https://www.prisma-statement.org/prisma-2020-flow-diagram), Page dkk. (2021), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Angka awal mencakup rekaman yang dipindahkan ke proyek dan impor manual. Hasil API yang belum dipindahkan dan acuan pengujian terpisah tidak ikut dihitung. Catat filter dan rekaman yang dilewati, serta cocokkan jumlah awal dengan log pencarian. Artikel tanpa naskah dicatat terpisah dari naskah yang dieksklusi setelah dibaca. Tinjau peringatan draf sebelum pelaporan. Diagram ini hanya satu bagian dari pelaporan SLR.

Keputusan satu tahap dari versi lama tersimpan sebagai riwayat dan perlu diperiksa ulang. Mengubah kelolosan atau mengganti dokumen dapat membatalkan keputusan berikutnya. Data proyek dan PDF tetap di browser. Unduh cadangan JSON, CSV pencarian, dan simpan PDF asli secara terpisah. Cadangan JSON tidak memuat berkas PDF atau datasheet pencarian. Gunakan proyek simulasi hanya untuk latihan. DOI dan dokumen nyata tidak diperlukan untuk contoh fiktif di dalamnya.

## Dari kueri ke datasheet

1. Buka **Strategi pencarian**. Pilih OpenAlex, Crossref, atau keduanya. Periksa kueri setiap sumber lalu tekan **Cari semua artikel**. Permintaan dijalankan dari browser tanpa server Telaah.
2. **Datasheet artikel** menampilkan jumlah yang dilaporkan tiap sumber dan jumlah yang tersimpan. Biarkan tab terbuka. Pilih **Jeda pencarian** untuk berhenti sementara. Buka kembali pencarian di proyek yang sama lalu pilih **Lanjutkan pencarian**. Data dari kelompok yang sudah diterima tetap tersedia.
3. Tinjau **Semua rekaman**, **Dengan DOI**, atau **Periksa DOI**. Pilih judul untuk memeriksa metadata. DOI dengan format yang sesuai belum tentu menunjuk ke artikel yang benar. Ketiadaan DOI tidak otomatis mengecualikan artikel.
4. **Unduh datasheet CSV** menyertakan semua halaman untuk filter aktif. Sebanyak 36 kolom mencakup metadata, tautan DOI, status DOI, status pengambilan, keputusan skrining awal, alasan eksklusi, penelaah, dan tanggal skrining. Tetapkan keputusan setelah memeriksa duplikasi. Jika masih berjalan atau terjeda, ekspor ditandai **Parsial**. Untuk berkas besar, browser yang mendukung dapat menyimpan langsung ke disk.
5. Gunakan **Ke verifikasi duplikasi** untuk meneruskan hasil sesuai filter ke pustaka proyek setelah dijeda atau selesai. Pilih **Semua rekaman** agar baris tanpa DOI ikut ditinjau. Rekaman tanpa judul tetap muncul dalam CSV untuk dilengkapi. Baris dari pencarian yang sama tidak ditambahkan dua kali lewat tombol ini. Impor manual terpisah tidak memeriksa ID baris tersebut. Mulai seleksi di **Skrining metadata**. Kolom keputusan dalam CSV untuk skrining eksternal tidak diimpor sebagai keputusan aplikasi.

## Asal saran dan batas AI

Pencocokan lokal menggunakan istilah kunci dan model k-NN dengan contoh tema berbahasa Indonesia dan Inggris. Panduan ditulis sebagai adaptasi awal untuk membantu penelaah memilih kerangka. Koleksi ini berfokus pada pendidikan dan tidak menambahkan kerangka baru secara otomatis dari hasil penelusuran atau menilai peringkat jurnal. Panduan lokal memakai istilah, pilihan sebelumnya, dan pasangan aspek dalam koleksi. Cakupannya terbatas. Desain penelitian hanya disarankan jika diminta atau secara manual dipilih dari seluruh koleksi. Jika topik belum dikenali, masukkan aspek dan rujukan sendiri atau aktifkan AI lokal. Selalu periksa kecocokan dengan artikel asli.

Opsi **AI generatif** memakai WebLLM dan Qwen 2.5 1.5B di browser. Model menerima tema, konteks diskusi dan pilihan aspek. Draf AI dapat menawarkan aspek eksploratif dengan kriteria, tanpa sumber terverifikasi. AI tidak menetapkan kategori secara otomatis. Pengunduhan awal sekitar 1 GB memerlukan WebGPU, HTTPS atau localhost, memori yang memadai dan akses ke jsDelivr, GitHub dan Hugging Face. Tema dan aspek diproses di perangkat. Jika unduhan gagal, panduan dan klasifikasi tetap dapat dipakai. Tinjau draf AI secara kritis.

### Artikel rujukan

- **Aktivitas pengguna notebook** — Lee dkk. (2011). [Computational thinking for youth in practice](https://doi.org/10.1145/1929887.1929902) · *ACM Inroads*. Penerapan Use–Modify–Create pada notebook merupakan adaptasi Telaah.
- **Praktik komputasi** — Weintrop dkk. (2016). [Defining Computational Thinking for Mathematics and Science Classrooms](https://doi.org/10.1007/s10956-015-9581-5) · *Journal of Science Education and Technology*.
- **Reproduksibilitas** — Rule dkk. (2019). [Ten simple rules for writing and sharing computational analyses in Jupyter Notebooks](https://doi.org/10.1371/journal.pcbi.1007007) · *PLOS Computational Biology*. Indikator dipilih dan dikelompokkan ulang untuk telaah.
- **Asesmen kreativitas ilmiah** — Xu, Reiss & Lodge (2025). [Comprehensive Scientific Creativity Assessment](https://doi.org/10.1007/s10763-024-10469-z) · *International Journal of Science and Mathematics Education*.

- **Metode pengajaran induktif** — Prince & Felder (2006). [Inductive Teaching and Learning Methods: Definitions, Comparisons, and Research Bases](https://doi.org/10.1002/j.2168-9830.2006.tb00884.x) · *Journal of Engineering Education*
- **Keterlibatan kognitif** — Chi & Wylie (2014). [The ICAP Framework: Linking Cognitive Engagement to Active Learning Outcomes](https://doi.org/10.1080/00461520.2014.965823) · *Educational Psychologist*
- **Proses kognitif** — Krathwohl (2002). [A Revision of Bloom’s Taxonomy: An Overview](https://doi.org/10.1207/s15430421tip4104_2) · *Theory Into Practice*
- **Fungsi AI dalam pendidikan** — Zawacki-Richter dkk. (2019). [Systematic review of research on artificial intelligence applications in higher education – where are the educators?](https://doi.org/10.1186/s41239-019-0171-0) · *International Journal of Educational Technology in Higher Education*
- **Ciri dan bentuk tugas kreativitas ilmiah** — Hu & Adey (2002). [A scientific creativity test for secondary school students](https://doi.org/10.1080/09500690110098912) · *International Journal of Science Education*
- **Fase pembelajaran inkuiri** — Pedaste dkk. (2015). [Phases of inquiry-based learning: Definitions and the inquiry cycle](https://doi.org/10.1016/j.edurev.2015.02.003) · *Educational Research Review*
- **Desain studi empiris** — Hong dkk. (2018). [The Mixed Methods Appraisal Tool (MMAT) version 2018 for information professionals and researchers](https://doi.org/10.3233/EFI-180221) · *Education for Information*

## Melanjutkan review

1. Lengkapi pertanyaan dan kriteria di **Protokol review**.
2. Buka **Strategi pencarian → Impor acuan**. Gunakan satu file berisi artikel acuan yang sudah diperiksa dan dideduplikasi. Impor ini menggantikan daftar acuan terpisah sebelumnya dan tidak menambah pustaka utama. Artikel yang ditandai sebagai acuan di pustaka ikut dihitung. Hindari memasukkan acuan yang sama dua kali.
3. Lihat frekuensi kata kunci per lima tahun. Pisahkan istilah alternatif dengan tanda `|` dan konsep wajib dengan baris baru. Uji lokal mencocokkan frasa utuh setelah normalisasi pada judul, abstrak, atau kata kunci. Periksa acuan yang luput. Gunakan kumpulan validasi terpisah dari bahan penyusunan strategi.
4. Sesuaikan draf di setiap tab database, lalu pilih **Simpan strategi**. Perubahan kelompok istilah membuat ulang semua draf. **Unduh semua kueri** memuat draf dan suntingan. Uji lokal tidak mengukur recall sebenarnya dan tidak meniru tesaurus atau pemeringkatan tiap platform.
5. Gunakan **Strategi pencarian** untuk mencari dan mengunduh metadata. Verifikasi di sumber asli, lalu buka **Irisan & duplikat**. Pilih impor file, tempel tabel beserta header atau tambah artikel manual. Jangan mengimpor kembali rekaman yang sudah dimasukkan langsung.
6. Susun **Klasifikasi** dengan dimensi, kategori, definisi dan referensi. Uji kerangka pada sampel sebelum coding penuh. Contoh dimensi yang dapat dipisahkan adalah model pembelajaran dan interaksi sosial.
7. Lakukan seleksi bertahap. Di **Siap direview**, buka judul untuk menentukan kategori, bukti dan lokasi kutipan. Simpan setiap keputusan. Jika mengubah definisi kategori, tinjau ulang coding yang sudah ada.
8. Di **Analisis**, klik kategori atau sel tabulasi silang untuk memeriksa artikel penyusunnya. Ekspor CSV untuk analisis lanjutan dan JSON untuk menyimpan seluruh proyek aktif. Pulihkan JSON lewat **Proyek saya → Buka cadangan**.

## Pencarian dan pemeriksaan metadata

Kamus istilah awal berfokus pada pendidikan. Sesuaikan istilah untuk setiap tema, cek sinonim dan uji kembali dengan artikel acuan sebelum memakai draf. Catat tanggal, platform, filter dan batas penelusuran.

- [OpenAlex](https://help.openalex.org/api/searching/) mendukung kueri Boolean. [Crossref](https://www.crossref.org/documentation/retrieve-metadata/rest-api/) menggunakan pencarian bibliografis dengan peringkat relevansi. Draf Crossref menggunakan istilah pertama setiap kelompok. Hasil kedua sumber dapat berbeda. Saat menekan tombol pencarian, browser mengirim kueri dan parameter halaman ke sumber yang dipilih. Akses mengikuti kuota publik.
- Jalankan draf Scopus dan Web of Science di pencarian lanjutan masing-masing. Uji deskriptor ERIC. Google Scholar menggunakan kombinasi singkat dan perlu diperiksa manual. Tautan ERIC dan Scholar membawa kueri saat dibuka. Telaah tidak mengunduh massal dari platform ini.
- Telaah tidak menetapkan batas jumlah hasil. Ukuran permintaan API dan jumlah baris di layar hanya untuk pemrosesan dan tampilan. [OpenAlex](https://help.openalex.org/api/paging/) mensyaratkan kunci gratis untuk pengambilan berkursor setelah halaman pertama. Tanpa kunci, penelusuran biasa dapat menjangkau 10.000 hasil sesuai kuota sumber. Kunci yang diisi di formulir hanya digunakan untuk panggilan OpenAlex dan tidak disimpan dalam proyek. Gunakan kunci sendiri pada perangkat tepercaya. [Crossref](https://www.crossref.org/documentation/retrieve-metadata/rest-api/tips-for-using-the-crossref-rest-api/) menggunakan kursor yang dapat kedaluwarsa. Jika diperlukan, lanjutkan untuk memindai ulang dengan melewati ID yang sudah tersimpan.
- Layanan dapat memperbarui indeks selama pencarian. Telaah mempertahankan ID berbeda dan rekaman lintas database untuk verifikasi. ID yang sama dalam satu sumber dan satu pencarian dihitung sekali. Periksa selisih hitungan, kuota layanan, koneksi dan kapasitas perangkat. Hasil parsial tidak boleh dilaporkan sebagai hasil lengkap.
- Data mencakup judul, penulis, tahun, DOI, URL, abstrak, jurnal, volume, nomor, halaman, nomor artikel, kata kunci, afiliasi, negara institusi, hubungan penulis dan afiliasi, ORCID, ISSN, penerbit atau organisasi, bahasa, jenis dokumen, tanggal terbit, ID sumber, database, tanggal pencarian, kueri, posisi hasil, asal rekaman dan catatan verifikasi. Ketersediaan bergantung pada sumber. Negara adalah negara afiliasi. Periksa data yang belum lengkap dan hubungan penulis dengan institusi melalui publikasi asli.
- Periksa DOI dan URL sebelum membuka tautan dari impor pihak ketiga. CSV **Rekaman asli** memuat satu baris per rekaman. CSV **Pustaka dan coding** mengambil metadata dari rekaman pertama dan mencantumkan semua database yang tergabung.

## Data dan batasan

- CSV atau TSV UTF-8 dengan judul pada kolom Title, Judul, Article Title atau TI. Kolom tambahan meliputi Authors, Year, DOI, Abstract, Keywords. Untuk RIS gunakan TY, TI atau T1, AU, PY, DO, AB, KW, dan ER. Periksa hasil impor karena variasi ekspor antarplatform.
- Rekaman baru selalu masuk terpisah. Penggabungan versi lama tetap dipertahankan. Periksa hingga 100 kandidat per tampilan berdasarkan DOI yang sama, judul ternormalisasi yang sama, atau kemiripan judul. Pencocokan mirip mensyaratkan tahun sama, minimal tujuh kata, tiga kata awal sama dan sedikitnya 80% kata unik sama dibanding himpunan yang lebih besar. Variasi lain bisa terlewat. Pilih **Bandingkan manual** untuk memasangkan dua artikel. Keputusan **Berbeda** dapat diperiksa lagi lewat fitur ini. Penggabungan mempertahankan coding artikel pertama dan semua rekaman asal. Cadangkan proyek sebelum menggabungkan.
- Rekaman sumber asli yang dimaksud adalah metadata yang dipetakan ketika diimpor. Simpan pula file ekspor asli di luar aplikasi. Irisan dihitung berdasarkan kombinasi sumber persis dari rekaman yang tersedia. Jumlah duplikat adalah banyaknya salinan tambahan yang digabung.
- Unit hitung adalah artikel setelah penggabungan. Kandidat duplikat yang belum diputuskan masih dihitung terpisah. Laporan PRISMA juga menghitung ID studi unik. Analisis kategori tetap menggunakan publikasi. Grafik tahunan menggunakan tahun rekaman pertama dan mengecualikan tahun kosong.
- Frekuensi menghitung satu artikel sekali per kategori. Persentase memakai semua artikel inklusi. Coding multi-label memungkinkan total di atas 100%. Tabulasi silang menghitung artikel inklusi yang memiliki dua kode sekaligus.
- Aplikasi memakai localStorage dan IndexedDB di browser. Datasheet disimpan terpisah dari pustaka dan tidak disertakan dalam cadangan JSON. Unduh CSV tiap pencarian sebelum membersihkan penyimpanan atau berpindah perangkat. Kapasitas terbatas, data tidak dienkripsi dan dapat hilang ketika data situs dihapus. Situs pada origin yang sama dapat mengakses penyimpanan itu. Gunakan satu tab, hindari materi sensitif, dan cadangkan JSON secara rutin. Hindari mengunggah data penelitian, token atau cadangan ke repositori.
- Prototipe ini belum divalidasi untuk penggunaan penelitian formal. Tinjauan manusia tetap diperlukan.

## Menjalankan secara lokal

Unduh file index.html dan buka dengan browser modern. Seluruh kode, gaya, ikon, font dan pemberitahuan lisensi pihak ketiga sudah disertakan dalam satu berkas. Aset lokal mencakup Plus Jakarta Sans, Source Serif 4, ikon Lucide, dan Papa Parse.

Untuk penyimpanan dengan alamat lokal yang konsisten, jalankan `python3 -m http.server 8673 --bind 127.0.0.1` di direktori berisi index.html, lalu buka http://127.0.0.1:8673/. Gunakan cadangan JSON untuk memindahkan proyek antara alamat lokal dan situs publik.
