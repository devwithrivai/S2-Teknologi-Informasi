# Salinan Sesi Chat LLM: Simulasi Rapat Kajian Layanan Surat Aktif Kuliah

- **Mata kuliah:** Pemodelan dan Implementasi Arsitektur Enterprise (UTS)
- **Nama / NIM / Kelas:** [isi]
- **LLM yang dipakai:** Claude (Anthropic), model Claude Opus 5.5
- **Tanggal sesi:** 11 Desember 2026
- **Peran dalam simulasi:** Claude sebagai Kepala Layanan Akademik sekaligus penguji Enterprise Architecture; mahasiswa sebagai analis layanan.
- **Lampiran yang diunggah ke sesi:** `1_Fondasi_EA_Masalah_Ruang_Lingkup_dan_Nilai_v03.html` (materi Pertemuan 1)

Salinan ini memuat seluruh pesan yang saling dikirim selama sesi, sesuai urutan. Langkah teknis LLM (membaca berkas, membuat diagram, membuat file .docx) tidak ditampilkan, hanya hasilnya.

---

## 1. Mahasiswa

> Bertindaklah sebagai Kepala Layanan Akademik sekaligus penguji Enterprise Architecture. Saya akan berperan sebagai analis layanan yang mengusulkan perbaikan alur Layanan Pengajuan Surat Aktif Kuliah berdasarkan dokumen kajian yang saya lampirkan.
> Berikut poin utama usulan saya:
>
> 1. Masalah Prioritas (M1): Sinkronisasi status tertinggal (kasus SA-07 tertinggal 5 jam, 30% pemohon komplain status berbeda) karena loket menyalin manual dari pesan unit akademik ke lembar terpisah.
> 2. Batas Kajian: Fokus hanya pada perpindahan status permohonan (Pemohon – Loket – Unit Akademik). Cara verifikasi internal akademik tidak diubah, dan masalah pengisian ulang identitas (M2) ditunda ke tahap berikutnya.
> 3. Solusi Usulan: Mengganti pesan dan lembar terpisah dengan satu catatan status bersama per nomor permohonan (SA-xx) yang ditulis langsung oleh unit akademik saat keputusan dibuat dan dibaca langsung oleh loket.
> 4. Target Hasil: Menurunkan komplain ketidaksesuaian status (IS) dari 30% menjadi ≤ 10% dalam periode pengamatan 4 minggu.
>
> Mulailah simulasi rapat ini dengan menyapa saya sebagai analis, lalu ajukan 3 pertanyaan kritis secara bertahap mengenai kelayakan usulan, pembagian tanggung jawab petugas, dan asumsi target saya. Tunggu jawaban saya di setiap pertanyaan sebelum lanjut ke pertanyaan berikutnya.
>
> *(Disertai teks soal UTS: kasus layanan surat aktif kuliah, bukti B1–B4, empat bagian isi tugas, dan ketentuan format PDF.)*

## 2. Claude (Kepala Layanan)

Selamat pagi. Silakan duduk. Terima kasih sudah datang membawa kajian alur Layanan Pengajuan Surat Aktif Kuliah.

Saya sudah membaca ringkasan usulan Anda. Saya setuju arahnya masuk akal: Anda memilih satu masalah, memberi batas yang jelas, dan menetapkan target yang bisa diukur. Tetapi rapat ini bukan untuk mengesahkan. Tugas saya memeriksa apakah usulan ini benar-benar bisa dijalankan dan bisa dipertanggungjawabkan. Saya akan bertanya satu per satu.

**Pertanyaan 1 dari 3: Kelayakan usulan**

Anda menyebut penyebab masalahnya adalah loket yang menyalin manual dari pesan ke lembar terpisah. Usulan Anda adalah satu catatan status bersama per nomor SA-xx.

Coba lihat lagi B2. Unit akademik mencatat "Selesai verifikasi" pukul 10.00, dan catatan loket baru diperbarui pukul 15.00. Bukti itu hanya menunjukkan **bahwa** ada jeda 5 jam. Bukti itu tidak menunjukkan **di mana** jeda itu terjadi. Bisa jadi pesan dari unit akademik baru terkirim siang hari, bisa juga pesannya sudah masuk tetapi loket belum sempat menyalin.

Jadi saya ingin tahu:

a. Bagaimana Anda tahu jeda itu terjadi di tahap penyalinan oleh loket, dan bukan karena unit akademik terlambat mengirim pesan? Mana yang merupakan **kejadian tercatat** dan mana yang masih **dugaan penyebab**?

