# Fase 2

CS50P tamat 12 Desember 2026 (arsipnya di folder [`cs50p`](../cs50p)). Folder ini berisi catatan fase 2 roadmap saya.

Jembatan dari CS50P ke sini ada di [`cs50p/setelah-sertifikat.md`](../cs50p/setelah-sertifikat.md), Hari 1 sampai 4. Catatan di folder ini meneruskan hitungannya mulai Hari 5.

## Roadmap fase 2

Target bulan 5 sampai 7. Praktiknya di `aplikasi-apotik` dan TahfidzFlow.

```
0. pengamanan TahfidzFlow    backup, log error, rollback, sslmode     SELESAI 24 Des 2026
   catatan bukti dampak      jumlah guru, santri, sejak kapan dipakai SELESAI 23 Des 2026
1. JavaScript dan cara kerja web                                     SEDANG JALAN mulai 25 Des 2026
2. Git lewat terminal
3. TypeScript dan SQL
4. React dan Next.js
```

Tanda lulusnya satu kalimat: *bisa menelusuri satu alur TahfidzFlow dari halaman sampai database.*

Pegangannya: satu jalur utama per fase, tidak menambah kursus baru sebelum yang sekarang selesai.

## Cara belajar JavaScript

Disepakati 25 Des 2026, berlaku untuk langkah 1 roadmap.

```
jalur utama          javascript.info Part 1: bagian 2 Fundamentals (termasuk ?? dan arrow function),
                     4 Objects, 5 Data types, 10 Error handling, 11 Promises async/await, 13 Modules
cara kerja web       satu artikel MDN "How the web works" (usulan: dibaca sesudah bagian 2, sebelum bagian 4)
tempat praktik       node di Ubuntu, folder ~/belajar-js
freeCodeCamp         ditunda, diambil nanti kalau butuh sertifikat
```

Aturannya:

1. **Saat buntu:** Claude seperti Duck, cuma memberi petunjuk bertahap (pertanyaan pancingan, lalu nama konsep atau bagian bab, lalu contoh kecil yang berbeda dari soalnya), tanpa kode jawaban.
2. **Lama mencoba sendiri:** istilah yang tidak dipahami, cari 5 menit di MDN lalu boleh tanya. Maksud soal boleh langsung didiskusikan. Sintaks atau error, 30 menit sendiri dulu. Alur yang buntu, tulis langkahnya sebagai komentar, lalu bawa sesudah 30 menit.
3. **Tombol "solution":** baru dibuka sesudah kode saya sendiri jalan di node, untuk membandingkan. Kalau terpaksa dibuka karena buntu, soal itu dikerjakan ulang dari layar kosong besoknya.
4. **Komentar sebelum kode:** tidak wajib. Tulis komentar dulu kalau ragu lebih dari semenit dua menit, atau soalnya lebih dari 3 langkah. Wajib cuma kalau buntu dan dibawa ke Claude. Patokannya: sesudah kodenya jalan, saya harus bisa menjelaskan setiap barisnya.
5. **Copilot di ~/belajar-js:** dimatikan, seperti saat murojaah. Autocomplete bawaan VS Code tetap boleh.
6. **Sesudah latihan:** kode yang sudah jalan dikirim ke Claude untuk dibahas, dan bagian yang keliru masuk ke kuis berikutnya.
7. **Urutan satu sesi:** kuis, kuis kosakata, pemanasan, baca satu subbab, ketik ulang contohnya di node tanpa copy paste, kerjakan latihannya, cari konsep yang sama di kode TahfidzFlow (cukup dibaca), lalu tutup sesi. Untuk langkah TahfidzFlow, Claude yang memilihkan satu file kecil dengan baris persisnya (5 sampai 15 baris), tugas saya menjawab baris mana yang memakai konsep hari ini dan apa yang dikerjakannya. Kalau tidak ada contohnya (misalnya alert), langkah ini dilewati.
8. **Target per sesi:** hari biasa 2 subbab beserta semua latihannya, hari padat minimal 1 subbab. Kalau target terlampaui, saya yang lapor.
9. **Latihan yang dikerjakan:** semuanya.
10. **Mencatat bantuan:** satu baris per latihan yang memakai petunjuk atau tombol solution, misalnya "2.3 no.2: petunjuk tingkat 2". Latihan itu diulang besok dan masuk kuis.
11. **Kata Inggris baru:** dicatat di [`kosakata.md`](kosakata.md) beserta arti dan contoh kalimat dari tempat ditemukan, lalu diulang lewat kuis kosakata dengan pengulangan berjarak (aturan di bawah).
12. **Tempat aturan ini:** bagian ini, dibaca buka-sesi tiap pagi.

