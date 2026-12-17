# 026 — Batas waktu adjudikasi 360 detik

```
Status: tested
Kelas: infra
Dibuat: 2026-12-17
Diperbarui: 2026-12-17
Mockup: — (kelas infra; kontrak di §4)
```

> Jalur darurat (`docs/WORKFLOW.md` §4): insiden produksi 2026-12-17 sudah
> terjadi (edisi dibangun ulang dengan OpenCode, tetapi adjudikasi melewati
> 240 s dan jatuh ke `fallback`). Perbaikan dikerjakan lebih dulu, tes menyusul.

## 1. Masalah

Build ulang 2026-12-17 (run `49958664098`) memakai OpenCode untuk penulis dan
verifikator, tetapi adjudikasi gagal:

```
! adjudikasi gagal (opencode timeout 240000ms) — memakai topik deterministik
adjudikasi: fallback · input bf12613fc91c3799 · token 0/0
```

Input hari itu 83 klaster, dan panggilan model terukur sampai 230 detik.
Batas default `OPENCODE_TIMEOUT_MS` 240 s terlalu mepet untuk adjudikasi yang
mengembalikan seluruh daftar topik. `deterministic-adjudicate` membuat health
check tetap tidak sehat (`ok=false`) walau edisi terbit 7 kartu.

## 2. Keputusan yang akan diambil

Batas waktu default panggilan non-writer di `daily.yml` dinaikkan dari 240 s
ke **360 s** lewat `OPENCODE_TIMEOUT_MS`. Timeout tetap **tidak diulang**
(`DEC-0026`); batas per kedalaman writer (`WRITER_TIMEOUT_MS`, `DEC-0038`)
tidak berubah.

## 3. Rencana

1. `.github/workflows/daily.yml` — set `OPENCODE_TIMEOUT_MS: 360000` di env job
   `build`.
2. `tests/llm-model.test.ts` — kunci nilai minimal 360000 di workflow.
3. `DECISIONS.md` — `DEC-0043`.

## 4. Kontrak

```yaml
OPENCODE_MODEL: opencode-go/deepseek-v4.1-flash
OPENCODE_TIMEOUT_MS: 360000
```

- Adjudikasi yang selesai ≤360 s tercatat `adjudikasi: llm`, `token > 0`.
- Panggilan yang melewati 360 s tetap jatuh ke fallback tanpa diulang.
- `npm run health -- --date 2026-12-17` → `ok=true` bila adjudikasi memakai
  OpenCode.

## 5. Tes

`tests/llm-model.test.ts` — `OPENCODE_TIMEOUT_MS` di `daily.yml` ≥ 360000.

## 6. Risiko dan rollback

| Risiko | Mitigasi |
|---|---|
| Satu panggilan macet menahan 6 menit | `CARD_CONCURRENCY=3`; batas job 75 menit; timeout tidak diulang |
| Model lambat menggeser waktu build | 360 s hanya untuk non-writer; writer memakai batas per kedalaman |

Rollback: hapus env `OPENCODE_TIMEOUT_MS` dari `daily.yml`.

## 7. Riwayat

- `2026-12-17` — `tested` — env timeout 360 s, 1 uji baru; menunggu run CI
  rebuild 2026-12-17.

## 8. Pelajaran

—
