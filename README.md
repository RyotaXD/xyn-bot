<p align="center">
  <img src="logo.svg" alt="XYN-BOT" width="560">
</p>

# XYN-BOT

Bot WhatsApp multi-fitur berbasis Baileys yang berjalan di Node.js.

## Persyaratan

- Node.js versi 20 atau lebih baru
- Panel Pterodactyl, VPS, atau Termux
- Satu nomor WhatsApp untuk dipakai bot

## File yang Dibutuhkan

Semua file di bawah ini harus berada dalam satu folder yang sama:

- `main.js` — file utama bot
- `package.json` — daftar dependensi
- `.npmrc` — buat file ini dengan isi `legacy-peer-deps=true` (wajib ada agar instalasi tidak error)
- `menu-assets/` — folder aset menu dan gambar, hasil ekstrak dari `menu-assets.zip`

## Instalasi

1. Upload semua file ke satu folder, misalnya `/home/container` di panel.
2. Ekstrak `menu-assets.zip` di folder yang sama. Pastikan hasilnya berupa folder `menu-assets/` yang sejajar dengan `main.js` — bukan folder di dalam folder.
3. Install dependensi lewat Console/terminal di folder tersebut:

   ```
   npm install
   ```

4. Tunggu sampai proses instalasi selesai.

## Menjalankan Bot

```
npm start
```

atau:

```
node main.js
```

Saat pertama kali dijalankan, bot menampilkan pilihan metode login:

1. **Scan QR Code** — pindai kode QR yang muncul dengan WhatsApp.
2. **Pairing Code (disarankan untuk panel)** — masukkan nomor bot, lalu tautkan kode 8 digit dari WhatsApp di HP lewat **Setelan → Perangkat tertaut → Tautkan perangkat**.

Setelah terhubung, bot siap menerima perintah. Ketik `.menu` di chat untuk melihat semua fitur yang tersedia.

## Catatan

- Bot tetap aktif selama prosesnya berjalan / panel menyala.
- Folder `auth_wa/` adalah kunci login bot. Jangan dibagikan ke siapa pun.
- Untuk menghentikan bot, tekan `Ctrl + C` di Console.

## Author

**RyotaXD**
- GitHub: [github.com/RyotaXD](https://github.com/RyotaXD)
- WhatsApp: [wa.me/62895428421402](https://wa.me/62895428421402)

## Sewa & Harga

Bot ini juga disewakan. Pilih paket yang cocok:

| Paket | Harga | Keterangan |
|---|---|---|
| **Sewa Script** | Rp15.000 (sekali bayar) | File bot full fitur, jalan di panel/Termux kamu sendiri |
| **Bot Jadi** | Rp15.000 / 30 hari | Tinggal pakai dengan nomor kamu sendiri (jadibot, maks 5 slot) |
| **Sewa Grup** | Rp10.000 / 30 hari | Bot masuk dan menjaga grup WhatsApp kamu |

Fitur andalan: stiker bersuara (`.ssuara`), gacha, level & XP, menu dashboard gambar, `.rvo`, dan banyak lagi — ketik `.menu` buat lihat semuanya.

**Order / tanya-tanya:** chat WhatsApp [wa.me/62895428421402](https://wa.me/62895428421402)

Pembayaran via QRIS (semua e-wallet / m-banking):

<img src="https://raw.githubusercontent.com/RyotaXD/RyotaXD/main/qris-donasi.png" alt="QRIS Pembayaran" width="320" />
