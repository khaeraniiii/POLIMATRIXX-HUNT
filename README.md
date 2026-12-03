# 📐 TKA Math Hunt

Game kuis edukatif dari **Paket Soal TKA Matematika Sederhana**, dengan materi **Eksponen, Bentuk Akar, SPLTV, SPtLDV, dan Trigonometri**.

## Menu Game
| Menu | Isi |
|---|---|
| 📖 Materi | 5 topik berisi rumus dan contoh, termasuk tabel sudut istimewa |
| 🏅 Lencana | 11 lencana, termasuk Master per topik |
| 🎯 Kuis | 25 soal: 10 pilihan ganda kompleks, 10 benar–salah, 5 isian singkat |
| 📊 Skor | Nilai dan poin terbaik, 10 percobaan terakhir |
| 🏆 Peringkat | Peringkat kelas dengan kode kelas (lihat catatan) |
| ❓ Petunjuk | Cara bermain dan aturan penilaian |

## Penilaian (sesuai pedoman paket soal)
- **Pilihan ganda kompleks:** 4 jika semua pilihan tepat, 2 jika sebagian benar tanpa pilihan salah, 0 selainnya.
- **Benar–salah:** 2 per pernyataan (2 pernyataan per soal).
- **Isian singkat:** 4 jika benar. Nilai maksimum 100.
- **Poin peringkat:** 10 per soal (PGK sebagian 5, benar–salah 5 per pernyataan) + bonus kecepatan (+5 / +3 / +1) + bonus beruntun (+2).

## Cara Menghubungkan ke GitHub (GitHub Pages)
1. Masuk ke [github.com](https://github.com), klik **New repository**.
2. Beri nama, misalnya `tka-math-hunt`, pilih **Public**, lalu **Create repository**.
3. Klik **uploading an existing file**, seret `index.html` dan `README.md`, lalu **Commit changes**.
4. Buka **Settings → Pages**, pilih **Deploy from a branch**, branch **main**, folder **/ (root)**, lalu **Save**.
5. Tunggu 1–2 menit. Game bisa dibuka di:
   `https://USERNAME.github.io/tka-math-hunt/`

## Catatan Penting: Peringkat Kelas
Peringkat bersama hanya aktif bila game dibuka lewat link artifact claude.ai. Di GitHub Pages, peringkat tampil dalam mode offline, sedangkan materi, kuis, poin, skor pribadi, dan lencana tetap berfungsi.

## Mengubah Soal dan Materi
Soal ada di array `Qs` (`P` pilihan ganda kompleks, `B` benar/salah dengan dua pernyataan, `I` isian singkat). Materi ada di array `TPS`. Isian bentuk akar ditulis dengan kode `r`, contoh jawaban `3r3` untuk 3√3.

## Teknologi
HTML, CSS, dan JavaScript dalam satu file, tanpa pustaka luar.
