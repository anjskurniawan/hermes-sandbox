# Hermes Sandbox

Repository sementara untuk pengujian runtime Hermes. Simpan langkah rebuild, skrip pengujian, dan bukti pengujian yang sudah disanitasi. Blueprint tetap dikelola terpisah.

- `REBUILD.md`: langkah membangun ulang sandbox (ditambahkan oleh Codex).
- `tests/`: skrip pengujian bila diperlukan.
- `results/LATEST.md`: hasil pengujian terbaru.

Repository ini public. Jangan unggah kredensial, token, konfigurasi autentikasi, file personal (termasuk USER.md dan SOUL.md personal), memory, sesi, database runtime, log mentah, atau data proyek privat. Tinjau isi dan diff sebelum push; `.gitignore` hanya lapisan tambahan. Publikasikan hanya file yang secara eksplisit dipilih dan aman dibagikan. Jangan mengubah instalasi Hermes aktual dari repository ini.

Gunakan commit langsung ke `main` untuk artefak pengujian yang telah diperiksa. Laporkan PASS, FAIL, atau NOT RUN berdasarkan bukti aktual, beserta batas pengujian.
