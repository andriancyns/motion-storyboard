---
name: motion-storyboard
description: "Buat naskah voice-over Indonesia dan storyboard motion siap produksi dari satu topik. Gunakan untuk explainer, tutorial, atau video edukasi vertikal 2–3 menit yang akan dianimasikan di Remotion, termasuk video software engineering dan teknologi."
---

# Naskah dan storyboard video motion

## Brief dari satu topik

- Terima satu topik atau judul sebagai satu-satunya input wajib. Langsung susun naskah dan storyboard. Jika topiknya luas, pilih satu pertanyaan yang bisa dijawab dengan satu contoh yang jelas, lalu cantumkan sudut bahasannya.
- Gunakan bahasa Indonesia percakapan, audiens yang sesuai dengan topik, satu narator AI, dan target awal 150 detik. Ikuti preferensi tambahan yang diberikan pengguna.
- Tetapkan batas durasi video final 120–180 detik. Rancang untuk komposisi 9:16, 1080 × 1920, 30 fps dan ekspor MP4.

## Menulis naskah

1. Mulai dengan situasi, pertanyaan, atau hasil yang bisa divisualisasikan. Beri alasan untuk terus menonton dalam beberapa detik pertama. Susun alur dari konteks ke mekanisme, contoh konkret, dan satu hal yang bisa dicoba penonton.
2. Tulis seluruh ucapan narator, termasuk pembuka dan penutup. Gunakan kalimat lisan dan gunakan istilah teknis saat membantu. Hindari sapaan pengisi waktu, klaim bombastis, dan frasa kontras klise. Tambahkan sesekali jeda alami dengan tanda baca. Gunakan CTA hanya jika relevan.
3. Mulai dari sekitar 280–330 kata untuk target 150 detik, sesuaikan dengan tempo bicara dan bagian yang perlu jeda visual. Hitung estimasi berdasarkan jumlah kata yang benar-benar dibacakan, laju bicara yang diasumsikan, dan jeda. Revisi konten jika estimasi keluar dari rentang. Durasi hasil TTS menentukan waktu final.
4. Untuk tutorial teknis, ikat setiap angka atau hasil pada kondisi contoh. Gunakan sumber resmi untuk perilaku yang berubah antarversi atau klaim spesifik yang perlu diverifikasi. Tandai simulasi, data ilustratif, dan asumsi. Tulis catatan sumber di luar narasi.
5. Tulis pelafalan istilah dalam bentuk yang enak dibaca mesin. Simpan kode mentah, URL, dan catatan arahan di luar teks yang dikirim ke TTS. Pertahankan ejaan teknis yang benar untuk caption. Gunakan ID scene yang konsisten seperti S01 dan S02 agar blok narasi mudah dipasangkan dengan storyboard.

## Merancang storyboard

- Susun sekitar 7–10 scene sesuai kebutuhan topik. Mulai timecode dari 00:00, gunakan rentang yang berurutan, dan akhiri sesuai target estimasi. Beri transisi saat hubungan antaride perlu terlihat.
- Pakai diagram, kartu, kode, grafik sederhana, atau simulasi UI sesuai konsep. Jelaskan apa yang masuk, bergerak, berubah, atau disorot serta kata atau frasa yang memicu perubahan. Gunakan gerak untuk menunjukkan mekanisme. Untuk dosis informasi yang tinggi, beri cukup waktu untuk membaca.
- Jaga keterbacaan di ponsel. Tampilkan potongan kode pendek dan fokus pada baris aktif. Atur posisi teks dan caption supaya elemen penting punya ruang dari tepi kanan dan area bawah tempat kontrol platform muncul.
- Pilih visual yang dapat dibangun dengan bentuk, teks, dan aset lokal di Remotion. Catat aset tambahan yang benar-benar diperlukan dan sumbernya bila sudah diketahui. Rancang contoh visual orisinal.

## Handoff

Buat kedua file berikut di satu folder episode yang diminta pengguna. Jika folder belum ditentukan, gunakan slug topik sebagai nama folder dan pilih lokasi output sesuai konteks. Pakai folder berbeda agar episode lama tidak tertimpa. Jika file tidak dapat dibuat, tampilkan dua bagian dengan nama yang sama di chat.

| File | Isi |
| --- | --- |
| `script.md` | Judul, sudut bahasan, audiens, estimasi durasi, dan arahan suara singkat. Sertakan narasi lengkap per scene dengan ID. Taruh setiap blok ucapan sebagai paragraf bersih yang bisa disalin ke TTS. Letakkan pelafalan tambahan, asumsi, dan sumber di bawah narasi. |
| `storyboard.md` | Rasio, dimensi, fps, durasi estimasi, dan tabel dengan kolom **Scene**, **Waktu estimasi**, **Pemicu dari narasi**, **Visual**, **Gerak atau transisi**, dan **Teks layar**. Cantumkan kode atau aset yang diperlukan serta catatan sinkronisasi. |

- Pastikan ID dan urutan scene sama di kedua file, semua waktu tersambung, dan hook serta kesimpulan membahas pertanyaan yang sama.
- Tulis arahan TTS singkat dalam bahasa biasa agar dapat dipakai di Google AI Studio atau layanan setara. Setelah audio dibuat, arahkan produksi untuk mencocokkan scene dan caption dengan audio aktual. Bila durasi di luar batas, edit narasi dan buat ulang bagian audio yang relevan.
- Akhiri dengan tautan hasil dan satu ringkasan singkat tentang sudut bahasan serta estimasi durasi. Proses ini menghasilkan materi praproduksi. Jalankan TTS, animasi, atau render hanya jika diminta dalam tugas terpisah.
