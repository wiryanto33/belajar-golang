# Dokumen Task: Membuat Modul Pembelajaran Golang dengan AI Agent

*Panduan kerja step by step, dari perencanaan sampai publikasi.*

## 1. Ringkasan

**Tujuan:** menghasilkan modul pembelajaran Golang yang lengkap (materi, contoh kode, latihan, quiz, dan proyek akhir) dengan AI agent sebagai asisten utama, sementara Anda berperan sebagai pengarah dan reviewer.

**Prinsip kerja:**

- **Human-in-the-loop:** agent menulis draf, Anda yang memutuskan dan memverifikasi.
- **Satu task, satu output:** setiap task kecil, jelas, dan bisa dicek.
- **Semua kode harus dijalankan:** jangan percaya kode yang belum lolos `go build`, `go vet`, dan `go test`.
- **Iteratif:** hasil fase sebelumnya menjadi input fase berikutnya.

**Hasil akhir yang diharapkan:**

| Deliverable | Keterangan |
| --- | --- |
| Silabus & learning outcomes | Peta kompetensi dari pemula sampai mahir dasar |
| Materi per bab | Penjelasan, analogi, contoh kode, kesalahan umum |
| Latihan + kunci jawaban | Berjenjang: mudah, sedang, menantang |
| Test otomatis | `_test.go` untuk memvalidasi jawaban latihan |
| Quiz | Pilihan ganda dan soal praktik |
| Proyek akhir | Aplikasi nyata (mis. REST API sederhana) |
| Repositori siap publikasi | README, lisensi, CI |

## 2. Cara Memakai Dokumen Ini

1. Kerjakan fase **berurutan** (Fase 0 sampai Fase 8).
2. Untuk setiap task, salin **prompt** ke AI agent Anda, lalu isi bagian dalam `[kurung siku]`.
3. Simpan output agent ke file yang disebutkan pada kolom **Output**.
4. Cek **Kriteria selesai** sebelum lanjut. Jika belum terpenuhi, minta agent memperbaiki.
5. Centang checklist (`- [ ]` menjadi `- [x]`) untuk melacak progres.

**Format setiap task:**

> **ID** · Nama task **Tujuan** · **Input** · **Prompt** · **Output** · **Kriteria selesai**

## 3. Prasyarat & Setup

### 3.1 Yang perlu disiapkan

- Go versi stabil terbaru terpasang (cek dengan `go version`).
- Git dan akun GitHub/GitLab.
- Editor (VS Code dengan ekstensi Go, atau GoLand).
- AI agent yang bisa membaca dan menulis file di repositori (mis. Claude Code atau agent coding sejenis). Jika hanya memakai chat biasa, salin hasilnya ke file secara manual.
- Opsional: Docker, `golangci-lint`, dan Make.

### 3.2 Menentukan profil pembelajar (isi dulu)

| Pertanyaan | Jawaban Anda |
| --- | --- |
| Siapa target pembelajar? (mahasiswa, karyawan, career switcher) |  |
| Level awal? (belum pernah coding / sudah paham bahasa lain) |  |
| Bahasa materi? (Indonesia / Inggris / dwibahasa) |  |
| Format utama? (artikel Markdown, slide, video script) |  |
| Durasi total modul? (mis. 6 minggu, 4 jam per minggu) |  |
| Tujuan akhir pembelajar? (bisa membuat REST API, lolos wawancara, dll.) |  |

### 3.3 Struktur repositori target

```
golang-learning-module/
├── README.md
├── CURRICULUM.md
├── AGENTS.md              # aturan untuk AI agent (lihat Task 0.3)
├── docs/
│   ├── style-guide.md
│   └── bab-template.md
├── modules/
│   ├── 01-pengenalan/
│   │   ├── README.md      # materi
│   │   ├── examples/      # kode contoh
│   │   ├── exercises/     # soal + test
│   │   ├── solutions/     # kunci jawaban
│   │   └── quiz.md
│   ├── 02-dasar-sintaks/
│   └── ...
├── capstone/              # proyek akhir
├── .github/workflows/ci.yml
└── go.mod
```

