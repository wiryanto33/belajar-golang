# AGENTS.md — Instruksi Kerja AI Agent

Dokumen ini memberikan konteks tetap bagi setiap sesi AI agent yang bekerja pada repositori `github.com/wiryanto33/belajar-golang`.

---

## 1. Tujuan Proyek & Profil Pembelajar

- **Tujuan proyek:** Menyusun modul pembelajaran Golang lengkap (kurikulum, materi Markdown per bab, contoh kode berjalan, latihan + test otomatis, kunci jawaban, quiz, proyek akhir, dan ujian akhir) secara bertahap dengan pola *human-in-the-loop*.
- **Target pembelajar:** *Career switcher*
- **Level awal:** Sudah paham PHP
- **Bahasa materi:** Dwibahasa dengan penjelasan (penjelasan utama dalam Bahasa Indonesia; istilah teknis Inggris dipertahankan dan dijelaskan artinya saat pertama kali muncul)
- **Format utama:** Artikel Markdown di repositori
- **Durasi modul:** 6 minggu × 4 jam/minggu (total 24 jam)
- **Tujuan akhir:** Mampu menggunakan bahasa pemrograman Golang sesuai kebutuhan

---

## 2. Dokumen Acuan Wajib

Sebelum menulis atau mengubah materi, baca terlebih dahulu:
- **Rencana kerja utama:** `TASKS.md` dan `Dokumen Task Membuat Modul Pembelajaran Golang dengan AI Agent.md`
- **Panduan gaya & konvensi:** `docs/style-guide.md`
- **Template bab:** `docs/bab-template.md` *(akan dibuat pada Task 2.1)*
- **Kurikulum & silabus:** `CURRICULUM.md` *(akan dibuat pada Fase 1)*

---

## 3. Aturan Ruang Lingkup & Alur Kerja

1. **Kerjakan satu task per giliran** sesuai urutan ID di rencana kerja, lalu berhenti dan tunggu persetujuan reviewer.
2. **Jangan mengubah file di luar cakupan task atau folder bab yang sedang dikerjakan** (mis. saat mengerjakan `modules/01-pengenalan/`, jangan menyentuh folder bab lain atau file konfigurasi global tanpa izin).
3. **Ajukan maksimal 3 pertanyaan klarifikasi** sebelum menulis jika ada instruksi yang ambigu.
4. **Jangan membuat *forward reference*:** Dilarang memakai konsep atau sintaks Go yang belum diajarkan di bab sebelumnya.

---

## 4. Standar Kualitas & Verifikasi Kode

1. **Perintah wajib sebelum menyatakan selesai** (untuk setiap task yang membuat/mengubah kode Go):
   ```bash
   gofmt -l .
   go vet ./...
   go test ./...
   ```
   Laporkan **output asli** dari perintah di atas, bukan perkiraan.
2. **Contoh kode wajib berjalan:** Setiap file di `examples/` harus fokus pada satu konsep, maksimal **40 baris**, bisa dijalankan dengan `go run`, diberi komentar `//` berbahasa Indonesia untuk bagian penting, dan diberi komentar `// Output:` bila relevan.
3. **Kode idiomatik:** Ikuti panduan resmi *Effective Go* dan *Go Code Review Comments*.
4. **Dilarang menebak fakta atau versi Go:** Jika ragu tentang perilaku bahasa, pustaka standar, atau versi Go, tulis `TODO(verify)` dan sebutkan sumber resmi yang perlu dicek reviewer (`go.dev`, *Effective Go*, *Go Tour*).
5. **Dilarang menyalin materi berhak cipta:** Tulis semua penjelasan dan contoh dengan kata sendiri; hanya tautkan sumber resmi.
