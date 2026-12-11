# Discord Auto Chat JS — Natural Conversation Bot

Script ini menjalankan dua akun Discord yang saling bercakap secara otomatis di sebuah channel, lengkap dengan simulasi delay membaca, typing indicator, dan reply berantai layaknya percakapan manusia sungguhan.

> ⚠️ **Peringatan**: Menggunakan selfbot (login dengan user token) melanggar [Discord Terms of Service](https://discord.com/terms). Akun kamu berisiko kena banned permanen. Gunakan hanya di akun dummy/testing, bukan akun utama.

---

## Daftar Isi

1. [Install Node.js di Windows (PowerShell)](#1-install-nodejs-di-windows-powershell)
2. [Download & Setup Project](#2-download--setup-project)
3. [Cara Ambil Self Token Discord](#3-cara-ambil-self-token-discord)
4. [Konfigurasi config.yaml](#4-konfigurasi-configyaml)
5. [Isi Percakapan di chat.txt](#5-isi-percakapan-di-chattxt)
6. [Menjalankan Bot](#6-menjalankan-bot)
7. [Troubleshooting](#7-troubleshooting)

---

## 1. Install Node.js di Windows (PowerShell)

### Langkah 1 — Buka PowerShell sebagai Administrator

Tekan tombol **Windows**, ketik `PowerShell`, klik kanan → pilih **"Run as administrator"**.

### Langkah 2 — Install Node.js via winget

Ketik perintah berikut lalu tekan Enter:

```powershell
winget install OpenJS.NodeJS.LTS
```

Tunggu sampai selesai. Jika muncul pertanyaan konfirmasi, ketik `Y` lalu Enter.

### Langkah 3 — Tutup dan buka kembali PowerShell

Setelah instalasi selesai, **tutup PowerShell** lalu buka lagi (tidak perlu as administrator). Ini penting agar Node.js terdeteksi.

### Langkah 4 — Verifikasi instalasi

```powershell
node --version
npm --version
```

Jika muncul angka versi (contoh: `v20.11.0` dan `10.2.4`), berarti Node.js sudah berhasil terinstall.

---

## 2. Download & Setup Project

### Opsi A — Download ZIP (lebih mudah untuk pemula)

1. Buka halaman GitHub project ini
2. Klik tombol hijau **"Code"** → pilih **"Download ZIP"**
3. Ekstrak ZIP ke folder mana saja, misalnya `C:\Users\NamaKamu\discord-bot`

### Opsi B — Clone via Git

Jika sudah punya Git terinstall:

```powershell
git clone https://github.com/username/discord-auto-chat-js.git
cd discord-auto-chat-js
```

### Install Dependencies

Buka PowerShell, arahkan ke folder project:

```powershell
cd C:\Users\NamaKamu\discord-bot
npm install
```

Perintah ini mengunduh semua library yang dibutuhkan ke folder `node_modules`. Tunggu sampai selesai.

---

## 3. Cara Ambil Self Token Discord

> Self token adalah token autentikasi akun Discord milik kamu. Jangan bagikan token ini ke siapapun — siapapun yang punya token ini bisa mengakses akun Discord kamu sepenuhnya.

Kamu perlu **2 akun Discord** (Akun 1 dan Akun 2). Lakukan langkah berikut di **browser Chrome/Firefox** (bukan aplikasi Discord desktop), untuk masing-masing akun:

### Langkah 1 — Buka Discord Web

Buka [https://discord.com/app](https://discord.com/app) dan **login** dengan akun yang ingin dipakai.

### Langkah 2 — Buka Developer Tools

Tekan **F12** di keyboard (atau klik kanan di halaman → "Inspect"). Pastikan kamu berada di tab **"Network"**.

### Langkah 3 — Filter request

Di kolom filter/pencarian di tab Network, ketik: `api`

### Langkah 4 — Trigger request

Klik sembarang channel atau kirim pesan di Discord. Ini memunculkan request API di panel Network.

### Langkah 5 — Ambil token dari header

1. Klik salah satu request yang muncul (biasanya namanya `messages`, `channels`, atau `science`)
2. Di panel kanan, cari tab **"Headers"**
3. Scroll ke bagian **"Request Headers"**
4. Cari baris: `authorization: xxxxxxxxxxxx`
5. Nilai setelah `authorization:` itulah **self token** kamu

Contoh tampilan:
```
authorization: MTQzODA3OTc0OTg3OTUwMDkxMw.GFrSz0.xxxxxxxxxxxxxxxxxxxxxx
```

Salin nilai tersebut (panjangnya sekitar 70 karakter).

### Cara alternatif — via Console

Di tab **"Console"** pada Developer Tools, paste kode berikut lalu tekan Enter:

```javascript
(webpackChunkdiscord_app.push([[''],{},e=>{m=[];for(let c in e.c)m.push(e.c[c])}]),m).find(m=>m?.exports?.default?.getToken!==void 0).exports.default.getToken()
```

Token kamu akan langsung tampil di bawahnya.

---

## 4. Konfigurasi config.yaml

Project ini sudah menyediakan file `config.yaml.example` sebagai template. Kamu tinggal menyalinnya menjadi `config.yaml`, lalu mengisi data yang sebenarnya.

### Langkah 1 — Salin file template

**Di PowerShell (Windows):**
```powershell
copy config.yaml.example config.yaml
```

**Di Terminal (Mac/Linux):**
```bash
cp config.yaml.example config.yaml
```

> File `config.yaml` sudah masuk `.gitignore` sehingga tidak akan ikut ter-upload ke GitHub. File `config.yaml.example` yang boleh di-commit karena tidak berisi data asli.

### Langkah 2 — Edit config.yaml

Buka file `config.yaml` dengan teks editor (Notepad, VS Code, dll), lalu ganti semua nilai placeholder dengan data kamu.

Isi lengkap `config.yaml`:

```yaml
# Token dua akun Discord kamu
token:
  - "TOKEN_AKUN_1_DISINI"
  - "TOKEN_AKUN_2_DISINI"

# ID channel Discord tempat bot akan bercakap
channel_id:
  - "ID_CHANNEL_DISINI"

# Jeda sebelum mengetik — simulasi user membaca & berpikir (dalam detik)
delay_before_typing:
  min: 45   # minimal jeda (detik)
  max: 60   # maksimal jeda (detik)

# Simulasi durasi typing indicator
typing_speed:
  mode: "dynamic"        # dynamic = berdasarkan panjang pesan
  speed_per_char_ms: 70  # estimasi kecepatan mengetik per karakter
  min: 12                # minimal durasi typing (detik)
  max: 20                # maksimal durasi typing (detik)

# true = reply dengan ping/mention, false = reply tanpa ping
ping_on_reply: false

# Jeda antar topik percakapan (detik)
next_conversation_delay: 15

# true = ulangi terus dari awal, false = berhenti setelah semua topik selesai
loop: true
```

### Cara ambil Channel ID

1. Buka Discord (web atau aplikasi)
2. Masuk ke **Settings → Advanced → Developer Mode** → aktifkan
3. Klik kanan channel yang ingin dipakai → pilih **"Copy Channel ID"**

---

## 5. Isi Percakapan di chat.txt

Sama seperti config, project sudah menyediakan `chat.txt.example` sebagai template.

### Langkah 1 — Salin file template

**Di PowerShell (Windows):**
```powershell
copy chat.txt.example chat.txt
```

**Di Terminal (Mac/Linux):**
```bash
cp chat.txt.example chat.txt
```

### Langkah 2 — Edit chat.txt

Buka `chat.txt` lalu ganti isinya dengan percakapan yang kamu inginkan. Format:

- `A.` untuk Akun 1 yang berbicara
- `B.` untuk Akun 2 yang berbicara
- `---` sebagai pemisah antar topik percakapan (baris baru)

Contoh isi `chat.txt`:

```
A. Halo bro, lagi senggang gak sekarang?
B. Santai aja nih bro, ada apa?
A. Mau nanya soal project kemarin, udah sempat kamu cek?
B. Udah barusan gue intip, overall keren tinggal dipoles dikit.
A. Mantap! Makasih ya udah bantu review.
B. Siip, kabarin kalau ada apa-apa lagi!

---

A. Pagi bro! Gimana progres hari ini?
B. Pagi! Baru selesai sarapan, mau lanjut coding nih.
A. Wih mantap, jangan lupa kopi biar makin fokus wkwk.
B. Pastinya haha, gaspol!
```

Kamu bisa tambahkan sebanyak yang kamu mau, dipisahkan dengan `---`.

---

## 6. Menjalankan Bot

Buka PowerShell, masuk ke folder project:

```powershell
cd C:\Users\NamaKamu\discord-bot
```

Jalankan bot:

```powershell
npm start
```

Atau bisa juga dengan:

```powershell
node index.js
```

Bot akan mulai login ke dua akun dan mengirim percakapan ke channel yang sudah dikonfigurasi. Kamu akan melihat log seperti ini:

```
=== Discord Two-Account Natural Conversation Bot ===
[INFO] Menginisialisasi & menghubungkan akun ke Discord Gateway WebSocket...
[READY] Akun 1 berhasil terhubung sebagai: username1#0000
[READY] Akun 2 berhasil terhubung sebagai: username2#0000
=== Memulai Percakapan Baru (6 pesan) di Channel 123456789 ===
[Akun 1 | username1#0000] Sedang membaca & berpikir... (52.3s)
...
```

Untuk **menghentikan bot**, tekan **Ctrl + C** di terminal.

---

## 7. Troubleshooting

| Masalah | Kemungkinan Penyebab | Solusi |
|---|---|---|
| `node: command not found` | Node.js belum terinstall / PowerShell belum di-restart | Install ulang Node.js, restart PowerShell |
| `Cannot find module` | Dependencies belum terinstall | Jalankan `npm install` di folder project |
| `Gagal login token` | Token salah atau sudah expired | Ambil ulang token dari browser |
| `Channel tidak ditemukan` | Channel ID salah, atau akun tidak punya akses ke channel | Pastikan Channel ID benar dan akun sudah join server |
| Bot jalan tapi pesan tidak terkirim | Token tidak punya izin kirim pesan di channel tersebut | Pastikan kedua akun punya izin Send Messages |
| `[TOKEN MATI]` di log | Discord mencabut token (biasanya karena selfbot terdeteksi) | Ganti akun/token |

---

## Struktur File

```
discord-auto-chat-js/
├── index.js              # Script utama bot
├── config.yaml           # Konfigurasi token, channel, delay (JANGAN di-share/commit)
├── config.yaml.example   # Template konfigurasi — salin ini menjadi config.yaml
├── chat.txt              # Isi percakapan yang akan dikirim (JANGAN di-share/commit)
├── chat.txt.example      # Template percakapan — salin ini menjadi chat.txt
├── package.json          # Daftar dependencies
└── README.md             # Panduan ini
```

---

## Lisensi

MIT License — lihat file [LICENSE](LICENSE) untuk detail lengkap.

> Penggunaan script ini sepenuhnya tanggung jawab pengguna. Pemilik repository tidak bertanggung jawab atas banned atau konsekuensi lain dari penggunaan selfbot.