## 4. Fase 0: Persiapan Proyek

### Task 0.1 · Inisialisasi repositori

- **Tujuan:** punya fondasi repositori dan modul Go.
- **Langkah manual:**

```bash
mkdir golang-learning-module && cd golang-learning-module
git init
go mod init github.com/[username]/golang-learning-module
```

- **Kriteria selesai:** `go.mod` ada dan commit pertama sudah dibuat.

### Task 0.2 · Tulis panduan gaya (style guide)

- **Tujuan:** agar seluruh bab konsisten walau ditulis agent di sesi berbeda.
- **Input:** profil pembelajar (bagian 3.2).
- **Prompt:**

```
Kamu adalah instructional designer sekaligus Go engineer senior.
Buat file docs/style-guide.md untuk modul pembelajaran Golang dengan profil berikut:
[tempel profil pembelajar]

Isinya harus mencakup:
1. Nada bahasa (santai tapi profesional, hindari jargon tanpa penjelasan)
2. Aturan istilah (istilah Inggris yang dipertahankan vs diterjemahkan)
3. Konvensi kode (gofmt, penamaan, komentar, maksimal panjang contoh)
4. Struktur bab standar
5. Aturan analogi dan contoh (relevan dengan konteks Indonesia bila memungkinkan)
6. Hal yang dilarang (kode tanpa penjelasan, contoh yang tidak bisa dijalankan)
```

- **Output:** `docs/style-guide.md`
- **Kriteria selesai:** Anda sudah membaca dan menyetujui aturannya.

### Task 0.3 · Buat file AGENTS.md (aturan untuk agent)

- **Tujuan:** memberi agent konteks tetap pada setiap sesi.
- **Prompt:**

```
Buat file AGENTS.md di root repositori berisi:
- Tujuan proyek dan profil pembelajar
- Lokasi style guide dan template bab
- Perintah wajib sebelum menyatakan selesai:
  gofmt -l ., go vet ./..., go test ./...
- Aturan: jangan mengubah file di luar folder bab yang sedang dikerjakan
- Aturan: setiap contoh kode harus bisa dijalankan dan diberi komentar "// Output:" bila relevan
- Aturan: jika ragu tentang fakta/versi Go, tandai dengan TODO(verify), jangan menebak
```

- **Output:** `AGENTS.md`
- **Kriteria selesai:** file ada dan konsisten dengan style guide.

### Task 0.4 · Siapkan CI dasar

- **Prompt:**

```
Buat .github/workflows/ci.yml yang menjalankan pada setiap push/PR:
gofmt check, go vet, go test ./... dengan versi Go stabil terbaru.
```

- **Kriteria selesai:** CI hijau pada commit pertama.

* [ ] 0.1 Repositori siap
* [ ] 0.2 Style guide disetujui
* [ ] 0.3 AGENTS.md dibuat
* [ ] 0.4 CI berjalan

## 5. Fase 1: Riset & Kurikulum

### Task 1.1 · Riset kebutuhan pembelajar

- **Tujuan:** memastikan modul menjawab kebutuhan nyata, bukan sekadar daftar fitur Go.
- **Prompt:**

```
Untuk profil pembelajar berikut: [profil]
Buat daftar:
1. 10 kesulitan umum pemula Go dengan latar belakang tersebut
2. 10 miskonsepsi umum tentang Go (pointer, slice, goroutine, error, dll.)
3. Keterampilan yang paling dicari dari developer Go junior
Tandai bagian yang perlu saya verifikasi dari sumber resmi (go.dev, Effective Go, Go Tour).
```

- **Output:** `docs/riset.md`
- **Kriteria selesai:** Anda sudah memverifikasi poin penting dari dokumentasi resmi go.dev.

### Task 1.2 · Susun learning outcomes

- **Prompt:**

