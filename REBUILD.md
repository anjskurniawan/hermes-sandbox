# Membangun ulang Hermes CLI sandbox

Gunakan installer sumber resmi Hermes Agent `v0.23.4`, commit `8fc0374447313e276f6b9a2764bfc750190c966a`. Instalasi awal menggunakan Linux x86-64 dan Python terkelola `3.14.9`. Repo ini menyimpan dokumentasi dan bukti uji tersanitasi. Siapkan runtime dan Hermes home di lokasi terpisah dari checkout repo.

## Instalasi

Jalankan di Bash dengan Git, `curl`, akses jaringan, dan lokasi tulis untuk sandbox. Pilih direktori baru untuk membangun ulang.

```bash
sandbox=/workspace/scratch/hermes-cli-v0.23.4-rebuild
pin=8fc0374447313e276f6b9a2764bfc750190c966a
install -d -m 700 "$sandbox"
curl -fsSL "https://raw.githubusercontent.com/NousResearch/hermes-agent/$pin/scripts/install.sh" \
  -o "$sandbox/install.sh"
export UV_CACHE_DIR="$sandbox/cache/uv"
export UV_PYTHON_INSTALL_DIR="$sandbox/python"
export XDG_CACHE_HOME="$sandbox/cache"
export GIT_TERMINAL_PROMPT=0
for stage in repository python-deps config; do
  bash "$sandbox/install.sh" --stage "$stage" --commit "$pin" \
    --dir "$sandbox/hermes-agent" --hermes-home "$sandbox/home" \
    --non-interactive --skip-browser --skip-computer-use || exit
done
export HERMES_HOME="$sandbox/home"
cli="$sandbox/hermes-agent/.hermes/bin/hermes"
"$cli" --version
"$cli" --help
"$cli" config path
"$cli" sessions list --limit 1
```

Tahap `repository`, `python-deps`, dan `config` memasang source yang dipin, dependensi terkunci, launcher lokal, dan home terisolasi. Setup interaktif, gateway, dan browser tidak diperlukan untuk smoke test ini.

## Baseline model

Set nilai di section yang sudah ada pada `config.yaml` di Hermes home baru.

```yaml
model:
  provider: openai-codex
  default: gpt-6.2-sol
agent:
  reasoning_effort: medium
auth:
  adopt_external_logins: false
memory:
  memory_enabled: true
  user_profile_enabled: true
```

Jika sandbox baru belum login, gunakan mekanisme OAuth resmi Hermes secara lokal. Jalankan pemeriksaan status dengan `"$cli" auth status openai-codex`. Untuk memulai sign-in, gunakan `"$cli" auth add openai-codex --type oauth --no-browser` dan selesaikan otorisasi di halaman resmi yang ditampilkan CLI.

File identitas profil default hanya disiapkan dari sumber privat yang disediakan di luar repo. Salin byte demi byte ke `SOUL.md` di root Hermes home serta `memories/USER.md`. Mulai dengan `memories/MEMORY.md` kosong pada home baru. Verifikasi file dengan perbandingan lokal dan periksa pemuatan prompt sesi baru sebelum menggunakannya.

## Smoke test model

Jalankan di direktori sandbox kosong. Untuk reproduksi publik, gunakan home uji tanpa file identitas privat karena prompt inferensi dapat memuat profil aktif.

```bash
"$cli" --provider openai-codex --model gpt-6.2-sol --reasoning medium --ignore-rules \
  -z 'Reply with exactly HERMES_SMOKE_OK. Do not call any tools.'
```

Catat tujuan, versi, konfigurasi uji, status PASS atau FAIL, bukti minimum yang disanitasi, dan batas pengujian pada [results/LATEST.md](results/LATEST.md). Gunakan NOT RUN jika pengujian belum dijalankan. Perbarui laporan setelah setiap pengujian berikutnya dan commit langsung ke `main` setelah meninjau diff. Publikasikan ringkasan atau penanda hasil yang aman. Simpan file profil, state autentikasi, memory, sesi, dan log mentah di luar checkout.

[Sumber installer resmi yang dipin](https://github.com/NousResearch/hermes-agent/blob/8fc0374447313e276f6b9a2764bfc750190c966a/scripts/install.sh)
