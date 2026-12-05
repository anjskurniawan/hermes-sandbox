# Hasil uji Hermes sandbox

## Provisioning ekosistem Hermes Windows · 5 Desember 2026

**Provisioning nonaktif: PASS. Rollout aktif: HOLD.** Blueprint `1cf057aa0a4d36b990cd4a8983a9ccd6fedef763` dibaca dari checkout terpisah dan cocok dengan `main` saat verifikasi. Runtime native tetap Hermes `v0.23.4` (`8fc0374447313e276f6b9a2764bfc750190c966a`), tanpa patch baru atau restart.

| Pemeriksaan | Hasil |
| --- | --- |
| Inventaris | 53 spesifikasi: 52 profil native unik di luar Default, terdiri dari 4 pilot yang dipertahankan dan 48 profil tambahan (47 worker dan 1 Task Architect). Standalone Domain tetap template, tidak dipasang. |
| Identitas dan registry | `SOUL.md`, skill adaptasi yang dideklarasikan, serta `memories/USER.md` dan `memories/MEMORY.md` cocok dengan blueprint. Slug dan rujukan skill cocok dengan registry sumber; registry deployment lokal dibaca balik dan cocok dengan inventaris native. |
| Model dan autentikasi | Semua 52 profil terkonfigurasi untuk `openai-codex` / `gpt-6.2-sol`; reasoning `high` untuk Orchestrator dan `medium` untuk profil lain. Resolver native menemukan OAuth bersama dari Default pada 52/52 profil, tanpa penyalinan kredensial, login ulang, atau refresh oleh pemeriksaan. Ini bukan bukti autentikasi langsung ke provider. |
| Isolasi | Semua 48 profil tambahan terverifikasi `standalone` dan `parked`, tanpa gateway aktif dan dengan dispatcher nonaktif. Allowlist dispatcher pilot tetap terbatas ke tiga worker pilot; tidak diperluas. Default tetap di luar routing ekosistem. |

Source runtime, Default, empat profil pilot, blueprint, dan checkout utama tidak diedit. Validasi dibatasi pada berkas, konfigurasi, registry, resolver OAuth, dan status gateway secara baca-saja. Tidak ada inferensi, pengujian ulang sandbox, atau aktivasi integrasi eksternal.

### Known issues yang menahan rollout aktif

1. **False timeout pasca-completion pada runtime native.** Smoke Windows mencatat dua event `timed_out` setelah worker sudah selesai. Ini berisiko memengaruhi pencatatan kegagalan, retry, dan wake, bukan sekadar tampilan. Patch sandbox lulus fixture deterministik dan kartu target live, tetapi tidak terpasang pada runtime native.
2. **Kartu lama bisa berjalan ulang setelah mencapai failure limit.** Dalam validasi patched, kartu target selesai dengan satu wake yang sah, tetapi kartu lain yang sebelumnya `gave_up` pada limit satu dipromosikan dan dieksekusi lagi tanpa instruksi baru. Penyebabnya belum diisolasi lewat uji tambahan. Rollout aktif tetap ditahan sampai lifecycle lintas kartu terbukti menghormati limit efektif.

## Validasi live final: wake completion pada runtime patched Windows · 5 Desember 2026

**Kartu target: PASS. Isolasi lifecycle board: FAIL. Keputusan: HOLD untuk provisioning penuh.** Satu instruksi membuat satu kartu baru dan membuktikan wake completion native. Worker kebetulan mencapai batas iterasi saat menuntaskan kartu, tanpa sengaja menurunkan budget. Namun, completion itu bertepatan dengan promosi dan eksekusi ulang kartu lama yang seharusnya tetap tertahan pada failure limit satu.

