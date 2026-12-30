# landing-ulama

Landing page resmi **Yayasan Unggul Amanah** — `https://unggulamanah.or.id`.

Situs statis (HTML + CSS tanpa dependensi eksternal) yang disajikan oleh nginx hardened di dalam Docker.
Tidak ada framework, tidak ada build step, tidak ada JavaScript.

## Isi repo

```
.
├── docker-compose.yml      # stack "landing-unggulamanah" (nginx-unprivileged, port host 8093)
├── .env.example            # contoh variabel (HTTP_PORT), salin ke .env
├── nginx/default.conf      # vhost unggulamanah.or.id + header keamanan + aturan cache
└── site/                   # konten yang disajikan (mount read-only)
    ├── index.html
    ├── 404.html
    ├── robots.txt
    ├── sitemap.xml
    └── assets/
        ├── style.css
        ├── logo.jpg
        └── icon-48x48.png
```

## Menjalankan

```bash
cp .env.example .env      # HTTP_PORT=8093
docker compose up -d
docker compose ps
```

Verifikasi lokal (tanpa mengubah DNS/hosts):

```bash
curl -sS -o /dev/null -w "%{http_code}\n" -H "Host: unggulamanah.or.id" http://127.0.0.1:8093/
```

## Alur deploy

1. Ubah konten di `site/` (atau `nginx/default.conf`).
2. Commit & push ke `main`.
3. Di server: `git pull` pada direktori stack, lalu:
   - perubahan `site/` → langsung berlaku (bind mount read-only);
   - perubahan `nginx/default.conf` → `docker exec landing-unggulamanah-web nginx -s reload`;
   - perubahan `docker-compose.yml` → `docker compose up -d`.

## Kanal & CTA (funnel)

Semua CTA konversi diarahkan ke **WhatsApp CS `0813-2170-5119`** (`https://wa.me/6281321705119`) dengan pesan pramuat, dan funnel sekunder ke **Instagram `@unggulamanah`**.

| Penempatan | Teks | Tujuan |
|---|---|---|
| Header (kanan) | Chat CS | WhatsApp |
| Hero | Salurkan Donasi via WA | WhatsApp (pesan: menyalurkan donasi) |
| Hero (sekunder) | Lihat Program | anchor `#program` (navigasi internal) |
| Panel donasi | Donasi via WhatsApp / DM Instagram | WhatsApp / Instagram |
| Kontak | kartu WhatsApp CS, Instagram, Facebook | masing-masing kanal |
| Footer | WhatsApp CS · 0813-2170-5119, Instagram | WhatsApp / Instagram |
| Tombol mengambang (FAB) | Chat CS | WhatsApp |
| Halaman 404 | Chat WhatsApp CS | WhatsApp |

Nomor ditulis dalam format internasional pada tautan (`wa.me/6281321705119`) dan format lokal pada teks (`0813-2170-5119`). Jika nomor berubah, ganti di ketujuh lokasi (cari `wa.me/`).

## Catatan operasional

- **Encoding**: semua berkas **UTF-8 tanpa BOM**. Jangan melewati `Get-Content`/`Set-Content` PowerShell 5.1 untuk mengedit (round-trip memakai codepage ANSI dan merusak karakter seperti `—` menjadi `â€"`); gunakan editor atau tool yang menulis UTF-8 secara eksplisit.
- **Cache aset**: CSS/JS dikirim `max-age=3600` tanpa `immutable`, sehingga aman untuk deploy konten. Gambar/font memakai `immutable` 7 hari. Saat mengubah `style.css`, naikkan query `?v=` pada `<link>` di `index.html` dan `404.html` agar cache browser lama tidak terpakai.
- **Header keamanan**: HSTS, CSP (`default-src 'self'`, tanpa `unsafe-inline`), X-Frame-Options, nosniff, Referrer-Policy. Karena itu **jangan** memakai `style="..."`, `<style>` inline, `<script>` inline, atau aset dari domain lain.
- **Edge**: domain berada di belakang Cloudflare Tunnel; host ini tidak membuka :80/:443.
- **Data non-publik**: `.env` tidak di-commit. Sistem relawan/donasi (`relawan.unggulamanah.or.id`) bersifat **internal** — jangan ditautkan dari situs publik. Rekening/alamat resmi belum dicantumkan di situs; konfirmasi selalu lewat WhatsApp CS atau Instagram.

## Legalitas

Yayasan Unggul Amanah — SK Kementerian Hukum dan HAM RI No. AHU-0008856.AH.10.04 Tahun 2021.
