SANNMAUL Director Studio Pro — paket aplikasi (bisa dipasang di layar utama)

ISI: index.html (encoder MP3 lamejs sudah tertanam, lisensi LGPL: lame.LICENSE.txt), manifest.webmanifest, sw.js, folder icons/  → semuanya harus diunggah BERSAMA dalam satu folder.

PEMASANGAN BUTUH ALAMAT https. Tidak bisa dari file lokal atau pratinjau Claude.

OPSI A — GitHub Pages (bisa dari HP, gratis)
1. Buka github.com → buat repositori baru (Public), mis. "sann-studio".
2. Add file → Upload files → pilih SEMUA isi paket ini (termasuk folder icons) → Commit.
3. Settings → Pages → Source: "Deploy from a branch" → Branch: main / (root) → Save.
4. Tunggu 1–2 menit; alamatnya https://NAMAANDA.github.io/sann-studio/

OPSI B — Netlify Drop (paling cepat dari komputer)
1. Ekstrak ZIP ini jadi folder.
2. Buka app.netlify.com/drop lalu seret foldernya. Anda langsung mendapat alamat https.

PASANG DI HP (Chrome Android): buka alamatnya → menu ⋮ → "Pasang aplikasi" / "Tambahkan ke layar utama".
iPhone (Safari): tombol Bagikan → "Tambah ke Layar Utama".
Komputer (Chrome/Edge): ikon pasang di kolom alamat.

PENTING
- Data proyek tersimpan per alamat. Proyek yang dibuat di tempat lain (pratinjau Claude / file lokal) TIDAK ikut pindah:
  di tempat lama: Settings → Cadangan proyek → Unduh; di alamat baru: Settings → Pulihkan dari cadangan.
- Setelah memperbarui index.html, naikkan VERSION di sw.js (mis. sann-v2) agar HP memuat versi terbaru.


VERSI 2.3
- Setelan > Data > Penyimpanan: pilihan menghapus rekaman atau semua data saat aplikasi ditutup, dan tombol Kosongkan semua sekarang.
- Gaya cerita baru: Stand up comedy.
- Diperbaiki: pembaruan aplikasi tidak lagi menghapus cache aplikasi lain di alamat github.io yang sama.

VERSI 2.2
- Daftar suara hanya berisi karakter (24 nama), tiap nama punya suara dasar dan ciri sendiri. Iklan, berita, informasi, dan dongeng dipilih lewat Gaya cerita.
- Artikulasi: ujung kata tidak lagi terpotong terlalu dekat, singkatan (TV, DNA) tidak lagi diubah, arahan gaya dipersingkat dan diberi "natural, clear diction".
- Tombol Salin naskah, dan saran gaya cerita dari isi naskah.

VERSI 2.1
- 40 karakter suara bernama (20 pria, 20 wanita) dengan umur dan kecocokan, bisa disaring per kategori.
- Arahan sutradara: 160 pilihan dalam 8 kelompok (Audio Studio, opsional).
- Aturan pembacaan dan Narator aktif diringkas.
- Selesai generate, halaman menggulir ke Master narasi; saat diputar muncul batang suara dan kalimat yang sedang dibaca.

VERSI 2.0
- Tampilan baru dan ikon baru. Huruf Orbitron & Exo 2 dimuat dari Google Fonts (tanpa internet pertama kali, dipakai huruf bawaan HP).
- API key sekarang di Dashboard.
- Script Editor: tombol Tempel, Hapus semua naskah, dan Kembalikan.
- Dibuang: berkas ganda (ikon di folder utama, lame.min.js yang sudah tertanam) dan kode lama yang tidak terpakai.

VERSI 1.7
- Nama aplikasi menjadi SANNMAUL Director Studio Pro (data proyek tetap).
- Gaya bawaan narator yang menyebut "Indonesia" dihapus, agar tidak ikut ke suara karakter dan dubbing bahasa lain.
- Notifikasi "Generate selesai" tidak lagi muncul dua kali.

VERSI 1.6
- Tiap karakter punya 3 pilihan suara.
- Gaya cerita yang tidak cocok dengan suara narator tidak bisa diklik.
- Cerita lebih dari 3 tokoh: tiap tokoh memakai karakternya sendiri.
- Usia di naskah, mis. "MITA (50 tahun):", menentukan karakter (50 tahun ke atas = nenek/kakek).

VERSI 1.5
- Audio Studio berurutan: 1. Suara tiap tokoh, 2. Gaya cerita, 3. Buat suara.
- Gaya cerita berlaku untuk semua suara; ketuk lagi untuk melepas.
- AUTO/PRO Director, geser kecepatan/nada, dan kontrol emosi per scene dihapus.
- Mode hemat dan Emosi otomatis berbentuk chip ON/OFF.

VERSI 1.4
- Tombol Mode hemat dan Emosi otomatis di bawah Generate.
- Saat membuat suara, hanya Batal yang bisa ditekan.
- Keterangan dalam [ ] tidak dibaca; emosi di dalamnya dipakai sebagai gaya, keterangan kejadian hanya memicu efek suara yang cocok.
- Emosi otomatis bawaan MATI, agar hasil Generate sama dengan saat suara dites. Preset gaya ditambahkan ke gaya karakter narator, tidak menggantikannya.