b. Seandainya penyebabnya ternyata unit akademik yang terlambat menyampaikan hasil, apakah catatan status bersama tetap menyelesaikan masalah? Atau masalahnya hanya berpindah tempat?

c. "Catatan status bersama" itu wujudnya apa secara konkret di kantor kita? Apakah cukup dengan sarana yang sudah ada, atau perlu aplikasi baru? Ingat, mengganti tampilan atau alat saja belum tentu menyelesaikan masalah kalau hubungan kerjanya tidak berubah.

Silakan jawab. Saya akan menunggu jawaban Anda sebelum masuk ke pertanyaan berikutnya, yaitu tentang pembagian tanggung jawab petugas.

## 3. Mahasiswa

> Saya tidak memastikan jeda 5 jam pada SA-07 terjadi di loket. Kejadian tercatat hanya menunjukkan hasil selesai pukul 10.00 dan loket baru memperbarui pukul 15.00 (B2), serta alur perpindahan status lewat pesan ke lembar terpisah (B4). Sementara penyebab pasti jeda SA-07—apakah pesan terlambat dikirim unit akademik, terlambat dibaca, atau terlambat dicatat loket—masih berstatus dugaan penyebab yang perlu dikonfirmasi langsung kepada petugas terkait.
>
> Benar, alat bersama saja tidak cukup dan masalah hanya berpindah tempat jika kebiasaan kerjanya tetap. Karena itu, usulan ini satu paket dengan aturan waktu pembaruan: unit akademik wajib mencatat status pada saat keputusan dibuat sebelum beralih ke berkas lain, sehingga tidak ada lagi langkah tambahan mengirim pesan. Kepatuhan waktu pencatatan ini juga akan diukur selama masa evaluasi.
>
> Cukup berupa satu tabel bersama per nomor permohonan (`SA-xx`) berisi kode status baku, waktu pembaruan, pembaru, dan catatan perbaikan—tanpa perlu aplikasi baru, cukup memanfaatkan modul sistem yang ada atau shared spreadsheet. Perubahan intinya bukan pada alat, melainkan pada tata kelola: menghapus pesan informal sebagai sumber status dan menghentikan penyalinan ganda di loket.

## 4. Claude (Kepala Layanan)

Jawaban yang jujur, dan itu yang saya cari. Anda memisahkan dengan tegas apa yang tercatat (B2, B4) dari apa yang masih dugaan, dan Anda tidak memaksakan kesimpulan. Saya juga setuju bahwa yang Anda ubah adalah tata kelolanya, bukan sekadar alatnya. Pesan informal tidak lagi menjadi sumber status, dan penyalinan ganda dihentikan.

Saya catat satu hal untuk dibahas nanti. Anda bilang kepatuhan waktu pencatatan akan diukur. Tetapi jika unit akademik sendiri yang menulis waktu keputusan sekaligus waktu pencatatan, bagaimana kita bisa tahu ada jeda di antara keduanya? Simpan dulu pertanyaan itu, kita kembali ke sana di pertanyaan ketiga.

**Pertanyaan 2 dari 3: Pembagian tanggung jawab petugas**

Dengan usulan Anda, peran loket berubah. Dulu loket **menulis** status, sekarang loket hanya **membaca**. Sebaliknya, unit akademik mendapat tugas baru: mencatat status di tabel bersama. Di kantor mana pun, perubahan seperti ini paling sering gagal karena tidak jelas siapa yang memegang apa. Jadi saya ingin tahu:

a. **Pemilik data status.** Siapa tepatnya yang berhak mengubah status pada tabel SA-xx? Apakah satu petugas tertentu di unit akademik, atau siapa saja di unit itu? Jika petugas tersebut cuti atau berhalangan, siapa penggantinya? Apakah loket sama sekali tidak boleh mengubah status, termasuk untuk status awal seperti "Diterima di loket"?

b. **Arti setiap status.** Anda menyebut "kode status baku". Sebutkan daftar statusnya dan siapa yang menetapkan masing-masing. Misalnya, siapa yang menulis "Diterima", "Sedang diverifikasi", "Perlu perbaikan", "Selesai verifikasi", dan "Surat siap diambil"? Jika satu status bisa ditulis oleh dua pihak, nanti kita kembali punya dua versi kebenaran.

