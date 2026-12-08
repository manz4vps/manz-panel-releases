# Manz4Panel Remote

Aplikasi Android untuk membuka dan mengelola **Manz4VPS Panel** langsung dari HP.

Repo ini khusus untuk **rilis APK**. Isinya dibuat otomatis oleh GitHub Actions setiap ada build baru, jadi tidak perlu diedit manual.

## Download

- **Versi terbaru:** [Releases > Latest](https://github.com/manz4vps/manz-panel-releases/releases/latest)
- **Link langsung (selalu versi terbaru):**
  `https://github.com/manz4vps/manz-panel-releases/releases/latest/download/Manz4Panel.apk`

Setiap rilis berisi dua file APK yang isinya sama:

| File | Fungsi |
| --- | --- |
| `Manz4Panel-v2.1.<nomor>.apk` | File dengan nomor versi |
| `Manz4Panel.apk` | Nama tetap, untuk link download langsung |

## Cara pasang

1. Unduh APK dari halaman Releases.
2. Buka file APK yang sudah diunduh.
3. Kalau Android meminta izin, aktifkan **Pasang aplikasi dari sumber ini** untuk browser atau file manager yang dipakai, lalu kembali dan ketuk **Install**.
4. Buka aplikasi **Manz4Panel Remote**, lalu login.

Persyaratan: Android 5.0 (API 21) ke atas dan koneksi internet.

## Update

Aplikasi mengecek rilis terbaru di repo ini setiap dibuka.

1. Kalau ada versi baru, muncul popup **Update tersedia**.
2. Ketuk **Update**. APK diunduh dengan progress bar.
3. Jendela pemasang Android terbuka. Ketuk **Install** untuk menyelesaikan.

Pertama kali, Android akan meminta izin **Pasang aplikasi tidak dikenal** untuk aplikasi ini. Aktifkan, lalu kembali ke aplikasi, dan unduhan mulai otomatis.

Update menimpa versi lama, jadi data dan login tetap aman, tidak perlu uninstall dulu.

## Tips pemakaian

- **Tarik ke bawah** dari paling atas halaman untuk memuat ulang.
- **Tombol kembali:**
  - 1x: kembali ke halaman sebelumnya.
  - 2x cepat: muncul pesan "Ketuk sekali lagi untuk keluar".
  - 3x cepat: aplikasi ditutup, dan saat dibuka lagi mulai dari dashboard.

## Masalah umum

**"Aplikasi tidak terpasang" atau konflik tanda tangan**
Versi lama kemungkinan ditandatangani kunci yang berbeda. Uninstall aplikasi lama sekali, lalu pasang versi baru. Setelah itu update berikutnya bisa langsung menimpa.

**Popup update tidak muncul**
- Pastikan HP terhubung internet.
- Popup hanya muncul kalau ada versi yang lebih baru dari yang terpasang.
- Aplikasi mengecek ulang paling cepat setiap 30 menit.

**Update berhenti saat membuka pemasang**
Aktifkan izin **Pasang aplikasi tidak dikenal** untuk Manz4Panel Remote di Pengaturan HP, lalu ketuk **Coba lagi** di popup.

## Catatan

- Nomor versi dibuat otomatis dari nomor build: `2.1.<nomor build>`.
- Jangan hapus atau edit rilis terbaru secara manual, karena aplikasi memakainya untuk mengecek versi.
- Kode sumber aplikasi disimpan di repo terpisah yang bersifat privat.