```
Berdasarkan docs/riset.md, tulis learning outcomes modul ini memakai kata kerja terukur
(Bloom's taxonomy): "Setelah modul ini, peserta mampu ...".
Buat 8-12 outcome utama, urut dari dasar ke lanjut.
```

- **Output:** bagian awal `CURRICULUM.md`

### Task 1.3 · Rancang silabus per bab

- **Usulan bab awal (sesuaikan dengan durasi):**

| No | Bab | Topik inti |
| --- | --- | --- |
| 01 | Pengenalan Go | Sejarah singkat, instalasi, `go run`, struktur program, `go mod` |
| 02 | Dasar Sintaks | Variabel, tipe data, konstanta, operator, `fmt` |
| 03 | Alur Kontrol | `if`, `switch`, `for`, `range`, `defer` |
| 04 | Fungsi | Parameter, multiple return, variadic, closure |
| 05 | Koleksi Data | Array, slice, map, perilaku slice (len/cap) |
| 06 | Struct & Method | Struct, embedding, method, pointer receiver |
| 07 | Pointer | Konsep pointer, kapan dipakai, nil |
| 08 | Interface | Implisit interface, polimorfisme, `any`, type assertion |
| 09 | Error Handling | `error`, wrapping, `errors.Is/As`, `panic`/`recover` |
| 10 | Package & Modul | Struktur proyek, visibilitas, dependency |
| 11 | Konkurensi | Goroutine, channel, `select`, `sync`, `context` |
| 12 | Testing | `testing`, table-driven test, benchmark |
| 13 | Generics | Type parameter, constraint |
| 14 | Pustaka Standar | `net/http`, `encoding/json`, `os`, `io`, `time` |
| 15 | Proyek Akhir | REST API + test + dokumentasi |

- **Prompt:**

```
Susun CURRICULUM.md lengkap dari learning outcomes dan daftar bab di atas.
Untuk tiap bab sertakan: tujuan, prasyarat, estimasi durasi, topik inti,
miskonsepsi yang harus ditangani, jenis latihan, dan cara menilai penguasaan.
Pastikan urutan bab tidak menggunakan konsep yang belum diajarkan.
```

- **Output:** `CURRICULUM.md`
- **Kriteria selesai:** tidak ada *forward reference* (konsep dipakai sebelum diajarkan) dan total durasi sesuai target.

* [ ] 1.1 Riset selesai dan diverifikasi
* [ ] 1.2 Learning outcomes final
* [ ] 1.3 Silabus disetujui

## 6. Fase 2: Template Bab

### Task 2.1 · Buat template bab

- **Prompt:**

```
Buat docs/bab-template.md dengan struktur tetap untuk setiap bab:
1. Judul + tujuan pembelajaran
2. Prasyarat
3. Apa & mengapa (motivasi / masalah nyata)
4. Konsep inti (bertahap, dari sederhana ke kompleks)
5. Contoh kode berjalan (dengan penjelasan baris penting)
6. Kesalahan umum & cara menghindarinya
7. Perbandingan dengan bahasa lain (opsional)
8. Rangkuman (3-5 poin)
9. Latihan (mudah, sedang, menantang)
10. Bacaan lanjutan (hanya sumber resmi/terpercaya)
```

- **Output:** `docs/bab-template.md`
- **Kriteria selesai:** template mencakup tempat untuk contoh kode, latihan, dan quiz.

### Task 2.2 · Uji coba pada satu bab (pilot)

- **Tujuan:** menemukan masalah proses sebelum memproduksi 15 bab.
- Kerjakan **Bab 01** secara penuh memakai template, lalu evaluasi: apakah panjang, kedalaman, dan gaya sudah pas? Revisi style guide dan template jika perlu.

* [ ] 2.1 Template final
* [ ] 2.2 Pilot Bab 01 ditinjau dan style guide diperbarui

## 7. Fase 3: Produksi Materi per Bab

Ulangi siklus **3.1 sampai 3.5** untuk setiap bab. Kerjakan satu bab per sesi agent agar konteks tetap fokus.

### Task 3.1 · Outline bab