c. **Saat status tidak bergerak.** Ada mahasiswa datang ke loket dan statusnya masih "Sedang diverifikasi" sejak dua hari lalu. Apa yang dilakukan petugas loket? Apakah ia boleh menghubungi unit akademik lewat pesan seperti dulu? Jika boleh, bukankah jalur pesan informal itu hidup lagi? Jika tidak boleh, bagaimana loket menyampaikan keterlambatan kepada unit akademik?

Silakan jawab. Setelah ini saya akan masuk ke pertanyaan terakhir, yaitu tentang asumsi target Anda.

## 5. Mahasiswa

> a. Hak ubah tidak dipegang satu orang saja, melainkan dibagi berdasarkan peran unit dan dicatat bersama kolom nama/unit pembaru untuk jejak audit. Petugas pemeriksa unit akademik (siapa pun petugas yang bertugas memeriksa berkas hari itu, sehingga tidak macet saat ada yang cuti) berhak mengubah status pemeriksaan. Loket tetap berhak menulis, tetapi dibatasi hanya pada status awal dan akhir layanan, bukan menyalin atau mengubah status pemeriksaan akademik.
>
> b. Daftar kode status baku & pemegang hak tulis: Daftar dan arti status ditetapkan secara resmi oleh Kepala Layanan, dengan pemisahan hak tulis tunggal agar tidak ada dua versi kebenaran:
>
> * Petugas Loket: menulis status awal "Diterima" (saat berkas masuk) dan status akhir "Disampaikan kepada pemohon" (saat hasil/surat diserahkan).
> * Petugas Pemeriksa Unit Akademik: menulis status proses pemeriksaan, yaitu "Sedang diperiksa", "Selesai verifikasi", dan "Perlu perbaikan" (wajib disertai keterangan alasannya).
>
> c. Penanganan saat status macet (> 1 hari kerja): Sesuai aturan batas waktu usulan, jika status belum berubah melewati 1 hari kerja:
>
> 1. Kepada mahasiswa, loket menyampaikan status apa adanya sesuai catatan bersama ("pembaruan belum diterima"), bukan menebak atau menyebut "Menunggu".
> 2. Loket tetap boleh menghubungi unit akademik lewat pesan sebagai alat konfirmasi/pengingat. Jalur ini tidak menghidupkan masalah lama karena pesan hanya berfungsi sebagai pemicu (trigger) agar unit akademik segera memperbarui tabel bersama—loket tetap dilarang mengedit tabel berdasarkan balasan pesan tersebut.

## 6. Claude (Kepala Layanan)

Jawaban yang rapi. Pembagian hak tulis berdasarkan peran sudah menutup risiko dua versi kebenaran, dan kolom nama pembaru memberi jejak yang bisa diperiksa. Saya juga setuju dengan cara Anda memperlakukan pesan: hanya sebagai pengingat, bukan sumber status. Itu pembedaan yang tepat.

Ada tiga catatan yang perlu Anda perbaiki di laporan:

1. **"Siapa pun petugas pemeriksa hari itu"** memang menghindari kemacetan saat ada yang cuti, tetapi tanggung jawabnya jadi kabur. Kalau semua orang berhak, sering tidak ada yang merasa wajib. Tuliskan bahwa ada **petugas pemeriksa yang bertugas per hari** menurut jadwal. Dialah yang bertanggung jawab, dan namanya tercatat.
2. **Ada status yang hilang.** Setelah "Selesai verifikasi", surat masih harus dibuat dan ditandatangani sebelum bisa "Disampaikan kepada pemohon". Siapa yang mencatat bahwa surat sudah siap? Jika tahap ini tidak tercatat, mahasiswa akan melihat "Selesai verifikasi", datang ke loket, lalu suratnya belum ada. Itu menjadi sumber komplain baru.
3. **Batas 1 hari kerja** adalah angka baru yang tidak ada di bukti B1–B4. Boleh dipakai, tetapi beri keterangan bahwa itu angka asumsi, sesuai ketentuan tugas.

**Pertanyaan 3 dari 3: Asumsi target**

Target Anda adalah komplain ketidaksesuaian status (IS) turun dari 30% menjadi ≤ 10% dalam 4 minggu. Saya ingin menguji apakah angka ini bisa dipercaya.

a. **Nilai awal.** Angka 30% berasal dari 6 dari 20 permohonan dalam **satu minggu** (B1). Apakah satu minggu cukup mewakili? Jika minggu itu ternyata minggu sibuk awal semester, nilai awal Anda bisa terlalu tinggi, dan "penurunan" nanti hanya karena minggu-minggu berikutnya lebih sepi. Lalu, tuliskan rumusnya secara tepat: apa pembilangnya, apa penyebutnya, dan dari mana datanya dihitung setelah perubahan?

