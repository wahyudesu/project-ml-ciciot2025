# Rencana Penyelesaian Proyek — Jalur Paralel

Berdasarkan `Proposal SPPA.docx`, `documents/2.progress/notes.md`, `documents/QNA.md`, `documents/TODO.md`, `TODO.md`, `logbook-bimbingan.md`, dan `BOT.md`.

Proyek ini tidak linear. Scope-nya terpisah dan sebagian besar **bisa dikerjakan bersamaan**. Ada 5 jalur: **A. Penelitian/Eksperimen**, **B. Penulisan Buku**, **C. Referensi**, **D. Presentasi**, **E. Sinkronisasi & Finalisasi**. Dependensi hanya ditarik saat satu jalur benar-benar butuh output jalur lain.

---

## Peta Jalur

| Jalur | Scope | Kondisi sekarang | Bisa jalan sekarang? |
|---|---|---|---|
| **A — Eksperimen** (`research/`) | data, notebook, model, evaluasi | notebook masih kosong; data CICIoT2023 belum ada | Ya — mulai dari A1/A2 |
| **B — Penulisan** (`documents/`) | Bab 1–5, buku final | Bab 1–2 lengkap, Bab 3 perlu rapi, Bab 4–5 template | Ya untuk B1/B2/B5; B3 tunggu A6, B4 tunggu B3 |
| **C — Referensi** (`references/`) | pustaka, PDF, paper baru, sitasi | 29 paper; ada PDF bolong & nomor loncat | Ya — independen penuh |
| **D — Presentasi** (`*/presentation/`) | slide progres & final | folder `2.progress/presentation/` kosong | Ya untuk D1; D2 tunggu A6 |
| **E — Sinkronisasi** (root) | TODO, logbook, QA, buku final, sidang | — | Akhir, saat A–D stabil |

---

## Jalur A — Penelitian & Eksperimen (`research/`)

Semua checklist di bawah hanya bisa dikerjakan berurutan di dalam jalur ini, tapi bisa jalan **paralel dengan B, C, D**.

- [ ] **A1. Sediakan data CICIoT2023** — unduh resmi dari CIC-UNB atau pakai salinan lokal; simpan `research/data/raw_files/ciciot2023/`. *(blocker utama jalur A)*
- [ ] **A2. Kunci definisi teknis** — tabel mapping label 33 subkategori → 5 kelas; tabel kesesuaian fitur CICIoT2023 ↔ DataSense; file config (`seed`, 5 kelas, batas 437.853, k=10, split 0.8, path).
- [ ] **A3. Pipeline CICIoT2023** — cleaning (duplikat, Inf, NaN, drop IP/port/timestamp) → label mapping → undersampling 437.853/kelas → Gini FS 48→10 → stratified 80:20 → Min-Max fit di train saja. Simpan artefak.
- [ ] **A4. Pipeline DataSense** — cleaning → label mapping (drop MitM/Malware) → feature alignment 10 fitur → Min-Max pakai parameter CICIoT2023 (tanpa refit).
- [ ] **A5. Training** — DT, RF, XGBoost di training split CICIoT2023.
- [ ] **A6. Evaluasi** — in-dataset (20% test) + cross-dataset (seluruh DataSense) → Macro F1, weighted AUC, accuracy, precision, recall, per-class F1, FPR, confusion matrix; hitung ΔMacro F1 & ΔAUC.
- [ ] **A7. Eksperimen tambahan** — kalau 10 fitur tidak semua tersedia di DataSense, latih ulang pada subset kompatibel dan laporkan penurunannya (tujuan 3).
- [ ] **A8. Output & reproduktibilitas** — simpan semua tabel/gambar ke `research/outputs/`; pastikan notebook bisa di-run ulang dengan hasil sama.

**Aturan kanonik:** acuan desain = `documents/2.progress/notes.md`. Notebook referensi `references/code/iiot-2025-eda-preprocessing.ipynb` (StandardScaler, split DataSense 80:20, Chi²/PCA/RF k=15) **bukan** desain skripsi — jangan disalin.

---

## Jalur B — Penulisan Buku (`documents/`)

