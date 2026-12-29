# Bot-Wa-Home-Droid-Server-Android-{Untuk Store/Jualan online]

Pembaruan Khusus untuk Homedroid

✅ Web Dashboard bawaan (http://<IP-HP>:3000) (web.js):

✔ Menampilkan QR Code gambar (SVG tajam) atau kode pairing 8 digit langsung di browser — jadi tidak perlu scan QR ASCII di terminal HP.
✔ Tombol nyalakan/matikan auto-reply, Reset Sesi WA, dan Aktifkan Lagi chat yang sedang di-pause (handoff CS).
✔ Pantau status koneksi, statistik pesan/order hari ini, pemakaian RAM, dan uptime.
✔ Editor store.json langsung di browser dengan validasi JSON & hot-reload otomatis.
✔ Dilengkapi proteksi password (DASHBOARD_PASSWORD) serta endpoint publik /health.

✅ Ramah memori & penyimpanan HP (storage.js): Penulisan state.json di-batch (STATE_FLUSH_MS=5000) dan log aktivitas hanya disimpan di RAM (maks 50 baris) agar storage internal HP lebih awet.

✅ Tanpa addon native berat: Hanya memakai paket pure JS/WASM (baileys, dotenv, pino, qrcode), aman untuk Alpine Linux di HP arm64-v8a maupun armeabi-v7a.

✅ Siap pakai di Homedroid Deployments: Dilengkapi pipeline.json (otomatis menjalankan npm run check & npm test sebelum bot start) dan start-alpine.sh jika ingin dijalankan manual dari Terminal Alpine Linux.


Verifikasi

🔴 npm install: 81 paket terpasang, 0 vulnerability.

🔴 npm run check && npm test (test-bot.js): lulus (uji auto-reply, jam buka/tutup, batched storage & ring-buffer log RAM, /health, login password, render QR SVG, toggle auto-reply, dan edit store.json lewat API). (Koneksi langsung ke WhatsApp belum diuji di sini karena perlu scan QR / pairing code dengan nomor WA Anda.)




Cara Pasang di Homedroid (Ringkas)

1. Buka dashboard Homedroid di http://<IP-HP>:8800 → menu Deployments → buat deployment baru.
2. Pilih Upload archive → unggah bot-wa-hijab-homedroid.tar.gz.
3. Atur Runtime: Node.js, Port: 3000, Start command: npm start.
4 .Tambahkan Environment Variables 👇
  Environment Variables
  PORT=3000
DASHBOARD_PASSWORD= Buat Passwowrd Kamu Sendiri
LOGIN_METHOD=qr
ADMIN_NUMBERS=6281234567890
TIMEZONE=Asia/Jakarta
AUTH_DIR=/srv/bot-wa-hijab-data/auth
DATA_DIR=/srv/bot-wa-hijab-data/data
STORE_PATH=/srv/bot-wa-hijab-data/store.json

5. Setelah berjalan, buka http://<IP-HP>:3000, login, lalu scan QR code dari HP WhatsApp bisnis Anda.

ss

<img width="932" height="381" alt="image" src="https://github.com/user-attachments/assets/b96c434e-e5bd-4ed5-adb4-c8fa8d718144" />

<img width="904" height="91" alt="image" src="https://github.com/user-attachments/assets/c13f5a5e-bc89-4c77-a684-c57d81a5d5b5" />


Give Me Coffe 
<img width="283" height="297" alt="image" src="https://github.com/user-attachments/assets/93160e0d-7d80-4021-b4de-5412633abad2" />
Thanks