```
Baca AGENTS.md, docs/style-guide.md, docs/bab-template.md, dan bagian Bab [NN - Nama]
di CURRICULUM.md. Buat outline detail bab ini (judul tiap subbagian, poin yang dibahas,
contoh kode yang direncanakan). Jangan menulis isi lengkap dulu. Tunggu persetujuan saya.
```

- **Kriteria selesai:** Anda menyetujui outline.

### Task 3.2 · Tulis contoh kode

```
Berdasarkan outline yang disetujui, buat contoh kode di modules/[NN-nama]/examples/.
Setiap contoh: satu konsep, kurang dari 40 baris, ada komentar, bisa dijalankan dengan go run.
Jalankan gofmt, go vet, dan go run. Laporkan output aktualnya.
```

- **Kriteria selesai:** semua contoh berjalan dan output sesuai penjelasan.

### Task 3.3 · Tulis materi

```
Tulis modules/[NN-nama]/README.md mengikuti template dan style guide.
Gunakan contoh kode dari folder examples/ (jangan membuat kode baru yang belum diuji).
Setiap konsep: mulai dari masalah, lalu solusi, lalu contoh. Tambahkan analogi sehari-hari.
Bagian "Kesalahan umum" harus berisi kode salah, penjelasan error, dan kode benar.
Jika tidak yakin tentang suatu fakta, tulis TODO(verify).
```

- **Kriteria selesai:** tidak ada TODO(verify) tersisa dan tidak ada istilah yang belum didefinisikan.

### Task 3.4 · Buat latihan, test, dan kunci jawaban

```
Buat 6 latihan untuk bab ini di modules/[NN-nama]/exercises/:
2 mudah, 2 sedang, 2 menantang.
Untuk setiap latihan buat: file soal (stub fungsi dengan komentar instruksi),
file test table-driven (_test.go) yang gagal sebelum diisi, dan solusi di solutions/
yang membuat semua test lulus. Jalankan go test pada solusi dan laporkan hasilnya.
```

- **Kriteria selesai:** stub gagal dengan pesan yang jelas, solusi lulus 100%.

### Task 3.5 · Buat quiz

```
Buat modules/[NN-nama]/quiz.md berisi 8 soal pilihan ganda dan 2 soal "prediksi output kode".
Setiap soal punya kunci jawaban dan penjelasan singkat mengapa pilihan lain salah.
Uji pemahaman konsep, bukan hafalan sintaks.
```

- **Kriteria selesai:** tiap soal punya tepat satu jawaban benar dan penjelasan.

### Checklist per bab

| Bab | Outline | Contoh kode | Materi | Latihan+test | Quiz | Review |
| --- | --- | --- | --- | --- | --- | --- |
| 01 Pengenalan | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] |
| 02 Dasar Sintaks | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] |
| 03 Alur Kontrol | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] |
| 04 Fungsi | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] |
| 05 Koleksi Data | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] |
| 06 Struct & Method | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] |
| 07 Pointer | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] |
| 08 Interface | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] |
| 09 Error Handling | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] |
| 10 Package & Modul | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] |
| 11 Konkurensi | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] |
| 12 Testing | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] |
| 13 Generics | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] |
| 14 Pustaka Standar | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] | \[ \] |

## 8. Fase 4: Proyek Akhir (Capstone)

### Task 4.1 · Tentukan proyek

Contoh proyek yang cocok: **REST API manajemen tugas (todo)**, **URL shortener**, atau **CLI pengelola catatan**.

```
Rancang proyek akhir untuk modul Golang ini dengan syarat:
- Memakai konsep dari bab 01-14 (struct, interface, error handling, goroutine, testing, net/http, JSON)
- Dapat diselesaikan dalam [X] jam
- Dibagi menjadi 5-7 milestone bertahap, tiap milestone punya acceptance criteria dan test
Buat capstone/README.md berisi spesifikasi, milestone, dan rubrik penilaian.
```

### Task 4.2 · Bangun proyek referensi