| Pemeriksaan | Bukti aktual |
| --- | --- |
| Scope dan runtime | Satu Orchestrator, satu Backend Engineer, satu instruksi, satu kartu **baru** di board pilot. Gateway sebelumnya berhenti dan lock dispatcher bebas sebelum cutover. Jejak runtime mengonfirmasi gateway Orchestrator, dispatcher, dan gateway worker memakai Hermes v0.23.4 `8fc0374` dengan patch `09efc23`; run ID dan claim lock native cocok. |
| Kartu target | File `wake-proof.txt` berisi `PATCHED_WAKE_FILE_OK`. Task `done`, run `completed`, worker exit code 0. Satu claim, satu spawn, satu run; tidak ada retry, eksekusi ganda, atau event kegagalan **pada kartu target**. Budget tetap 6 iterasi worker dan 12 Orchestrator. Probe mencatat finalizer worker masuk jalur budget pada 6/6 dengan run dan claim asli; claim tetap tertutup dan failure counter 0. |
| Automatic wake | Giliran awal berakhir `QUEUED`. Tepat satu wake native, hanya `completed`, membuka giliran pada sesi Orchestrator yang sama. Orchestrator membaca kartu sekali pada giliran wake dan membalas `PATCHED_WAKE_OK`. Tidak ada false wake, polling aktif, atau instruksi susulan. Bukti dibaca setelah jendela pasif 115 detik. |
| Retry di luar kartu target | Kartu uji terdahulu yang berakhir `gave_up` pada limit satu tercatat `promoted`, `claimed`, dan `spawned` lagi. Percobaan kedua mencapai `completed`. Tidak ada instruksi tambahan atau unblock operator. Riwayat asli dipertahankan; status kartu lama memang berubah. |
| Rollback | Listener loopback uji ditutup, konfigurasi pilot dipulihkan byte demi byte, gateway worker sementara dihentikan, dan gateway serta dispatcher pilot kembali memakai runtime sebelumnya. Identitas Default tetap sama. Instalasi utama, source patch, blueprint, dan checkout utama tidak diubah. |

Source `hermes_cli/kanban_db.py` menjelaskan jalur yang konsisten dengan urutan event: `complete_task` memanggil `recompute_ready(conn)` tanpa limit efektif dispatcher. Fungsi itu memakai default dua untuk kartu tanpa override, sehingga kartu dengan satu kegagalan dapat dipromosikan. Log board menempatkan promosi pada detik completion kartu target. **Gate GO:** pastikan completion tidak membuka kembali kartu lain yang sudah mencapai failure limit efektif. Tidak ada uji kedua, provisioning, atau perubahan patch.

## Integrasi deterministik finalizer Kanban Windows · 5 Desember 2026

**Integration test: PASS (2/2). Pengiriman wake live: NOT RUN. Keputusan provisioning penuh: HOLD.** Checkout patched Hermes v0.23.4 (`8fc0374`, patch publik `09efc23`) diverifikasi masih cocok dengan patch terbitan. Test memakai SQLite dan board fixture terisolasi, tanpa inferensi dan tanpa menjalankan gateway live.

Jalur yang dijalankan: dispatcher native membuat claim, binder worker native memasang identitas run/claim dari frame fixture, handler `kanban_complete` menutup run, lalu cabang budget exhaustion pada finalizer dipanggil dengan `IterationBudget` **1/1** pada identitas run dan claim yang sama. Jejak pemanggilan mengonfirmasi finalizer mencapai jalur pencatatan kegagalan, bukan melewatinya. Proses worker dan HTTP self-post hanya diganti di batas I/O; kolektor notifier, klasifikasi, payload wake, dan cursor SQLite tetap native.

| Urutan yang diuji | Bukti aktual |
| --- | --- |
| Finalizer terlambat sebelum notifier mengambil completion | Task tetap `done`; status run `done` dengan outcome `completed`. Snapshot penuh `tasks`, `task_runs`, `task_events` tidak berubah. Nol `timed_out`; counter kegagalan nol; claim tetap tertutup dan jejak claim run asli utuh. Tick dispatcher berikutnya tidak melakukan retry atau spawn tambahan. Notifier membentuk satu wake `completed` ke sesi asal dan tidak mengirim wake duplikat ke stub transport. |
| Finalizer terlambat setelah cursor completion maju | Hasil task, run, claim, counter, dan retry sama. Wake completion pertama sudah diterima stub; notifier tidak membentuk wake baru saat diperiksa ulang. |

Kedua fixture lulus `PRAGMA quick_check`. Tidak ada HTTP live atau kelanjutan sesi live yang diuji. Validasi live patched terdahulu tetap `NOT VERIFIED` untuk completion pada iterasi terakhir; hasil fixture ini tidak menggantikan bukti delivery tersebut. **Gate GO:** validasi pengiriman wake completion nyata pada runtime patched dengan scope terbatas sebelum provisioning penuh. Instalasi utama, runtime Default/pilot, blueprint, dan source patch tidak diubah.

## Validasi live patch finalizer Kanban Windows · 5 Desember 2026

**Status: NOT VERIFIED untuk regresi live pasca-completion.** Patch dari `09efc23` cocok dengan checkout Hermes v0.23.4 terpisah (`8fc0374`); regresi offline lulus **7/7**, tanpa inferensi di tahap offline. Pilot lama sudah berhenti saat preflight dan lock dispatcher bebas sebelum pilot patched dimulai. Tidak ada dispatcher pilot ganda.