- [ ] **B1. Refine Bab 3** *(bisa sekarang, tidak butuh A)* — rapikan subbab/heading, tambah step-by-step implementasi dari sudut pandang peneliti, tentukan daftar gambar & tabel, "finishing highlight", tulis ulang bagian yang masih template. Pakai `/grill-me` untuk mempertajam.
- [ ] **B2. Konsistensi Bab 1–2** *(bisa sekarang)* — perbaiki Bab 2 yang masih menyebut k-NN/NB/SVM/LR; cek angka 46 vs 48 fitur di Bab 3 §3.2.1 vs §3.4.4.
- [ ] **B3. Bab 4 — Eksperimen dan Analisis** *(butuh A6/A8)* — isi 4.1–4.7 dari template: karakteristik data, tabel param, tabel metrik per model, confusion matrix, tabel komparasi model & akurasi, pembahasan, keterbatasan. Angka harus 100% sinkron dengan output notebook.
- [ ] **B4. Bab 5 — Penutup** *(butuh B3)* — kesimpulan & saran.
- [ ] **B5. Penulisan humanis** *(bisa sekarang)* — rumuskan ulang masalah & tujuan, sistematika penulisan lebih natural, bahasa lebih "manusia".
- [ ] **B6. Buku final** *(butuh B1–B5)* — salin & stabilkan Bab 1–5 ke `documents/3.buku-final/`.

---

## Jalur C — Referensi (`references/`)

Independen — bisa jalan kapan pun, termasuk sambil menunggu data CICIoT2023.

- [ ] **C1. Lengkapi PDF** — 5 PDF belum ada (`[24]`, `[25]`, `[7]`, `[14]`, `[18]`), perbaiki `[17]` yang 0-byte, rename `27.pdf`.
- [ ] **C2. Tambah paper** — Wiley `10.1155/2023/3939895` dan Semantic Scholar "Machine Learning Frameworks for IIoT".
- [ ] **C3. Ganti satu related work** dengan paper tahun 2026.
- [ ] **C4. Finalisasi daftar pustaka** — masukkan `[27]` Cantone & `[29]` Elangovan ke docx, perbaiki nomor yang loncat (`[26]`→`[28]`), seragamkan format sesuai `references/`.
- [ ] **C5. Rumuskan masalah & solusi dari pustaka** + **rumuskan desain sistem dari pustaka** — feed langsung ke B1/B2.
- [ ] **C6. Bersihkan sisa** — hapus kalimat `## references: mau ku tambahin,`; perbaiki wording "Asia IT" di `references-code.md` jadi DataSense/CIC IIoT 2025.

---

## Jalur D — Presentasi (`documents/*/presentation/`)

- [ ] **D1. Rancang slide progres** *(bisa sekarang)* — alur 7-why, komparasi dataset CICIoT2023 vs DataSense, diagram workflow, usulan flow. Folder `2.progress/presentation/` masih kosong.
- [ ] **D2. Tambah slide hasil** *(butuh A6)* — hasil baseline & generalization gap.
- [ ] **D3. Slide final** *(butuh B/C selesai)* — untuk sidang.

---

## Jalur E — Sinkronisasi & Finalisasi (root)

- [ ] **E1. Sinkronkan `TODO.md`, `documents/TODO.md`, `logbook-bimbingan.md`** — centang yang selesai, update timestamp logbook.
- [ ] **E2. QA konsistensi** — cocokkan angka notebook ↔ Bab 4 ↔ slide; cek sitasi `[N]` valid.
- [ ] **E3. Cek reproduktibilitas** — notebook run ulang dari raw → hasil sama; dokumentasikan cara run.
- [ ] **E4. Kesiap-siagaan sidang** — latihan presentasi, jawaban pertanyaan berbasis `QNA.md`.

---

## Dependensi (hanya di titik yang benar-benar butuh)

```
Bisa mulai serentak:
  A1/A2 ── A3 ── A4 ── A5 ── A6 ── A7 ── A8
  B1, B2, B5   (pabrik tulisan & humanis)
  C1..C6       (referensi, independen semua)
  D1           (slide 7-why & workflow)

Tunggu:
  B3 (Bab 4)  ← A6/A8
  B4 (Bab 5)  ← B3
  D2 (slide hasil) ← A6
  B6 (buku final) ← B1–B5
  D3 (slide final) ← B, C, A selesai
  E1–E4 ← semua jalur stabil
```

## Cara mulainya (sesi praktis)

Bisa memilih ngapain dulu sesuai mood, tidak bisa belok dari jalur:
1. **Agar jalur A bergerak:** A1 (download CICIoT2023) + A2 (mapping & config).
2. **Sambil data diunduh, kerjakan jalur lain:** B1 (refine Bab 3) atau C4/C5 (pustaka & sitasi) atau D1 (slide).
3. **Saat A6 selesai:** langsung isi B3 (Bab 4) dan D2 (slide hasil).
4. **Penutup:** B4 → B6 → E1–E4.
