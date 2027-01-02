# Murojaah Fase 2

Mengulang satu prosedur fase 2 dari layar kosong, supaya saya bukan cuma paham waktu dibimbing, tapi bisa menjalankannya sendiri.

Murojaah CS50P yang lama tetap jalan tiap Minggu di [`cs50p/murojaah.md`](../cs50p/murojaah.md), supaya kode Python-nya tidak hilang.

## Aturan

```
jadwal        setiap Sabtu jam 05.20
tanpa         catatan, AI, Copilot
boleh         membuka dokumentasi resmi
aman          hanya prosedur yang cuma membaca data, atau dikerjakan di branch latihan
              data TahfidzFlow yang sedang dipakai guru tidak disentuh
ukurannya     hasil yang bisa dicek sendiri, misalnya file dump ada dan daftar tabelnya lengkap
```

Begitu masuk JavaScript nanti, bentuknya kembali seperti murojaah CS50P: menulis program kecil dari layar kosong.

## Prosedur yang siap dimurojaah

Hanya yang sudah pernah berhasil saya jalankan. Daftarnya bertambah setiap ada prosedur yang berhasil pertama kali.

```
restore ke branch latihan di Neon    berhasil Hari 3, 16 Desember (tabel Student 255 baris)
pg_dump                              berhasil Hari 5, 18 Desember (file 570K, semua tabel)
pg_restore --list                    berhasil Hari 5, 18 Desember (264 entri, 28 tabel + isinya)
restore dump ke database percobaan   berhasil Hari 5, 18 Desember (branch latihan, database
                                     restore_test, Student 255 sama dengan production)
backup.sh versi pertama              berhasil Hari 6, 19 Desember (dump bertanggal otomatis
                                     tahfidzflow-2026-12-19.dump, 570K)
pengaman -pooler di backup.sh        berhasil Hari 8, 21 Desember (alamat asli: dump 570K, $? 0;
                                     alamat contoh pooler: berhenti, $? 1)
daftar dump lama (tanpa hapus)       berhasil Hari 8, 21 Desember (ls -1r | tail -n +8 kosong,
                                     tail -n +2 tampil 19 dan 18)
backup.sh dari PowerShell            berhasil Hari 8, 21 Desember (wsl.exe -d Ubuntu-24.04 --
                                     bash /home/azka/scripts/backup.sh, dump 570K)
task Backup TahfidzFlow              berhasil Hari 9, 22 Desember (Create Task Daily 06:30,
                                     Run manual, Last Run Result 0x0, dump 570K jam 07:04)
log di backup.sh                     berhasil Hari 9, 22 Desember (exec >> "$LOG" 2>&1, mulai dan
                                     selesai; WiFi mati: $? 1, error tercatat, tanpa selesai)
membaca log dengan grep              berhasil Hari 9, 22 Desember (grep selesai, -c mulai 4,
                                     -i error, -v mulai)
backup.sh dengan .tmp lalu mv        berhasil Hari 10, 23 Desember (manual 570K; WiFi mati: $? 1,
                                     dump 23 tetap 570K, .tmp kosong tertinggal; WiFi nyala: .tmp
                                     tersapu rm -f)
rollback Vercel lalu promote         berhasil Hari 10, 23 Desember (Instant Rollback 5315866 ke
                                     91ad5a8, lalu Promote 5315866 lagi). Cek dulu isi perbedaannya,
                                     dan cuma saat tidak ada guru yang memakai
backup otomatis jalan sendiri        berhasil Hari 11, 24 Desember (06.30, jendela hitam dibiarkan:
                                     dump 570K, mulai 06:30:09 selesai 06:30:17, 0x0)
backup.sh dari layar kosong          berhasil Hari 11, 24 Desember (~/latihan-backup, LOG dan FOLDER
                                     di situ: dump 570K, $? 0, log bersih; diff dengan aslinya,
                                     yang terlupa cuma rm -f .tmp sisa)
diff dua skrip                       berhasil Hari 11, 24 Desember (< file pertama, > file kedua,
                                     kosong = sama persis)
sslmode=verify-full di Vercel        berhasil Hari 11, 24 Desember (alamat pooled baru dari Neon,
                                     Edit DATABASE_URL, Redeploy, Runtime Logs production kosong).
                                     Mengubah production: cuma saat tidak ada guru, rollback siap
```