| Pemeriksaan | Hasil aktual |
| --- | --- |
| Runtime dan identitas native | Terverifikasi. Jejak fungsi runtime cocok dengan hash checkout patched pada gateway Orchestrator, dispatcher, gateway Backend, dan finalizer worker. `run_id` dan claim lock yang diterima finalizer cocok dengan row run native. |
| Completion tepat saat budget habis | **NOT VERIFIED.** Satu instruksi dan satu kartu. Pada iterasi pertama, worker memilih `kanban_show`, bukan `kanban_complete`. Budget `1/1` habis sebelum completion. Task menjadi `blocked`, run `gave_up`, dengan alasan budget timeout dan failure limit efektif `1`. |
| Retry, duplikasi, event palsu | Satu claim, satu spawn, dan satu run tanpa retry. Tidak ada event `timed_out` terpisah; satu wake `gave_up` sah untuk kegagalan aktual. Tidak ada kesimpulan live tentang false timeout, false wake, atau automatic wake **setelah completion**, karena completion tidak terjadi. |
| Rollback | Terverifikasi. Listener loopback khusus uji ditutup, konfigurasi pilot dipulihkan byte demi byte, dan gateway/dispatcher Orchestrator kembali memakai runtime sebelumnya. Gateway worker sementara yang masih idle dihentikan. Identitas proses Default dan checkout utama tetap sama; blueprint tidak diubah. |

Tidak ada percobaan smoke kedua atau provisioning tambahan. Riwayat board dipertahankan. Hasil offline tidak menggantikan bukti live untuk kondisi `kanban_complete` dan budget habis pada iterasi yang sama.

## Patch sandbox: finalizer Kanban v0.23.4 · 5 Desember 2026

**Status: PASS untuk regresi offline; belum dideploy.** Diagnosis di bawah dikonfirmasi. Saat jatah iterasi habis sesudah `kanban_complete`, guard lama hanya melindungi penutupan run, bukan penulisan event. Akibatnya event `timed_out` tanpa run tetap dapat mencapai notifier.

