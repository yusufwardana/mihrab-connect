# Mihrab Connect

Open-source digital information board and management tools for mosques,
built and maintained by [Yusuf Wardana](https://github.com/yusufwardana)
(COSMICLABS), Indonesia.

Mihrab Connect helps mosque administrators publish prayer schedules,
announcements, Friday officer rosters, events, and transparent cash
reports on a TV display — managed from a simple dashboard, with WhatsApp
submissions reviewed before they appear. It is designed for real mosque
operations: role-based access for the chair, treasurer, and caretaker,
offline-friendly display for low-end Android TV boxes, and data that stays
with the mosque when administrators change.

**Status:** actively maintained. The Board and Admin are live and were
validated in a pilot at Masjid Jami' Abdul Latief Al Furqon, Wuryantoro,
Wonogiri, Indonesia (November 2026). "Mihrab Connect" is the working name
of the project.

## What's inside

- **Board** — TV display: prayer times with adhan/iqamah countdown,
  announcement ticker and slides, cash transparency, event and Friday
  officer information. Vanilla HTML/CSS/JS with fallbacks for old WebViews
  (Android 6 set-top boxes).
- **Admin** — dashboard for announcements, cash book and handover, events,
  schedules, administrators, archive, and audit log, with per-admin PIN
  login and role permissions.
- **Finance** — QRIS cash categories and one-click cash handover.
- **WhatsApp intake** — Meta WhatsApp Cloud API webhook; submissions enter
  a review queue and only appear after approval.
- **Kiosk app** — Android kiosk (Kotlin) for TV boxes: autostart,
  fullscreen, remote configuration, watchdog, offline cache.
- **Backend** — Supabase/Postgres schema with row-level security
  (`docs/supabase-schema.sql`, migrations in `docs/migrations/`).

## License

[MIT](LICENSE) © 2026 Yusuf Wardana (COSMICLABS).

---

## Struktur produk

| Produk | Peran | Status (22 Nov 2026) |
| --- | --- | --- |
| Mihrab Connect Board | Papan informasi digital. Produk pertama. Fokus repo ini. | Live, P0 selesai |
| Mihrab Connect Admin | Dashboard pengelolaan. | Live, 8 layar |
| Mihrab Connect Finance | Keuangan dan kas. | P0 selesai (QRIS + Serah Terima) |
| Mihrab Connect Community | Jamaah dan komunikasi. | Dilewati user 22 Nov — menunggu nomor WA |
| Mihrab Connect Event | Kajian dan kegiatan. | P0 selesai |
| Mihrab Connect Archive | Arsip dan dokumentasi. | P0 selesai |

Tagline utama: **"Atur dari dashboard, kirim dari WhatsApp. Ganti pengurus,
data tetap di masjid."**

Palet: hijau gelap, emas lembut, putih hangat.

## Isi repo

| File | Isi |
| --- | --- |
| `docs/konsep-brand.md` | Konsep brand MIHRAB CONNECT (makna nama, positioning, 4 pilar, persona, suara, visual). |
| `docs/scope-board.md` | Dokumen scope Mihrab Connect Board (masuk/tidak masuk scope, batas teknis, kriteria selesai). |
| `docs/backend-spec.md` | Spesifikasi backend (model data, alur persetujuan, endpoint API, matriks izin, perilaku offline). |
| `docs/masjid-board-fitur-dan-usp.md` | Dokumen sumber: fitur utama & USP Masjid Board. |
| `docs/hasil-validasi-al-furqon.md` | Transkripsi setia hasil validasi di Masjid Al Furqon (22 Nov 2026). |
| `docs/supabase-schema.sql` | Skema Supabase (Postgres) dari spek backend — 14 tabel, RLS least-privilege (migrasi 003), data contoh. |
| `vercel-admin/` | Kode Admin live (Vercel, root `vercel-admin`): 12 file `api/`, 3 file `lib/`, `public/index.html`, `vercel.json`, README dengan daftar deviasi. |
| `vercel-board/` | Kode Board live (Vercel, root `vercel-board`, vanilla: `public/index.html` satu file + `api/board.js` + `lib/`, `vercel.json`; React sempat dipakai 23 Nov 2026 lalu di-rollback ke vanilla). |
| `frontend/masjid-board.html` | Export landing page Masjid Board v2, satu file (gambar inline; font masih dari Google, fallback bila offline). |
| `frontend/mihrab-connect-board.html` | Export prototipe Board P0, satu file mandiri penuh (font & gambar inline, tanpa dependensi eksternal). |
| `frontend/mihrab-connect-admin.html` | Export prototipe Admin P0, satu file (font masih dari Google, fallback bila offline; tanpa backend nyata). |

Dokumen PDF (7 halaman konsep brand, 5 halaman scope) adalah hasil render
dari dokumen-dokumen di atas dan tersimpan di workspace; repo ini menyimpan
sumber Markdown-nya agar bisa diedit dan dilacak perubahannya.

## Keputusan izin yang sudah dikunci (22 Nov 2026)

- Ketua BOLEH mencatat kas lewat dashboard saja (tidak lewat WhatsApp).
- Bendahara BOLEH mengirim kiriman WhatsApp bila nomornya terdaftar;
  kiriman tetap menunggu persetujuan ketua sebelum tayang.
- Penyedia WhatsApp dikunci 22 Nov 2026: Meta Cloud API langsung
  (resmi; Rp0 di volume pilot). Semua kiriman WhatsApp masuk
  "menunggu" dan disetujui ketua dari dashboard — karena Sarino,
  Gondes, dan Paijo memakai satu nomor yang sama,
  peran pengirim tidak bisa dibedakan dari nomor, jadi aturan spek
  "auto-tayang bila pengirim ketua" tidak berlaku untuk kiriman WA.
  Buat pengumuman dari dashboard tetap langsung tayang (pembuatnya
  jelas ketua).

## Status

- Landing page Masjid Board v2 sudah publik.
- Prototipe Board P0 (layar TV) selesai, lolos audit; temuan audit
  (panel simulasi di TV, overlay sholat, font offline) sudah diperbaiki.
- Board: 4 variasi tema selesai + terverifikasi live 23 Nov 2026
  20:13–20:27 WIB (commit afab0058 + perbaikan kontras d4a0a978) —
  gelap (default), terang, emas, biru-malam, dipilih lewat
  `?tema=`; kontras teks/latar utama tiap tema ≥4,5:1 (terang sempat
  cacat: baris passed 2,05:1, diperbaiki ke 5,90:1, terverifikasi
  ulang live). Tema default: **biru-malam** (dipilih founder 23 Nov
  2026; sebelumnya gelap).
- Board: REDESIGN React 19 + Vite 8 + Tailwind 4, selesai +
  terverifikasi live 23 Nov 2026 20:58–20:59 WIB (commit e7551d02)
  — hijau zamrud `#05261B`/`#0A3D2D`, emas `#D4AF37`, pola geometris
  Islami, siluet lengkung mihrab di kartu countdown, serif untuk nama
  masjid, ticker marquee, sistem tema `?tema=` dipertahankan. Data
  tetap asli dari `/api/board` (kas kosong → `Rp —`, QRIS null →
  empty state). Slide kajian + petugas Jumat DIKEMBALIKAN 23 Nov 2026
  21:15 WIB (commit 9cd4af6b, terverifikasi live): strip full-width
  antara kolom utama dan ticker, rotasi 9 detik + dot; `/api/board`
  kini memuat `petugas_jumat` (Jumat terdekat, khutbah = Dzuhur di
  tanggal itu); kajian tampil hanya bila ada yang tayang, petugas
  kosong tampil "Belum ada petugas Jumat". Slide poster pengumuman
  tetap tidak ada (pengumuman di ticker marquee).
- Board: ROLLBACK ke vanilla 23 Nov 2026 21:32 WIB (head c97bbe5f,
  terverifikasi live) — redesign React DIBATALKAN atas permintaan
  founder; `public/index.html` vanilla + config lama dipulihkan dari
  commit 79421873, 16 file React dihapus dari repo. Board kembali
  statis + fallback CSS WebView lama (STB Android 6 bisa lagi);
  `petugas_jumat` di API ikut kembali ke versi lama (tidak ada di
  payload — slide petugas Jumat tampil kosong seperti sebelumnya).
  History redesign tetap tersimpan (e7551d02, 9cd4af6b).
- Board: DESAIN VANILLA ikut mockup hijau-emas 24 Nov 2026 21:17 WIB
  (commit e25a7722, terverifikasi live) — pola geometris Islami halus
  di header + kartu countdown, bingkai lengkung mihrab di countdown,
  ornamen emas di bawah nama masjid, strip status jadi 3 pil (mode,
  murotal, koneksi), baris sholat berikutnya + Total Saldo lebih
  menonjol. Angka kas/QRIS mockup TIDAK dipakai (kas tetap `Rp —`).
  Perbaikan lanjutan 21:25 WIB (commit 110f0d60, terverifikasi live):
  teks baris sholat berikutnya putih terang di tema gelap (sebelumnya
  emas pucat di atas wash emas, terbaca redup). 4 tema + fallback CSS
  WebView lama tetap utuh; dot slide hanya indikator (tidak bisa
  diklik), rotasi 9 detik dan berhenti saat mode sholat.
- Board: adaptasi 5 ide Google Stitch 25 Nov 2026 (terverifikasi live) —
  Total Saldo jadi bar emas isi penuh dengan teks gelap (terang: teks
  warm white di atas emas gelap, kontras 5,82:1; gelap/biru-malam
  7,69:1; emas 10,63:1), label "WIB" di header jadwal dan
  "Transparansi" di header Info Masjid, kartu mini event/murotal
  mengisi ruang bawah (angka H- diperbesar), QRIS belum dikonfigurasi
  tampil sebagai placeholder garis putus-putus, lengkung mihrab ganda
  di kartu countdown. Export Stitch tersimpan di
  `stitch-export-2026-11-25/code.html` (referensi saja, tidak disalin
  ke Board); token desain di `docs/DESIGN.md`.
- Board: kartu mini 25 Nov 2026 — `.duo` diubah dari `flex:1` menjadi
  tinggi-isi (`flex:0 0 auto`) dan ruang bebasnya diberikan ke kartu
  countdown `.hero` (isi hero kini terpusat vertikal), supaya kartu
  mini event/murotal memeluk isinya dan tidak lagi tampak kosong di
  bawah; terverifikasi live 25 Nov 12:37–12:41 WIB (tema default + terang).
- Board: layout ponsel 25 Nov 2026 — teks menumpuk di layar ≤900px karena
  blok TV (di akhir stylesheet) menimpa media query: `.board height:100%`
  + `.page height:100dvh; overflow:hidden` mengunci Board setinggi viewport
  dan `.board font-size` jatuh ke 7,8px (bukan 14px). Perbaikan: blok
  `@media (max-width:900px)` dipindah ke SETELAH blok TV supaya menang,
  ditambah `height:auto` + `overflow:visible` di `.page`/`.board`,
  `.stage-wrap` jadi `display:block`, `.hero` tinggi-isi, dan header
  diperkecil (nama masjid 2em, jam 2,4em, countdown 3,2em). Transisi slide
  juga diperbaiki jadi cross-fade sejati (dulu slide lama hilang instan
  sementara slide baru masih opacity 0, panel tampak kosong ~0,7 dtk tiap
  9 dtk). Layout TV, 4 tema, dan fallback WebView lama tidak berubah.
- Board: komposisi font TV 25 Nov 2026 — skala font dasar TV naik dari
  0,81vw ke 0,95vw (1366px: ~11px → ~13px; 1920px: ~15,5px → ~18px) dan
  override TV yang dulu mengecilkan font dibalik: countdown 4,1em → 5,2em,
  nama sholat 2,5em → 3,1em, jam 3em → 3,4em, angka mini 1,7em → 2,2em,
  tanggal 1,08em → 1,25em; baris jadwal non-berikutnya dicerahkan
  (nama jadi `var(--warm)`, passed .48 → .68), teks murotal/kas/petugas/
  catatan slide dicerahkan dan diperbesar, padding `.b-main`/hero/mini
  dilegakan supaya strip kosong di kolom tengah terisi. Slide Jumat
  isinya dipusatkan vertikal; slide poster kosong tampil sebagai kartu
  judul di tengah (aturan `:has(#posterMeta:empty)`, browser modern saja,
  WebView lama tetap cap bawah). Layout ponsel, urutan cascade
  (fallback → TV → responsif), 4 tema, dan cross-fade tidak berubah.
- Board: selaraskan skala prototipe P0 25 Nov 2026 — skala dasar TV naik ke 1,02vw (ikut prototipe; 1366px ~13,9px, 1920px tetap cap 19px), nama masjid TV 3,0em → 3,1em; jam sholat 1,62em dan jam 3,4em ternyata sudah sama dengan prototipe, countdown 5,2em tetap (lebih besar dari prototipe 4,6em); tidak ada aturan pengecil TV ala prototipe (`data-hatch-target`) di Board live. Nama event di kartu mini diperkecil ke 0,8em supaya 'Ramadan 1448 H' tidak membungkus jadi 'H' sendirian di 1920px. Slide Jumat diubah dari center menjadi space-between (pemusatan ternyata masih menyisakan ruang kosong di bawah) + baris petugas lebih lega. Tidak ada konten contoh prototipe yang disalin; layout ponsel, urutan cascade, 4 tema, dan cross-fade tidak berubah.
- Board: motion v1 5 Des 2026 (port dari demo `your_files/mihrab-connect-board/board-motion-v1.html`, skill continuity-craft; Stitch tidak dipakai karena login Google tertahan) — cincin countdown 2 lapis di hero (luar emas ke adzan, dalam emas-lembut ke iqomah, `stroke-dashoffset` tiap detik) + odometer digit berubah; slide Info Masjid bertransisi geser+fade (keluar 450ms, masuk tertunda 200ms) dan dot kini bisa diklik; ticker berjalan marquee sungguhan (isi digandakan, durasi dari lebar konten, pause saat hover, fade tepi via mask); highlight baris jadwal berikutnya berpindah halus (transisi + geser 4px); dot pulsing di pill status; fallback `prefers-reduced-motion`. Bar linear hero diganti cincin; hitung mundur iqomah sudah eksplisit di Board live (fase MENUJU IQOMAH) dan dipertahankan — demo yang menampilkan 00:00:00 di jendela iqomah tidak diikuti. Tidak ada konten contoh demo yang disalin; layout ponsel, urutan cascade, 4 tema tidak berubah.
- Board: perbaikan cincin countdown 5 Des 2026 (cacat motion v1: angka membungkus 2 baris di TV/laptop karena wadah cincin min(24vh,240px) lebih sempit dari teks 5,2em) — cincin kini dekorasi latar hero (SVG absolute inset 0, `preserveAspectRatio="none"`, meregang jadi elips; rotasi -90° di `<g>` SVG, `vector-effect="non-scaling-stroke"` jaga garis 7/3); countdown di atasnya (`z-index:1`, `white-space:nowrap`, tetap 5,2em TV / 3,2em HP); matematika progres `setRings` tidak berubah; teks hero (label/nama/sub) juga `z-index:1` supaya elips tidak menutup teks.
- Kiosk APK sendiri (Mihrab Kiosk v1.0.0, 24 Nov 2026): app Android
  (Kotlin, minSdk 23) untuk STB — autostart + Home, fullscreen,
  config URL dari HP + perintah remote via Supabase (migrasi 004:
  kiosk_config/kiosk_status/kiosk_commands), watchdog, offline cache,
  auto refresh, branding COSMICLABS; tanpa lisensi per perangkat.
  APK release terverifikasi (apksigner VERIFIED, 630 KB, package
  id.cosmiclabs.mihrabkiosk); source di `kiosk-app/`; keystore hanya
  lokal (tidak di repo). Uji di STB masih menunggu.
- Spesifikasi backend selesai (10 halaman).
- Kit validasi untuk Masjid Al Furqon disetujui founder 22 Nov 2026.
- Validasi 22 Nov 2026: 4/4 kriteria pilot "Ya", persetujuan pilot
  ditandatangani pengurus Sarino — lolos pilot secara formal, tetapi
  jawaban wawancara kosong dan nama marbot pengirim WA belum tertulis
  (lihat `docs/hasil-validasi-al-furqon.md`).
- Admin tersambung Supabase + deploy Vercel 22 Nov 2026: proyek
  `mihrab-connect-admin` (team 0x's projects, git-linked ke repo ini,
  root `vercel-admin`, auto-deploy tiap push),
  https://mihrab-connect-admin-0xs-projects-798a67b4.vercel.app;
  env `SUPABASE_URL` + `SUPABASE_SERVICE_ROLE_KEY` terpasang. Layar:
  Beranda, Board, Jadwal, Kas, Pengurus, Persetujuan, Event, Arsip.
  API (12 file): pengumuman (GET/POST + setujui/tolak/akhiri),
  kas (GET/POST/PUT QRIS), serah-terima, event, jadwal, pengurus,
  log, arsip, board. Perlu login Vercel untuk membuka (Vercel
  Authentication aktif). Migrasi `kas_kategori.created_at` diterapkan
  22 Nov 2026 (API butuh kolom itu untuk urutan). Layar Jadwal kini
  punya tombol Simpan + form Tambah petugas (commit 2b52960e,
  terverifikasi live 22 Nov 2026 18:53–18:56 WIB; petugas tes sudah
  dihapus lagi, pengaturan tidak berubah).
- Finance P0 selesai + terverifikasi live 22 Nov 2026 19:47–19:48 WIB
  (commit d9d5880f, perbaikan fab16cb0 + 95c70b6f): QRIS per kategori
  (input + Simpan QRIS di kartu kas, status langsung berubah tanpa
  reload; Board membaca qris_url) dan Serah Terima 1 klik (form
  dari → ke + catatan, hanya dari ketua; saldo akhir per kategori
  dihitung per tanggal serah terima; riwayat + berita acara yang bisa
  dicetak). Bug saat verifikasi pertama: GET serah terima mengurutkan
  berdasarkan `created_at` yang tidak ada di tabel itu — diperbaiki
  (urutan per tanggal saja). Placeholder "Masjid Contoh An-Nur" dan
  angka 4/3 di Beranda diganti nama asli dan "…" agar tidak tampil
  angka salah saat data dimuat. Semua data uji dibersihkan (2 baris
  serah terima uji + URL QRIS uji dihapus; log aktivitas tetap
  sebagai jejak audit).
- Event P0 selesai + terverifikasi live 22 Nov 2026 20:09–20:18 WIB
  (commit da71ab2f Admin + 5c258c6b Board, perbaikan hapus 646d380a):
  layar Event di Admin (hari besar & event: tambah/ubah/saklar
  countdown/duplikasi ke tahun depan/hapus; kajian: tambah/ubah/status
  draf → tayang → selesai) dan slide "Kajian Berikutnya" di Board
  (muncul bila ada kajian tayang, rotasi jadi 4 slide). Bug saat
  verifikasi pertama: hapus memakai `window.confirm()` yang tidak
  muncul di browser sehingga hapus tidak pernah jalan — diganti
  konfirmasi dua langkah di tombol ("Hapus" → "Yakin hapus?").
  Data uji dibersihkan (3 baris event/kajian uji dihapus; yang
  tersisa hanya 2 event seed: Ramadan 1448 H dan Idul Fitri 1448 H).
- Archive P0 selesai + terverifikasi live 22 Nov 2026 20:38–21:02 WIB
  (commit 6baa1a02, perbaikan routing a1ccfffd, banner sukses
  ef94ccda): layar Arsip di Admin (daftar arsip tayangan dengan cari
  teks + filter jenis; Log Aktivitas dengan cari teks) dan GET
  /api/arsip (baris tersimpan + event yang tanggalnya sudah lewat
  sebagai turunan bacaan, bukan baris tersimpan); "Akhiri tayang"
  untuk pengumuman tayang (tayang → selesai + tulis baris arsip +
  log); kajian tayang → selesai otomatis masuk arsip. Bug saat
  verifikasi pertama: Setujui DAN Akhiri tayang sama-sama ditolak
  HTTP 405 — bukan salah kodenya, tapi rewrite lama di
  vercel-admin/vercel.json (`/api/:path*` → `/api/:path*`) menelan
  rute dinamis `[id]` sehingga permintaan dilempar ke index.html
  statis yang menolak POST; diperbaiki jadi satu fallback SPA yang
  mengecualikan `/api` (`/((?!api/).*)` → `/index.html`), dan semua
  rute `[id]` (setujui/tolak/akhiri) kini bekerja. Pelajaran: rute
  `[id]` belum pernah diuji live sebelum Archive P0 — semua rute
  dinamis harus diuji sekali saat dibuat. Temuan kecil: Setujui/Tolak
  tidak menampilkan banner sukses (hanya memuat ulang) — diperbaiki
  di ef94ccda. Data uji dibersihkan (2 pengumuman uji + 1 kajian uji
  + 2 baris arsip uji dihapus; arsip/pengumuman/kajian kembali 0;
  log aktivitas tetap sebagai jejak audit).
- Buat pengumuman dari dashboard selesai + terverifikasi live 22 Nov
  2026 21:13–21:14 WIB (commit 2abfdd8b): POST /api/pengumuman (isi
  wajib, jenis default "Pengumuman") + form "Buat pengumuman" di layar
  Persetujuan (textarea + select jenis + tombol "Tayangkan"). Dibuat
  dari dashboard langsung berstatus tayang sebagai ketua (preseden
  spek §4.3: kiriman ketua auto-tayang; dashboard hanya dioperasikan
  ketua), dengan catatan jujur di bawah form. Alur penuh terverifikasi
  live: buat dari form → tampil di Board (slide INFO MASJID + ticker)
  → Akhiri tayang → masuk Arsip, dengan log "Menambah pengumuman"
  dan "Mengakhiri tayang". Validasi isi kosong ditahan browser
  (tooltip native "Please fill out this field"); server juga menolak
  400. PUT edit pengumuman selesai (lihat di bawah). Data uji dibersihkan
  (1 pengumuman uji + 1 baris arsip uji dihapus; pengumuman/arsip
  kembali 0; log tetap sebagai jejak audit).
- Edit pengumuman selesai + terverifikasi live 22 Nov 2026
  21:39–21:40 WIB (commit c513b2fd): PUT /api/pengumuman (isi dan/atau
  jenis) + tombol "Ubah" dengan form edit inline di layar Persetujuan.
  Hanya status menunggu/draft yang bisa diubah (tayang harus diakhiri
  dulu, selesai sudah masuk arsip — server menolak 409). Terverifikasi
  live: ubah pengumuman menunggu (isi + jenis Pengumuman → Kegiatan)
  berhasil dan tetap menunggu; pengumuman tayang tidak punya tombol
  Ubah; log "Mengubah pengumuman" tercatat. Data uji dibersihkan
  (2 pengumuman uji + 1 baris arsip uji dihapus; pengumuman/arsip
  kembali 0; log tetap sebagai jejak audit).
- Login Admin khusus selesai + terverifikasi live 22 Nov 2026
  23:02–23:18 WIB: pilih nama pengurus + PIN 6 digit (hash scrypt,
  bukan teks), sesi HMAC 12 jam via cookie httpOnly, kunci 15 menit
  setelah 5 PIN salah, Ganti PIN sendiri + Reset PIN oleh ketua. Peran
  ikut matriks spek: ketua semua layar; bendahara Beranda/Jadwal/Kas/
  Arsip/Board; marbot Beranda/Jadwal/Board saja. Semua endpoint Admin
  wajib login; log tercatat atas nama pengurus yang login. Migrasi 002
  diterapkan (kolom pin_hash, pin_salt, pin_gagal, pin_terkunci_sampai);
  ADMIN_SESSION_SECRET sudah diset di Vercel (Production + Preview).
  PIN awal 3 pengurus terpasang (diserahkan ke founder 22 Nov 2026
  untuk dibagikan; ketua bisa reset PIN dari layar Pengurus). Login
  Vercel (SSO) DIMATIKAN 22 Nov 2026 23:19 WIB setelah login baru
  terverifikasi — Admin kini publik dengan login PIN sebagai satu-satunya
  penjaga. Dua cacat UI ditemukan saat verifikasi pertama dan sudah
  diperbaiki + diverifikasi ulang: dashboard sempat berkedip sebelum
  login, dan error PIN salah sempat muncul terlambat di Beranda.
  Deploy pertama (commit e5cfacc0) GAGAL karena batas 12 function di paket
  Hobby Vercel (18 file api/) — diperbaiki dengan menggabungkan
  endpoint jadi 11 function (dispatcher api/auth.js + api/pengumuman/
  [id]/aksi.js + rewrite di vercel.json), tanpa mengubah URL maupun
  peran. Jangan tambah file api/ baru tanpa menggabungkan.
- Board live di Vercel 22 Nov 2026: proyek `mihrab-connect-board`
  (team 0x's projects, git-linked ke repo ini, root `vercel-board`),
  https://mihrab-connect-board-0xs-projects-798a67b4.vercel.app —
  publik tanpa login (SSO protection dimatikan); data dari function
  `/api/board` sendiri di proyek itu (bukan dari domain Admin, karena
  Admin dilindungi login Vercel); panel simulasi dihapus, data dari
  Supabase, poll 60 detik. Data pilot terisi 22 Nov 2026 19:15 WIB,
  dikoreksi 19:29 WIB dari shareloc user: Masjid Jami' Abdul Latief
  Al Furqon, Ploso, Mlopoharjo, Wuryantoro, Wonogiri 57661, koordinat
  -7.89367, 110.84866; Ketua Sarino, Bendahara Gondes, Marbot Paijo
  (nomor WA terdaftar); pengurus contoh + transaksi
  uji Rp1.000 dihapus.
- WhatsApp: penyedia dikunci 22 Nov 2026 (Meta Cloud API langsung,
  resmi; Rp0 di volume pilot) — lihat "Keputusan izin" di atas.
  Backend webhook + intake + status + notifikasi SELESAI 25 Nov 2026
  (service Vercel baru `mihrab-connect-whatsapp`, root
  `vercel-whatsapp`, commit bc1855e7, deploy READY, webhook
  https://mihrab-connect-whatsapp-0xs-projects-798a67b4.vercel.app/api/whatsapp
  — fail-closed terverifikasi live: verify 403, webhook 403,
  notifikasi 503). BELUM BISA dipakai end-to-end: nomor HP baru
  khusus masjid BELUM ADA (per 22 Nov 2026 21:30 WIB), akun Meta
  Business + kartu pembayaran belum ada, dan env
  `SUPABASE_SERVICE_ROLE_KEY` belum disalin ke proyek baru (nilai
  tidak bisa dibaca lewat tool — salin manual dari proyek Admin,
  lihat `vercel-whatsapp/README.md`). Perhatian saat beli SIM:
  jangan didaftarkan di aplikasi WhatsApp biasa (nomor Cloud API
  harus belum pernah terdaftar di WA).
- Community DILEWATI user 22 Nov 2026 20:22 WIB ("Lewati Community,
  ke Archive"): fungsi intinya (kirim WhatsApp + notifikasi) terblokir
  penyedia — kini penyedia sudah dipilih, tetapi Community tetap belum
  dibangun; yang sudah ada hanya sisi persetujuan (draft → antrean →
  tayang). Dibuka lagi bila nomor WA sudah ada.
- Stack Admin dikunci 22 Nov 2026: Vercel + Supabase (tier gratis),
  hosting ikut Vercel.
- Keputusan terbuka: brand final.
- Menunggu / belum dikerjakan: instalasi TV
  Board di Masjid Al Furqon (masjid setuju pasang, belum tercatat
  terpasang; rencana perangkat: STB ZTE B860H v2.1 sudah unlock
  (RAM belum diketahui; analisis 23 Nov 2026: layak, fallback CSS
  WebView lama sudah kembali lewat rollback 23 Nov; keputusan 24 Nov
  2026: tanpa kiosk — browser bawaan + app pinning, Board dibuka
  manual setelah restart/mati lampu; panduan instalasi PDF 5 halaman
  selesai 24 Nov 2026); celah bukti validasi (satu contoh insiden tercatat,
  lingkari LOLOS PILOT di formulir, tanggal tanda tangan Sarino,
  fitur paling dibutuhkan + keberatan terbesar).
- Selesai 23 Nov 2026: login Admin per pengurus terverifikasi live
  22 Nov 23:02–23:18 WIB + SSO Vercel Admin dimatikan 22 Nov 23:19 WIB;
  RLS diperketat 23 Nov 12:46 WIB (migrasi 003: hapus policy starter,
  authenticated hanya SELECT konten publik, pengurus/kas/log/arsip
  ditolak penuh untuk akses langsung; Admin/Board tidak berubah
  karena memakai service_role).
