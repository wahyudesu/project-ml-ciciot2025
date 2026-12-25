---
type: Document
title: Cross-Dataset Evaluation of IoT/IIoT Intrusion Detection
description: Evaluasi generalisasi model IDS berbasis ML dari CICIoT2023 ke DataSense CIC IIoT 2025
tags: [ciciot, iiot, machine-learning, intrusion-detection, cross-dataset]
---

# Cross-Dataset Evaluation of IoT/IIoT Intrusion Detection

Evaluasi generalisasi model *intrusion detection* berbasis machine learning yang
dilatih pada **CICIoT2023** lalu diuji pada **DataSense (CIC IIoT 2025)** tanpa
pelatihan ulang.

## Pertanyaan Penelitian

Model IDS berbasis ML di CICIoT2023 umumnya hanya dievaluasi *in-dataset*.
Belum ada studi yang mengukur apakah model tersebut tetap performan pada
lingkungan IIoT industri yang berbeda secara fundamental — protokol, skala,
pola trafik, attack surface.

**Seberapa besar generalization gap antara domain IoT konsumen dan IIoT industri?**

## Dataset

| Dataset | Keterangan |
|---|---|
| CICIoT2023 | 105 perangkat IoT, 33 skenario serangan, 7 kategori |
| DataSense / CIC IIoT 2025 | Testbed IIoT industri, sensor + trafik jaringan, 50 skenario serangan |

## Metode

- **Model:** Decision Tree, Random Forest, XGBoost (single tree → bagging → boosting)
- **Metrik utama:** Macro F1
- **Kelas bersama:** DDoS, DoS, Recon, Brute Force, Benign
- **Generalization gap:** ΔMacro F1 = Macro F1_in − Macro F1_cross

## Struktur Repo

```
documents/      # proposal, progres, buku final
references/     # bibliografi, catatan referensi, kode referensi
research/       # dataset, notebook, tools
archive/        # arsip dan duplikat
```

## Alat & alur

- **Task management:** Linear (team `ME`) — status dan progres proyek dilacak di issue Linear.
- **Workspace:** Orca IDE pada folder `project-ml-ciciot2025` (bot di grup `PROGRESS PA`).
- **Dokumen:** WordCraft via MCP (`wordcraft-cli mcp`, konfigurasi di `mcp.json`); `.docx` diedit lewat WordCraft, bukan export markdown.

## Navigasi

1. [index.md](index.md) — master index
2. [AGENTS.md](AGENTS.md) — panduan kerja AI
3. [documents/index.md](documents/index.md) — dokumen tulisan
4. [documents/QNA.md](documents/QNA.md) — Q&A metodologi
5. [references/references-paper.md](references/references-paper.md) — bibliografi


ntah kenapa dari dulu konsep one person company blum pernah masuk di gw, gw gamau ngembangin bisnis sendirian, gw mau ngerjain ama tim, ama orang, client mau dimanusiakan gamau konten yg ditonton dan yg respon mereka itu AI, one person company kontribusi ekonominya kemana? lapangan kerja? ekonomi yg hrusnya memberikan manfaat sebesar besarnya ke masyarakat malah cuman ke pajak ama yg punya token aja