**Upstream:** `NousResearch/hermes-agent/main` diperiksa pada `33956501940a5623205fcde896ac4843ddd44111`. Jalur finalizer di SHA itu masih tidak meneruskan identitas run/claim atau failure limit. [PR #80320](https://github.com/NousResearch/hermes-agent/pull/80320) masih terbuka dan [PR #120724](https://github.com/NousResearch/hermes-agent/pull/120724) ditutup tanpa merge saat pemeriksaan. Tidak ditemukan perbaikan yang sudah masuk ke `main` untuk jalur ini.

**Patch:** [kanban-finalizer-v0.23.4.patch](../patches/kanban-finalizer-v0.23.4.patch), basis Hermes `8fc0374447313e276f6b9a2764bfc750190c966a`. Finalizer memverifikasi `run_id`, claim lock, status running, dan run yang masih terbuka dalam transaksi SQLite yang sama. Claim dispatcher menyimpan `failure_limit` efektif per run. Override `max_retries` per kartu tetap menang. Run lama yang tidak memiliki metadata limit memakai default bawaan. Tidak ada perubahan schema atau filter notifier.

**Bukti:** Baseline: 4 gagal sesuai ekspektasi, 1 kontrol lulus. Setelah patch dan dua pemeriksaan tambahan: 7/7 lulus di Windows, menggunakan database fixture, dispatcher native dengan spawn stub, dan query event yang dipakai notifier. Setelah completion, satu-satunya event yang memenuhi syarat wake adalah `completed`. Finalizer dengan identitas hilang, claim berbeda, atau run lama tidak mengubah task/run/event; budget habis pada run aktif mengikuti batas dispatcher dan override kartu.

Tes disertakan dalam patch. Dari checkout sandbox dengan dependensi runtime Hermes dan `HERMES_HOME` kosong yang terisolasi, jalankan `python -B -m unittest discover -s tests/agent -p test_kanban_budget_claim_regression.py -v`. Tidak ada inferensi, listener, pengiriman wake live, perubahan instalasi/blueprint, atau deployment. Ini bukan pengujian ulang smoke test Windows atau full test suite.

## Diagnosis read-only: event `timed_out` pasca-completion Windows · 5 Desember 2026

**Keputusan: HOLD untuk full ecosystem provisioning.** Smoke test tetap lulus, tetapi jalur finalisasi worker dapat mengirim wake kegagalan palsu dan tidak mengikat pencatatan timeout ke identitas run yang memicunya. Jangan perluas provisioning sampai kedua jaminan itu terbukti.

**Penyebab terkonfirmasi:** Backend dan Frontend selesai dalam 35 detik, di bawah batas runtime 75 detik. Empat dan lima detik setelah `completed`, masing-masing mengeluarkan `timed_out` tanpa `run_id` dengan alasan budget iterasi model `6/6`, lalu mencatat `worker_result` dengan exit code `0`. Ini bukan timeout durasi atau crash Windows. Pada source terpasang `8fc0374`, `agent/turn_finalizer.py:48–78,174–195` memanggil `_record_task_failure` saat budget habis tanpa memeriksa bahwa `kanban_complete` telah menutup run. `hermes_cli/kanban_db.py:1857–1888` melindungi run yang sudah ditutup, tetapi `hermes_cli/kanban_db_dispatch.py:1405–1453` tetap menambahkan event ketika UPDATE tidak memengaruhi baris dan `_end_run` mengembalikan `None`.

| Aspek | Temuan |
| --- | --- |
| Lifecycle dan integritas state uji | Kedua kartu tetap `done`; masing-masing satu run `completed`, tanpa claim aktif, counter kegagalan tetap nol, dan tidak ada retry atau eksekusi ganda. QA selesai. SQLite `quick_check` melaporkan `ok`; riwayat event tetap kontradiktif. |
| Wake dan telemetri | Bukan sekadar tampilan. `gateway/kanban_watchers_notifier.py:47–56` memasukkan `timed_out` sebagai pemicu wake. Log mengonfirmasi timeout Backend ikut dalam wake gabungan completion dan timeout Frontend memicu wake tersendiri. |
| Risiko lifecycle, retry, dan duplikasi | Inferensi dari source, tidak terjadi pada smoke test: finalizer hanya menyerahkan ID task, bukan `run_id`/claim asal. Jika kartu sudah diklaim ulang ketika finalizer lama tiba, jalur itu bisa melepaskan claim dan menutup run aktif yang berbeda, sehingga membuka risiko retry atau efek ganda. Selain itu, jalur ini tidak meneruskan `failure_limit: 1` dispatcher; tanpa override per kartu (ketiga kartu tidak memilikinya), ia menggunakan default dua. |

**Gate sebelum rollout penuh:** pastikan finalizer menjadi no-op jika run asal sudah selesai atau claim berbeda, batas retry dihormati, dan tidak ada wake timeout palsu setelah completion. Diagnosis hanya membaca log, SQLite dan source terpasang; tidak ada uji ulang, modifikasi source, perubahan konfigurasi, atau provisioning tambahan.

## Smoke test end-to-end Windows · 5 Desember 2026

**Status: PASS untuk empat kriteria smoke test.** Satu instruksi dikirim ke Orchestrator Windows melalui API native yang terikat ke loopback. Orchestrator menjawab `QUEUED`, membuat tepat tiga kartu di `orchestration-pilot`, dan kemudian mengonsolidasikan hasil sebagai `WINDOWS_WORKFLOW_OK`. Bukti lengkap teramati dalam jendela pengamatan 110 detik. Operator hanya mengamati secara baca-saja, tanpa instruksi tambahan, retry, atau intervensi pada kartu. Pilot memakai `openai-codex` / `gpt-6.2-sol` dengan dua slot dan batas dua spawn per tick.

| Kriteria | Status | Bukti aktual |
| --- | --- | --- |
| Parallel execution | PASS | Run Backend Engineer dan Frontend Engineer bertumpang tindih selama 28 detik, diukur dari admission owner sampai completion berdasarkan timestamp native. |
| Dependency management | PASS | Orchestrator membuat dua edge parent ke QA Engineer. QA tertahan oleh dependensi dan baru diklaim setelah kedua parent selesai. |
| Worker completion | PASS | Ketiga kartu berstatus `done` dengan satu run `completed` per profil. Dua file cocok dengan marker `WINDOWS_BACKEND_OK` dan `WINDOWS_FRONTEND_OK`, dengan toleransi satu newline akhir. QA mengembalikan `WINDOWS_QA_OK`. |
| Automatic wake | PASS | Tiga kartu berlangganan ke sesi Orchestrator yang sama. Empat callback wake native tercatat untuk sesi itu, termasuk wake dari kartu QA. Setelah completion QA, transcript sesi yang sama menunjukkan pembacaan board dan laporan akhir `WINDOWS_WORKFLOW_OK`. Ini bukan bukti pengiriman exactly-once. |

**Anomali telemetri:** Satu event `timed_out` tercatat setelah completion untuk masing-masing kartu Backend dan Frontend. Kedua run tetap berakhir `completed`, tidak ada run kedua, dan QA berhasil. Penyebab event tambahan belum ditetapkan.

**Batas dan pemisahan:** Batas kartu 75 detik, circuit breaker dispatcher pada kegagalan pertama, dan batas giliran model 12 untuk Orchestrator serta 6 per worker. Default hanya mengirim satu instruksi dan mengamati. Identitas proses Default, file Default yang dilindungi selain store OAuth native yang memang boleh diperbarui, serta HEAD dan status checkout utama tidak berubah. Blueprint tidak diubah. Listener loopback khusus uji ditutup setelah semua kartu selesai; gateway pilot dan dispatcher tetap aktif pada konkurensi dua, dengan riwayat kartu utuh. Tidak ada pengujian ulang sandbox Linux.

## Pilot Windows: provisioning dan readiness lokal · 5 Desember 2026

**Status: PASS untuk provisioning dan control plane lokal.** Gateway standalone Orchestrator dan dispatcher embedded aktif pada 08.50 UTC+07. Board pilot masih kosong. Inferensi dan lifecycle kartu belum dijalankan di Windows. Referensi: blueprint `1cf057aa0a4d36b990cd4a8983a9ccd6fedef763`, [REBUILD.md](../REBUILD.md), audit pra-implementasi di bawah, serta runtime `v0.23.4` pada pin `8fc0374447313e276f6b9a2764bfc750190c966a`.

| Pemeriksaan | Status | Bukti tersanitasi |
| --- | --- | --- |
| Sumber provisioning | PASS | Blueprint dibaca dari checkout sparse terpisah yang dipin ke `origin/main`. HEAD dan status checkout utama diverifikasi tidak berubah. Rekonsiliasi edit lokal ditunda. |
| Profil native | PASS | Empat profil dipublikasikan atomik setelah konfigurasi standalone dan marker parkir diterapkan pada staging. `orchestrator` memakai reasoning `high`; `backend-engineer`, `frontend-engineer`, dan `qa-engineer` memakai `medium`. Seluruhnya memakai `openai-codex` / `gpt-6.2-sol`. Role, memory template, dan skill adaptasi cocok byte demi byte dengan sumber. Toolset CLI terverifikasi: `file`, `skills`, `kanban` untuk Orchestrator; `file`, `skills`, `terminal` untuk worker. |
| Shared OAuth | PASS untuk resolusi native | Keempat profil menyelesaikan sumber OAuth ke store root Default tanpa file autentikasi per profil, penyalinan token, login ulang, atau refresh saat readiness check. Pengecualian yang disetujui hanya shared authentication model, termasuk refresh native yang dapat menulis kembali ke root. `PROVISIONING.md` masih mengecualikan Default sebagai fallback; klarifikasi kebijakan dicatat untuk revisi blueprint berikutnya. |
| Board, workspace, gateway, dan dispatcher | PASS untuk control plane | Board `orchestration-pilot`, workspace, dan lock pilot terpisah dari Default. Native named pipe membuktikan owner Orchestrator terpisah; tidak ada gateway worker atau platform pesan eksternal yang dijalankan. Log dan lock hidup membuktikan dispatcher embedded. Allowlist hanya tiga worker bernama, auto-decompose nonaktif, kapasitas awal satu. Default tidak masuk allowlist, tool routing pilot, atau fallback agent. State board pilot menunjukkan nol kartu dan nol run. Pemisahan ini bukan sandbox filesystem tingkat OS. |
| Rollback pilot kosong | PASS | Gateway pilot saja dihentikan dan diaktifkan kembali; profil parkir dan state pilot tetap disimpan. Native control plane kembali siap. Identitas proses Default tetap sama, dan fingerprint konfigurasi, identitas, autentikasi, serta pointer Kanban Default yang diperiksa tidak berubah saat aktivasi. |
| Workflow Windows | NOT RUN | Tidak ada inferensi, kartu, dispatch worker, recovery, atau automatic wake yang dieksekusi. Hasil PASS sandbox dipertahankan sebagai bukti historis, bukan bukti lulus workflow Windows. Tidak ada reinstall, perubahan blueprint, atau restart Default. |

## Audit pra-implementasi Windows · 5 Desember 2026

**Keputusan: HOLD untuk rollout.** Runtime dasar cocok dengan pin sandbox, tetapi profil dan isolasi pilot belum siap di Windows. Pemeriksaan dilakukan secara baca-saja pukul 08.39 UTC+07. Referensi: blueprint `main` pada `1cf057aa0a4d36b990cd4a8983a9ccd6fedef763` (`PROVISIONING.md`, `DOC-005`, Roadmap, Deployment Registry, dan konfigurasi empat target), serta [REBUILD.md](../REBUILD.md) dan catatan sandbox pada `44522492791527c1014a8aa07d6c47e2973b4dd2`.

| Pemeriksaan | Status | Bukti tersanitasi |
| --- | --- | --- |
| Git master | HOLD | Root dan origin terverifikasi; branch `main`. Setelah fetch, lokal `dc1894e` tertinggal lima commit dari `origin/main`, tanpa commit lokal tambahan. Ada 32 file berubah, 12 terhapus, dan dua untracked. Jalur perubahan lokal bertabrakan dengan perubahan upstream, termasuk blueprint. Fast-forward tidak diterapkan; blueprint dibaca langsung dari commit remote yang sudah di-fetch. |
| Runtime Windows | PASS untuk kecocokan pin | Windows x64, Python terkelola `3.14.9`, launcher dan install stamp Hermes `v0.23.4`; HEAD sumber sama dengan pin sandbox `8fc0374447313e276f6b9a2764bfc750190c966a`. Checkout sumber tidak bersih: dua perubahan pada kode informasi versi dan tesnya. Ini bukan bukti paritas perilaku dengan Linux. |
| Default dan OAuth Codex | PASS untuk observasi statis | Konfigurasi tersimpan memakai `openai-codex` / `gpt-6.2-sol`, selaras dengan sesi audit. Root berisi rekaman OAuth native; yang diperiksa hanya kelengkapan struktur, bukan validitas grant atau refresh. Konfigurasi Default bukan salinan baseline sandbox. File konfigurasi, autentikasi, dan identitas yang diperiksa tidak berubah selama snapshot. |
| Profil sasaran | BELUM SIAP | `orchestrator`, `backend-engineer`, `frontend-engineer`, dan `qa-engineer` tidak ditemukan di root profil aktif. Template blueprint belum menetapkan model. Baseline pilot untuk konfigurasi bernama adalah `openai-codex` / `gpt-6.2-sol`, reasoning `high` untuk Orchestrator dan `medium` untuk worker. Toolset, skill, dan izin efektif belum diverifikasi. |
| Board, workspace, gateway | BELUM TERVERIFIKASI | State Kanban Default ada. Di proses audit tidak terlihat override board, home Kanban, runtime, atau XDG pilot. Belum ada bukti jalur Windows yang memisahkan board, workspace, dan gateway pilot dari Default. Pemisahan direktori bukan isolasi filesystem pada tingkat OS. |
| Workflow Windows | NOT RUN | Tidak ada provisioning, login, refresh, inferensi pilot, dispatch, perubahan Default atau blueprint, reinstall, restart, ataupun pengulangan uji sandbox. PASS historis untuk graf tiga worker, recovery, eksekusi paralel, dan automatic wake hanya berlaku untuk sandbox. |

**Gate sebelum rollout:** selesaikan benturan Git tanpa menimpa edit lokal. Tegaskan pengecualian autentikasi sebelum aktivasi: `PROVISIONING.md` mengecualikan Default sebagai fallback, sedangkan pilot memakai OAuth dari root native. Sumber Hermes terpasang menunjukkan bahwa refresh grant pinjaman dapat menulis kembali ke store root. Jangan menyalin atau mengganti kredensial, dan jangan mengaktifkan profil sampai batas ini disepakati. Setelah ada izin terpisah, tetapkan board, workspace, allowlist, dan rollback Windows sebelum gate runtime pertama.

## Final workflow pilot · 5 Desember 2026

Hermes CLI `v0.23.4` menjalankan dua kartu independen pada board `orchestration-pilot`. Gateway standalone Orchestrator dibatasi ke database board pilot dengan konkurensi dua. Pengujian memakai shared OAuth `openai-codex` dan model `gpt-6.2-sol`, dengan reasoning `high` untuk Orchestrator dan `medium` untuk kedua worker.

| Pemeriksaan | Status | Bukti aktual |
| --- | --- | --- |
| Parallel Execution | **PASS** | Dispatcher menjalankan Backend Engineer dan Frontend Engineer dalam dua proses worker berbeda. Kedua run mulai pada detik yang sama, bertumpang tindih selama **35 detik**, dan mencapai `done` pada percobaan pertama. Kedua kartu tidak memiliki dependensi. |
| Automatic Wake | **PASS** | Giliran awal selesai dengan `QUEUED`. Sekitar 37 detik kemudian, notifikasi completion Kanban membuka giliran baru pada sesi Orchestrator yang sama melalui API loopback native. Giliran tersebut memeriksa kedua kartu dan file, lalu melaporkan `PARALLEL_WAKE_OK` sekitar 48 detik setelah giliran awal berakhir. Log notifier mengonfirmasi pengiriman wake. |

`parallel-backend.txt` berisi `PARALLEL_BACKEND_OK` dan `parallel-frontend.txt` berisi `PARALLEL_FRONTEND_OK`. Satu instruksi dikirim. Setelah `QUEUED`, pengamatan berlangsung pasif selama 100 detik tanpa polling aktif, pesan susulan, atau intervensi manual. Gateway pilot tetap berjalan dengan konkurensi dua. Listener API loopback ditutup setelah uji. Profil Default dan blueprint tidak diubah.

## Autonomous blocker recovery · 5 Desember 2026

**Status** PASS
**Runtime** Hermes CLI `v0.23.4`, board `orchestration-pilot`, shared OAuth `openai-codex`, model `gpt-6.2-sol`. Reasoning `high` untuk Orchestrator dan `medium` untuk kedua worker.

Satu instruksi diterima. Pengujian memakai dua kartu, dua worker, satu file, dan satu tindakan pemulihan. Session Orchestrator diberi batas 24 giliran model dan 235 detik untuk eksekusi.

| Urutan | Bukti native |
| --- | --- |
| 1 | QA memeriksa file yang belum tersedia dan kartunya masuk `blocked` melalui `kanban_block`, jenis `needs_input`, dengan alasan `FIXTURE_INPUT_MISSING`. |
| 2 | Setelah mendeteksi blocker, Orchestrator membuat kartu Backend. Backend menyelesaikannya dalam satu run dan `recovery-input.txt` berisi persis `RECOVERY_INPUT_OK`. |
| 3 | Setelah kartu Backend `done`, Orchestrator memverifikasi file dan memanggil `kanban_unblock` sekali untuk kartu QA yang sama. Dispatcher menjalankan run kedua QA. |
| 4 | QA memvalidasi file, lalu kartu yang sama mencapai `done` dengan ringkasan `RECOVERY_OK`. Orchestrator mengembalikan laporan akhir dengan penanda yang sama. |

Transisi QA yang terverifikasi adalah `running → blocked → unblocked → running → done`. Assignment, unblock, dan completion dilakukan oleh Hermes tanpa intervensi manual. Tidak ada percobaan ulang dari luar workflow. Status dibaca melalui tool Kanban native. Wake melalui notifikasi terpisah tidak teramati.

## Workflow Orchestrator tiga worker · 4 Desember 2026

**Status** PASS
**Runtime** Hermes CLI `v0.23.4`, board `orchestration-pilot`, provider `openai-codex`, model `gpt-6.2-sol`. Reasoning `high` untuk Orchestrator dan `medium` untuk worker.

Satu instruksi diterima oleh sesi gateway native Orchestrator. Orchestrator memilih ketiga worker, membuat tiga kartu di workspace uji bersama, dan menentukan dependensi langsung dari kedua kartu pembuat file ke kartu QA.

| Worker | Hasil kartu | Bukti artefak |
| --- | --- | --- |
| Backend Engineer | `done`, satu percobaan | `backend.txt` berisi `BACKEND_OK` |
| Frontend Engineer | `done`, satu percobaan | `frontend.txt` berisi `FRONTEND_OK` |
| QA Engineer | `done`, satu percobaan | `result.txt` berisi `WORKFLOW_OK` |

Dispatcher menjalankan kedua kartu input secara berurutan sesuai batas konkurensi pilot. QA mulai setelah keduanya `done`. Orchestrator membaca status Kanban melalui tool native, memeriksa artefak, dan mengembalikan laporan akhir `Workflow lulus (WORKFLOW_OK)`. Belum ada bukti wake berbasis notifikasi terpisah pada pengujian ini.

Pengamatan dilakukan secara baca-saja. Assignment, approval, unblock, dan completion tidak diintervensi secara manual.

## Orchestration Pilot dengan shared OAuth · 4 Desember 2026

**Status** PASS untuk autentikasi, discovery melalui inferensi, dan dispatch dasar.
**Sumber** Hermes CLI `v0.23.4` dan blueprint `main` commit `1cf057a`.

Empat profil yang sudah diprovision dipindahkan secara utuh ke direktori profil pada root Hermes yang memegang OAuth Codex tervalidasi. Hermes memakai fallback autentikasi root dan mekanisme refresh native. Tidak ada `auth.json` lokal pada keempat profil, file autentikasi yang disalin, atau login OAuth baru. Konfigurasi personal profil default tidak diubah. Board dan workspace pilot tetap terpisah dari Kanban default.

| Pemeriksaan | Status | Bukti tersanitasi |
| --- | --- | --- |
| OAuth efektif | PASS | `orchestrator`, `backend-engineer`, `frontend-engineer`, dan `qa-engineer` melaporkan `openai-codex: logged in`. |
| Model dan isolasi profil | PASS | Seluruh profil mempertahankan `gpt-6.2-sol` dengan reasoning `high` untuk Orchestrator dan `medium` untuk ketiga worker. Direktori SOUL, skills, memory, sesi, dan konfigurasi tetap per profil. |
| Discovery Orchestrator | PASS | Satu permintaan read-only melalui `openai-codex` mengembalikan tepat `backend-engineer`, `frontend-engineer`, dan `qa-engineer`. |
| Gateway dan dispatcher | PASS | Gateway standalone Orchestrator kembali `running`. Dispatcher embedded aktif pada board `orchestration-pilot`, dengan konkurensi satu. |
| Spawn dan completion worker | PASS | Dispatcher mengeksekusi satu kartu sintetis untuk tiap worker. Ketiganya `done` pada percobaan pertama dengan ringkasan `HERMES_PILOT_OK`. |
| Wake, recovery dan workflow proyek | NOT RUN | Pengujian hanya mencakup kesiapan dasar dan tiga kartu independen. Pembatasan filesystem lintas profil di tingkat OS belum dibuktikan. |

## Pemeriksaan awal sebelum shared OAuth · 4 Desember 2026

**Status** Tertahan pada OAuth pilot. Provisioning empat profil, pemeriksaan lokal, dan dry-run dispatcher lulus.

**Sumber** Blueprint `main` commit `1cf057a`. Hermes `v0.23.4`, commit `8fc0374447313e276f6b9a2764bfc750190c966a`.

| Pemeriksaan | Status | Bukti tersanitasi |
| --- | --- | --- |
| Provisioning native | PASS | Empat profil bernama tersedia di home pilot terpisah. Konfigurasi efektif masing-masing memakai provider `openai-codex` dan model `gpt-6.2-sol`. Reasoning `high` untuk Orchestrator dan `medium` untuk tiga worker. |
| Skill dan tools lokal | PASS | `skill_view` menemukan paket adaptasi yang cocok pada setiap home. Schema lokal memuat tool file dan skill pada keempat profil, Kanban pada Orchestrator, serta terminal pada worker. |
| Workspace dan izin yang diperlukan | PASS | Tool file native berhasil menulis, membaca, dan memverifikasi fixture pada masing-masing workspace. Fixture dibersihkan. Pembatasan akses filesystem lintas profil pada backend lokal belum dibuktikan. |
| Discovery kandidat | PASS | Tool `read_file` dalam konteks profil Orchestrator membaca katalog dengan slug backend-engineer, frontend-engineer, dan qa-engineer. Pemilihan kandidat oleh model belum dijalankan. |
| Gateway native dan dispatcher | PASS | Gateway standalone Orchestrator memperoleh lock dispatcher pilot. Log startup melaporkan dispatcher embedded dengan interval 10 detik. Tidak ada platform pesan yang diaktifkan. |
| Routing dispatcher | PASS | Native `dispatch --dry-run` memilih ketiga worker dalam fixture terpisah dan menolak assignee `default` melalui allowlist. Board pilot tetap kosong. |
| OAuth pilot | BLOCKED | Status provider keempat profil melaporkan `logged out`. Meminjam grant default dapat menulis state autentikasi ke root saat refresh, sementara login kedua ke akun yang sama dapat mengganggu grant yang lebih lama. Grant default tidak dipinjam, disalin, atau dirotasi oleh pilot. |
| Inferensi pilot, wake, dan spawn worker | NOT RUN | Menunggu OAuth pilot yang dapat digunakan tanpa mengubah state default. Gateway berjalan dan dry-run telah diperiksa. |

Home, konfigurasi, dan state profil default yang sudah ada dipisahkan dari pilot. Blueprint `project-notes` tetap utuh. Langkah rebuild pilot ada di [REBUILD.md](../REBUILD.md).

## Baseline Hermes CLI sebelumnya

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