b. **Indikator yang bisa membaik tanpa perbaikan nyata.** Ini yang paling saya khawatirkan. Setelah perubahan, loket membaca tabel yang sama dengan unit akademik. Artinya, informasi dari loket **pasti** sama dengan tabel, walaupun unit akademik terlambat mencatat selama 5 jam. Mahasiswa tidak lagi mendapat status yang berbeda, tetapi tetap mendapat status yang terlambat. Komplain IS turun, padahal masalah ketepatan waktu belum tentu selesai. Bagaimana Anda membedakan dua keadaan ini?

c. **Pertanyaan yang saya simpan tadi.** Jika unit akademik sendiri yang mencatat status, bagaimana Anda mengukur jeda antara saat keputusan sebenarnya dibuat dan saat status dicatat? Bukti tambahan apa yang perlu dikumpulkan selama 4 minggu itu supaya hasilnya bisa dinilai dengan jujur?

Silakan jawab. Ini pertanyaan terakhir. Setelah itu saya akan memberi kesimpulan rapat dan catatan untuk laporan Anda.

## 7. Mahasiswa

> Satu minggu (20 permohonan pada B1) memang belum tentu mewakili volume normal karena bisa terpengaruh lonjakan musiman (seperti awal semester). Karena itu, periode evaluasi ditetapkan 4 minggu sekaligus mengecek apakah volume 20 permohonan/minggu memang angka lazim.
>
> Jika unit akademik mencatat sendiri, jeda antara keputusan dibuat dan status dicatat memang tidak terlihat dari log tabel saja (karena keduanya terekam di waktu pencatatan). Untuk mengujinya secara jujur selama 4 minggu, bukti tambahan yang dikumpulkan adalah:
>
> 1. Audit silang stempel waktu (timestamp) berkas: Membandingkan jam/tanggal yang tertera pada lembar pemeriksaan fisik atau dokumen verifikasi unit akademik dengan jam input pada tabel bersama.
> 2. Proporsi kepatuhan pembaruan: Persentase permohonan yang statusnya diperbarui pada hari yang sama saat pemeriksaan dilakukan, serta rasio permohonan yang melewati batas waktu konfirmasi 1 hari kerja.
> 3. Keterangan petugas & rekap alasan kontak: Wawancara singkat dengan petugas loket/akademik untuk memvalidasi apakah hambatan teknis atau beban kerja masih membuat pencatatan tertunda, ditambah pencatatan alasan kontak pemohon (membedakan komplain status vs sekadar bertanya prosedur).

## 8. Claude (Kepala Layanan)

Terima kasih. Bagian c Anda jawab dengan baik. Audit silang stempel waktu adalah cara yang tepat untuk melihat jeda yang tidak tampak di tabel. Memisahkan alasan kontak (komplain status vs bertanya prosedur) juga penting, karena tanpa itu angka komplain Anda bisa tercampur dengan pertanyaan biasa.

Tetapi ada bagian yang belum terjawab, dan ada satu jebakan di jawaban Anda sendiri.

**1. Rumus indikator belum Anda tulis.** Saya minta pembilang, penyebut, dan sumber data. Usulan saya:

> **IS (%) = jumlah permohonan yang pemohonnya menghubungi loket karena menerima status berbeda ÷ jumlah permohonan masuk pada periode yang sama × 100%**
> Nilai awal: 6 ÷ 20 = 30% (B1).

Hitung **per permohonan, bukan per kontak**. B1 sendiri mengingatkan bahwa satu permohonan bisa tercatat di dua kelompok, jadi satu pemohon yang menghubungi tiga kali tetap dihitung satu. Sumber data setelah perubahan: rekap kontak loket yang mencatat nomor SA-xx dan alasan kontak. Dengan volume sekitar 20 per minggu, target ≤ 10% berarti paling banyak sekitar 2 komplain per minggu, atau sekitar 8 dari 80 permohonan dalam 4 minggu. Tulis angka absolutnya juga, supaya pembaca paham betapa kecilnya sampel ini.

**2. Masalah nilai awal belum selesai.** Evaluasi 4 minggu memeriksa keadaan **sesudah** perubahan. Itu tidak memperbaiki nilai awal yang hanya diambil dari satu minggu **sebelum** perubahan. Jika rekap loket minggu-minggu sebelumnya masih ada, hitung ulang IS dari situ. Jika tidak ada, tulis terus terang bahwa nilai awal 30% berasal dari satu minggu dan bisa jadi tidak mewakili.