Satu yang tidak boleh dimurojaah sembarangan: restore **selalu** ke database percobaan di branch latihan, tidak pernah ke database production.

## JavaScript material to murojaah

Added 30 Dec 2026. Azka asked for a murojaah for the JavaScript material too, so it sticks.

**Decided 31 Dec 2026 (option 1):** the Saturday 05.20 fase 2 slot alternates JavaScript and bash. Sunday 05.20 stays CS50P.

```
#2  Sat 2 Jan     JavaScript    DONE (parts 1-4 right, table 9/12). rewrite 2 passed tasks from a blank screen, plus a guess-first
                                table of conversions and comparisons, then check with node.
                                Added 1 Jan (Azka's plan): primes (2.13 task 7) from a blank
                                file, and guess while (i++ < 5) vs while (++i < 5), then node
#3  Sat 9 Jan     bash          one procedure from "Prosedur yang siap dimurojaah"
#4  Sat 16 Jan    JavaScript    and so on, in turn
```

Same rules: blank screen, no notes, no AI, Copilot off, docs allowed. Only small programs in `~/belajar-js`, nothing in TahfidzFlow. Tasks that use prompt/alert run in the browser console, or in node with a hand-set variable instead of prompt.

Material that already passed once (from a blank screen or with the guess first):

```
2.4 variables, let/const, "use strict"   2-4-tugas1.js: let fixed, "use strict" ->
                                         ReferenceError without let (29 Dec)
2.5 template strings                     hello 1 / hello name / hello Ilya (29 Dec)
2.6 A simple page                        prompt + alert in an HTML page, no help (29 Dec)
2.8 postfix/prefix, assignment result    c 2, d 1 and a 4, x 5, from memory (30 Dec)
2.8 fix the addition                     +a + +b on prompt strings (30 Dec)
2.10 if ("0"), the official name         task 1 right; task 2 right after the quotes fix (31 Dec)
2.11 OR / AND results                    tasks 1, 3, 5, 8 right first try (31 Dec)
2.12 ?? self-check                       0, 5, tamu, guesses first, all right (1 Jan)
2.13 loops                               tasks 1, 3, 4, 5 done; task 6 after one } fix (1 Jan)
2.13 primes, postfix, evens              from a blank screen in murojaah #2, all right (2 Jan)
2.10 the official name                   from a blank screen in murojaah #2, right (2 Jan)
2.14 switch                              task 1 right; task 2 needs the case 1 fix (2 Jan)
```

Weak points to put in (from 30 Dec):

```
2.8 type conversions     true + false -> 1; "  -9  " + 5 -> "  -9  5" (spaces stay);
                         first try 12/14
2.9 comparisons          "2" > "12" -> true (string vs string); null === +"\n0\n" -> false
                         (=== never converts); first try 5/7
2.5                      NaN is a number; undefined vs never declared (ReferenceError)
2.7                      the ternary roles: cond ? if-true : if-false
```

Weak points to put in (from 31 Dec):

```
2.10 ternary vs if       the ternary chooses a value (let result = cond ? 'A' : 'B');
                         use if..else for actions; task 3 redone with if/else if/else
2.10 login == ''         ' ' (space) is not ''; false == ' ' -> true (0 == 0)
2.11 return values       alert/console.log return undefined (falsy), tasks 2 and 4
2.11 ranges              between = &&; outside = !( ... && ... ) or age < 14 || age > 90
2.11 nested if           task 9: the password check inside the Admin branch, ESC -> null
```

Weak points to put in (from 1 Jan):

```
2.13 primes              nested loop, continue with a label on the outer loop,
                         console.log after the inner loop; rewritten from blank 1 Jan
2.13 postfix condition   while (i++ < 5) -> 1..5, while (++i < 5) -> 1..4
2.13 continue in while   continue before the step = infinite loop
2.12 ?? vs ||            0 ?? 5 -> 0, 0 || 5 -> 5; null ?? undefined -> undefined
```

Weak points to put in (from 2 Jan):

