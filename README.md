# CUSCUS REPORT CENTER — PWA shell

## Isi
- `index.html`: dashboard HTML awal yang diberi identitas CUSCUS REPORT CENTER dan panel panduan instalasi.
- `manifest.webmanifest`: metadata instalasi PWA.
- `sw.js`: service worker untuk app shell/offline cache dan menerima Web Push.
- `icons/`: ikon aplikasi.

## Deploy
Upload seluruh isi folder ke root repository GitHub Pages (atau hosting HTTPS lain). Jangan hanya upload `index.html`; manifest, service worker, dan folder icons harus berada di path yang sesuai.

## Batasan yang perlu diketahui
Ini adalah fondasi PWA, bukan sistem produksi yang sudah tersambung ke Supabase. Login username saja belum aman untuk autentikasi sebenarnya dan data dashboard HTML awal masih lokal. Jadwal push otomatis, pembatalan reminder saat report masuk, dan akun creator harus diselesaikan dengan Supabase Auth/Edge Functions atau backend push terjadwal, tabel langganan push, serta RLS. Notifikasi iOS memerlukan iOS/iPadOS 16.4+, aplikasi ditambahkan ke Home Screen, dan izin notifikasi diberikan. Browser/OS dapat membatasi suara dan getaran; alarm berulang yang dijamin berbunyi saat aplikasi ditutup tidak dapat dijanjikan.