```
Implementasikan solusi referensi proyek akhir di capstone/reference/ mengikuti milestone.
Setiap milestone satu commit. Sertakan test dan pastikan go test ./... lulus.
```

### Task 4.3 · Buat starter kit untuk peserta

```
Buat capstone/starter/ dari solusi referensi: sisakan kerangka, TODO, dan test yang gagal
untuk tiap milestone sehingga peserta mengisi bertahap.
```

- **Kriteria selesai:** starter gagal sesuai desain, referensi lulus 100%.

* [ ] 4.1 Spesifikasi dan rubrik
* [ ] 4.2 Solusi referensi
* [ ] 4.3 Starter kit

## 9. Fase 5: Assessment Akhir

### Task 5.1 · Ujian akhir

```
Buat final-exam.md: 20 soal pilihan ganda (berbobot per bab sesuai CURRICULUM.md)
dan 3 soal praktik kode dengan test otomatis. Sertakan kunci jawaban dan rubrik skor,
serta ambang kelulusan.
```

### Task 5.2 · Peta kompetensi

Buat tabel yang memetakan setiap learning outcome ke bab, latihan, dan soal ujian. Pastikan **setiap outcome punya minimal satu bentuk penilaian**.

- [ ] 5.1 Ujian akhir
- [ ] 5.2 Peta kompetensi

## 10. Fase 6: Quality Assurance

### Task 6.1 · Review otomatis oleh agent (sesi baru)

Gunakan **sesi agent baru** agar penilaiannya tidak bias terhadap penulisan sebelumnya.

```
Kamu reviewer teknis Go yang kritis. Review modules/[NN-nama]/ dengan checklist:
1. Akurasi teknis (cocokkan dengan dokumentasi resmi go.dev)
2. Kode idiomatik sesuai Effective Go dan Go Code Review Comments
3. Ada forward reference atau istilah belum didefinisikan
4. Kejelasan penjelasan untuk profil pembelajar: [profil]
5. Kualitas soal latihan dan quiz (ambigu, terlalu mudah, jawaban ganda)
Keluarkan daftar temuan dengan tingkat keparahan (kritis/sedang/minor) dan saran perbaikan.
Jangan mengubah file; hanya laporkan.
```

### Task 6.2 · Verifikasi otomatis

```bash
gofmt -l .
go vet ./...
go test ./...
# Opsional
golangci-lint run
```

- **Kriteria selesai:** semua perintah bersih. Catatan: folder latihan sengaja memiliki test gagal, jadi pisahkan dengan *build tag* atau jalankan test hanya di `solutions/` pada CI.

### Task 6.3 · Review manusia

- [ ] Anda membaca setiap bab dari sudut pandang pemula
- [ ] Verifikasi klaim penting terhadap go.dev (versi fitur, perilaku bahasa)
- [ ] Cek tautan, tidak ada tautan mati
- [ ] Cek konsistensi istilah dan gaya

### Task 6.4 · Uji dengan pembelajar nyata

Minta 2-3 orang yang sesuai profil target mengerjakan 1-2 bab dan Bab 15. Catat: di mana mereka macet, berapa lama waktunya, bagian mana yang membingungkan. Perbaiki berdasarkan temuan.

## 11. Fase 7: Pemolesan & Dokumentasi

### Task 7.1 · README utama

```
Buat README.md utama: deskripsi modul, target pembelajar, prasyarat, cara instalasi Go,
cara menjalankan contoh dan test, daftar bab dengan tautan, alur belajar yang disarankan,
cara berkontribusi, dan lisensi.
```

### Task 7.2 · Panduan instruktur (opsional)

Buat `docs/panduan-instruktur.md`: saran jadwal mingguan, poin diskusi, jebakan umum, dan cara menilai.

### Task 7.3 · Glosarium dan cheat sheet

Hasilkan `docs/glosarium.md` (istilah Go dan padanannya) dan `docs/cheatsheet.md` (sintaks dan pola penting satu halaman per topik).

## 12. Fase 8: Publikasi & Pemeliharaan