### Kuis kosakata (pengulangan berjarak)

Disepakati 25 Des 2026, mulai 26 Des. Kuis utama tidak berisi soal kosakata lagi.

```
jadwal ulang     besok, lalu 3 hari, 7 hari, 14 hari
salah            kembali ke "besok"
benar di 14 hari dianggap hafal, jarang muncul (sekitar sebulan sekali)
kuisnya          pilihan ganda, sekitar 10 soal (kira-kira 5 menit), sesudah kuis utama
arah soal        campur: arti dari kata Inggris, dan memilih kata yang pas di kalimat
yang diambil     kata yang jatuh tempo hari ini atau sudah lewat, paling lama duluan;
                 lebih dari 10 pindah ke besok, kurang dari 10 kuisnya lebih pendek
```

Daftar kata dan jadwalnya ada di [`kosakata.md`](kosakata.md), diperbarui saat tutup sesi.

## Isi folder

```
pengamanan-tahfidzflow.md    backup, restore, log error, rollback, sslmode
javascript.md                langkah 1: JavaScript dan cara kerja web (mulai Hari 12)
murojaah.md                  murojaah fase 2, tiap Sabtu 05.20
kosakata.md                  kata Inggris baru dan jadwal ulangnya
```

Satu file per topik, isinya dibagi per Hari. File baru menyusul sesuai urutan roadmap.

## Murojaah mingguan

```
Sabtu 05.20    murojaah fase 2, satu prosedur dari layar kosong    fase-2/murojaah.md
Minggu 05.20   murojaah CS50P, satu soal lama dari layar kosong    cs50p/murojaah.md
```

Keduanya tanpa catatan, tanpa AI, Copilot dimatikan, dokumentasi boleh dibuka. Yang harian (sesudah kuis) namanya pemanasan, bukan murojaah.

## Kuis harian

Sekitar 14 soal, pilihan ganda:

```
~10 soal   materi fase 2 yang baru dipelajari
~4 soal    CS50P lama, dua minggu yang sedang gilirannya
```

Kosakata tidak lagi masuk kuis ini. Mulai 26 Des ada kuis kosakata terpisah sesudahnya (lihat Cara belajar JavaScript).

Giliran minggu CS50P lama, berputar terus mulai Kuis #38:

```
#38   Week 3 dan Week 8
#39   Week 4 dan Week 9
#40   Week 0 dan Week 5
#41   Week 1 dan Week 6
#42   Week 2 dan Week 7
#43   kembali ke Week 3 dan Week 8, dan seterusnya
```

Soal yang salah muncul lagi di dua kuis berikutnya dengan bentuk berbeda.

## Posisi terakhir

Diperbarui setiap tutup sesi. Terakhir: 26 Desember 2026, sesudah Hari 13.

