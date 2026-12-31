# data/

Semua file data gitignored (besar). Jangan baca isi datanya secara penuh; uraian
struktur ada di subfolder.

Layout mengikuti konvensi paper DataSense:

- `raw_files/` — pcap + json sensor per capture (arsip `.tar.xz` per kategori
  `attack_data/`, `benign_data/`) + mirror CICIoT2023
  (`ciciot2023/CICIOT23/{train,test,validation}.csv`).
- `processed_files/` — CSV fitur per time window 1–10 detik
  (`attack_data/attack_samples_{N}sec.csv` + `.tar.xz`,
  `benign_data/benign_samples_{N}sec.csv` + `.tar.xz`,
  `all_attack_benign_samples.tar.xz`) + hasil pipeline siap-ML
  (`ciciot2023/`, `datasense2025/`, `models/`).

Detail per subfolder: `raw_files/AGENTS.md` dan `processed_files/AGENTS.md`.
