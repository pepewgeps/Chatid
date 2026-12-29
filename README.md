# ChatID

Aplikasi chat web yang cepat, ringan, dan sederhana. Masih versi uji coba.

**Alamat:** https://pepewgeps.github.io/Chatid/

## Isi repository

| File | Fungsi |
|---|---|
| `index.html` | Seluruh tampilan dan logika aplikasi |
| `firestore.rules` | Aturan keamanan database |
| `manifest.json`, `icon-*.png` | Ikon layar utama |

## Fitur

- Login nomor HP (Firebase Authentication)
- Chat 1-on-1 dengan enkripsi end-to-end, termasuk kirim foto
- Telepon suara dan video call (WebRTC, saat kedua pihak membuka aplikasi; belum ada server TURN)
- Nama dan foto profil
- Status pesan berikon pintu: mengirim, terkirim, sampai, dibaca
- Tema: pilihan siap pakai, warna bebas, foto latar, dan bentuk gelembung
- Tiga tab: Rumah (satu pintu per teman), Pesan, dan Pengaturan
- Jumlah pesan belum dibaca, pencarian teman, dan pilihan mematikan tanda dibaca
- Tampilan neumorphism (mode terang dan gelap)
- Animasi pintu kayu saat aplikasi dibuka

## Pengaturan Firebase

1. Aktifkan login **Phone** dan izinkan wilayah SMS yang dipakai.
2. Tambahkan `pepewgeps.github.io` di **Authorized domains**.
3. Publish `firestore.rules`. Ulangi setiap kali file itu berubah.

## Keterbatasan

- Enkripsi belum diaudit ahli keamanan.
- Kunci tersimpan di perangkat; ganti perangkat berarti pesan lama tidak bisa dibuka.
- Nama, foto, nomor, dan waktu kirim tidak dienkripsi.
