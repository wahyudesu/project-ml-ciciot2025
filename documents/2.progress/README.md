# 3.progress — Acuan Penulisan Progres PA

Folder ini berisi ringkasan isi Buku Proyek Akhir per bab dalam bentuk markdown.
Tujuannya jadi **acuan/konteks untuk AI** saat menulis ke dokumen Word (via
WordCraft) — bukan untuk di-export sebagai docx.

Dokumen yang sedang ditulis: `progress-pa.docx` (di folder ini).

## Peta file

| File | Isi | Status |
| --- | --- | --- |
| `bab1-pendahuluan.md` | Bab 1 — Pendahuluan (1.1–1.5) | Lengkap |
| `bab2-kajian-pustaka.md` | Bab 2 — Kajian Pustaka (2.1–2.3, Tabel 2.2) | Lengkap |
| `bab3-desain-sistem.md` | Bab 3 — Desain Sistem (3.1–3.7, Gambar 3.1, Persamaan 3.1–3.2) | Lengkap |
| `bab4-eksperimen-dan-analisis.md` | Bab 4 — Eksperimen dan Analisis (4.1–4.7) | Masih template |
| `bab5-penutup.md` | Bab 5 — Penutup (5.1–5.2) | Masih template |
| `lampiran.md` | Lampiran | Masih template |

Cover dan daftar pustaka sengaja tidak ada di sini — keduanya urusan buku/docx.

## Struktur folder

```
3.progress/
├── README.md
├── progress-pa.docx          # dokumen yang sedang ditulis
├── bab1-pendahuluan.md
├── bab2-kajian-pustaka.md
├── bab3-desain-sistem.md
├── bab4-eksperimen-dan-analisis.md
├── bab5-penutup.md
├── lampiran.md
├── assets/                   # gambar, diagram, rumus (direferensikan dari markdown)
└── notes/                    # catatan bimbingan / revisi dosen
```

## Konvensi penamaan

- Semua nama file lowercase, kebab-case, ASCII, tanpa spasi.
- Bab memakai prefix nomor: `bab{1-5}-{judul.md}`.
- Heading: `#` = judul bab, `##` = subbab bernomor (`## 3.4 Data Preprocessing`),
  label tebal (`**...**`) = sub-sub bagian sesuai docx asli.
- Gambar: `fig-{bab}-{urut}-{slug}.png` (contoh `fig-3-1-perancangan-sistem.png`).
- Rumus berupa gambar: `eq-{bab}-{urut}-{slug}.png`.
- Tabel dikutip di teks sebagai `*Tabel {bab}.{urut} ...*`, gambar sebagai
  `*Gambar {bab}.{urut} ...*`.

## Catatan

- Isi bab mengikuti `progress-pa.docx`; heading subbab yang di docx tidak
  bernomor diturunkan nomornya (1.1, 1.2, ...) mengikuti urutan.
- Gambar placeholder template ("Contoh Judul Lampiran") tidak ikut dipindah.
- Slide/daftar pustaka & cover dikelola di dokumen Word, bukan di folder ini.
