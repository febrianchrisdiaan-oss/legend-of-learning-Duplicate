# Legends of Learning

## Deploy frontend ke Vercel

1. Import repository ini ke Vercel dan biarkan **Root Directory** tetap di root repository.
2. Atur environment variables berikut di Vercel (Production, Preview, dan Development sesuai kebutuhan):
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
   - `VITE_AUTH_URL`
   - `VITE_SERVER_URL` — URL WebSocket publik server game, menggunakan `wss://`.
3. Deploy. `vercel.json` menjalankan build client dan menyajikan hasilnya sebagai SPA.
4. Tambahkan domain Vercel ke daftar redirect URL yang diizinkan pada konfigurasi Supabase/Auth.

Contoh nilai variabel tersedia di [`.env.example`](./.env.example). Jangan mengisi file contoh dengan kredensial asli atau mengunggah file `.env`.

## Deploy server game

Server Colyseus harus berjalan sebagai proses Node.js persisten pada hosting yang mendukung WebSocket; jangan deploy proses ini sebagai Vercel Function. Deploy direktori repository yang sama di hosting server terpisah dengan:

- Build command: `npm run build:server`
- Start command: `npm run start --prefix server`

Server memakai `PORT` yang disediakan platform. Set `VITE_SERVER_URL` di Vercel ke alamat `wss://` server tersebut, lalu redeploy frontend.

## Pengembangan lokal

- `npm run dev` menjalankan client dan server.
- `npm run build` membangun client dan server.
