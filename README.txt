SANN NineSix Studio Director Pro — paket aplikasi (bisa dipasang di layar utama)

ISI: index.html (encoder MP3 sudah tertanam; lame.min.js tetap disertakan sebagai cadangan, lisensi LGPL: lame.LICENSE.txt), manifest.webmanifest, sw.js, folder icons/  → semuanya harus diunggah BERSAMA dalam satu folder.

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