VERSI 1.3 — SUARA ASLI, SESUAI PILIHAN
- Suara tidak lagi diubah nada/temponya setelah dibuat Google (penyebab suara seperti robot).
- Satu karakter = satu suara Gemini + satu gaya pendek, sama di tombol contoh, Generate, dan Dubbing.
- Preset gaya hanya mengubah cara bercerita dan jeda; suara yang dipilih tidak diganti.
- Perancangan suara otomatis (Voice design) dilepas agar hasil bisa diprediksi. Suara bawaan Gemini tidak ada yang benar-benar suara anak kecil.
- Kartu status hasil, bunyi dan notifikasi saat selesai, serta kotak Mode hemat di Audio Studio.

VERSI 1.2.2
- Dihapus: kartu "Uji kemiripan suara" (berisi nama suara lama), pengukur nada semua suara, dialog dubbing lama, preset gaya lama, dan kode lain yang sudah tergantikan.
- Diperbaiki: di HP, contoh suara karakter bisa gagal terputar otomatis.

VERSI 1.2.1
- Daftar "Pilih karakter suara" dan pilihan suara pemeran sekarang berisi karakter (menggantikan nama suara lama). Kartu dan tombol tambahan dihapus.
- Narator ikut nada dan tempo karakter yang dipilih.

VERSI 1.2 — KARAKTER SUARA, GAYA CERITA, DUBBING DUA VERSI
- 20 karakter suara (anak, remaja, Gen Z Jaksel, bapak, ibu, kakek, nenek, pendongeng, iklan, berita, informasi) dipilih otomatis dari nama tokoh, bisa diganti. Suara khas dirancang lewat Gemini Voice design saat contoh diputar (model 3.8).
- 21 gaya cerita dan 4 contoh naskah (dialog, dongeng, iklan, berita).
- Dubbing: satu tombol menghasilkan versi Indonesia dan versi bahasa pilihan; naskah di editor tidak diubah. Instruksi "Indonesia" tidak lagi ikut ke suara bahasa lain.
- Perkiraan sisa batas API dan menit audio (Google tidak menyediakan angka sisa kuota).
- Batas per menit dari Google tidak lagi dianggap kuota harian habis.

VERSI 1.1.1 — PERBAIKAN SUARA TOKOH
- Tombol "Ukur nada semua suara" (menggantikan "Ambil info nada dari Google" yang memakai alamat API yang tidak ada): membacakan satu kalimat per suara (±30 permintaan, sekali saja), mengukur nada dan kecerahan, lalu dipakai untuk memilih suara tokoh yang paling berjauhan dan untuk tombol "Pilih pria bernada tinggi".
- Pemilihan suara otomatis: jarak terukur jadi pertimbangan utama, usia hanya bonus kecil.
- Persona suara per tokoh jauh lebih kontras (nada, tempo, tekstur) dan kecepatan bicara berbeda per tokoh (0,90–1,10).
- Audisi tokoh memakai kalimat asli tiap tokoh dari naskah (dengan emosinya), bukan satu kalimat yang sama.
- Audio di HP: kunci pemutaran dibuka saat tombol ditekan, supaya audisi dan pratinjau tidak diblokir browser.

VERSI 1.1 — DUBBING BAHASA LAIN
- Tombol "🌐 Dubbing bahasa lain" di tab Studio: naskah diterjemahkan dengan Gemini (16 bahasa), lalu dibuat sebagai proyek baru dengan tokoh dan suara yang sama. Proyek asli tidak berubah. Bisa dibatalkan; jika gagal tidak ada proyek setengah jadi.
- Proyek dubbing otomatis melewati kamus pelafalan dan eja angka khusus bahasa Indonesia.
- Hasil terjemahan sebaiknya dibaca ulang oleh orang yang menguasai bahasanya.

VERSI 1.0.1 — PERBAIKAN
- Ekspor WAV/MP3: umpan balik langsung saat tombol ditekan (status "Menyiapkan…", bar progres, tombol terkunci agar tidak ditekan dua kali).
- Uji mandiri tidak lagi bergantung pada pengaturan perangkat (mode satu narator, kamus bawaan, eja angka, perpustakaan tokoh); hasil yang gagal tampil paling atas dengan tombol "Salin hasil yang gagal".
- Tab Setelan tidak lagi bisa ter-reset sendiri saat dipilih.

VERSI 1.0 FINAL — RINGKASAN PERUBAHAN
- Ekspor MP3: encoder tertanam di index.html, berjalan di worker, bitrate otomatis aman untuk 24 kHz, ada tombol "Unduh WAV saja" bila gagal, dan tombol "Unduh ulang".
- Suara tokoh: urutan suara dibuat paling berbeda, nada dan ciri suara otomatis per tokoh, peringatan suara mirip, Audisi (tokoh proyek / semua suara pria / semua suara wanita), Perpustakaan tokoh lintas proyek.
- Pelafalan: kamus bawaan ±70 istilah (Latin, ilmiah, Jepang), pindai naskah, ekspor/impor kamus, eja angka-tanggal-uang-satuan-singkatan.
- Emosi dan intonasi: deteksi emosi lokal lebih peka, peta emosi per baris (ketuk untuk ganti), take per baris, preset gaya cerita.
- Alur kerja: pra-periksa naskah (juga memblokir Generate bila ada masalah serius), peringatan dialog tanpa tanda kutip, layar tetap menyala saat Generate.
- Tampilan: tab Suara dan tab Setelan dibagi menjadi sub-tab, banner jaringan ringkas dan bisa ditutup.
- Uji mandiri engine: 47 uji (Setelan → Uji).

CATATAN PENTING
- Format naskah: dialog harus berlabel dan diapit tanda kutip, mis.  RIN: "Halo."  Tanpa tanda kutip, semua tokoh dibaca satu suara.
- Kualitas suara, emosi, dan intonasi ditentukan model Gemini; cek dengan Audisi dan satu episode pendek sebelum proyek besar.
