# JavaScript and how the web works

Step 1 of the phase 2 roadmap. The main path is [javascript.info](https://javascript.info/) Part 1 (selected chapters) plus one MDN article about how the web works. I practice with node in Ubuntu (folder `~/belajar-js`), then I look for the same concept in the TahfidzFlow code, just reading.

The learning rules are in [`README.md`](README.md), section **How I learn JavaScript**.

This file was translated into English on 27 Dec 2026. Hari 12 and 13 were first written in Indonesian.

# Hari 12 - 25 December (Friday)

About 3 hours. In the morning, quiz #44 and pemanasan, still about the backup material from Hari 11. After that I chose a learning source for step 1, agreed on 12 rules for learning JavaScript, and started reading the javascript.info introduction. From noon to the afternoon I tidied up GitHub. In the evening we agreed on a vocabulary quiz separate from the main quiz.

## Quiz #44

18 questions: repeats from #42 and #43, Hari 11 material, CS50P Week 4 and Week 9, 3 vocabulary. Result **16/18**.

Repeats that were **right**: isnumeric with `" 15 "`, print without return (its schedule is done), the dot in regex (done). All the questions about quotes, `$`, `$( )`, `2>&1`, `tail -n +8`, `set -u`, and diff were also right. The 3 vocabulary questions were all right.

```
number 3     break at the same level as if inside for     WRONG (and this was the last chance)
number 15    type hints                                   WRONG
```

**Number 3.** The code:

```
for nama in ["Ali", "Budi", "Caca"]:
    if nama == "Budi":
        print("ketemu")
    break
```

The `break` at the same level as `if` is not part of the if, so it runs in **every** loop round. First round is Ali, the if is false, then break stops the loop right away. Nothing is printed at all. I proved it with a version that has `print("cek", nama)` above it:

```
cek Ali        (only one line, the loop stops in the first round)
```

If break goes inside the if (at the same level as `print("ketemu")`), the loop runs until Budi and then stops. Like a santri doing setoran: break inside the if is "stop when you reach the ayah you are looking for", break at the same level as if is "stop after the first ayah, whatever it is".

**Number 15.** `def dobel(n: int)` then `dobel("3")`. I thought Python would reject it because it is not an int. In fact `n: int` is only a note, Python **does not check it** while the program runs. A string times 2 means it is repeated:

```
python3 -c 'print("3" * 2, 3 * 2)'
33 6
```

The tool that can catch mistakes like this is mypy, not Python itself.

## Pemanasan (Hari 11 material)

```
1. pipeline and set -e           half
2. pooler vs direct              half (the pg_dump side RIGHT, Hari 11 repeat done)
3. the 17 Dec preview            almost right
4. xargs without -r and rm -f    not yet
5. ls all dumps in $FOLDER       wrong
```

**Number 1.** I said "it looks at the one before". The right answer is the opposite: the exit code of a pipeline is the code of the **last** command (xargs), so an ls error in front is hidden. The result I had not said yet: 0 does not always mean safe, so the log must still be read.

**Number 2.** The pg_dump side was already right: through the pooler the connection can switch in the middle, but pg_dump needs one whole connection. The DATABASE_URL side I had not said yet: on Vercel, every time a teacher opens a page, many small servers start, and each one opens its own connection. Without the pooler, the number quickly goes over Neon's limit.

**Number 3.** "It keeps the old address" was right. The missing key word: variables are copied **when the deployment is made**. Changing a variable does not change a deployment that already exists, so a redeploy is needed. And that preview link is still connected to the real database.

**Number 4.** I forgot the chain:

```
without -r, there are not more than 7 dumps yet
xargs still runs rm with no file name
-> rm: missing operand
-> xargs exits 123
-> set -e stops the script
-> "selesai" is not logged, even though the dump was made
```

`-r` is `--no-run-if-empty`. `-f` on `rm` makes rm not complain if there is no leftover .tmp, so there is no false alarm.

**Number 5.** I wrote `ls -lh "$FILE"`, which is only today's dump. The right way: the variable inside quotes, the star outside.

```
ls -lh "$FOLDER"/tahfidzflow-*.dump
```

I ran the experiments myself, and all results matched the discussion:

```
printf '' | xargs rm -v --; echo $?                    123
printf '' | xargs -r rm -v --; echo $?                 0
rm /tmp/tidak-ada.tmp; echo $?                         1
rm -f /tmp/tidak-ada.tmp; echo $?                      0
ls -lh "$FOLDER/tahfidzflow-*.dump"; echo $?           2   (a star inside quotes becomes a normal letter)
ls -lh "$FOLDER"/tahfidzflow-*.dump; echo $?           0
```

Bonus: the 25 Dec 06:30 dump is there, 570K. The automatic backup ran by itself again. There were only 6 dumps (18, 19, 21, 23, 24, 25), so nothing was deleted yet.

## Choosing a learning source for step 1

Before choosing, I counted what appears most in the TahfidzFlow code (396 files in `web/src`), so what I learn is what I will read later:

```
=>  (arrow function)        1956
import / export             1861 / 941
await / async               1106 / 530
??  and  ?.                 630 / 429
.map  .filter               435 / 146
... (spread)                348
new Date                    237
const { } (destructuring)   130
try { } catch               68
```

There were two choices:

```
javascript.info Part 1      text and small tasks, free, no video, no certificate
freeCodeCamp JavaScript     interactive, has quizzes and projects, no video
```

I asked about the certificate. The freeCodeCamp javascript-v9 page now says that course **has no exam and certificate anymore**. According to freeCodeCamp's announcement on 22 Dec 2026, the JavaScript material was merged into the course "Web Design with HTML, CSS, and JavaScript", and there is one exam for all three, at most once every 30 days. So if I only learn JavaScript, that exam is hard to pass.

My decision: **a certificate is not required, what matters is staying on the roadmap.** The main path is javascript.info Part 1, because its chapters match the list above:

```
part 2    Fundamentals (18 chapters, already includes ?? and arrow functions)
part 4    Objects
part 5    Data types (array methods, Date, JSON)
part 10   Error handling
part 11   Promises, async/await
part 13   Modules (import/export)
```

Plus one MDN article "How the web works" for the web side. freeCodeCamp waits until I need a certificate. Node is already on my Ubuntu: `node --version` prints `v24.18.0`.

## JavaScript runs in two places

An important point before starting: JavaScript runs in the **browser** (the page teachers see) and on the **server** through node (the part that gets data from Neon). TahfidzFlow uses both.

```
browser     has alert, prompt (F12 then the Console tab)
node        has no alert and prompt, used in ~/belajar-js
```

While reading the javascript.info introduction I found the sentence "a minimum of environment-specific notes". *Environment* there means the place where JavaScript runs, the browser or node. So the tutorial focuses on JavaScript that runs anywhere, and things that belong to only one place are kept as few as possible.

## Rules for learning JavaScript

In CS50P there is the Duck, which does not give the answer directly, it only guides with questions. javascript.info has no Duck, and the answer to every task opens with one click on "solution". So we agreed on rules first. The full 12 rules are in the README, the core:

```
when stuck          Claude is the Duck: step-by-step hints, no answer code
how long to try     a word: 5 minutes on MDN, syntax/error: 30 minutes alone first
solution button     opened only after my code runs; if I have to, redo it tomorrow from a blank screen
comments first      not required; required only when stuck and brought to Claude
Copilot             off in ~/belajar-js
target              a normal day 2 sub-chapters, a busy day at least 1 sub-chapter
recording help      one line per task that used a hint, that task is redone tomorrow
```

Like setoran hafalan: the ustadz does not read the ayah for you, he only gives the first word when the santri gets stuck. Step-by-step hints are the same: a guiding question first, then the name of the concept, then a small example that is different from the task.

About comments before code, I asked if they are required, because in CS50P when I can already picture the flow I write the code right away. The answer: not required. The test: after the code runs, I must be able to explain **every line**. If there is one line I cannot explain, that task should have been commented first.

To find a concept in the TahfidzFlow code, I don't have to search 400 files myself. Claude picks one small file with its lines, and I just say which line uses today's concept and what it does. Example for 2.4 (variables): `web/src/lib/database-url.ts`, 9 lines, line 2 is

```
const connectionString = process.env.DATABASE_URL;
```

a `const` that holds the DATABASE_URL I changed in Vercel yesterday.

About phase 0: when the journal was updated into a map of phases 0 to 4, phase 0 (securing TahfidzFlow) went past its target. The first guess was about 1 hour, but it took 10 days (15 to 24 Dec), and the content went much deeper. Phase 1 CS50P was 35 days faster than the target.

## Tidying up GitHub

A side job today, but with many terms that were new to me:

```
profile README       GitHub only shows the README from the repo whose name is EXACTLY the username.
                     This notes repo used to be azkaparhanm (P), my username is azkafarhanm (F),
                     so its README never showed. Now this repo is renamed to azkafarhanm,
                     and the old address redirects automatically.
                     Never make a new repo named azkaparhanm, so the redirect does not break.
public repo          opens the WHOLE commit history, not only the current files.
                     Even deleted files can still be read. That is why TahfidzFlow
                     (real student data) and ALEDOTCOM (committee phone numbers) stay private,
                     shown only through links and a description in the profile README
pin                  the profile showcase, at most 6 repos I choose myself
repo description     the sentence in the About box (gear icon), also shown on the pin card
session cookie       a "logged in" mark the app leaves in my browser, so on my laptop the
                     TahfidzFlow link goes straight into admin. Other people don't have that
                     cookie, so they stop at the login page (check: Ctrl+Shift+N)
MIT license          people may use and change the code as long as they credit my name.
                     Without a license, legally people may not use it
.venv                virtual environment, a copy of Python and pip made automatically.
                     Not needed on GitHub (it can be made again), just put it in .gitignore
```

Because the TahfidzFlow link is now in the public profile README, I changed the TahfidzFlow admin password.

## A separate vocabulary quiz

With only 3 vocabulary questions per quiz, new words pile up faster than they get reviewed. So from 26 Dec vocabulary has its own quiz with **spaced repetition**: a word comes back tomorrow, then after 3 days, 7 days, 14 days. Wrong goes back to the start, right at 14 days counts as memorized. The list is in [`kosakata.md`](kosakata.md), first 34 words from quizzes #36 to #44 plus three words from today. The main quiz is now about 14 questions with no vocabulary.

## Kosakata

```
thematic                 berdasarkan tema atau topik tertentu   thematic articles (javascript.info Part 3)
concentrate              memusatkan perhatian, fokus            we concentrate on the language itself
environment-specific     khusus satu tempat jalan (browser      a minimum of environment-specific notes
                         atau node)
```

All three are in `kosakata.md`, in tomorrow's vocabulary quiz.

## Yang mau dicoba (things to try)

```
javascript.info chapters 2.1 to 2.4      Hello world, Code structure, "use strict", Variables,
                                         with the tasks. Only the tutorial introduction is read so far
variabel.js in ~/belajar-js              guess first before node variabel.js: what is printed,
                                         and does "sampai sini?" still show after juz = 29
const in TahfidzFlow                     web/src/lib/database-url.ts line 2, just read it
first murojaah fase 2                    Sat 26 Dec 05.20, backup.sh from a blank screen in
                                         ~/latihan-backup, then diff with ~/scripts/backup.sh
quotes, $, flags until they stick        every quiz and pemanasan
MDN "How the web works"                  suggestion: after part 2 is done, before part 4
regex vs wildcard                        small, along the way when using grep
check Neon Compute numbers               once a month
download the CS50P certificate PDF       before 30 June 2027
```

# Hari 13 - 26 December (Saturday)

About 2 hours. In the morning quiz #45, the first vocabulary quiz, pemanasan, and a git history experiment. No time for chapters 2.1 to 2.4, because in the afternoon I tidied up VS Code on my laptop (the Windows side) through Claude in the VS Code extension.

## Quiz #45

16 questions: 3 repeats, 10 phase 2, 3 CS50P Week 0 and Week 5. Result **12/16**.

Repeats that were **right**: where break goes (first repeat from #44), isnumeric with `"-5"` (its schedule is **done**). The questions on single quotes in date, a star inside quotes, the meaning of `--`, the pooler on Vercel, deployments copying variables, run after missed, verify-full, the profile README, and pytest were also right.

```
number 2     type hints, dobel(4) with n: str      WRONG (second time, after #44)
number 6     echo $"TANGGAL"                       WRONG
number 11    >> when the log file does not exist   WRONG
number 14    Week 0, print with sep and end        WRONG
```

I proved the corrections myself, guessing first, then running:

```
python3 -c 'def dobel(n: str): return n * 2
print(dobel(4))'                                            8
T=2026; echo $"T"; echo "$T"                                T
                                                            2026
rm -f /tmp/coba.log; echo hai >> /tmp/coba.log; cat /tmp/coba.log
                                                            hai
python3 -c 'print("a", "b", sep="-", end="!"); print("c")'  a-b!c
```

| Number | What I thought | What is right |
|---|---|---|
| 2 | rejected because it is not a str | `n: str` is only a note, not checked. 4 * 2 = 8 |
| 6 | prints 2026 | `$` sticks to the quote, not to the name, so it prints the letter T. The right way is `"$T"` |
| 11 | error because the file does not exist | `>>` creates the log file by itself. Only the folder is not made automatically, that is why there is `mkdir -p` |
| 14 | a-b then c on a new line | end replaces the newline with `!`, so the next print sticks to it: `a-b!c` |

Like number 2: the label "juz 30" on the cover of a mutaba'ah book does not make the santri memorize juz 30. It is only a label, what counts is what is recited.

## The first vocabulary quiz

The vocabulary quiz separate from the main quiz, 10 words due today. Result **9/10**. The only wrong one was **off by one** (meleset satu angka), so it went back to "tomorrow". The other nine moved up one step in [`kosakata.md`](kosakata.md).

## Pemanasan (Hari 12 material)

```
1. JavaScript in two places, alert, environment-specific    half
2. why TahfidzFlow stays private                            half, then understood through an experiment
3. session cookie, check with incognito mode                RIGHT
4. ls /tidak-ada | wc -l; echo $?                           RIGHT (pipeline repeat done)
5. xargs without -r                                         half, repeated again
```

**Number 1.** Browser and server were right, the reason for alert was also right. The wrong part was the meaning of *environment-specific*. I read it as "as few environments as possible". The right meaning: things that **only work in one place where JavaScript runs**, for example alert, which only exists in the browser. "As few as possible" comes from the words *a minimum*: the tutorial keeps such things as few as possible.

**Number 4.** The result was 0, because the exit code of a pipeline comes from the last command (wc). The ls failure is hidden. So 0 does not always mean safe, the backup log must still be read.

**Number 5.** Missing operand then 123 was right. Two things I got wrong:

```
what I said                             what is right
the backup did not run                  the dump WAS MADE, only the "selesai" line is missing in the log
                                        (set -e stops the script after 123)
-r so it still runs even if empty       the opposite: -r makes rm NOT run if the list is empty,
                                        so the SCRIPT keeps going until "selesai"
```

## Git history: a deleted file can still be read

I answered pemanasan number 2 with "because it has real school data". That is right, but one thing was missing: a public repo opens the **whole commit history**. I proved it in a test folder (the password is fake):

```
rm -rf /tmp/coba-git && mkdir /tmp/coba-git && cd /tmp/coba-git && git init -q
echo "password=rahasia123" > .env
git add .env && git -c user.name=coba -c user.email=coba@coba commit -qm "tambah env"
git rm -q .env && git -c user.name=coba -c user.email=coba@coba commit -qm "hapus env"
ls -a
git show HEAD~1:.env
```

The result:

```
.  ..  .git                 .env is no longer in the folder
password=rahasia123         but its content comes back from the history
```

Like a mutaba'ah book written with a pen. Every commit is a new page, and old pages are never torn out.

| Line | Meaning |
|---|---|
| `git init -q` | makes a new history book (the .git folder). `-q` means quiet, no messages |
| `echo ... > .env` | makes a .env file with a fake password |
| `git add` then `commit` | page 1: .env with that password. `-c user.name=...` is just a temporary author name so git does not refuse |
| `git rm` then `commit` | page 2: .env is deleted. Page 1 is still there |
| `ls -a` | what is in the folder now: no .env, only .git |
| `git show HEAD~1:.env` | HEAD = the newest page, `~1` = one page back. Show .env as it was on page 1 |

The lesson for TahfidzFlow: if a secret was ever committed to a public repo, deleting the file is **not enough**, the password must be changed. That is why I changed the TahfidzFlow admin password yesterday.

## Tidying up VS Code (the Windows side)

My VS Code workspace looked messy, so I tidied it through Claude in the VS Code extension. Claude Duet can send messages to that session after I type `/remote-control` in the extension session (the laptop and VS Code must stay on).

What made it messy:

```
Untitled (Workspace)    the workspace was never saved as a .code-workspace file
folder azkaparhanm      a copy of the profile repo with the old name (P), my username is azkafarhanm (F)
loose files             data.js, halo.js, main.js, student.py, students.csv and others
                        mixed in the root of D:\azkacoding, next to the project folders
Antigravity 1.22 GB     an old installer copy (April 2026) also in D:\azkacoding,
                        while the installed one is on C: (July 2026)
```

The new layout:

```
D:\dev                  code: tahfidz-tracker, aurum-motors, aledotcom, kuliah, latihan
D:\dev\workspaces       one .code-workspace file per group (tahfidz-tracker, kuliah,
                        aledotcom, latihan)
D:\dev\latihan\js-parkir  loose JS files parked until ~/belajar-js in WSL is made
D:\arsip                course documents, old installers, old workspace files
D:\backup-tahfidzflow   NOT moved, because backup.sh at 06.30 writes there
Amanah Cash             all in WSL ~/projects/amanah-cash, not in Windows
```

Almost missed: the first plan also moved `D:\backup-tahfidzflow`. If it had, tomorrow morning's automatic backup could fail, because the script writes to `/mnt/d/backup-tahfidzflow`. That step was crossed out.

New terms:

| Term | Meaning |
|---|---|
| workspace | the set of folders open in the Explorer panel |
| `.code-workspace` | a file that saves the workspace layout, opened through File > Open Workspace from File |
| two worlds | VS Code is still one app, the difference is whether the window "stands" in Windows (D:\...) or inside Linux WSL (~/...) |
| `code .` | from the Ubuntu terminal, opens VS Code in the WSL world. The bottom left corner says **WSL: Ubuntu**, and the terminal is Linux automatically |
| the blue `><` button | another way without a terminal: Connect to WSL, then File > Open Folder |
| extensions in WSL | installed separately. An extension in Windows sometimes needs "Install in WSL" |

For learning JavaScript, the workspace is in WSL (`~/belajar-js`), because node v24 is only installed in WSL, not in Windows. The WSL world itself is already tidy: projects, scripts, latihan-backup, amanah-cash-backups, shotbox.

What is left for me to do myself: delete `D:\amanah-cash` (its content was copied to WSL) and `D:\azkacoding` (already empty) in File Explorer, open the new workspaces in VS Code, point the four repos in GitHub Desktop to their new places. The Antigravity folder in the archive can be deleted if things run normally for a few weeks.

## Kosakata

```
workspace                kumpulan folder yang dibuka di VS Code  Untitled (Workspace)
```

Already in `kosakata.md`, in tomorrow's vocabulary quiz together with off by one.

## Yang mau dicoba (things to try)

Updated 27 Dec. Done and removed: VS Code tidy on Windows, `~/belajar-js` setup in WSL, the first murojaah fase 2.

```
javascript.info chapters 2.1 to 2.4      Hello world, Code structure, "use strict", Variables,
                                         with the tasks. Not read yet. In node use console.log,
                                         alert only exists in the browser
variabel.js in ~/belajar-js              guess first, then node variabel.js: what is printed,
                                         and does "sampai sini?" still show after juz = 29
const in TahfidzFlow                     web/src/lib/database-url.ts line 2, just read it
D:\azkacoding                            empty now, delete it yourself in File Explorer
Amanah Cash folder                       still at D:\amanah-cash, no workspace yet
quotes, $, flags until they stick        in every quiz and pemanasan
MDN "How the web works"                  suggestion: after part 2, before part 4
check Neon Compute numbers               once a month
```

# Hari 14 - 27 December (Sunday)

About 5 hours of coding and 10 minutes of English. A long day. In the morning: murojaah CS50P #15, quiz #46, the vocabulary quiz, and pemanasan. Then I fixed my contribution graph, finished tidying VS Code on Windows, and made `~/belajar-js` in WSL. In the afternoon: murojaah fase 2 #1 (backup.sh from a blank screen). In the evening: my first javascript.info chapter, 2.1.

From today my new notes are in simple English. Hard words get the Indonesian meaning in brackets and also go into `kosakata.md`.

Other notes from today:

- Murojaah CS50P #15 (Felipe's Taqueria, 1.5 hours, check50 7/7) is in [`../cs50p/murojaah.md`](../cs50p/murojaah.md).
- Murojaah fase 2 #1 (backup.sh from a blank screen, 84 minutes, passed) is in [`murojaah.md`](murojaah.md).

## Quiz #46

16 questions: repeats from #44 and #45, phase 2, CS50P Week 1 and Week 6. Result **13/16**.

Repeats that were **right**: break at the same level as if (its schedule is **done**, it was the last time), sep and end in print (done), `ls $"FOLDER"`. Also right: single vs double quotes, `"*-pooler*"` inside quotes, `$("date ...")`, `2>&1`, `set -u`, `-Fc`, Week 1 if/elif and match, Week 6 mode `"w"` and replace.

```
number 1     type hints, sapa(5) with nama: str       WRONG (third time: #44, #45, #46)
number 3     >> into a folder that does not exist     WRONG (second time, opposite of #45)
number 10    tail -n +8                               WRONG
```

| Number | What I thought | What is right |
|---|---|---|
| 1 | the hint `nama: str` made the TypeError | the hint is never checked. The error came from `"halo " + nama`: you cannot join text and a number with `+` |
| 3 | `>>` makes the folder and the file | `>>` can make the FILE, but never the FOLDER. No folder means `No such file or directory`, so `mkdir -p` comes first |
| 10 | the last 8 lines | `+8` means start FROM line 8. With `ls -1r` (newest first) those are the oldest dumps, the ones to delete |

I proved them in the terminal:

```
def sapa(nama: str): return nama * 2   then sapa(5)      10   (the hint says str, 5 still works)
echo hai >> /tmp/baru/coba.log                          No such file or directory
mkdir -p /tmp/baru; echo hai >> /tmp/baru/coba.log; cat /tmp/baru/coba.log
                                                        hai
a list d10 down to d1 (newest first, like ls -1r):
tail -n +8                                              d3 d2 d1
tail -n 8                                               d8 d7 d6 d5 d4 d3 d2 d1
```

Like a mutaba'ah book again: the label on the cover does not stop a santri from reciting the wrong surah. The mistake shows up when he recites (the `+`), not on the label.

## Vocabulary quiz

10 words. Result **9/10**. The only wrong one was **dump**, so it goes back to "tomorrow".

```
dump        empty the whole database into one file, like taking everything out of a cupboard
            into one box. Example: tahfidzflow-<date>.dump, made by pg_dump
snapshot    a frozen photo of the database at one second. pg_dump uses a snapshot so the box
            is consistent, but the file it makes is still called a dump
```

## Pemanasan (Hari 13 material)

```
1. why change the password + HEAD~1         history RIGHT, HEAD half
2. VS Code two worlds                        almost right
3. why D:\backup-tahfidzflow must not move   WRONG
4. xargs without -r                          half (third time)
5. ls -lh "$FOLDER"/tahfidzflow-*.dump        RIGHT
```

**Number 1.** I thought HEAD is "the page before". HEAD is the **newest** commit. `~1` is the part that goes one step back. So `HEAD~1` is the commit before the newest one.

**Number 2.** The ways in were right (the blue `><` button, and `code .` from the Ubuntu terminal), and so was why node is in WSL. I said "Windows server and WSL server". It is not two servers, it is one app with a window in one of two worlds. I forgot that extensions are installed separately in WSL.

**Number 3.** I thought WSL cannot read Windows folders. It can, through `/mnt/d`. The real reason: `backup.sh` writes to a fixed path. I checked:

```
ls /mnt/d/backup-tahfidzflow                     7 dumps (19, 21, 23 to 27 Dec) and backup.log
grep -n backup-tahfidzflow ~/scripts/backup.sh   line 5 (LOG) and line 18 (FOLDER)
```

So the 27 Dec backup ran this morning. If the folder moves, the first thing that breaks is `exec >> "$LOG"`. With `set -eu` the script stops there with exit 1, and the error does not reach the log, because the log file cannot be opened. The backup fails and leaves nothing in the log.

**Number 4.** 123, `set -e`, and "the dump is made" were right. I still said "the backup failed". It did not: the dump is fine, only "selesai" is missing from the log. And I did not explain `-r`: with `-r`, if the list is empty, rm does not run at all, so the script goes on to "selesai".

**Number 5.** Right: the variable is in quotes so spaces are safe, the star is outside quotes so it stays alive.

## My commits did not count on GitHub

Commits made for me since 24 Dec used the author `Claude <noreply@anthropic.com>`, so they did not show as green squares on my contribution graph. GitHub counts a commit only if its email belongs to my account.

What we did:

```
author for new commits   azkafarhanm <azkafarhanm@users.noreply.github.com>
                         plus a Co-Authored-By Claude line at the end of the message
old commits              64 commits with the Anthropic email were rewritten to my email,
                         then force pushed (the files stayed exactly the same)
side effect              every commit after the first rewritten one gets a new hash.
                         10 commits made on the GitHub website lost their Verified mark
```

After a force push, my laptop clone must be updated before I push from it again.

## VS Code on Windows, finished

```
workspaces          all .code-workspace files in D:\dev\workspaces
Project Manager     extension (by Alessandro Fragnani) that lists my projects, with tags
one window          openFoldersInNewWindow off, so projects open in the same window
inline suggestions  off (no AI writing code for me while I learn)
belajar-js          made in WSL, opened with code -r . (reuse this window),
                    saved in Project Manager with the tag Latihan
```

In my VS Code the Explorer panel is on the **right** side.

Folder rule: course projects in `D:\dev\kuliah`, personal projects in `D:\dev`, practice in `D:\dev\latihan`.

## javascript.info 2.1 "Hello, world!"

The first real chapter. Most of it is about the `<script>` tag in an HTML page. Words and ideas I asked about while reading:

| Phrase | What it means |
|---|---|
| attach a script | put a JavaScript file into an HTML page, so the browser runs it when the page opens |
| modern markup | HTML written the way it is written now. **Markup** = the tags in HTML |
| `type` and `language` | old attributes of `<script>`. Now obsolete (usang), not needed |
| ancient books | very old JavaScript books (a joke). Code wrapped in HTML comments is a sign of old code |
| "more complex ones reside in separate files" | longer scripts live in their own `.js` file. **ones** = scripts, **reside** = live, stay |
| "download it and store it in its cache" | the browser keeps the file. Another page that needs the same `script.js` takes it from the cache, so it opens faster |
| "devoted to the JavaScript language" | Part 1 is only about the language itself. Browser things come in Part 2. That is why Part 1 works in node |
| convenient | easy, practical. The browser is convenient because everyone has one. For me node is just as convenient |

Like a halaqah that is only for tahsin, not for hafalan: Part 1 is "devoted" to the language only.

### Task 1: Show an alert

`alert` only exists in the browser, so in node I used `console.log`. File `2-1-alert.js`:

```
console.log("I'm JavaScript!");
```

```
node 2-1-alert.js
I'm JavaScript!
```

### Task 2: Show an alert with an external script

This one needs HTML and a browser. I made two files in `~/belajar-js`: `alert.js` with `alert("I'm JavaScript!");` (here alert is fine, it runs in the browser) and `index.html`. I opened the page in the Windows browser from the WSL terminal:

```
explorer.exe index.html
```

My first `index.html`:

```
<script>src="alert.js"</script>
```

The page was **blank**. I closed the opening tag with `>` first, then wrote `src="alert.js"` after it. So the browser read `src="alert.js"` as **JavaScript code** inside the tag, not as the file address. That code only puts a text into a variable named src, so nothing showed.

The fix: `src` goes **inside** the opening tag, between the word `script` and `>`, and nothing goes between the opening and closing tags:

```
<script src="alert.js"></script>
```

I saved, reloaded the page, and the alert "I'm JavaScript!" showed.

Like the address label on the cover of a folder: if you put the label inside the folder, the staff do not know where to get the file from.

Help used (rule 10): `2.1 task 2: Claude showed why the page was blank and where src goes`. So I redo this task from a blank screen tomorrow.

### Small things I learned

```
explorer.exe index.html   opens the WSL file in the Windows browser
                          (address: wsl.localhost/Ubuntu-24.04/home/.../belajar-js/index.html).
                          The red dot (exit 1) in the terminal is normal for explorer.exe,
                          it opened the browser anyway
code 2-1-alert.js         makes and opens a new file from the terminal (saved after Ctrl+S).
                          Or the New File icon next to the folder name in Explorer
a dot on the file tab     the file is not saved yet
IntelliSense              the small word box in VS Code. Not AI: it only offers names that
                          really exist in JavaScript, like a dictionary opening to your letters.
                          While learning I still type the whole word, then press Esc
```

TahfidzFlow step: skipped today, the `<script>` tag and alert have no small example in the code.

### Regex vs wildcard

Asked today because it was on my list:

```
wildcard (bash)   pattern for FILE NAMES. * = any characters. tahfidzflow-*.dump
regex (grep)      pattern for TEXT. . = any one character, * = repeat the thing before it,
                  so .* = anything
```

## Kosakata

```
attach                   melampirkan, memasang                   attach a script to a page
markup                   kode penanda di HTML (tag-tag)          modern markup
obsolete                 usang, sudah tidak dipakai              the type attribute is obsolete
ancient                  kuno, sangat tua                        you may find it in ancient books
reside                   tinggal, berada                         more complex ones reside in separate files
cache                    simpanan sementara di laptop            store it in its cache
devoted to               dikhususkan untuk                       devoted to the JavaScript language
convenient               praktis, tidak merepotkan               a browser is convenient
```

All eight are in `kosakata.md`.

## Yang mau dicoba (things to try)

```
javascript.info 2.2 to 2.4               Code structure, "use strict", Variables, with all tasks
                                         (target: 2 sub-chapters on a normal day)
redo 2.1 task 2 from a blank screen      alert.js + index.html, src inside the opening tag
                                         (I used help today, rule 10)
variabel.js in ~/belajar-js              after 2.4. Guess first, then node variabel.js: what is
                                         printed, and does "sampai sini?" still show after juz = 29
const in TahfidzFlow                     web/src/lib/database-url.ts line 2, just read it
D:\azkacoding                            empty, delete it yourself in File Explorer
Amanah Cash folder                       still at D:\amanah-cash, no workspace yet
quotes, $, flags until they stick        in every quiz and pemanasan
MDN "How the web works"                  suggestion: after part 2, before part 4
check Neon Compute numbers               once a month
```

# Hari 15 - 28 December (Monday)

About 4 hours of coding and 10 minutes of English. In the morning: quiz #47, the vocabulary quiz, pemanasan, and redoing 2.1 task 2. Then three javascript.info chapters: 2.2 Code structure, 2.3 "use strict", 2.4 Variables, with all the tasks. I stopped at 13.53 to go to the gym.

I went past the target: 3 sub-chapters, the target is 2.

## Quiz #47

16 questions: repeats from #45 and #46, Hari 14 material (2.1), CS50P Week 2 and Week 7. Result **16/16**.

All repeats were **right**:

```
type hints          ulang(3, 2) with teks: str  ->  6      right for the FIRST time after 3 wrongs
                    tambah("5", "3") with a: int  ->  53   (the hint changes nothing)
>> missing folder   No such file or directory, exit 1, "mulai" never printed
tail -n +8          seq 10 | tail -n +8  ->  8 9 10
$"NAMA"             prints the word NAMA, not Azka       (its schedule is done, last time)
```

Also right: the star inside quotes, single vs double quotes, `rm -f`, `src` with code inside the tag (the inner code is ignored), `alert` in node (ReferenceError), `type` is obsolete, cache, IndexError at `students[3]`, a for loop on a dict gives the keys, the dot in regex, `re.search` gives `None`.

## Vocabulary quiz

10 words. Result **10/10**. dump is finally right. It moves to "3 hari", the other 9 move to "7 hari".

## Pemanasan (Hari 14 material)

```
1. <script> src written after >            RIGHT
2. alert in node + why Part 1 works there  half
3. cache                                   RIGHT
4. xargs without -r                        half (4th time), fixed with an experiment
5. HEAD and HEAD~1                         HEAD wrong again
```

**Number 2.** "alert is browser-only" was right. But I said Part 1 works in node because "the language is environment-specific". It is the opposite: Part 1 is about the language **itself**, which is the same everywhere. Only things like `alert` are environment-specific.

**Number 4.** I said without `-r` rm does not run and the backup did not run. Both backwards. I tried it in the terminal with an empty list:

```
echo -n "" | xargs rm -v --        rm: missing operand   (rm DOES run, with nothing to delete)
echo $?                            123
echo -n "" | xargs -r rm -v --     (nothing, rm does not run)
echo $?                            0
```

So without `-r`: rm runs with an empty list, protests, xargs gives 123, `set -e` stops the script. The dump was already made before that line, so it is safe. Only "selesai" is missing from the log.

**Number 5.** I still thought HEAD is "the previous page". HEAD is the **newest** commit, where I stand now. `HEAD~1` is one step back. Like the last page a santri recited (HEAD) and the page before it (HEAD~1).

I checked it in `/mnt/d/dev/aurum-motors` with `git log --oneline`. The explanation about merge commits having two parents was too advanced for me today, so that is for later.

## Redo 2.1 task 2 from a blank screen

Because I used help yesterday (rule 10). Folder `~/belajar-js/2-1-ulang`. This time I put `src` inside the opening tag by myself:

```
<script src="alert.js"></script>
```

and `alert.js` with `alert("I'm JavaScript")`. The alert showed. **Passed**, no help.

## javascript.info 2.2 Code structure

No tasks in this chapter. The main ideas:

| Idea | What it means |
|---|---|
| statement | one command, like `alert('Hello')` |
| semicolon `;` | closes a statement. JavaScript often adds it for me, but not always |
| comment `//` | one line for humans, never run |
| comment `/* ... */` | many lines |
| nested comments | `/* /* */ */` is not allowed, it breaks |

### The semicolon trap

I typed this in `2-2-struktur.js` with no semicolon at the end of line 1:

```
console.log("Hello")
[1, 2].forEach(console.log)
```

```
node 2-2-struktur.js
Hello
TypeError: Cannot read properties of undefined (reading '2')
```

Without `;` JavaScript reads the two lines as one line, like `console.log("Hello")[1, 2]`. The result of console.log is undefined, so it tries to take item 2 from undefined and fails. After I added `;` at the end of line 1:

```
Hello
1 0 [ 1, 2 ]
2 1 [ 1, 2 ]
```

`forEach` gives console.log three things: the item, its number (from 0), and the whole list.

Like waqf (berhenti) in reciting: if you do not stop at the right place, two ayat run into each other and the meaning breaks.

### Reading a node error vs a Python traceback

```
Python    read from the BOTTOM, the error message is the last line (most recent call last)
node      read from the TOP: file and line first (2-2-struktur.js:3), then the code with ^,
          then the error message. Lines starting with node:internal are node itself, skip them
```

### TahfidzFlow step: web/src/auth.ts lines 70 to 72

```
// Determine if identifier is email or username
const isEmail = identifier.includes("@");
const rateLimitKey = `login:${identifier}:${clientAddress}`;
```

The comment I got right. The semicolon I got right too, but there are **two**: at the end of line 71 and line 72, one for each statement.

`rateLimitKey` is a label to count login tries: what was typed in the login box plus the device address. Lines 74 to 76 use it to allow at most 5 tries in 10 minutes. Like an absence book per santri: after 5 wrong tries, wait first. The backticks and `${...}` put a variable inside a text, like an f-string in Python. That has its own chapter later.

### Small things

```
developer console    in the browser F12, then the Console tab. In node, type node alone
                     (the REPL, like python alone)
```

## javascript.info 2.3 "use strict"

No tasks. JavaScript added features for years without breaking old code, so old mistakes stayed. In 2009 the rules were fixed, but the fixes are **off by default** so old code does not break. `"use strict"` at the very top of a file turns the stricter rules ON.

I tested it in `2-3-strict.js`:

```
x = 5;                  node 2-3-strict.js    5
console.log(x);

"use strict";           node 2-3-strict.js    ReferenceError: x is not defined
x = 5;
console.log(x);
```

At first I said "use strict" adds features without breaking, and the error is weird. Both backwards. It is a **switch** for stricter rules, and the error is the point: without strict, `x = 5` with no `let` quietly makes a new variable, even if it was a typo. Like `set -u` in backup.sh, which refuses `$FOLDR` that was never set.

| Question | Answer |
|---|---|
| Why does modern code usually not write it? | classes and modules (import, export) are strict automatically |
| TahfidzFlow | has no `"use strict"` at all, because its files are modules. **Right** |
| `"use client"` | 105 TahfidzFlow files start with it. Same shape (a text on the first line, a directive), but it is for Next.js, not JavaScript itself |

## javascript.info 2.4 Variables

```
let           a box whose content can change
const         a box whose content cannot be replaced after it is filled
var           the old way, do not use
names         letters, digits, $ and _, not starting with a digit. camelCase (myName).
              Case matters: apple and APPLE are different
UPPERCASE     const BIRTHDAY = "19.03.2002": known BEFORE the program runs (hard-coded)
const         const age = someCode(BIRTHDAY): calculated while the program runs, so lowercase
```

### Tasks

```
task 1  working with variables   name = "John", admin = name, console.log(admin)  ->  John   RIGHT
task 2  giving the right name    planetName, currentUser                          names RIGHT
task 3  uppercase const?         BIRTHDAY uppercase, age lowercase                RIGHT
```

**Task 2.** The names were good, but I wrote them without `let`. It still ran because the file is not strict. With `"use strict"` at the top it would be an error, like `2-3-strict.js`. So it must be `let planetName = "Earth";`.

**Task 3.** One small addition: `age` is also const, so after it is calculated it does not change. The only difference is *when* the value is known, before the program runs or after it is calculated.

**The error in my task file:** `ReferenceError: someCode is not defined`. `someCode` in the chapter is not a real function, it only stands for "code that calculates the age". Fix: make it a comment, or use a plain number like `const age = 24;`.

**`name` with a line through it in VS Code:** the browser already has an old built-in variable called `name`, marked deprecated (usang). My code is still fine.

No help used on any task.

### variabel.js

```
"use strict";
const juz = 30;
let santri = 6;
console.log(juz, santri);
juz = 29;
console.log("sampai sini?");
```

My guess: "sampai sini?" does not show because juz is const. **Right**. I forgot that line 4 runs first, and I guessed the error is called "constantly unchanged". Also the file was not saved yet (the dot on the tab), so Ctrl+S first.

```
node variabel.js
30 6
TypeError: Assignment to constant variable.
```

Like a santri's juz target written in the school report: it is set once, nobody is allowed to cross it out and write another number in the middle of the semester.

JavaScript vs Python error names:

```
TypeError        exists in both
ReferenceError   JavaScript    =  NameError in Python (a name that does not exist)
const            Python has none. UPPERCASE in Python is only an agreement, it can still change
```

### TahfidzFlow step: web/src/lib/database-url.ts line 2

```
const connectionString = process.env.DATABASE_URL;
```

I said: it is const, and it holds the database address from `DATABASE_URL`. **Right**. Two corrections:

- **Not "forever":** const only locks the name during one run of the function. When I change DATABASE_URL in Vercel and redeploy, the function runs again and gets the new address. const stops the code below from replacing the address by mistake.
- **The secret is not from const:** the address is safe because it is not written in the code. It lives in Vercel as a sensitive variable, and the code only reads it through `process.env`.

## Kosakata

New words I asked about today, all in `kosakata.md`:

```
concrete        nyata, konkret                     a concrete example
occupy          menempati, memakai (tempat)        comments occupy the rest of the line
hesitate        ragu-ragu                          don't hesitate to comment your code
footprint       jejak, ukuran yang ditinggalkan    comments don't increase the script footprint
evolve          berkembang pelan-pelan             JavaScript evolved without compatibility issues
existing        yang sudah ada                     never breaking existing code
benefit         manfaat, keuntungan                that had the benefit of never breaking
imperfect       tidak sempurna                     imperfect decisions stuck in the language
by default      bawaan, kalau tidak diubah         such modifications are off by default
modification    perubahan                          most such modifications are off by default
directive       perintah khusus di awal file       the directive "use strict"
quite           cukup, lumayan                     quite soon we'll learn functions
namely          yaitu                              namely, the developer console
reliable        bisa diandalkan                    an ugly but reliable way
ensure          memastikan                         to ensure use strict
goods           barang (dagangan)                  goods being sold in a shop
concise         ringkas, padat                     concise variable names
grasp           memahami, menangkap                you can easily grasp the concept
odd             aneh                               a little odd at first sight
confer          memberikan (manfaat, hak)          this limitation confers benefits
ahead           di depan, yang akan datang         it may have a long life ahead
mere            cuma, sekadar                      a mere assignment without let
widespread      tersebar luas, umum                a widespread practice
mistype         salah ketik                        if we mistype the color
from scratch    dari nol                           rather than writing from scratch
rather than     daripada, bukannya                 rather than writing from scratch
extend          memperluas, menambah               modifying and extending an existing code base
repay           membalas, membayar kembali         doing so will repay you handsomely
reference       menunjuk ke, merujuk               the value the variable is referencing
obvious         jelas, gampang terlihat            it should be obvious
evil            jahat, buruk                       an extra variable is good, not evil
debugging       mencari dan membetulkan bug        it costs more time in debugging
minifier        alat pemadat kode                  modern minifiers make code smaller
```

## Yang mau dicoba (things to try)

```
javascript.info 2.5 Data types           the next chapter, with all tasks (target: 2 sub-chapters)
                                         idea: 2.5 + 2.6 Interaction (alert, prompt, confirm)
2.4 task 2 with let                      let planetName = "Earth"; let currentUser = "Azka";
                                         then add "use strict" at the top and run it again
HEAD vs HEAD~1                           HEAD = newest commit (where I am), ~1 = one step back
D:\azkacoding                            empty, delete it yourself in File Explorer
Amanah Cash folder                       still at D:\amanah-cash, no workspace yet
quotes, $, flags until they stick        in every quiz and pemanasan
MDN "How the web works"                  suggestion: after part 2, before part 4
check Neon Compute numbers               once a month
```

# Hari 16 - 29 December (Tuesday)

About 4 hours of coding and 10 minutes of English. In the morning: quiz #48, the vocabulary quiz, pemanasan, and the small fix on 2.4 task 2. Then two javascript.info chapters: 2.5 Data types and 2.6 Interaction (alert, prompt, confirm), with all the tasks. I also found `null` in the TahfidzFlow code.

Target met: 2 sub-chapters.

## Quiz #48

14 questions: the last repeats (type hints, `>>`, `tail -n +8`), git HEAD, quotes, `2>&1`, Hari 15 material (2.2 to 2.4), CS50P Week 3 and Week 8. Result **12/14**. Wrong: **3** and **6**.

**Number 3, `tail -n +8` on 9 dumps.** `ls -1r` puts the newest on line 1. `tail -n +8` starts FROM line 8, so only lines 8 and 9 go to rm: the **2 oldest** dumps. The 7 newest stay. I checked it:

```
seq 9 | sort -r | tail -n +8        2
                                    1
```

**Number 6, quotes.** Double quotes are alive, single quotes are frozen:

```
echo "Hari $(date +%Y)"      Hari 2026
echo 'Hari $(date +%Y)'      Hari $(date +%Y)
```

Like a santri reading the mushaf (double quotes: the words are recited, they come alive) and a santri only copying the shape of the letters (single quotes: written exactly as it is).

Both come back in quiz #49 and #50 in a new form.

Right this time: type hints (`gandakan("ab")` with `teks: int` gives `abab`, the hint changes nothing), `>>` makes a new file when the folder exists, HEAD is the newest commit, HEAD~1 is one step back, `2&>1` gives exit 127, the semicolon trap, `x = 5` without "use strict" prints 5, const (30 then TypeError), UPPERCASE const, `int(" 5 ")` is 5, printing an object with no `__str__`, the setter also runs inside `__init__`.

## Vocabulary quiz

10 words. Result **10/10**. All 10 move from "3 hari" to "7 hari" (next 5 Jan).

## Pemanasan (Hari 15 material)

```
1. semicolon trap                          RIGHT
2. "use strict"                            half
3. const in database-url.ts                RIGHT
4. xargs without -r                        half (5th time), fixed with an experiment
5. node error vs Python traceback          RIGHT
```

**Number 2.** "A switch for stricter rules, off by default" was right. I did not say why the error is good: with "use strict", a mistyped variable name stops the program at once. Without it, the typo quietly becomes a new variable and the bug shows up much later. Same idea as `set -u` in bash.

**Number 3.** One small correction: in Vercel the address lives in the **Environment Variables** settings, not in a `.env` file in the repo. `process.env` reads it when the code runs.

**Number 4.** I said again "without -r, rm does not run". Backwards. The message "missing operand" comes **from rm**, so rm did run, with an empty list:

```
printf '' | xargs rm -v; echo "exit $?"       rm: missing operand
                                              exit 123
printf '' | xargs -r rm -v; echo "exit $?"    exit 0   (rm does not run at all)
```

In backup.sh: without `-r`, `set -e` stops the script at 123. The dump of that day is already safe. Only "selesai" is missing from the log.

I sent the outputs without writing my guesses first. Next time: write the guess, then run.

## 2.4 task 2 with let and "use strict"

File `~/belajar-js/2-4-tugas1.js`. First with `let planetName` and `let currentUser`: no error. Then I removed `let` and put `"use strict";` on line 1. My guess: ReferenceError. **Right**:

```
John
/home/azka/belajar-js/2-4-tugas1.js:7
planetName = "Earth"
           ^
ReferenceError: planetName is not defined
```

John was printed first, because the lines before the error still run (like `30 6` in variabel.js). Node shows the place at the TOP: file, line 7, and `^` under the `=`.

## javascript.info 2.5 Data types

JavaScript has 8 types. 7 are primitive (only one value inside), 1 is not:

```
number      1, 3.14, Infinity, NaN
bigint      123n                     integers of any length
string      "hello", 'hello', `hello ${name}`
boolean     true, false
null        "nothing", known to be empty
undefined   "no value was given yet"
symbol      (later)
object      not primitive, holds many values (later, part 4)
```

### Infinity and NaN

At first I thought NaN is the same as Python's `None`. **Wrong.** NaN is still a **number** (`typeof NaN` is "number"). It means "the math result is not a number". Python's `None` is closer to JavaScript's `null` or `undefined`.

```
                      JavaScript          Python
1 / 0                 Infinity            ZeroDivisionError
"abc" * 2             NaN                 "abcabc"
NaN + 1               NaN                 (no NaN like this)
```

NaN propagates (menular): once one part is NaN, the whole result is NaN. Like one wrong ayah in a chain of murojaah: everything recited after it is also counted wrong. The one exception is `NaN ** 0`, which is 1.

In JavaScript, math never crashes the program. At worst, we get NaN.

### The safe integer limit and BigInt

A normal number can only hold integers safely up to 2^53 - 1:

```
Number.MAX_SAFE_INTEGER        9007199254740991
```

Past that, numbers are only approximate. For bigger integers there is BigInt: write `n` at the end, like `1234567890123456789012345678901234567890n`. BigInt is for things like timestamps with microsecond precision or cryptography. In TahfidzFlow I will almost never need it.

I was curious about bits (why 53). I parked it: a short side lesson later. The famous `0.1 + 0.2` comes in chapter 5.2 Numbers.

### null vs undefined

```
null         "checked, and it is really empty"      set on purpose
undefined    "nothing was put here yet"             the default
```

`let age;` then `console.log(age)` prints `undefined`. Normally we use `null` to say "empty" ourselves, and leave `undefined` for JavaScript.

### typeof

```
typeof null            "object"       an old bug, kept so old code does not break
typeof alert           "function"     a function is an object, but typeof shows "function"
typeof 1 + 2           "number2"
typeof (1 + 2)         "number"
```

`typeof` is an operator, not a function, so it runs first on `1`. That gives the string "number", and string + number joins them: "number2". I explained this myself correctly.

### Task: String quotes

File `~/belajar-js/2-5-tipe-data.js`:

```
let name = "Ilya";
console.log(`hello ${1}`);        hello 1
console.log(`hello ${"name"}`);   hello name
console.log(`hello ${name}`);     hello Ilya
```

Lines 2 and 3 I guessed right. Line 1 I was unsure (undefined or 1). The hint that helped: `${ }` is like an f-string in Python, it puts the value of whatever is inside. `${1}` is just the number 1.

### VS Code: F2 rename and window.name

The word `name` on one line had a strikethrough. That is the old browser global `window.name` (deprecated). When I used F2 to rename, only my `let name` line changed, because VS Code thought the other line meant `window.name`. I fixed that line by hand. Lesson: after F2, check every line, and do not use `name` as a variable name in browser code.

### TahfidzFlow step: web/prisma/fill-derived-summative.ts lines 238 and 241

I searched `=== null` with Ctrl+Shift+F.

```
line 238    sudahAda: existingBy.get(...) ?? null,
line 241    if (cand.sudahAda === null) { tulis.push(cand); continue; }
```

What I understood: if there is no value yet, write it, then go to the next one. The details:

- `Map.get(...)` gives `undefined` when the key is not in the Map.
- `?? null` changes that `undefined` into `null` (the `??` operator comes in chapter 2.12).
- `=== null` then means "checked, really empty", so the value gets written.

Like checking the mutaba'ah book: no grade written yet (null), so the teacher writes it. A grade already there is left alone.

## javascript.info 2.6 Interaction: alert, prompt, confirm

These three are **browser-only**, so I practiced with an HTML page in the browser, not with node. I opened the page with `explorer.exe index.html` from WSL. The red marks after it are only explorer.exe giving exit 1, harmless.

All three are **modal**: the page stops until I deal with the window.

```
prompt("question", 20)
  OK, nothing changed       "20"      the default (shown in [ ] in the docs = optional)
  type something, OK        what I typed (always a string)
  delete everything, OK     ""        empty string
  Cancel or Esc             null      not 0

confirm("...")
  OK                        true
  Cancel                    false
```

At first I said Cancel gives "0". It gives `null`.

### Task: A simple page

From a blank screen, no peeking. The task asks for a name; I asked for age instead, which is fine:

```
prompt("Berapa umurmu?", "")      in script.js, the answer goes into a variable
alert(`...${...}...`)             shows the answer with a template string
```

Tried with 24 (works) and Cancel (`null`). **Passed**, no help.

## Kosakata

New words I asked about today, all in `kosakata.md`:

```
at worst                    paling buruk                       at worst, we will get NaN
approximate                 kira-kira, tidak persis            numbers outside the range are approximate
propagate                   menular, menyebar terus            NaN propagates in math operations
arbitrary                   sembarang, berapa pun              integers of arbitrary length
consist of                  terdiri dari                       a string consists of characters
stand apart                 berdiri sendiri, berbeda           the special value undefined stands apart
primitive                   sederhana, satu nilai saja         all other types are called primitive
for the sake of completeness   supaya lengkap                  mentioned for the sake of completeness
deal with (dealt)           menangani, mengurus                until they have dealt with the window
denote                      menandakan                         the square brackets denote optional
rich (richer)               kaya, lebih lengkap                richer interaction with the visitor
```

## Yang mau dicoba (things to try)

```
javascript.info 2.7 Type Conversions     the next chapter, with all tasks (target: 2 sub-chapters)
                                         idea: 2.7 + 2.8 Basic operators
side lesson: bits                        why 53 bits, short, after part 2 (0.1 + 0.2 is in 5.2)
write the guess before running           every experiment
D:\azkacoding                            empty, delete it yourself in File Explorer
Amanah Cash folder                       still at D:\amanah-cash, no workspace yet
quotes, $, flags until they stick        in every quiz and pemanasan
MDN "How the web works"                  suggestion: after part 2, before part 4
check Neon Compute numbers               once a month
```

# Hari 17 - 30 December (Wednesday)

About 6 hours of coding and 10 minutes of English. In the morning: quiz #49, the vocabulary quiz and pemanasan. Then three javascript.info chapters: 2.7 Type Conversions, 2.8 Basic operators, maths (with all tasks) and 2.9 Comparisons (with the task). I also found a type conversion in the TahfidzFlow code.

Target met, and more: 3 sub-chapters.

## Quiz #49

16 questions: repeats (`tail -n 8` vs `tail -n +8`, quotes, `*` inside quotes, the last HEAD question), `mkdir -p`, Hari 16 material (2.5 and 2.6), CS50P Week 4 and Week 9. Result **14/16**. Wrong: **10** and **13**.

**Number 10, `typeof 1 + 2`.** `typeof` is an operator and runs first, only on the value next to it. `typeof 1` is the string "number", then "number" + 2 joins them:

```
typeof 1 + 2        "number2"
typeof (1 + 2)      "number"       the brackets make 1 + 2 = 3 first
```

**Number 13, `statistics.mean([100, 90, 80])`.** An old Week 4 mistake came back. Mean = add everything, then divide by how many: 270 / 3 = **90**. Quick check: the mean is never bigger than the biggest number and never smaller than the smallest.

I wrote my guesses for both before running them, and both were right:

```
node -e 'console.log(typeof 1 + 2); console.log(typeof (1 + 2))'      number2
                                                                       number
python3 -c 'import statistics; print(statistics.mean([100, 90, 80]))'  90
```

Both come back in quiz #50 and #51 in a new form.

Right this time: `tail -n 8` without + deletes 8 dumps (only the newest stays), single quotes to print `$(date +%Y)` as it is, `*` inside quotes is a plain letter, `mkdir -p` on a folder that exists (no message, exit 0), HEAD~2, `typeof NaN` is "number", `"abc" * 2` (JS NaN, Python abcabc), `1 / 0` and `NaN + 1` (Infinity NaN), `typeof null` is "object", an emptied prompt + OK gives `""`, `${ }` only works inside backticks, `__name__` of an imported file is its own name, `len({"Ali", "ali", "Ali"})` is 2, `type({})` is dict.

## Vocabulary quiz

10 words. Result **10/10**. off by one and workspace move to "7 hari" (next 6 Jan). The other 8 move to "3 hari" (next 2 Jan).

## Pemanasan (Hari 16 material)

```
1. NaN vs None vs null vs undefined        half
2. null vs undefined, ?? null, === null     half, fixed with an experiment
3. prompt results, browser only, modal      RIGHT
4. why the "use strict" error is good       RIGHT
5. xargs without -r                         RIGHT (6th time, finally)
```

**Number 1.** None is closest to null: right. I forgot the main point: NaN is itself a **number** (`typeof NaN` is "number"). It is the result of failed math, not an "empty" mark.

**Number 2.** I said undefined means "not declared yet". **Wrong.** undefined means declared, but no value assigned yet. A name that was never declared gives a ReferenceError. I guessed this experiment right:

```
node -e 'let x; console.log(x); console.log(y)'      undefined
                                                     ReferenceError: y is not defined
```

Like a santri whose name is already on the attendance list but has no grade yet (undefined), and a name that is not on the list at all (ReferenceError).

**Number 5.** All of it right this time: rm still runs with an empty list, "missing operand", xargs gives 123, `set -e` stops the script, the dump of that day is safe, only "selesai" is missing from the log. It comes once more in quiz #50 to make sure.

## javascript.info 2.7 Type Conversions

JavaScript changes types by itself much more than Python does.

```
                      JavaScript          Python
"6" / "2"             3                   TypeError (str / str)
"6" + "2"             "62"                "62"
"6" - "2"             4                   TypeError
```

The exception is **+**: if one side is a string, + joins (concatenation). All other math operators (`- * /`) change strings into numbers first. I guessed `3 62 4` right before running.

Three kinds of conversion:

```
to string     String(value)       true -> "true", null -> "null"
to number     Number(value)       "  123  " -> 123, "123z" -> NaN, "" -> 0
                                  true -> 1, false -> 0, null -> 0, undefined -> NaN
to boolean    Boolean(value)      values that feel "empty" become false:
                                  0, "", null, undefined, NaN
                                  everything else is true, also "0" and " "
```

`Boolean("0")` is true in JavaScript and in Python. Only some other languages (PHP) treat "0" as false. In Python, `bool("")` and `bool(0)` are False too, same as JavaScript.

`Number` is a **function** (called with brackets: `Number(value)`). `typeof` is an **operator** (works without brackets: `typeof 1`).

Chapter 2.7 has no tasks of its own. Its practice is the type conversions task in 2.8.

### TahfidzFlow step: web/src/components/JuzFilteredSurahInput.tsx line 206

I searched `Number(value)` with Ctrl+Shift+F.

```
const nextJuz = value === "all" ? "all" : Number(value);
```

`value` is the choice from the juz dropdown. The options are "Semua Surah" (value "all", no juz filter) and juz 30 down to 1 (line 32). Like prompt, a dropdown in the browser always gives a **string**. So `Number(value)` changes "7" into 7. Without it, a later check like `juz === 30` would be false, because `"30" === 30` does not match (=== never changes types).

At first I did not know this syntax (`?` and `:`). It is the ternary operator, a one-line if-else (chapter 2.10):

```
condition ? value if true : value if false
```

I first mixed up the roles. The part after `?` is used when the condition is TRUE (value really is "all", so keep "all"). The part after `:` is used when it is FALSE (convert with Number). Python has the same idea in another order: `x if condition else y`.

## javascript.info 2.8 Basic operators, maths

```
operand          the thing an operator works on (5 * 2 has two operands)
unary -          one operand, flips the sign: -x
binary -         two operands, subtracts: y - x
%                remainder, NOT percent: 5 % 2 = 1
**               power: 2 ** 3 = 8
                 power of a fraction = root: 16 ** 0.5 = 4 (square root),
                 8 ** (1/3) = 2 (cubic root)
```

I first guessed `16 ** 0.5` as 8, then fixed it myself: half power is the square root, 4. `25 ** (1/2)` = 5 right.

`-y` alone does not change y. `y = -y` does, because of the assignment.

### Unary + converts

Unary + does the same as `Number()`, shorter:

```
let apples = "2";
let oranges = "3";
apples + oranges          "23"      binary + joins strings
+apples + +oranges        5         unary + converts both first, then binary + sums
```

That is the "abundance of pluses" in the chapter: the unary pluses run first because they have higher precedence.

### Precedence

Precedence = which operator runs first. Bigger number in the table = runs first. Same number = left to right.

```
14   unary + -
13   **
12   * /
11   binary + -
 2   =  (assignment runs almost last)
```

So `2 + 3 * 4` is 14, not 20.

### Assignment returns a value, and the walrus

In JavaScript, `=` gives back a value, so `c = 3 - (a = b + 1)` works. In Python this is a SyntaxError. Python's way is the walrus `:=`, which saves and uses a value in one step:

```
while (kata := input()) != "selesai":
```

I explained the walrus back correctly: it needs brackets, and it is mostly used inside if and while.

### Bitwise, a little

Bitwise operators work on the binary digits (bits). Place values from the right are 1, 2, 4:

```
5 = 101
6 = 110
5 & 6 = 100 = 4       & keeps only the places where BOTH have 1
011 = 3               I worked this one out myself
```

Not needed for normal web code. It belongs to the side lesson on bits later.

### Postfix and prefix

At first I thought postfix means the plus is in front. **Wrong.**

```
prefix      ++counter      adds 1, gives the NEW value
postfix     counter++      adds 1, gives the OLD value (the value prior to the increment)
```

If I want the new value directly, use prefix.

### Tasks

All done from memory, no peeking at the solution.

```
postfix and prefix       let a = 1, b = 1; let c = ++a; let d = b++;
                         a 2, b 2, c 2, d 1                                    RIGHT
assignment result        let a = 2; let x = 1 + (a *= 2);   a 4, x 5            RIGHT
fix the addition         prompt gives strings, so "1" + "2" = "12".
                         Fix: +a + +b                                          RIGHT
type conversions         14 expressions, first try 12/14
```

The two I got wrong in type conversions (I asked that the first score counts):

```
true + false        I said "true or 1"       answer 1 (booleans become numbers: 1 + 0)
"  -9  " + 5        I said -4                answer "  -9  5" (+ with a string JOINS,
                                             and the spaces stay)
```

After the hints, number 3 was fixed. Number 10 I first fixed to "-95", but forgot that the spaces stay, because nothing is converted when joining. Both go to pemanasan and the next quiz.

Also checked: `null + 1` is 1 (null becomes 0), `undefined + 1` is NaN, `"4px" - 2` is NaN, `"  -9  " - 5` is -14 (minus converts, the spaces are dropped).

## javascript.info 2.9 Comparisons

Comparisons give a boolean: true or false.

### Strings are compared like a dictionary

"Lexicographical" order = dictionary order, letter by letter. The first different letter decides:

```
"Z" > "A"              true
"Glow" > "Glee"        true     (o > e at the 3rd letter)
"Bee" > "Be"           true     (longer wins when the start is the same)
"Bob" > "Alexander"    true     (B > A, the length does not matter)
"a" > "A"              true     (Unicode: A is 65, a is 97)
```

### Different types: changed into numbers

```
'2' > 1         true       '2' becomes 2
'01' == 1       true       '01' becomes 1
true == 1       true
'01' === 1      false      === never converts
```

In Python, `'2' > 1` is a TypeError and `'01' == 1` is just False. JavaScript quirks.

Strange but true: two values can be equal with `==`, but one is true and one is false as a boolean:

```
0 == "0"           true
Boolean(0)         false
Boolean("0")       true
```

### null and undefined, the special rule

```
null == undefined      true      they are only equal to each other
null === undefined     false     different types
null == 0              false     == does NOT convert null
null >= 0              true      > < >= <= DO convert null to 0
undefined > 0          false     undefined becomes NaN, every comparison with NaN is false
```

Like a santri on leave (null) and a santri not registered yet (undefined): the office says "both are not here" (==), but they are not the same case (===).

The chapter's advice: be careful with `null` and `undefined` in `> < >= <=`, and check for them separately.

### Task: Comparisons

7 expressions, first try **5/7**.

```
5 > 4                       true      RIGHT
"apple" > "pineapple"       false     RIGHT (a < p)
"2" > "12"                  true      WRONG, I said false
undefined == null           true      RIGHT
undefined === null          false     RIGHT
null == "\n0\n"             false     RIGHT (the == special rule)
null === +"\n0\n"           false     WRONG, I said true
```

- **"2" > "12"**: I thought they get converted into numbers. No: both are **strings**, so dictionary order: the first letters "2" > "1", so true.
- **null === +"\n0\n"**: I thought null becomes 0. `===` never converts. null and the number 0 are different types, so false.

After the hint questions, I fixed both with the right reasons.

## Kosakata

New words I asked about today, all in `kosakata.md`:

```
intuitively          secara naluri, langsung terasa        values that are intuitively "empty" (2.7)
despite              meskipun, walaupun                    despite its appearance, % is not percent (2.8)
square root          akar kuadrat                          ** 1/2 is the square root (2.8)
cubic root           akar pangkat tiga                     ** 1/3 is the cubic root (2.8)
standpoint           sudut pandang                         from a mathematical standpoint (2.8)
abundance            jumlah yang berlimpah                 an abundance of pluses (2.8)
bitwise              per bit, tingkat bit                  the very lowest (bitwise) level (2.8)
postfix              ditulis di belakang (counter++)       the postfix form (2.8)
prefix               ditulis di depan (++counter)          the prefix form (2.8)
fiddle with          mengutak-atik                         fiddle with numbers (2.8)
peculiarities        keanehan, hal yang khas               the peculiarities of comparisons (2.9)
roughly              kurang lebih, kira-kira               roughly, strings are compared letter by letter (2.9)
differentiate        membedakan                            === to differentiate 0 from false (2.9)
analogous            serupa, mirip                         !== is analogous to != (2.9)
incomparable         tidak bisa dibandingkan               the incomparable undefined (2.9)
exclusion            pengecualian                          with the exclusion of === (2.9)
```

I also forgot **grasp** (already in the list, quiz on 1 Jan).

## Yang mau dicoba (things to try)

```
javascript.info 2.10 Conditional branching    the next chapter, with all tasks (it also explains
                                               the ternary ? : from today). Idea: 2.10 + 2.11
murojaah for JavaScript                       decide the system (see murojaah.md): Saturday is the
                                               fase 2 slot, Sunday stays CS50P
side lesson: bits                             why 53 bits, short, after part 2 (0.1 + 0.2 is in 5.2)
write the guess before running                every experiment (good today)
D:\azkacoding                                 empty, delete it yourself in File Explorer
Amanah Cash folder                            still at D:\amanah-cash, no workspace yet
quotes, $, flags until they stick             in every quiz and pemanasan
MDN "How the web works"                       suggestion: after part 2, before part 4
check Neon Compute numbers                    once a month
```

# Hari 18 - 31 December (Thursday)

About 3 hours of coding and 10 minutes of English. In the morning: quiz #50, the vocabulary quiz and pemanasan, and I chose how to murojaah the JavaScript material. Then two javascript.info chapters with all their tasks: 2.10 Conditional branching and 2.11 Logical operators.

Target met: 2 sub-chapters.

## Quiz #50

17 questions: the last repeats of `tail -n +8` and quotes with `$( )`, `ls "*.dump"`, `xargs` without `-r`, `set -u`, `exec >> "$LOG" 2>&1`, type conversions and comparisons from 2.7 to 2.9, the ternary, CS50P Week 0 and Week 5, and the Week 4 mean. Result **17/17**.

```
tail -n +8 and $( ) quotes     repeats DONE (that was the last time)
xargs without -r               confirmed: missing operand, the pipeline still gives 123
typeof "5" + 1, mean           right, they come once more in quiz #51 in a new form
```

## Vocabulary quiz

10 words. Result **9/10**. Wrong: **occupy** (menempati, memakai tempat). From 2.2: "comments occupy the rest of the line", a `//` comment uses the line until its end. It goes back to "besok".

dump moved up to "7 hari" (next 7 Jan). The other 8 (concrete, hesitate, footprint, evolve, existing, benefit, imperfect, by default) moved up to "3 hari" (next 3 Jan).

## Pemanasan (Hari 17 material)

```
1. true + false, "  -9  " + 5           RIGHT (guess 1 and "  -9  5" first, node agreed)
2. "2" > "12", null === +"\n0\n"        RIGHT (string vs string letter by letter;
                                        === never converts)
3. NaN is a number, undefined vs        half
   never declared
4. line 206 ternary, read aloud         RIGHT
5. null == 0 vs null >= 0               RIGHT (== has a special null rule, >= turns null into 0)
```

**Number 3.** undefined vs ReferenceError was right. NaN was still vague. The point to say plainly: NaN itself has the type number (`typeof NaN` is "number"). It is the result of failed math, not an "empty" mark. It comes back in pemanasan.

## Murojaah for JavaScript: decided

I chose option 1. The Saturday 05.20 fase 2 slot now **alternates** JavaScript and bash:

```
#2  Sat 2 Jan    JavaScript    rewrite 2 passed tasks from a blank screen, plus a guess-first
                               table of conversions and comparisons, checked with node
#3  Sat 9 Jan    bash          one procedure, like #1
#4  Sat 16 Jan   JavaScript    and so on
```

Details are in `murojaah.md`.

## javascript.info 2.10 Conditional branching: if, '?'

```
if (condition) { ... }           the condition is converted to boolean (2.7 rules)
else if / else                   the same as Python elif / else
condition ? valueA : valueB      the ternary returns a value
cond1 ? a : cond2 ? b : c        several ? in a row (chained ternary)
```

The ternary has **three operands** (condition, value if true, value if false). That is why it is called "ternary" (made of three). Compare with unary `-x` (one operand) and binary `a + b` (two) from 2.8.

The ternary is for **choosing a value**. For running different actions (like `alert`), use `if`. The book says a ternary used only to run code is harder to read.

```
good        let result = (a + b < 4) ? 'Below' : 'Over';
works, bad  (a + b < 4) ? result = 'Below' : result = 'Over';
```

`prompt` and `alert` exist only in the browser. In node they give a ReferenceError. So I did the prompt tasks in the Chrome console (F12, Console, type "allow pasting" the first time). Another way: replace prompt with a variable I set by hand and test each branch.

### Tasks

5 tasks, done in the Chrome console.

```
1. if ("0")                  RIGHT ("0" is a non-empty string, so truthy)
2. the official name         SyntaxError first, then RIGHT
3. show the sign             works, but I used a nested ternary. Redo with if / else if / else: RIGHT
4. rewrite with ?            works, but I assigned inside the ternary and had no let
5. rewrite if..else with ?   bug with ' ' (space), fixed to '': RIGHT
```

**Task 2, quotes inside quotes.** The same quotes miss as in bash, now in JavaScript:

```
prompt("What is the "official" name of JavaScript?")     SyntaxError: the second " ends the string
prompt('What is the "official" name of JavaScript?')     right: outer single quotes
```

**Task 3.** My first try gave "SyntaxError: Unexpected end of input", because the ternary was missing its `:` part. The task asked for `if..else`, so I redid it with `if / else if / else`.

**Task 4.** I wrote variables without `let`. In the console this works, but it makes an implicit global variable (a variable that belongs to the whole page). Always declare with `let` or `const`.

**Task 5.** I compared with `' '` (a space) instead of `''` (empty). When I tested with `confirm`, it gave a wrong answer that looked right:

```
confirm(...)        returns true or false (not text)
prompt(...)         returns text, '' if emptied + OK, null if ESC / Cancel
false == ' '        true!  false -> 0, ' ' -> 0, so 0 == 0 (the 2.8 conversion rules)
```

## javascript.info 2.11 Logical operators

```
||    OR     left to right, returns the FIRST truthy value as it is (not converted)
             if none is truthy, returns the LAST operand
&&    AND    left to right, returns the FIRST falsy value as it is
             if all are truthy, returns the LAST operand
!     NOT    converts to boolean, then returns the inverse (kebalikan)
!!           the first ! converts to boolean and flips, the second ! flips it back
             = Boolean(x)
```

My guesses, checked with node:

```
node -e 'console.log("" || 0 || null, 0 || "0" || 5)'     null "0"     both RIGHT ("0" is truthy)
```

A classical (Python-like boolean-only) OR gives only true or false. JavaScript OR gives back the original value. That is why it is used for default values (`firstName || lastName || "Anonymous"`) and for short-circuit (stop early). Python `or` / `and` also return the original value, like JavaScript.

At first I said that in `!!` the conversion to boolean happens at the end. Not quite: the **first** `!` already converts and flips. The second `!` only flips back.

**Precedence.** `!` is higher than everything else here, `&&` is higher than `||`. In Python `not` is lower than comparisons, in JavaScript `!` is higher. So brackets are needed:

```
!age >= 14             wrong: !14 -> false, then false >= 14 -> 0 >= 14 -> false
!(age >= 14)           right
1 || 2 && 3            2 && 3 runs first
```

### Tasks

9 tasks, in the file `2-11-logical-operators.js` and the console.

```
1. alert(null || 2 || undefined)              RIGHT (2)
2. alert(alert(1) || 2 || alert(3))           answer right, reason wrong
3. alert(1 && null && 2)                      RIGHT (null)
4. alert(alert(1) && alert(2))                answer right, reason wrong
5. null || 2 && 3 || 4                        RIGHT (3, && first)
6. check the range between                    used || first, fixed to &&: RIGHT
7. check the range outside                    both versions RIGHT after fixing the ! brackets
8. a question about "if"                      RIGHT (first and third run)
9. check the login                            needed 3 rounds, then RIGHT
```

**Tasks 2 and 4.** The point I missed: `alert(...)` and `console.log(...)` **return undefined**, which is falsy. Printing is a side effect (efek samping); the return value is a different thing.

```
alert(alert(1) || 2 || alert(3))      shows 1 (inner alert), it returns undefined (falsy),
                                      OR goes on to 2 (truthy), stops. Shows 2. alert(3) never runs
alert(alert(1) && alert(2))           shows 1, it returns undefined (falsy), && stops.
                                      Shows undefined. alert(2) never runs
```

Like a santri who reads his setoran aloud (the side effect), but the teacher's grade book gets nothing written (undefined).

**Task 6, between 14 and 90.** "Between" needs both conditions true, so `&&`. With `||` it is always true (every number is >= 14 or <= 90).

**Task 7, outside 14 and 90.** Version 1 with `!`: `!(age >= 14 && age <= 90)`. Version 2 without `!`: I first wrote `&&`, then reasoned it out myself: a number can't be below 14 and above 90 at the same time, so it must be `age < 14 || age > 90`.

**Task 9, login.** I first used a nested ternary with alerts (the task asked for nested `if`). Two bugs:

```
ESC                    gives null, not '', so I showed "I don't know you" instead of "Canceled"
password check         was outside the Admin branch, so a non-Admin still got asked
```

Final version: the password check is nested inside the `if (userName === 'Admin')` branch, with `let password`. It matched the solution.

## Help I used

```
2.10 task 3      review feedback: asked for if..else, redone the same day
2.10 task 5      review feedback: ' ' vs '', fixed the same day
2.11 task 2, 4   review feedback on the reason (alert returns undefined)
2.11 task 6, 7   review feedback (|| vs &&, ! brackets), fixed the same day
2.11 task 9      review feedback, 3 rounds, fixed the same day
```

All of them were fixed before I opened the solutions. They go into quiz #51 and pemanasan.

## Kosakata

New words I asked about today, all in `kosakata.md`:

```
appeal (appeals to)    menarik bagi, disukai              which appeals to some programmers (2.10)
span                   membentang, mencakup; rentang      code blocks which span several lines (2.10)
inverse                kebalikan                          returns the inverse value (2.11)
```

## Yang mau dicoba (things to try)

```
javascript.info 2.12 Nullish coalescing '??'  the next chapter, with all tasks (the ?? I asked about)
                                              https://javascript.info/nullish-coalescing-operator
                                              then 2.13 Loops: while and for
                                              https://javascript.info/while-for
murojaah fase 2 #2 (JavaScript)               Sat 2 Jan 05.20, only in ~/belajar-js
side lesson: bits                             why 53 bits, short, after part 2 (0.1 + 0.2 is in 5.2)
write the guess before running                every experiment
always use let or const                       no variables without a declaration
D:\azkacoding                                 empty, delete it yourself in File Explorer
Amanah Cash folder                            still at D:\amanah-cash, no workspace yet
quotes, $, flags until they stick             in every quiz and pemanasan
MDN "How the web works"                       suggestion: after part 2, before part 4
check Neon Compute numbers                    once a month
```

# Hari 19 - 1 January (Friday)

About 3 hours of coding and 10 minutes of English. In the morning: quiz #51, the vocabulary quiz and pemanasan. Then two javascript.info chapters: 2.12 Nullish coalescing `??` (reading and a self-check, the chapter has no tasks) and 2.13 Loops with all 7 tasks. The primes task (task 7) was the big fight of the day.

Target met: 2 sub-chapters.

## Quiz #51

19 questions (longer than usual, because I asked for **all 10** of Hari 18's misses in it), plus CS50P Week 1 and Week 6. Result **16/19**.

```
3   false == ' ', '' == ' ', 0 == ' '      wrong
5   confirm Cancel, prompt ESC             wrong
11  typeof NaN, NaN === NaN                wrong
```

The right answers:

```
false == ' '      true    false -> 0, ' ' -> 0 (only spaces become 0), so 0 == 0
'' == ' '         false   string vs string: compared as text, no conversion. '' is not ' '
0 == ' '          true    ' ' -> 0
confirm Cancel    false   confirm gives true or false
prompt ESC        null    prompt gives text, '' only for an emptied box + OK
typeof NaN        "number"
NaN === NaN       false   NaN is not equal to anything, not even itself
```

These three come back in quiz #52 and #53 in a new form. The other 8 of Hari 18's misses were right. `typeof (1 + "1")` and the mean were right for the last time: those repeats are DONE.

**A question I asked after the quiz.** Does `==` turn values into numbers when one side is not a string? Yes. Two strings are compared as text. Other mixed types become numbers. The exception: `null` and `undefined` are only `==` to each other (and to nothing else). So I should use `===` by default.

## Vocabulary quiz

10 words. Result **10/10**. All 10 (occupy, modification, directive, quite, namely, reliable, ensure, goods, concise, grasp) moved up to "3 hari" (next 4 Jan). occupy was wrong yesterday and right today. odd was the 11th word and was not in the quiz: it moves to 2 Jan.

## Pemanasan (Hari 18 material)

```
1. prompt ESC / prompt OK empty / confirm Cancel        RIGHT (null, '', false)
2. false == ' ' and '' == ' ', with the rule            RIGHT
3. typeof NaN, NaN === NaN, checked with node -e        RIGHT ("number", false)
4. console.log(console.log(1) || 2 || console.log(3))   half
   console.log(console.log(1) && console.log(2))        RIGHT (1 then undefined)
5. "outside 14..90" two ways                            RIGHT
```

Result **4.5/5**.

**Number 4, line 1.** I forgot that the inner `console.log(1)` prints `1` first, before `||` moves on. The right output is `1` then `2`. The print is a side effect that happens the moment the inner call runs, whatever the outer line does after it.

**A small slip in number 2.** I called `' '` (one space) an "empty string". It is not empty: it has one character. `''` is the empty one.

## javascript.info 2.12 Nullish coalescing operator '??'

```
a ?? b            gives a, unless a is null or undefined, then gives b
nullish           null or undefined (-ish like "reddish": null-like)
coalescing        merging many into one result: the first value that is not nullish
a ?? b ?? c       the first non-nullish value; if it is b, c never runs (short-circuit)
null ?? undefined undefined (when all are nullish, the LAST value)
```

`??` has **no else part**. At first I thought that when both sides are nullish it goes to some "else after the semicolon". No: `:` belongs to the ternary `? :`, and `;` only ends the statement. When everything is nullish, `??` just gives the last value.

`??` vs `||`, the main point of the chapter:

```
0 ?? 5      0     0 is not null/undefined, so it stays
0 || 5      5     || skips every falsy value (0, '', false, null, undefined, NaN)
```

`||` was there first (since the start of JavaScript). `??` came in 2020. So `height || 100` turns a real height of 0 into 100. `height ?? 100` keeps 0.

**Precedence.** Mixing `??` with `||` or `&&` without brackets is a SyntaxError, so JavaScript forces brackets: `(a || b) ?? c`. The book says this limit is debatable (it can be argued about), but it was added to avoid mistakes.

**Polyfill.** Code that patches old browsers so they support newer JavaScript features (like `??`, added in 2020). The name comes from Polyfilla, a filler for holes in walls. I don't need one in node v24.

### Self-check

In `~/belajar-js/2-12-nullish-coalescing.js`, with my guesses written as comments first:

```
console.log(0 ?? 5)                      0      RIGHT
console.log(0 || 5)                      5      RIGHT
console.log(null ?? undefined ?? "tamu") tamu   RIGHT
```

Two comment fixes for my English: "falsy is skip" -> "falsy values are skipped"; "cause not nullish" -> "because it is the first value that is not nullish".

## javascript.info 2.13 Loops: while and for

Two reasons for loops: go through each item of a list one after another, or run the same code for each number from 1 to 10. Like Python `for item in list` and `for i in range(1, 11)`.

```
while (condition) { ... }           check first, then run
do { ... } while (condition);       run first, then check: the body runs AT LEAST ONCE
for (begin; condition; step) { }    the usual counter loop
break                               leave the loop, go to the first line after it
continue                            skip the rest of this round, go to the next round
label: for (...)                    a name for a loop, for break label / continue label
```

"at least once" (minimal sekali) is not "at once" (sekaligus, segera).

### The order of a for loop

The header is written `begin; condition; step`, but it **runs** in another order:

```
begin                          once
condition -> body -> step      then this, again and again
condition -> body -> step
condition is false             stop
```

The same loop written with while makes it clear:

```
let i = 0;            // begin
while (i < 3) {       // condition
  console.log(i);     // body
  i++;                // step
}
```

Any part can be left out. `for (;;)` has no condition at all, so it loops forever, like Python `while True`, and only `break` stops it. JavaScript people usually write `while (true)` for that. In node, Ctrl+C stops a loop that never ends.

### One variable or two?

I thought `let i = 0; for (i = 0; i < 3; i++)` makes two variables with the same name. Wrong:

```
let i = 0;
for (i = 0; i < 3; i++) { }      no let in the header: it REUSES the outer i
console.log(i);                  3

for (let j = 0; j < 3; j++) { }  let in the header: j lives only inside the loop
console.log(j);                  ReferenceError: j is not defined
```

Python is the opposite of what I expected. It has no block scope, so the loop variable survives:

```
for i in range(3): pass
print(i)                         2
```

The `i = 0` in the header with an outer `i` resets it (for example an outer 5 goes back to 0). The normal habit is a new `let` for each loop.

### break with a condition

```
let value = +prompt("Enter a number", '');
if (!value) break;
```

I first thought typing 5 makes it break. No: `!5` is `false`, so no break. It breaks only when `value` is falsy:

```
empty + OK     +'' -> 0        !0 true     break
Cancel         +null -> 0      !0 true     break
text "abc"     NaN             !NaN true   break
0              0               !0 true     break (a side effect: typing 0 also stops)
5              5               !5 false    goes on
```

`break` runs when the `if` condition is true. The `!` turns "empty" into true.

### continue and the remainder

```
if (i % 2) alert(i);          relies on truthy/falsy: odd i -> remainder 1 (truthy) -> alert
                              even i -> remainder 0 (falsy) -> no alert
if (i % 2 == 0) continue;     the same result, written out
if (i % 2 == 1) alert(i);     the explicit version
```

`break` and `continue` can't go inside a ternary `? :`. The ternary is an expression that gives a value, `break` and `continue` are statements. The same lesson as Hari 18 miss 2.

### Labels

`break` alone leaves only the nearest loop. To leave two nested loops at once, give the outer loop a label:

```
outer: for (let i = 0; i < 3; i++) {
  for (let j = 0; j < 3; j++) {
    let input = prompt(`Value at coords (${i},${j})`, '');
    if (!input) break outer;      // Cancel -> null -> !null true -> stops BOTH loops
  }
}
```

Any text I type is truthy, so `!input` is false and the loops go on. Cancel gives `null`, so `break outer` stops both loops. `break` works in any loop, not only `while (true)`: these for loops have their own limits too.

A label can't jump anywhere. `break label` must be inside the labeled block. A plain labeled block (`cek: { ... break cek; ... }`) works too, but it is rarely used; functions with `return` do that job.

The `if` only decides **when**. `break` is what leaves the loop or the block.

Python has no labels. `break` leaves only the nearest loop; for nested loops it uses a flag variable or `return` from a function.

### Tasks

7 tasks (https://javascript.info/while-for#tasks). "Run the demo" runs the solution code, so I only press it after my own answer.

```
1. last loop value                 done
2. which values does while show?   guessed wrong for the postfix version, then understood
3. which values does for show?     done
4. output even numbers             done
5. replace for with while          done
6. repeat until the input is right SyntaxError first, then RIGHT
7. output prime numbers            long struggle, done with a skeleton, then rewritten
                                   from a blank file: RIGHT
```

**Task 2, postfix vs prefix in the condition.**

```
let i = 0; while (++i < 5) console.log(i);     1 2 3 4     ++i gives the NEW value to <
let i = 0; while (i++ < 5) console.log(i);     1 2 3 4 5   i++ gives the OLD value to <
```

With `i++ < 5`, the comparison sees the old value (0 < 5, ... 4 < 5), but `console.log` runs after the step and sees the new value. So the last round compares 4 < 5 and prints 5.

**Task 6.** "SyntaxError: Unexpected end of input" means a `}` is missing at the end. My `while {` had an `if {` inside, and I closed only the `if`. Count the `{` and the `}`.

**Task 7, primes.** I didn't know what a prime number is. Like sharing candy evenly: 5 candies can only go to 1 child or to 5 children. 6 can also go to 2 or 3 children. A prime can be evenly divided only by 1 and itself, and the first one is 2.

My tries and what was wrong:

```
try 1   only skipped even numbers           3 5 7 9: but 9 = 3 x 3 is not prime, and 2 is
                                            prime but even. Odd is not the same as prime
try 2   nested loop, log inside the inner   7 printed 5 times: the log ran once per divisor
        loop, plain continue
```

There is no formula for primes. It is a checking recipe: for each number, try every divisor from 2 to number - 1. If any `%` gives 0, it is not prime, stop. If none does, it is prime.

Then I traced the skeleton by hand, and corrected three more ideas:

```
inner condition        j < i, not j <= n. At i = 2: 2 < 2 is false, so the inner loop runs
                       0 times and 2 is printed
j does not carry over  let j = 2 runs again every time the inner loop starts (j resets)
one failed if          does not jump to console.log. The inner loop keeps going (j++) until
                       j < i is false; only then the log runs
```

Tracing 9 and 5:

```
i = 9    j = 2: 9 % 2 = 1 (go on)    j = 3: 9 % 3 = 0 -> continue cek (no log)
i = 5    j = 2, 3, 4: no remainder 0, then 5 < 5 false -> log 5
```

One more slip: `7 % 4`. The calculator shows 1.75, but the remainder is `7 - 4 x 1 = 3`. The .75 is a decimal part, not the remainder.

The final version, rewritten from a blank file with no skeleton at the end of the day:

```
let n = 10;
cek: for (let i = 2; i <= n; i++) {
  for (let j = 2; j < i; j++) {
    if (i % j == 0) continue cek;
  }
  console.log(i);
}
```

Output 2 3 5 7. The parts: the label `cek` on the outer loop, `i <= n`, `j < i`, `continue cek` (a plain `continue` only skips to the next j), and `console.log(i)` AFTER the inner loop.

**An experiment in the console that never ended.**

```
let number = 0;
while (number < 10) {
  if (number % 2 == 0) continue;    // continue skips number++
  number++;
}
```

Infinite loop: at 0, `continue` jumps back to the condition and `number++` never runs. Ctrl+C stopped it in the terminal. In a while loop the step must come before `continue`. A for loop does the step by itself.

Also: a comment line without `//` gives "SyntaxError: Unexpected identifier".

### The plan to make today's hard parts stick

Agreed at 20.16. Three things were hard today: the primes logic, postfix vs prefix in a condition, and `continue` skipping the step in a while loop.

```
tonight         rewrite primes from a blank file, no skeleton        DONE 20.23, RIGHT
Sat 2 Jan       murojaah fase 2 #2: primes from a blank file + guess
                while (i++ < 5) vs while (++i < 5), then check with node
then            the 3 items in pemanasan and the quiz on spaced days
                (1, 3, 7 days; wrong = back to 1), trace-style questions,
                for example "at i = 9, which j stops it?", "does this loop stop?"
```

## Help I used

```
2.13 task 7      the skeleton (cek: label, nested loop) came from Claude after a long
                 struggle; I filled j < i, i % j, continue cek, console.log(i).
                 Redone from a blank file the same day: RIGHT
2.13 task 2      review feedback on postfix in the condition
```

## Kosakata

New words I asked about today, all in `kosakata.md`:

```
brevity              keringkasan, kesingkatan           for brevity (2.12)
debatable            masih bisa diperdebatkan           the limitation is surely debatable (2.12)
one after another    satu per satu, berurutan           outputting goods from a list one after another (2.13)
evenly               secara merata, habis (dibagi)      can't be evenly divided (2.13 task 7)
```

## Yang mau dicoba (things to try)

```
murojaah fase 2 #2 (JavaScript)               Sat 2 Jan 05.20, only in ~/belajar-js:
                                              primes from a blank file, the postfix/prefix
                                              guess, plus the plan in murojaah.md
javascript.info 2.14 The "switch" statement   the next chapter, with all tasks
                                              https://javascript.info/switch
primes, postfix, continue before the step     spaced days 1, 3, 7 until they stick
side lesson: bits                             why 53 bits, short, after part 2 (0.1 + 0.2 is in 5.2)
write the guess before running                every experiment
always use let or const                       no variables without a declaration
D:\azkacoding                                 empty, delete it yourself in File Explorer
Amanah Cash folder                            still at D:\amanah-cash, no workspace yet
quotes, $, flags until they stick             in every quiz and pemanasan
MDN "How the web works"                       suggestion: after part 2, before part 4
check Neon Compute numbers                    once a month
```

# Hari 20 - 2 January (Saturday)

About 3 hours of coding and 10 minutes of English. In the morning: murojaah fase 2 #2 (JavaScript, from a blank screen), then quiz #52 and the vocabulary quiz. No pemanasan today: the murojaah already covered it. Then javascript.info 2.14 `switch` with both tasks, and 2.15 Functions up to "Returning a value".

Target: 2.14 done, 2.15 half done (I stopped right before "Naming a function").

## Murojaah fase 2 #2

Blank screen, no notes, no AI, in `~/belajar-js/murojaah-2.js`. Full result is in `murojaah.md`. Short version:

```
1. primes from a blank file        RIGHT   n = 10 -> 2 3 5 7, n = 20 -> up to 19
2. while (i++ < 5) vs (++k < 5)    RIGHT   guessed 1..5 and 1..4, with the right reasons
3. 2.10 the official name          RIGHT   tested "ECMAScript" and a wrong answer
4. 2.13 even numbers 2..10         RIGHT   for + continue on odd numbers
5. guess table, 12 lines           9/12
```

The three I guessed wrong in the table:

```
true + false      I said true    it is 1: both become numbers, 1 + 0
undefined == 0    I said true    it is false: undefined is only == to null
false == " "      I said false   it is true: false -> 0, " " -> "" -> 0, so 0 == 0
```

And one reason to fix: `null === +"\n0\n"` is false because `===` never converts (the types are different, done). I found the three misses myself after running node.

## Quiz #52

18 questions, CS50P Week 2 and Week 7. Result **13/18**.

```
1   ' ' == 0, ' ' == '', ' '.length         wrong
7   console.log(console.log('a') ?? 'b')    wrong
9   let i = 5; for (i = 0; i < 3; i++)      wrong
10  +prompt + if (!value) break             wrong
11  if (k % 2) console.log(k)               wrong
```

The traces, line by line:

```
1   ' ' == 0     types differ -> ' ' becomes a number -> spaces removed -> '' -> 0
                 0 == 0 -> true
    ' ' == ''    both strings -> nothing converted -> one space vs empty -> false
    ' '.length   1 (a space is one character)

7   step 1   the inner console.log('a') runs first -> prints a, gives undefined
    step 2   undefined ?? 'b' -> undefined is nullish -> 'b'
    step 3   the outer console.log('b') -> prints b

9   line 1   let i = 5            i = 5
    line 2   i = 0 (no let)       the SAME i is reset, i = 0
             0 < 3 true -> 1, 1 < 3 true -> 2, 2 < 3 true -> 3, 3 < 3 false -> stop
    line 3   console.log(i) -> 3

10  type 7      +"7" = 7    -> !7 = false -> no break, the loop goes on
    type 0      +"0" = 0    -> !0 = true  -> break
    empty OK    +"" = 0     -> break
    Cancel      +null = 0   -> break

11  k = 1  1 % 2 = 1 truthy -> print    k = 2  0 falsy -> skip
    k = 3  print                         k = 4  skip
    k = 5  print                         k = 6  skip      -> 1 3 5
```

The three spaced items were all right: primes at i = 9 (j = 3 stops it), `while (c++ < 3)` prints 1 2 3, and `continue` before `m++` never stops. So were the prompt/confirm and NaN repeats.

After the quiz I guessed this before running it, and got it right with the right reasons:

```
node -e "console.log(Number(' '), ' ' == '', false == ' ')"
0 false true
```

## Vocabulary quiz

10 words. Result **10/10**. odd, confer, ahead and mere moved up to "3 hari" (next 5 Jan). too restrictive, append, verbose, snapshot, rollback and promote moved up to "14 hari" (next 16 Jan). The other 9 due words (widespread and the 8 at "3 hari") were not in the quiz and move to 3 Jan.

## javascript.info 2.14 The "switch" statement

A `switch` compares one value with several `case` values, one by one, and runs the code from the first match. It stops at `break`. Without `break` it falls through (jatuh terus) into the next cases too. Cases with no code between them are grouped, like `case 2: case 3:`.

Important: `switch` uses strict equality (`===`). So `case 3` does not match the string `"3"` from `prompt`.

### Tasks

```
task 1   switch -> if         RIGHT   else if with || for Chrome, Firefox, Safari, Opera;
                                      tested with "Edge"
task 2   if -> switch         structure right (case 2 and case 3 grouped, break after each),
                              BUT case 1 had console.log(b), a variable that does not exist
```

I only ran `a = 0` and `a = 2`, so the `case 1` bug never showed. With `a = 1` it gives `ReferenceError: b is not defined`. Fix: `console.log(a)`, then test `a = 1` and a value with no match, like `a = 5`.

Lesson: **test every branch.** A bug can hide in the branch I never ran, like testing a santri only on the surahs that are already strong.

## javascript.info 2.15 Functions (first half)

I read Function Declaration, Local variables, Outer variables, Parameters, Default values and Returning a value.

### Outer variables

I thought I needed a "label" to use an outer variable inside a function, like in Python. The word I was looking for is `global`, and a label is something else (a name for a loop, for `break`/`continue`).

```
Python       a function can READ an outer variable freely;
             to CHANGE it, it needs global
JavaScript   no keyword: a function can read AND change an outer variable directly;
             let inside the function makes a NEW local variable with the same name
             (it hides the outer one, called shadowing)
```

### Parameter vs argument

```
parameter   the name in the function declaration     function showMessage(from, text)
argument    the value given when calling it           showMessage('Ann', 'Hello')
```

Each argument goes to its respective (masing-masing pasangannya) parameter, in order.

### Default values

```
function showMessage(from, text = "no text given")

showMessage("Ann")              text is missing -> undefined -> the default is used
showMessage("Ann", undefined)   the default is used too
showMessage("Ann", null)        null is a value -> NO default, text is null
```

The default expression only runs when the value is missing. If I pass a value, it is never calculated.

### Returning a value

`return` gives a value back to the place that called the function, and stops the function there. This is the same lesson as CS50P: printing is not returning.

## Kosakata

New words I asked about today, all in `kosakata.md`:

```
put (something) straight   meluruskan, merapikan supaya jelas   to put these terms straight (2.15)
aforementioned             yang disebutkan sebelumnya           found in 2.15 Functions
```

## Yang mau dicoba (things to try)

```
javascript.info 2.15 Functions, second half   from "Naming a function", then the 4 tasks
                                              https://javascript.info/function-basics#function-naming
2.14 task 2                                   check the fix: console.log(a) in case 1,
                                              then run a = 1 and a = 5
find functions in TahfidzFlow                 after 2.15: read only, look at one function,
                                              its parameters and what it returns
primes, postfix, continue before the step     next spaced day Mon 5 Jan, then 12 Jan
write the guess before running                every experiment
test every branch                             every case, every if, and the "no match" case
murojaah CS50P #16                            Sun 3 Jan 05.20, camelCase suggested
side lesson: bits                             why 53 bits, short, after part 2 (0.1 + 0.2 is in 5.2)
D:\azkacoding                                 empty, delete it yourself in File Explorer
Amanah Cash folder                            still at D:\amanah-cash, no workspace yet
quotes, $, flags until they stick             in every quiz and pemanasan
MDN "How the web works"                       suggestion: after part 2, before part 4
check Neon Compute numbers                    once a month
```
