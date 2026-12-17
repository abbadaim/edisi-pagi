# PLAN-INDEX.md — daftar rencana berjalan

**Pintu masuk tunggal.** Setiap perubahan yang punya rencana terdaftar di sini.
Alur dan gerbangnya ada di `docs/WORKFLOW.md`.

Status yang mungkin: `plan-draft`, `plan-approved`, `mockup-v1`,
`mockup-approved`, `implementing`, `tested`, `shipped`, `superseded`.

---

## Berjalan

| # | Rencana | Kelas | Status | Diperbarui |
|---|---|---|---|---|
| 002 | [DeepSeek opt-in](plans/002-deepseek-opt-in.md) | pipeline | `tested` | 2026-11-11 |
| 003 | [Verifikasi katalog model](plans/003-model-catalog-check.md) | infra | `tested` | 2026-11-11 |
| 009 | [Verifikasi jadwal setelah deploy](plans/009-schedule-verification.md) | docs | `shipped` | 2026-11-12 |
| 011 | [Cache prompt terukur](plans/011-prompt-cache.md) | pipeline | `tested` | 2026-11-12 |
| 012 | [OpenCode layak untuk build harian](plans/012-opencode-feasible.md) | pipeline | `shipped` | 2026-11-12 |
| 013 | [Ulang sekali saat JSON editor cacat](plans/013-editor-json-retry.md) | pipeline | `tested` | 2026-11-12 |
| 014 | [Ulang sekali saat feed gagal](plans/014-feed-retry.md) | pipeline | `tested` | 2026-11-12 |
| 015 | [Pemeriksaan jadwal otomatis](plans/015-schedule-check-auto.md) | infra | `tested` | 2026-11-12 |
| 004 | [Paritas newsroom mingguan](plans/004-weekly-newsroom-parity.md) | pipeline | `tested` | 2026-11-11 |
| 005 | [Sitemap sumber primer](plans/005-primary-sitemap.md) | pipeline | `tested` | 2026-11-11 |
| 006 | [Teks penuh meta lokal](plans/006-local-meta-text.md) | pipeline | `tested` | 2026-11-11 |
| 007 | [Kartu gap & debate](plans/007-gap-debate-cards.md) | pipeline | `tested` | 2026-11-11 |
| 016 | [Edisi perspektif (POC)](plans/016-perspektif.md) | UI | `tested` | 2026-11-16 |
| 017 | [Registry pemilik media](plans/017-registry-pemilik.md) | pipeline | `tested` | 2026-11-16 |
| 018 | [Deteksi build turun mutu + surel](plans/018-build-health-alert.md) | infra | `tested` | 2026-11-16 |
| 019 | [Lokal off, fokus tindak lanjut](plans/019-lokal-off-followup.md) | pipeline + UI | `tested` | 2026-11-16 |
| 020 | [Rekap mingguan berdiri sendiri](plans/020-mingguan-berdiri-sendiri.md) | infra | `tested` | 2026-11-16 |
| 021 | [Jadwal berlapis + penjaga idempoten](plans/021-jadwal-berlapis.md) | infra | `tested` | 2026-11-17 |
| 022 | [Batas waktu per kedalaman + run merah](plans/022-timeout-dan-run-merah.md) | infra | `tested` | 2026-11-17 |
| 023 | [Status build + minta edisi dari aplikasi](plans/023-minta-edisi-dari-aplikasi.md) | UI + infra | `tested` | 2026-11-17 |
| 022 | [Tanya AI dan pantau pertanyaan pembaca](plans/022-tanya-pantau.md) | infra + pipeline + UI | `tested` | 2026-11-17 |
| 024 | [Jadwal dari luar GitHub (pg_cron)](plans/024-jadwal-luar.md) | infra | `tested` | 2026-11-18 |
| 025 | [Pertanyaan `failed` bisa dikirim ulang](plans/025-failed-retry.md) | UI + pipeline | `tested` | 2026-11-18 |
| 026 | [Batas waktu adjudikasi 360 detik](plans/026-timeout-adjudikasi.md) | infra | `tested` | 2026-12-17 |

`002` selesai di kode dan tes: 4 uji baru di `tests/llm-resolve.test.ts`.
Menunggu tidak ada; menunggu hanya konfirmasi run `daily.yml` berikutnya bahwa
edisi tetap terbit dengan OpenCode saja.

---

## Selesai

| # | Rencana | Kelas | Status | Selesai |
|---|---|---|---|---|
| 001 | [Harness tes UI](plans/001-ui-test-harness.md) | infra | `shipped` | 2026-11-11 |
| 008 | [Arsip edisi & gestur kembali](plans/008-arsip-dan-gestur-kembali.md) | UI | `shipped` | 2026-11-11 |

---

## Gerbang singkat

| Kelas | Sebelum kode | Tes |
|---|---|---|
| UI | mockup HTML + persetujuan manusia | unit + `test:ui` |
| pipeline | kontrak (potongan JSON/log) | unit |
| infra | kontrak (perintah + keluaran) | tes + run CI |
| docs | — | `typecheck` bila menyentuh kode |

**Tidak ada implementasi sebelum `mockup-approved`.** Hanya manusia yang boleh
menyetujui; agen mengusulkan dan menjalankan.

---

## Tertunda / ide

- `gap` dan `debate` card — butuh amplifikasi (Reddit, komentar, Trends, TikTok).
  Lihat `AGENTS.md` §4.7.
- `P4b` sumber primer: sitemap, PDF, atau API resmi. Lihat `AGENTS.md` §5.

Ide di sini belum boleh dikerjakan. Naikkan menjadi rencana bernomor bila siap.
