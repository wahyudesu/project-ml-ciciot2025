# processed_files/

CSV fitur per time window (1–10 detik) DataSense/CIC IIoT 2025 + hasil pipeline:
- `attack_data/attack_samples_{N}sec.csv` + `.tar.xz`
- `benign_data/benign_samples_{N}sec.csv` + `.tar.xz`
- `all_attack_benign_samples.tar.xz` — arsip semua window CSV.

Tersedia: attack N = 1–10; benign N = 1–10 (6sec & 7sec attack diekstrak dari
`all_attack_benign_samples.tar.xz`). Tiap CSV 94 kolom; label ada di kolom
`label1`–`label4`.

Hasil pipeline siap-ML (`lib/data.py`, `lib/models.py`): `ciciot2023/`,
`datasense2025/`, `models/`.

Lihat `../AGENTS.md`.