**3. Pertanyaan b belum dijawab, dan ini paling penting.** Setelah perubahan, loket dan unit akademik membaca tabel yang sama. Jadi komplain "status berbeda" hampir pasti turun, walaupun pencatatannya tetap terlambat. Karena itu IS tidak bisa berdiri sendiri. Anda perlu **indikator pendamping tentang ketepatan waktu**, yang datanya sebenarnya sudah Anda siapkan lewat audit stempel waktu.

**4. Jebakan di ukuran kepatuhan Anda.** Anda mengusulkan "persentase status yang diperbarui pada hari yang sama". Coba terapkan pada SA-07: selesai pukul 10.00, tercatat pukul 15.00, masih di hari yang sama. Dengan ukuran Anda, **kasus yang menjadi bukti utama masalah justru dihitung patuh.** Ukurannya harus dalam jam, misalnya "persentase permohonan dengan jeda keputusan ke pencatatan ≤ 1 jam". Angka 1 jam itu asumsi, jadi beri keterangan. Selain itu, pastikan dulu lembar pemeriksaan fisik memang mencantumkan jam. B3 hanya menyebut isian identitas, jadi keberadaan jam di lembar itu juga masih asumsi.

**Kesimpulan rapat**

Usulan Anda **saya terima dengan perbaikan**. Diagnosisnya jujur, batas kajiannya jelas, dan solusinya menyentuh tata kelola, bukan sekadar alat. Sebelum laporan diserahkan, lengkapi hal berikut:

1. Pada **Diagnosis**, tandai penyebab jeda SA-07 sebagai dugaan yang perlu dikonfirmasi kepada petugas.
2. Pada **Usulan**, tambahkan petugas pemeriksa terjadwal per hari, status "Surat siap diambil" beserta pencatatnya, dan pesan yang hanya berfungsi sebagai pengingat.
3. Pada **Ukuran hasil**, tulis rumus IS dengan pembilang dan penyebut, nilai awal 6/20, target dalam persen dan angka absolut, serta indikator pendamping jeda dalam jam.
4. Beri keterangan **asumsi** pada batas 1 hari kerja, ambang 1 jam, volume 20 permohonan per minggu, dan jam pada lembar pemeriksaan.

Satu pengingat administratif: karena simulasi ini memakai LLM, lampirkan salinan sesi chat ini pada PDF Anda sesuai ketentuan tugas.

Rapat saya tutup. Kalau Anda mau, kirimkan draf bagian Ukuran Hasil setelah direvisi, dan saya periksa sekali lagi.

## 9. Mahasiswa

> Rumus indikator IS (dihitung per nomor permohonan, bukan per jumlah kontak):
>
> IS = (jumlah permohonan dengan ≥1 kontak karena status berbeda ÷ jumlah seluruh permohonan dalam periode) × 100%
>
> * Pembilang: Jumlah nomor permohonan (`SA-xx`) yang pemohonnya menghubungi loket minimal sekali karena menerima info status yang tidak cocok dengan catatan terakhir unit akademik saat itu.
> * Penyebut: Total seluruh permohonan yang masuk pada periode evaluasi.
> * Sumber data setelah perubahan: Rekap log kontak di loket per nomor permohonan yang wajib mencatat alasan kontak, menggunakan metode pencatatan yang sama seperti B1.

## 10. Claude (Kepala Layanan)

Rumusnya sekarang jauh lebih baik. Menghitung per nomor permohonan dengan syarat minimal satu kontak sudah sesuai dengan catatan B1, dan mewajibkan loket mencatat alasan kontak menutup risiko komplain tercampur dengan pertanyaan biasa. Ada empat hal yang masih perlu Anda perbaiki.

**1. Definisi pembilang masih terkena jebakan pertanyaan 3b.** Anda menulis status "tidak cocok dengan catatan terakhir unit akademik saat itu". Setelah perubahan, loket membaca tabel yang sama dengan unit akademik, jadi keadaan "tidak cocok dengan catatan" hampir mustahil terjadi. Akibatnya IS bisa turun ke nol walaupun pencatatan tetap terlambat 5 jam seperti SA-07. Bandingkan dengan **keputusan pemeriksaan yang sebenarnya**, bukan dengan catatan di tabel:

