# Ganti Perintah `laravel`: Laravel CLI vs Composer Installer

Catatan pribadi untuk laptop ini. Sejak 2026-12-10 perintah `laravel` default-nya adalah **Laravel CLI** baru (bisa membuat project PHP, Go, dan Rust). Installer lama dari Composer tetap ada dengan nama `laravel-php`.

## Kondisi Sekarang

| Perintah | Binary | Versi |
| --- | --- | --- |
| `laravel` | `~/.laravel/bin/laravel` | Laravel CLI 0.5.2 |
| `laravel-php` | `~/.config/composer/vendor/bin/laravel-php` | Laravel Installer 5.32.0 (Composer) |

- `~/.laravel/bin` masuk ke `PATH` lewat `~/.config/laravel-cli/env.sh`, yang di-source oleh baris ini di `~/.bashrc` (sekitar baris 169) dan `~/.profile` (sekitar baris 40):

  ```bash
  . "$HOME/.config/laravel-cli/env.sh"  # Laravel CLI (new default since 2026-12-10)
  ```

- Backup Laravel CLI lama: `~/sandbox/laravel-cli-0.4.0.bak`.

## Cek Perintah Mana yang Aktif

Buka terminal baru, lalu:

```bash
which -a laravel
laravel --version
```

Output diawali `Laravel CLI` berarti CLI baru aktif. `Laravel Installer 5.x` berarti Composer installer.

## Kembali ke Composer Installer (Cara Lama)

```bash
# 1. kembalikan nama binary Composer installer
mv ~/.config/composer/vendor/bin/laravel-php ~/.config/composer/vendor/bin/laravel

# 2. matikan PATH Laravel CLI (beri komentar pada baris env.sh)
sed -i 's|^\. "\$HOME/.config/laravel-cli/env.sh"|# . "$HOME/.config/laravel-cli/env.sh"|' ~/.bashrc ~/.profile
```

Buka terminal baru, lalu jalankan `laravel --version`. Hasilnya harus `Laravel Installer 5.32.0`. CLI baru masih bisa dipanggil lewat path lengkap `~/.laravel/bin/laravel`.

## Pindah Lagi ke Laravel CLI Baru

```bash
# 1. beri nama lain untuk Composer installer agar tidak bentrok
mv ~/.config/composer/vendor/bin/laravel ~/.config/composer/vendor/bin/laravel-php

# 2. aktifkan lagi PATH Laravel CLI (hapus komentar baris env.sh)
sed -i 's|^# \. "\$HOME/.config/laravel-cli/env.sh"|. "$HOME/.config/laravel-cli/env.sh"|' ~/.bashrc ~/.profile
```

Buka terminal baru, lalu `laravel --version` harus diawali `Laravel CLI`.

## Update Laravel CLI

Laravel CLI tidak punya `self-update`. `laravel new` akan memberi tahu kalau ada versi baru dan menawarkan update. Bisa juga menjalankan ulang installer tanpa mengubah file shell:

```bash
curl -fsSL https://laravel.com/install.sh | LARAVEL_CLI_NO_MODIFY_PATH=1 sh
```

## Catatan

- Kalau dijalankan dari agent AI (Claude Code dsb.), `laravel new` tidak menampilkan prompt dan langsung mengembalikan JSON. Pilih bahasa dengan `--php`, `--go`, atau `--rust`.
- Hasil uji coba ketiga bahasa ada di `~/sandbox/laravel-cli-multilang/` (`php-app`, `go-app`, `rust-app`).
- Dokumentasi resmi: https://laravel.com/php/docs/installation dan https://github.com/laravel/cli
