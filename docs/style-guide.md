# Style Guide — Modul Pembelajaran Golang

Dokumen ini menjadi acuan tunggal gaya penulisan, istilah, dan konvensi kode untuk seluruh bab dalam modul pembelajaran Golang agar konsisten di setiap sesi penulisan.

---

## 1. Profil Pembelajar (Acuan Keputusan)

- **Target pembelajar:** *Career switcher*
- **Level awal:** Sudah paham PHP (familiar dengan variabel, fungsi, array, OOP dasar, dan pengembangan web, tetapi belum tentu terbiasa dengan *static typing*, *pointer*, atau *concurrency* di Go)
- **Bahasa materi:** Dwibahasa dengan penjelasan (penjelasan utama dalam Bahasa Indonesia; istilah teknis berbahasa Inggris dipertahankan dan dijelaskan artinya saat pertama kali muncul)
- **Format utama:** Artikel Markdown di repositori
- **Durasi modul:** 6 minggu × 4 jam/minggu (total 24 jam)
- **Tujuan akhir:** Mampu menggunakan bahasa pemrograman Golang sesuai kebutuhan (idiomatik, aman, teruji, dan siap dipakai di kasus nyata)

---

## 2. Nada dan Gaya Bahasa

- **Santai tapi profesional:** Gunakan sapaan **"kamu"** (bukan "Anda" yang kaku, bukan "lo/gue"). Nada seperti mentor senior yang menjelaskan ke rekan kerja baru.
- **Mulai dari masalah, baru solusi:** Sebelum memperkenalkan fitur Go, jelaskan masalah nyata yang ingin diselesaikan (bisa dikaitkan dengan kebiasaan atau keterbatasan di PHP).
- **Hindari jargon tanpa penjelasan:** Jangan melempar istilah seperti *garbage collector*, *zero value*, *race condition*, atau *stack vs heap* tanpa penjelasan singkat dalam Bahasa Indonesia yang mudah dicerna.
- **Kalimat ringkas dan aktif:** Pecah paragraf panjang menjadi poin atau subbagian pendek agar nyaman dibaca dalam sesi belajar 1–2 jam.

---

## 3. Aturan Istilah (Dwibahasa dengan Penjelasan)

Penjelasan utama ditulis dalam **Bahasa Indonesia** yang natural, sementara istilah teknis Go dan rekayasa perangkat lunak berbahasa Inggris **dipertahankan** agar pembelajar terbiasa dengan dokumentasi resmi (`go.dev`) dan dunia kerja.

### Aturan Penulisan Istilah
1. **Kemunculan pertama di tiap bab:** Tulis istilah Inggris dengan cetak miring (*italic*) diikuti penjelasan singkat dalam Bahasa Indonesia di dalam kurung atau kalimat yang sama.
   - Contoh: *"Di Go, kita sering memakai **slice** (potongan/tampilan dinamis di atas array yang ukurannya bisa berubah) daripada array berukuran tetap."*
2. **Kemunculan berikutnya:** Boleh langsung memakai istilah Inggris tanpa cetak miring atau pengulangan definisi.
3. **Istilah yang dipertahankan dalam bahasa Inggris:**
   - Konsep inti Go: *package*, *module*, *slice*, *map*, *struct*, *method*, *pointer*, *interface*, *goroutine*, *channel*, *defer*, *panic*, *recover*, *zero value*, *type assertion*, *embedding*, *error wrapping*, *table-driven test*, *benchmark*, *generics*, *constraint*.
   - Istilah teknis umum: *compile*, *runtime*, *static typing*, *type safety*, *concurrency*, *race condition*, *build*, *dependency*, *standard library*, *refactoring*.
4. **Istilah yang diterjemahkan ke Bahasa Indonesia:**
   - Kata umum pemrograman yang padanannya sudah lazim: variabel (*variable*), konstanta (*constant*), fungsi (*function*), perulangan (*loop*), percabangan (*branching*), tipe data (*data type*), parameter (*parameter*), nilai kembalian (*return value*), berkas/file (*file*), galat/error (*error* boleh dipakai bergantian).
5. **Konsistensi:** Jangan mencampur terjemahan yang berbeda untuk konsep yang sama (mis. jangan kadang menulis "irisan" dan kadang "slice" — selalu pakai *slice*).

---

## 4. Konvensi Kode

Semua kode dalam materi, `examples/`, `exercises/`, dan `solutions/` wajib mengikuti aturan berikut:

1. **Format standar:** Wajib lolos `gofmt -l .` tanpa perubahan apa pun.
2. **Validasi statis & eksekusi:** Wajib lolos `go vet ./...` dan `go test ./...`.
3. **Idiomatik Go:** Ikuti panduan resmi *Effective Go* dan *Go Code Review Comments*:
   - Penamaan variabel singkat yang jelas untuk lingkup kecil (`i`, `n`, `err`, `ctx`), dan `camelCase` / `PascalCase` untuk lingkup lebih luas (bukan `snake_case` ala PHP).
   - Huruf kapital di awal nama (`Exported`) hanya jika memang perlu diakses dari luar *package*.
   - Tangani `error` secara eksplisit (`if err != nil`); dilarang mengabaikan error dengan `_` tanpa alasan yang dijelaskan.