```
kuis terakhir         #45, 12/16, salah nomor:
                      2  type hints: def dobel(n: str), dobel(4) -> 8 (n: str cuma catatan,
                         tidak dicek; ini salah kedua kali sesudah #44 no.15)
                      6  echo $"TANGGAL" -> keluar tulisan TANGGAL ($ menempel ke kutip,
                         bukan ke nama). Yang benar "$TANGGAL"
                      11 >> membuat file log SENDIRI kalau belum ada; yang tidak dibuat
                         otomatis cuma foldernya (makanya mkdir -p)
                      14 Week 0: print("a", "b", sep="-", end="!"); print("c") -> a-b!c
                      ulangan BENAR: break (ulangan pertama dari #44), isnumeric "-5" (SELESAI)
                      benar juga: kutip satu date, bintang di dalam kutip, --, pooler Vercel,
                      deployment menyalin variabel, run after missed, verify-full, README
                      profil, pytest.raises
kuis berikutnya       #46, giliran Week 1 dan Week 6
                      komposisi: ~10 fase 2 + ~4 CS50P, tanpa kosakata
kuis kosakata         Minggu 27 Des, sesudah kuis utama. Jatuh tempo 27 Des ada 12 kata
                      (off by one dan workspace dulu), jadi 2 yang paling akhir pindah ke 28 Des.
                      Hasil 26 Des: 9/10, off by one salah (kembali ke besok)
wajib diulang         dari #45, di #46 dan #47, bentuk berbeda:
                      type hints cuma catatan (salah dua kali, beri bentuk baru)
                      $"VAR" lawan "$VAR"
                      >> membuat file sendiri, folder tidak
                      sep dan end di print (Week 0)
                      dari #44, terakhir kali di #46:
                      break sejajar if lawan break di dalam if
                      permintaan Azka, di SETIAP kuis/pemanasan/latihan sampai nempel:
                      kutip dua (hidup: $VAR, $(cmd)) lawan kutip satu (beku: date '+%Y ...')
                      lawan tanpa kutip (pola *-pooler*, tahfidzflow-*.dump)
                      "$FILE" bukan $"FILE"; $(date +%Y-%m-%d) bukan $("date ...")
                      arti flag: set -e -u, pg_dump -Fc -d -f, ls -lh, ls -1r, tail -n +8,
                      xargs -r, rm -v, rm -f, --, mkdir -p
                      2>&1 bukan 2&>1 (exec: 2: not found, exit 127)
pemanasan berikutnya  (updated 27 Dec, from today's pemanasan and murojaah fase 2)
                      git: HEAD = newest commit, ~1 = one step back (HEAD~1 = the one before)
                      why D:\backup-tahfidzflow must not move: backup.sh writes to a fixed path
                      /mnt/d/backup-tahfidzflow (LOG line 5, FOLDER line 18). WSL CAN read
                      Windows folders through /mnt/d. If the folder moves, exec >> "$LOG" fails,
                      set -eu stops the script, and nothing reaches the log
                      xargs without -r (3rd time half right): empty list -> rm: missing operand
                      -> 123 -> set -e stops. The dump is FINE, only "selesai" is missing
                      from the log. With -r, rm does not run at all, so the script goes on
                      VS Code: one app, two worlds (window in Windows D:\ or in WSL ~/),
                      extensions are installed separately in WSL
                      .tmp sweep: rm -f "$FOLDER"/tahfidzflow-*.dump.tmp cleans leftovers from
                      failed days. rm -f "$FILE.tmp" only removes today's (useless after mv)
                      pipeline exit = exit code of the LAST command (a typo in ls is hidden by
                      xargs; estafet: only the last runner's result is reported)
                      shebang: #!/bin/bash (slash in front; "#! bin/bash" is wrong)
                      * inside quotes is literal: "tahfidzflow-*.dump" made a file named with a star
posisi roadmap        langkah 1 JavaScript dan cara kerja web SEDANG JALAN (mulai 25 Des):
                      javascript.info Part 1, aturan di bagian Cara belajar JavaScript
lanjut dari           ~/belajar-js is ready in WSL (27 Dec). Next: javascript.info chapters 2.1
                      to 2.4 (Hello world, Code structure, "use strict", Variables) with the
                      tasks, then variabel.js (guess first). Then read const in
                      web/src/lib/database-url.ts line 2
murojaah fase 2       #1 DONE 27 Dec (moved from Sat 26 Dec): backup.sh from a blank screen,
                      84 min, 1 help, passed (exit 0, dump 570K, log mulai/selesai). Notes in
                      fase-2/murojaah.md. Next: Sat 2 Jan 05.20
murojaah CS50P        #15 SELESAI 27 Des: Felipe's Taqueria, 1,5 jam, check50 7/7 (catatan di
                      cs50p/murojaah.md). Berikutnya #16, Minggu 3 Jan 05.20, usul camelCase (Pset 2)
```
