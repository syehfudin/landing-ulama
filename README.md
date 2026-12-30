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

## Catatan operasional

- **Cache aset**: CSS/JS dikirim `max-age=3600` tanpa `immutable`, sehingga aman untuk deploy konten. Gambar/font memakai `immutable` 7 hari. Saat mengubah `style.css`, naikkan query `?v=` pada `<link>` di `index.html` dan `404.html` agar cache browser lama tidak terpakai.
- **Header keamanan**: HSTS, CSP (`default-src 'self'`, tanpa `unsafe-inline`), X-Frame-Options, nosniff, Referrer-Policy. Karena itu **jangan** memakai `style="..."`, `<style>` inline, `<script>` inline, atau aset dari domain lain.
- **Edge**: domain berada di belakang Cloudflare Tunnel; host ini tidak membuka :80/:443.
- **Data non-publik**: `.env` tidak di-commit. Sistem relawan/donasi (`relawan.unggulamanah.or.id`) bersifat **internal** — jangan ditautkan dari situs publik. Rekening/alamat/kontak resmi belum dicantumkan di situs; hanya kanal terverifikasi (Instagram, Facebook).

## Legalitas

Yayasan Unggul Amanah — SK Kementerian Hukum dan HAM RI No. AHU-0008856.AH.10.04 Tahun 2021.
