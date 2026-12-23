| Komponen       | Isi yang perlu diketahui bot                                    |
| -------------- | --------------------------------------------------------------- |
| Identity       | Identitas mahasiswa, jurusan, kampus, dosen pembimbing          |
| Already Knows  | Topik skripsi, latar belakang, dataset, metodologi, progress    |
| Jobs           | Research, literature review, coding, writing, analysis          |
| Goals          | Membantu menyelesaikan skripsi secara sistematis                |
| Knowledge Base | Paper, jurnal, buku, dokumentasi, pedoman skripsi               |
| Memory         | Keputusan penelitian, revisi dosen, progress, research findings |
| Tools          | Web search, Google Scholar, Zotero, Python, GitHub              |
| Workflows      | Research → Experiment → Analysis → Writing                      |
| Rules          | Citation rules, academic integrity, batasan AI                  |
| Evaluation     | Akurasi referensi, validitas eksperimen, kualitas jawaban       |

## What it already knows
- agents md dan index untuk tiap project 
- konteks yg super detail soal background dan context, tpi juga ga terlalu banyak, biar ga bingung

## Playbooks it can run
- analisis data cyber security, serta domain yg mendalam mnggunakan uncensored model
- bisa bangun model dan evaluasi ML model otomatis
- menulis hasil eksperimen ke dalam buku dgn format yg sesuai dan jelas

## Jobs that run on their own
- routine review: 2 hari sekali ngetest user dgn ngasih 5 pertanyaan soal ttg project PA
- routine insight: ngasih insight rutin ttg berita akademik, riset, dan teori cybersecurity yang relevan 

## apps / mcp
- wordcraft
- zotero
- github

## stack
wordcraft + orca + server

---

## BOT (plan)

### 1. ML Engineer (kode dan eksperimen)
- /python-engineering
- /ml-model-development
- /ml-model-evaluation-analysis

### 2. Research Reviewer (penelitian dan paper)
- /paper-reference-relevance (menggunakan Zotero MCP)
- /formatting
- /methodology-review

### 3. Academic Writer, mostly human (penulisan skripsi)
- /writing-refinement: memperbaiki tulisan dan typo, bertanya kembali jika ada yang ambigu, serta memberi saran tanpa mengubah tulisan secara signifikan
- /chapter-consistency

### 4. Cyber Data Analyst (analisis data cyber)
- /cybersecurity-domain
- /dataset-forensics
- /statistical-analysis


## skills
/untuk mengerjakan skills dan bersama dengan orang lain 

## routine
/