> Pembilang: jumlah nomor SA-xx yang pemohonnya menghubungi loket minimal sekali karena status yang ia terima berbeda dari hasil pemeriksaan yang sudah diputuskan unit akademik pada saat itu.

Dengan definisi ini, kasus seperti SA-07 tetap terhitung.

**2. Periode penyebut perlu dipertegas.** Permohonan yang masuk Jumat sore bisa dikomplain pada minggu berikutnya. Tetapkan aturannya, misalnya: setiap permohonan dihitung pada minggu ia masuk, dan kontak terkait permohonan itu tetap dihitung walaupun terjadi di minggu berikutnya.

**3. "Metode pencatatan sama seperti B1" adalah asumsi.** B1 tidak menjelaskan cara loket mencatat kontak. Beri keterangan bahwa Anda menganggap rekap B1 dibuat dengan cara yang sama, karena kalau caranya berbeda, nilai awal dan hasil tidak bisa dibandingkan.

**4. Bagian yang belum ada di draf ini:**
- Nilai awal: 6 ÷ 20 = 30% (B1, satu minggu).
- Target: ≤ 10%, atau sekitar ≤ 8 dari ±80 permohonan dalam 4 minggu (volume 20/minggu adalah asumsi).
- **Indikator pendamping:** persentase permohonan dengan jeda antara keputusan dan pencatatan ≤ 1 jam (ambang asumsi), dari audit stempel waktu. Tanpa indikator ini, laporan Anda tetap bisa membuktikan bahwa status sudah seragam, tetapi belum membuktikan bahwa status sudah tepat waktu, padahal ketepatan waktu juga diminta Kepala Layanan.

**Catatan teknis penulisan rumus.** Di LaTeX, kata-kata di dalam `\frac` akan menempel tanpa spasi. Gunakan `\text{}`:

```latex
IS = \left( \frac{\text{jumlah permohonan dengan} \geq 1 \text{ kontak karena status berbeda}}{\text{jumlah seluruh permohonan dalam periode}} \right) \times 100\%
```

Setelah keempat poin itu masuk, bagian Ukuran Hasil Anda sudah layak diserahkan.

## 11. Mahasiswa

> jadikan file docx

## 12. Claude

*(Claude menyusun laporan Word `Kajian_Surat_Aktif_Kuliah.docx` berisi empat bagian tugas, diagram alur as-is dengan batas kajian dan titik masalah P, serta tabel asumsi.)*

Laporan Word `Kajian_Surat_Aktif_Kuliah.docx` sudah jadi. Isinya mengikuti urutan tugas, yaitu Diagnosis, Batas Kajian, Usulan, dan Ukuran Hasil, dan semua perbaikan dari rapat tadi sudah dimasukkan:

- **Diagram alur** memakai jalur Pemohon, Loket, dan Unit Akademik. Titik masalah P ditandai di diagram, batas kajian diberi garis putus-putus merah, dan kegiatan di luar kajian diberi warna abu-abu.
- **Usulan** sekarang mencantumkan petugas pemeriksa yang bertugas sesuai jadwal. Status "Surat siap diambil" yang tadinya tidak ada sudah ditambahkan, dan pesan hanya dipakai sebagai pengingat.
- **Ukuran hasil** memakai definisi pembilang yang sudah diperbaiki, yaitu dibandingkan dengan keputusan sebenarnya, bukan dengan isi tabel. Ada juga aturan periode, target dalam persen dan angka absolut, serta indikator pendamping untuk jeda dalam jam.
- **Tabel asumsi** ada di bagian akhir, sesuai ketentuan tugas.

Sebelum dijadikan PDF, ada beberapa hal yang perlu Anda lakukan:

1. Isi nama, NIM, dan kelas di halaman pertama.
2. Ganti tulisan pengganti di bagian Sumber dengan tautan GitHub atau salinan sesi chat ini.
3. Dokumennya sekarang sekitar 3 halaman lebih sedikit. Halaman 4 hanya berisi tabel asumsi dan sumber. Jika dosen membatasi tepat 3 halaman, bagian itu bisa dipadatkan.
4. Target ketepatan waktu ≥ 90% dan pihak penerbit surat adalah asumsi saya, bukan dari diskusi kita. Ubah jika Anda punya angka atau informasi lain.

## 13. Mahasiswa

> sesi chat buatkan dalam link github publik

## 14. Claude

*(Claude menyiapkan salinan sesi ini sebagai file Markdown untuk diunggah ke repositori GitHub publik.)*
