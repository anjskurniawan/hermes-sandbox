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

## Orchestration Pilot

Gunakan blueprint `Setup Agent/Hermes Agent` dari `main` pada commit yang telah diverifikasi. Hasil pilot di bawah memakai baseline blueprint `1cf057a` dan Hermes `v0.23.4`. Siapkan checkout Hermes serta Hermes home khusus pilot. Jalankan tahap installer resmi untuk dependensi dan konfigurasi di home ini. Pertahankan home CLI sebelumnya sebagai lingkungan terpisah.

1. Buat `orchestrator`, `backend-engineer`, `frontend-engineer`, dan `qa-engineer` di home pilot via `hermes profile create <slug> --no-alias --no-skills --no-credentials`. Pasang SOUL spesifikasi dan salin hanya paket skill adaptasi yang dirujuk ke `skills/<nama-skill>/SKILL.md` profil masing-masing. Verifikasi resolusinya melalui `skill_view`.
2. Gunakan model `gpt-6.2-sol` dan provider `openai-codex` pada keempat profil. Tetapkan reasoning `high` untuk Orchestrator dan `medium` untuk worker. Pisahkan workspace runtime dan batasi toolset CLI. Gunakan `file`, `skills`, dan `kanban` pada Orchestrator, serta `file`, `terminal`, dan `skills` pada worker. Backend `local` menetapkan cwd, tetapi pemisahan direktori saja tidak membatasi akses filesystem lintas profil.
3. Gunakan `auth.adopt_external_logins: false`. Simpan grant yang terotorisasi hanya pada home pilot. Hermes dapat merotasi grant bersama dan menulisnya kembali ke root pemilik. Pertahankan grant profil default sebelumnya di luar pilot. Jangan menyalin file autentikasi antar-home.
4. Buat board `orchestration-pilot` dengan `hermes -p orchestrator kanban boards create orchestration-pilot`. Aktifkan `gateway.standalone` dan `kanban.dispatch_in_gateway` pada Orchestrator. Gunakan direktori `XDG_STATE_HOME` dan `XDG_RUNTIME_DIR` yang hanya dipakai pilot, dengan dukungan socket lokal. Tetapkan allowlist dispatcher pada tiga slug worker, `auto_decompose: false`, dan konkurensi awal satu. Jalankan `hermes -p orchestrator gateway run` dari workspace pilot.
5. Siapkan katalog tiga kandidat di workspace Orchestrator berdasarkan metadata blueprint. Bedakan kandidat yang ditemukan dari kandidat yang siap menerima tugas. Gunakan `kanban dispatch --dry-run --json` dengan database fixture terpisah untuk menguji assignee, serta periksa `kanban diagnostics` dan status board pilot melalui CLI. Hanya buka dispatch tugas nyata setelah OAuth, inferensi, dan batas akses yang relevan terverifikasi.
