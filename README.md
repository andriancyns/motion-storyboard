# Motion Storyboard

Skill Codex untuk mengubah **satu topik** menjadi naskah voice-over bahasa Indonesia dan storyboard motion yang siap diproduksi di Remotion. Cocok untuk tutorial, video edukasi, dan penjelasan konsep software engineering dalam format vertikal.

## Mulai cepat

Kalau skill sudah terpasang, buka proyek video di Codex dan masukkan topik.

```text
$motion-storyboard N+1 Query di Laravel
```

Codex akan memilih satu sudut bahasan, lalu menghasilkan `script.md` dan `storyboard.md` dengan ID scene yang sama. Kalau kamu punya preferensi, tambahkan langsung ke prompt.

```text
$motion-storyboard Apa itu database index? Targetkan developer junior.
Gunakan analogi indeks buku dan diagram bergerak. Target durasi 2 menit 30 detik.
```

Topik lain yang bisa langsung dicoba: *Apa itu context window?*, *Bagaimana webhook bekerja?*, atau *Kenapa job queue bisa gagal dua kali?*

## Instal di Codex

Untuk instalasi dari GitHub, pilih salah satu cara berikut. Jika skill sudah tersedia di daftar skill Codex, langsung gunakan contoh di atas.

**Semua proyek, lewat Git**

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/andriancyns/motion-storyboard.git "$HOME/.agents/skills/motion-storyboard"
```

Untuk instalasi khusus satu proyek, jalankan dari root proyek. [Lokasi skill yang dibaca Codex](https://learn.chatgpt.com/docs/build-skills).

```bash
mkdir -p .agents/skills
git clone https://github.com/andriancyns/motion-storyboard.git .agents/skills/motion-storyboard
```

**Semua proyek, lewat Skills CLI**

Dengan Node.js yang mendukung Skills CLI, jalankan perintah berikut. [Opsi instalasi Skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md).

```bash
npx skills add andriancyns/motion-storyboard --skill motion-storyboard -a codex -g
```

Buka sesi Codex di proyek yang ingin kamu gunakan, lalu pilih skill dari daftar atau panggil dengan `$motion-storyboard`.

## Input dan format default

| Pengaturan | Default |
| --- | --- |
| Input wajib | Satu topik atau judul |
| Input opsional | Audiens, sudut bahasan, durasi target, gaya visual, dan contoh yang ingin dipakai |
| Narasi | Bahasa Indonesia percakapan, satu narator |
| Durasi video | 120–180 detik, dengan target awal 150 detik |
| Storyboard | Sekitar 7–10 scene, menyesuaikan topik |
| Format produksi | 9:16, 1080 × 1920, 30 fps, MP4 |

Kalau topiknya luas, skill memilih satu pertanyaan yang bisa dijawab lewat satu contoh konkret. Misalnya, topik “performa Laravel” bisa difokuskan menjadi “kenapa membuka daftar post memicu query berulang?”.

## File yang dihasilkan

| File | Isi | Dipakai untuk |
| --- | --- | --- |
| `script.md` | Judul, sudut bahasan, audiens, estimasi durasi, arahan suara, dan narasi lengkap per scene. Catatan pelafalan, asumsi, dan sumber berada di luar blok narasi. | Membuat voice-over dan memeriksa teks caption. |
| `storyboard.md` | Spesifikasi video, timecode estimasi, pemicu dari narasi, visual, gerakan atau transisi, dan teks layar per scene. | Membuat komposisi Remotion dan menyelaraskannya dengan audio. |

Kedua file disimpan di folder episode yang sama. Jika lokasi belum ditentukan, skill menggunakan nama folder dari topik. Waktu storyboard mengikuti estimasi naskah sampai audio selesai dibuat.

### Contoh satu scene

Cuplikan berikut menunjukkan bagaimana ID scene menghubungkan narasi dengan animasi.

**Di `script.md` — S03**

> Laravel mengambil sepuluh post dalam satu query. Saat kita membuka relasi author satu per satu untuk setiap post, muncul sepuluh query tambahan. Totalnya sebelas.

**Di `storyboard.md`**

| Scene | Waktu estimasi | Pemicu dari narasi | Visual | Gerak atau transisi | Teks layar |
| --- | --- | --- | --- | --- | --- |
| S03 | 00:35–00:50 | “satu per satu” | Daftar post, kartu author, dan counter query | Mulai dari 1. Sorot setiap post saat kartu author muncul, lalu naikkan counter sampai 11. | `1 + 10 = 11 query` |

Angka ini berlaku untuk contoh ketika sepuluh post diambil terlebih dahulu, lalu relasi `author` yang belum dimuat diakses untuk setiap post.

## Dari naskah ke MP4

1. **Review naskah dan storyboard.** Cek apakah hook bisa divisualisasikan dan setiap angka sesuai dengan contoh. Kalau ada kode, pastikan hanya bagian yang sedang dijelaskan yang tampil.
2. **Buat voice-over.** Salin paragraf narasi dari `script.md` ke layanan TTS. Pertahankan suara dan gaya baca yang sama antarscene. Dengarkan pelafalan istilah teknis, lalu simpan audio sebagai `voice-over.wav` atau `voice-over.mp3`. [Coba Google AI Studio](https://aistudio.google.com/generate-speech).
3. **Serahkan materi ke Codex di proyek Remotion.** Sertakan `script.md`, `storyboard.md`, dan audio. Gunakan waktu audio aktual untuk menempatkan scene dan caption. Kalau durasinya di luar 120–180 detik, sesuaikan naskah dan buat ulang audio sebelum mengunci timing. [Skill resmi Remotion untuk coding agent](https://www.remotion.dev/docs/agents/skills).
4. **Preview dan render lokal.** Cek keterbacaan di ponsel, kecocokan caption dengan ucapan, dan jarak teks dari kontrol aplikasi. Gunakan menu **Render** di Remotion Studio untuk mengekspor MP4. [Panduan render Remotion](https://www.remotion.dev/docs/render).

Contoh prompt untuk tahap produksi di Codex.

```text
Gunakan script.md, storyboard.md, dan voice-over.wav dari folder episode ini.
Buat komposisi Remotion 1080 × 1920 pada 30 fps. Sesuaikan pergantian scene
dan caption per frasa dengan audio aktual. Ikuti pemicu visual di storyboard,
jaga teks terbaca di ponsel, lalu siapkan preview di Remotion Studio.
```

Untuk gaya visual, lihat [Remotion Code Hike](https://www.remotion.dev/templates/code-hike) untuk transisi antarcuplikan kode dan [Remotion TikTok](https://www.remotion.dev/templates/tiktok) untuk contoh animasi caption.

## Pertanyaan umum

**Perlu API key untuk membuat naskah dan storyboard?** Pakai Codex dengan akses yang sudah kamu miliki. Instalasi skill ini menggunakan Git atau Skills CLI. Voice-over dan render dijalankan pada tahap produksi dengan tool pilihanmu.

**Bisa untuk topik selain coding?** Bisa. Beri topik yang dapat dijelaskan dengan satu contoh visual, misalnya “kenapa grind size memengaruhi rasa kopi?”. Jika perlu, tambahkan audiens atau gaya visual ke prompt.

**Kenapa timecode storyboard masih bisa berubah?** Tempo dan jeda dari TTS memengaruhi panjang narasi. Pakai audio final untuk mengunci posisi scene, caption, dan gerakan utama.

**Bagaimana kalau skill belum terlihat di Codex?** Periksa apakah folder `motion-storyboard` berisi `SKILL.md` langsung di bawah `.agents/skills/` proyek atau `~/.agents/skills/`. Buka sesi Codex dari proyek yang sesuai dan cek daftar skill.

## Struktur repository

```text
motion-storyboard/
├── README.md
├── SKILL.md
├── agents/
│   └── openai.yaml
└── assets/
    └── icon.svg
```

[SKILL.md](SKILL.md) berisi aturan yang dipakai Codex untuk menyusun naskah dan storyboard. [Metadata tampilan](agents/openai.yaml) memuat nama, ikon, dan contoh prompt.
