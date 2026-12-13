SANN NineSix Studio Director Pro — paket aplikasi (bisa dipasang di layar utama)

ISI: index.html, manifest.webmanifest, sw.js, folder icons/  → semuanya harus diunggah BERSAMA dalam satu folder.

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
