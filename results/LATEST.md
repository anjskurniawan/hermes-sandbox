# Hasil uji Hermes sandbox

**Tanggal** 4 Desember 2026
**Runtime** Hermes Agent CLI `v0.23.4`, commit `8fc0374447313e276f6b9a2764bfc750190c966a`, Python `3.14.9` pada Linux x86-64
**Baseline terverifikasi** `openai-codex` / `gpt-6.2-sol` / reasoning `medium`

Tujuan pengujian adalah memverifikasi instalasi CLI, autentikasi Codex Subscription, respons model, dan pemuatan konfigurasi profil default dalam sandbox terpisah.

| Pemeriksaan | Status | Bukti tersanitasi |
| --- | --- | --- |
| Instalasi sumber resmi | PASS | Installer menyelesaikan tahap repository, dependensi terkunci, dan konfigurasi. Launcher melaporkan `Hermes Agent v0.23.4` dan Python `3.14.9`. |
| Fungsi dasar CLI | PASS | `--version`, `--help`, `config path`, dan `sessions list --limit 1` berhasil. Lokasi konfigurasi yang ditampilkan berada di Hermes home sandbox. |
| Autentikasi OAuth Codex Subscription | PASS | Pemeriksaan status provider melaporkan `openai-codex: logged in`. |
| Inferensi awal | PASS | Provider `openai-codex` dengan `gpt-6-sol` mengembalikan `HERMES_SMOKE_OK`. |
| Inferensi dengan `gpt-5.4-mini` dan `gpt-5.3-codex` | FAIL | Provider mengembalikan HTTP 400 dan menyatakan kedua model tidak didukung untuk tipe akun ChatGPT yang diuji. |
| Inferensi baseline | PASS | Provider `openai-codex`, model `gpt-6.2-sol` dan reasoning `medium` mengembalikan `HERMES_SMOKE_OK`. Kombinasi ini kemudian disimpan sebagai baseline sandbox. |
| Pemuatan profil default setelah konfigurasi | PASS | Perbandingan byte mengonfirmasi kedua file identitas cocok dengan sumber. Perakitan prompt lokal pada sesi baru menemukan blok SOUL dan USER melalui loader native. Mekanisme memory aktif dan file memory berukuran nol byte. |
| Inferensi setelah file identitas diterapkan | NOT RUN | Pemeriksaan prompt terakhir bersifat lokal dan offline, tanpa permintaan ke provider yang membawa file identitas. |
| Gateway, Kanban dan provisioning ekosistem | NOT RUN | Cakupan pengujian ini terbatas pada Hermes CLI dan profil default sandbox. |

Publikasi ini merangkum pengujian yang sudah dilakukan. Tidak ada pengujian Hermes yang dijalankan ulang untuk menyiapkan laporan. Prosedur rebuild dan tata cara pembaruan bukti ada di [REBUILD.md](../REBUILD.md).