```
2.8 / 2.9 table          true + false -> 1; undefined == 0 -> false; false == " " -> true
2.14 switch              test every case, and a value with no match; switch uses ===
2.15 default values      undefined -> default; null -> no default
```

## Daftar murojaah

Notes from 27 Dec 2026 are in English.

### Murojaah 1 - backup.sh from a blank screen, 27 December (moved from Sat 26 Dec)

Second time for this procedure (the first was practice step 4 on 24 Dec). File: `~/latihan-backup/murojaah-27des.sh`, with LOG and FOLDER inside `~/latihan-backup`, so the real backup was not touched.

```
time        15.59 to 17.23 WIB, about 84 minutes
help        1: the rotation line (rm needs xargs -r, ls needs "$FOLDER"/pattern,
            tail -n +8, no rm -r)
result      PASSED: exit 0, dump dated 27 Dec, 570K, log has mulai and selesai
```

Errors on the way, in order:

```
#! bin/bash                     shebang missing the / in front. Fixed: #!/bin/bash
*pooler-*                       pooler pattern written the wrong way. Fixed: *-pooler*
"tahfidzflow-*.dump" in FILE    star inside quotes is literal (beku), so a file really named
                                tahfidzflow-*.dump.dump appeared. Cleaned up
.dump twice                     FILE already ended in .dump, then mv "$FILE.dump" added
                                another one, and ls "$FILE" did not match
tahifdzflow (typo)              in the rotation line. ls failed, but the pipeline still
                                gave 0: the exit code comes from the LAST command (estafet:
                                only the last runner's result is reported)
backup.env location             forgot where it is, found it with find (not counted as help)
.conifg                         typo in the source path
```

The diff with `~/scripts/backup.sh` showed one real miss: **how wide the .tmp sweep is**.

```
what I wrote       rm -f "$FILE.tmp"                           only today's file, and useless
                                                               after mv already moved it
the real script    rm -f "$FOLDER"/tahfidzflow-*.dump.tmp      sweeps leftovers from any failed
                                                               day, like the empty 23 Dec .tmp
```

I changed it to the star pattern. A `touch` test proved it: with a fake leftover `.tmp` from 23 Dec and one from today, `rm -f "$FILE.tmp"` removed only today's, and the star pattern removed the 23 Dec one too. `"$FILE"*.tmp` also only matches today, because FILE already has today's date inside it. The final run after the fixes gave exit 0.

New things learned while reading the diff:

```
<  >            line only in the first file / only in the second file
3c3, 5a6        c = changed, a = added, numbers are line numbers in each file
code --diff     the same diff, side by side in VS Code
diff -B -w      ignore blank lines and spaces, so only real differences show
```

Weak points go into the next pemanasan: the .tmp sweep pattern, pipeline exit, and the shebang.


### Murojaah 2 - JavaScript from a blank screen, 2 January

First JavaScript murojaah. File: `~/belajar-js/murojaah-2.js`. Blank screen, no notes, no AI, Copilot off.

```
time        started about 05.20 WIB, result sent 06.33 WIB
help        0
result      PASSED: parts 1 to 4 right, guess table 9/12
```

```
1. primes (2.13 task 7)          RIGHT, from a blank file, no skeleton:
                                 n = 10 -> 2 3 5 7, n = 20 -> 2 3 5 7 11 13 17 19
2. while (i++ < 5) vs (++k < 5)  RIGHT, guesses written first: 1..5 and 1..4,
                                 reasons right (postfix compares the OLD value)
3. 2.10 the official name        RIGHT, tested "ECMAScript" and a wrong answer
4. 2.13 even numbers 2..10       RIGHT, for + if (index % 2 == 1) continue
5. guess table (12 lines)        9/12
```

The three misses in the table:

```
true + false      guessed true     is 1 (both become numbers: 1 + 0)
undefined == 0    guessed true     is false (undefined is only == to null)
false == " "      guessed false    is true (" " -> "" -> 0, false -> 0)
```

Reason fix: `null === +"\n0\n"` is false because `===` never converts. I spotted the three misses myself after running node.

Weak points go into the next quiz and pemanasan: the three table misses.

Next murojaah fase 2: #3 Saturday 9 January 05.20 = bash.