4. **Batas panjang contoh kode:**
   - Setiap file di `examples/` fokus pada **satu konsep** dan maksimal **40 baris** (termasuk `package` dan `import`) agar mudah dibaca utuh tanpa *scroll* berlebihan.
5. **Komentar pada kode:**
   - Gunakan komentar `//` berbahasa Indonesia untuk menjelaskan **mengapa** sesuatu dilakukan atau bagian penting yang baru dipelajari.
   - Sertakan komentar `// Output:` pada contoh yang dijalankan lewat `go run` bila membantu pembelajar mencocokkan hasil.
6. **Kode di Markdown (`README.md`):**
   - Selalu gunakan *code fence* dengan penanda bahasa (` ```go `, ` ```php `, ` ```bash `).
   - Setiap potongan kode di materi harus berasal dari file di `examples/` yang sudah benar-benar dijalankan, bukan kode karangan yang belum diuji.

---

## 5. Struktur Bab Standar

Setiap bab di `modules/[NN-nama]/README.md` mengikuti urutan tetap (detail lengkap ada di `docs/bab-template.md`):

1. **Judul + Tujuan Pembelajaran** (terukur, sesuai `CURRICULUM.md`)
2. **Prasyarat** (bab sebelumnya yang harus sudah dipahami)
3. **Apa & Mengapa** (motivasi dan masalah nyata yang diselesaikan)
4. **Konsep Inti** (bertahap dari sederhana ke kompleks)
5. **Contoh Kode Berjalan** (merujuk file di `examples/` + penjelasan baris penting + output aktual)
6. **Kesalahan Umum & Cara Menghindarinya** (kode salah, penjelasan error/perilaku, dan kode benar)
7. **Perbandingan dengan PHP (Opsional, dianjurkan jika relevan)** — jembatan mental dari PHP ke Go (mis. array asosiatif PHP vs `map` + `struct` di Go, exception vs multiple return `error`)
8. **Rangkuman** (3–5 poin inti)
9. **Latihan** (tautan ke soal di `exercises/`: 2 mudah, 2 sedang, 2 menantang)
10. **Bacaan Lanjutan** (hanya tautan sumber resmi/terpercaya seperti `go.dev/doc`, *Effective Go*, *Go Tour*)

---

## 6. Aturan Analogi, Contoh, dan Konteks PHP

- **Analogi sehari-hari (konteks Indonesia):** Gunakan analogi yang dekat dengan keseharian di Indonesia bila membantu (mis. antrean kasir/warteg untuk *channel*, nomor loker untuk *pointer*/alamat memori, formulir standar untuk *interface*), selama akurat dan tidak menyesatkan secara teknis.
- **Jembatan dari PHP ke Go:** Karena pembelajar sudah paham PHP, manfaatkan perbandingan seperlunya untuk meluruskan kebiasaan PHP yang berbeda di Go (misalnya: di PHP tipe variabel bisa berubah dinamis, sedangkan di Go bertipe statis; di PHP array serbaguna, sedangkan di Go dipisah menjadi *array*, *slice*, dan *map*).
- **Batasan perbandingan:** Jangan terlalu lama membahas PHP hingga mengalihkan fokus dari Go; perbandingan hanya berfungsi sebagai batu loncatan.

---

## 7. Hal yang Dilarang

1. **Kode tanpa penjelasan atau belum dijalankan:** Dilarang menaruh kode yang belum lolos `gofmt`, `go vet`, dan `go run`/`go test`.
2. **Output karangan:** Dilarang menulis output perkiraan; selalu laporkan output aktual dari eksekusi.
3. ***Forward reference*:** Dilarang menggunakan konsep/sintaks yang belum diajarkan di bab sebelumnya (mis. memakai *goroutine* atau *generics* di bab dasar sebelum waktunya), kecuali disebutkan sekilas sebagai pratinjau tanpa kode yang membingungkan.
4. **Menebak fakta atau versi Go:** Jika tidak yakin mengenai perilaku spesifik versi Go atau pustaka standar, tulis `TODO(verify)` beserta sumber resmi yang harus dicek (`go.dev`, *Effective Go*, *Go Tour*).
5. **Menyalin materi berhak cipta:** Seluruh penjelasan dan contoh harus ditulis ulang dengan kata sendiri; hanya tautkan sumber resmi.
6. **Mengabaikan error atau praktik buruk demi singkatnya contoh:** Kecuali di bagian *"Kesalahan Umum"* yang memang sengaja menunjukkan kode salah (dan harus diberi label jelas).