- [ ] Pilih lisensi (mis. MIT untuk kode, CC BY-SA untuk materi tulisan)
- [ ] Push ke GitHub dan aktifkan CI
- [ ] Publikasikan sebagai situs (mis. GitHub Pages dengan mdBook atau Docusaurus)
- [ ] Tambahkan template *issue* untuk laporan koreksi
- [ ] Jadwalkan pembaruan setiap rilis Go baru (cek *release notes* resmi)
- [ ] Kumpulkan umpan balik dan rilis versi 1.1

## 13. Contoh Linimasa (6 minggu)

| Minggu | Fokus | Output |
| --- | --- | --- |
| 1 | Fase 0-2 | Repo, style guide, kurikulum, template, pilot Bab 01 |
| 2 | Fase 3 | Bab 02-05 |
| 3 | Fase 3 | Bab 06-09 |
| 4 | Fase 3 | Bab 10-14 |
| 5 | Fase 4-5 | Proyek akhir dan ujian akhir |
| 6 | Fase 6-8 | QA, uji pembelajar, polesan, publikasi |

Sesuaikan dengan waktu Anda; satu bab penuh (3.1-3.5) realistisnya butuh 2-4 jam termasuk review.

## 14. Definition of Done (Seluruh Modul)

- [ ] Semua bab memiliki materi, contoh, latihan, test, dan quiz
- [ ] Semua contoh dan solusi lulus `gofmt`, `go vet`, `go test`
- [ ] Tidak ada `TODO(verify)` tersisa
- [ ] Setiap learning outcome terpetakan ke penilaian
- [ ] Proyek akhir lengkap (spesifikasi, referensi, starter, rubrik)
- [ ] Review teknis dan review manusia selesai
- [ ] Sudah diuji oleh minimal 2 pembelajar nyata
- [ ] README, glosarium, dan lisensi tersedia
- [ ] CI hijau dan repositori dipublikasikan

## 15. Tips & Jebakan Umum Saat Bekerja dengan AI Agent

1. **Jangan minta seluruh modul sekaligus.** Hasilnya dangkal dan tidak konsisten. Kerjakan per bab.
2. **Selalu beri konteks tetap** (AGENTS.md, style guide) di awal sesi baru.
3. **Kode adalah sumber kebenaran.** Minta agent menjalankan kode dan melaporkan output nyata, bukan menebak.
4. **Waspada fakta versi.** Fitur Go berubah antarrilis (mis. perilaku variabel loop, generics, `slices`/`maps`). Verifikasi di go.dev dan catat versi minimum Go di README.
5. **Pisahkan penulis dan reviewer.** Gunakan sesi baru untuk review.
6. **Commit kecil dan sering.** Satu commit per task agar mudah dibatalkan.
7. **Minta agent bertanya** bila ada ambiguitas: tambahkan "Ajukan pertanyaan klarifikasi sebelum menulis jika ada yang tidak jelas."
8. **Jangan menyalin materi berhak cipta.** Minta agent menulis dengan kata sendiri dan hanya menautkan sumber resmi.
9. **Uji dengan manusia.** Agent tidak bisa merasakan bagian mana yang membingungkan bagi pemula.

## 16. Lampiran: Prompt Pembuka Sesi (Salin-Tempel)

```
Kamu adalah asisten pembuat modul pembelajaran Golang.
Baca dulu: AGENTS.md, docs/style-guide.md, CURRICULUM.md, docs/bab-template.md.
Hari ini kita mengerjakan: Bab [NN - Nama], task [ID task].
Ikuti aturan di AGENTS.md. Jalankan gofmt, go vet, dan go test sebelum menyatakan selesai.
Jika ada yang ambigu, tanyakan dulu. Setelah selesai, rangkum file yang kamu buat/ubah
dan hal yang perlu saya verifikasi.
```

---

**Langkah berikutnya yang disarankan:** mulai dari **Task 0.1 sampai 0.4**, lalu isi tabel profil pembelajar pada bagian 3.2 karena jawabannya menentukan hampir seluruh keputusan berikutnya.
