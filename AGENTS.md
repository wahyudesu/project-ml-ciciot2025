# AGENTS.md — Panduan Kerja AI

Proyek Akhir (Sarjana Terapan) tentang **cross-dataset evaluation** model deteksi
intrusi berbasis machine learning: model dilatih pada **CICIoT2023** (IoT konsumen,
105 perangkat, 33 skenario serangan) lalu diuji generalisasinya pada **DataSense /
CIC IIoT 2025** (IIoT industri, sensor Arduino + trafik jaringan).

Pertanyaan inti: seberapa besar *generalization gap* antara domain IoT konsumen
dan IIoT industri?

## Fakta kunci

- **Model:** Decision Tree → Random Forest → XGBoost (pohon tunggal → bagging → boosting).
- **Metrik utama:** Macro F1 (distribusi kelas sangat tidak seimbang).
- **Kelas bersama (5):** DDoS, DoS, Recon, Brute Force, Benign.
- **Pipeline:** CICIoT2023 → cleaning → random undersampling (437.853 sampel/kelas)
  → Gini feature selection (48 → 10 fitur) → Min-Max → train. DataSense → cleaning
  → feature alignment (10 fitur) → Min-Max (parameter dari CICIoT2023) → test.
- **Generalization gap:** ΔMacro F1 = Macro F1_in − Macro F1_cross.
- **Sitasi:** `[N]` di teks merujuk entri `[N]` di `references/references-paper.md`.

## Peta repo

```
documents/           # semua tulisan: proposal, progres, buku final
  QNA.md             # rationale keputusan metodologi ("kenapa")
  TODO.md            # task penulisan dokumen
  1.proposal/        # dokumen proposal SPPA
  2.progress/        # dokumen progres PA (Bab 1-5)
  3.buku-final/      # buku final (belum diisi)
  others/            # template panduan kampus + pengajuan judul (read-only)
references/          # bibliografi, catatan referensi, kode referensi
research/            # dataset, notebook, tools
archive/             # arsip & duplikat — JANGAN dibaca kecuali diminta
TODO.md              # task kerja umum (agents + human)
logbook-bimbingan.md # catatan progres harian
index.md             # master directory map
```

## Routing: tugas → baca file

| Tugas | Baca dulu |
|---|---|
| Menulis/merevisi bab, proposal, atau buku | `documents/AGENTS.md` → `documents/N.*/AGENTS.md` → `notes.md` di folder itu |
| Jawab soal "kenapa" keputusan metodologi | `documents/QNA.md` |
| Cek daftar paper, status PDF, catatan per paper | `references/references-paper.md` |
| Cari sumber sitasi untuk klaim tertentu | `references/references-writing.md` |
| Lihat data & notebook eksperimen | `research/AGENTS.md` |
| Lihat progres tugas | `TODO.md` (umum) dan `documents/TODO.md` (dokumen) |

## Alat kerja

- **Task management:** Linear (team `ME`) — project **PA — Cross-Dataset Evaluation
  CICIoT2023 → DataSense**
  (`https://linear.app/wahyudesu/project/pa-cross-dataset-evaluation-ciciot2023-datasense-8eb589e588d0`).
  Milestone: **Pengajuan Judul → Proposal → Progress → Buku Final**.
  Scope label issue: `references`, `research`, `documents` (judul issue juga
  berawalan `[references]` / `[research]` / `[documents]`).
  API key tersimpan di `~/.config/linear-api-key` (jangan di-commit); `orca linear`
  dipakai untuk operasi issue harian, GraphQL API untuk project/milestone.
- **Workspace utama:** Orca IDE pada repo `project-ml-ciciot2025` (main worktree
  di `/home/wahyudesu/Workspace/project-ml-ciciot2025`).
- **Dokumen `.docx`:** WordCraft via MCP (`wordcraft-cli mcp`, terdaftar di
  `mcp.json`); edit lewat WordCraft, jangan ubah XML `.docx` langsung.

## Aturan kerja

- Di folder dokumen, `notes.md` = acuan/konteks untuk AI saat menulis ke `.docx`.
  Dokumen `.docx` ditulis lewat WordCraft (1 docx = dokumen kerja), **bukan**
  pipeline export markdown → docx.
- `references/references-*.md` = isi bibliografi; jangan ubah tanpa diminta.
  `references/paper/` di-gitignore dan folder PDF bisa kosong — status per entri
  ada di `references-paper.md`.
- `research/data/` isinya besar & gitignored — jangan baca isi datanya; lihat
  `research/AGENTS.md` untuk strukturnya.
- `archive/` dan `documents/others/` (materi resmi kampus) read-only, jangan
  diedit dan jangan dibaca kecuali diminta.
- Konvensi nama: lowercase, kebab-case, ASCII, tanpa spasi; folder dokumen
  bernomor `N.nama`.

## Indeks per folder

- `documents/AGENTS.md` · `references/AGENTS.md` · `research/AGENTS.md` · `archive/AGENTS.md`
- Master map: `index.md`
