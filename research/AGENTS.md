# research/ — Implementasi & Eksperimen

Sisi implementasi proyek: data, notebook, tools. Hasilnya mengalir ke `documents/`.

## Isi folder

| Path | Keterangan |
|---|---|
| `data/raw_files/` | CSV per time window (1-10 detik): `attack_data/attack_samples_{N}sec.csv`, `benign_data/benign_samples_{N}sec.csv` + arsip `.tar.xz` |
| `data/processed_files/` | Arsip `.tar.xz` per kategori serangan & benign |
| `notebook/data_processsing.ipynb` | Notebook utama: EDA, preprocessing, feature engineering |
| `tools/unpack_dataset.py` | Script ekstrak & verifikasi arsip `.tar.xz` (SHA-256, proteksi path traversal) |

Data di `research/data/` gitignored & besar — jangan baca isinya. Struktur detail ada di `data/AGENTS.md`.

## Hubungan

- `references/` → dasar teori & kode acuan
- `research/` → data, model, metrik, visualisasi
- `documents/` → narrative akademis

## Konvensi

- Nama file data: `{label}_samples_{N}sec.csv` (N = 1-10), kategori lowercase.
- Label utama: `attack`, `benign`.
