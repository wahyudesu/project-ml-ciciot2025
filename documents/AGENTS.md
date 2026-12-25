# documents/ — Folder Dokumen Tulisan

Folder ini berisi semua dokumen tulis-menulis proyek: proposal, progres, dan
buku final. Sumber data & referensi ada di `../research/` dan `../references/`.

## Struktur

```
documents/
├── 1.proposal/     # proposal SPPA (docx + notes + presentasi)
├── 2.progress/     # progres PA / Bab 1-5 (docx + notes Bab 3)
├── 3.buku-final/   # buku final (belum diisi)
├── others/         # template panduan kampus + pengajuan judul (read-only)
├── QNA.md          # rationale keputusan metodologi ("kenapa")
├── TODO.md         # task penulisan dokumen
└── index.md        # navigasi
```

## File penting

| File | Peran |
|---|---|
| `QNA.md` | FAQ metodologi — jawaban "kenapa" keputusan penelitian (cross-dataset, DT/RF/XGBoost, Macro F1, dll.) |
| `TODO.md` | Task khusus penulisan dokumen. Task kerja umum ada di root `../TODO.md` |
| `index.md` | Link ke semua isi folder |

## Aturan kerja

- Tiap folder dokumen punya `AGENTS.md` (isi folder) dan `notes.md`
  (acuan/konteks). `notes.md` dipakai AI sebagai referensi saat menulis ke `.docx`.
- `.docx` ditulis lewat WordCraft, **bukan** hasil export dari markdown.
- `others/` = materi resmi kampus (template panduan, pengajuan judul), read-only.
- Nama file: lowercase, kebab-case, ASCII, tanpa spasi.
- Sitasi `[N]` merujuk `../references/references-paper.md`.
