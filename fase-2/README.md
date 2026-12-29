# Fase 2

I finished CS50P on 12 December 2026 (the archive is in the [`cs50p`](../cs50p) folder). This folder holds my notes for phase 2 of my roadmap.

Notes before 27 Dec 2026 are in Indonesian.

The bridge from CS50P to here is in [`cs50p/setelah-sertifikat.md`](../cs50p/setelah-sertifikat.md), Hari (day) 1 to 4. The notes in this folder continue that count from Hari 5.

## Roadmap fase 2

Target: months 5 to 7. I practice on `aplikasi-apotik` and TahfidzFlow.

```
0. secure TahfidzFlow        backup, error log, rollback, sslmode     DONE 24 Dec 2026
   impact note               number of teachers, students, used since DONE 23 Dec 2026
1. JavaScript and how the web works                                  IN PROGRESS since 25 Dec 2026
2. Git in the terminal
3. TypeScript and SQL
4. React and Next.js
```

The sign that I pass is one sentence: *I can trace one TahfidzFlow flow from the page to the database.*

My rule: one main path per phase, no new course before the current one is finished.

## How I learn JavaScript

Agreed on 25 Dec 2026, for step 1 of the roadmap.

```
main path            javascript.info Part 1: part 2 Fundamentals (including ?? and arrow functions),
                     4 Objects, 5 Data types, 10 Error handling, 11 Promises async/await, 13 Modules
how the web works    one MDN article "How the web works" (suggestion: after part 2, before part 4)
where I practice     node in Ubuntu, folder ~/belajar-js
freeCodeCamp         later, only if I need a certificate
```

The rules:

1. **When I'm stuck:** Claude acts like the Duck. It only gives step-by-step hints (a guiding question, then the name of the concept or the chapter part, then a small example that is different from the task), with no answer code.
2. **How long I try alone:** a word I don't understand, search MDN for 5 minutes, then I may ask. The meaning of a task can be discussed right away. Syntax or errors, 30 minutes alone first. A stuck flow, write the steps as comments, then bring them after 30 minutes.
3. **The "solution" button:** I open it only after my own code runs in node, to compare. If I have to open it because I'm stuck, I redo that task from a blank screen the next day.
4. **Comments before code:** not required. I write comments first if I hesitate for more than a minute or two, or if the task has more than 3 steps. Required only when I'm stuck and bring it to Claude. The test: after the code runs, I must be able to explain every line.
5. **Copilot in ~/belajar-js:** turned off, like during murojaah. VS Code's built-in autocomplete (IntelliSense) is still allowed.
6. **After practice:** I send the working code to Claude to discuss, and the wrong parts go into the next quiz.
7. **Order of one session:** quiz, vocabulary quiz, pemanasan, read one sub-chapter, retype its examples in node without copy paste, do the tasks, find the same concept in the TahfidzFlow code (just reading), then tutup sesi. For the TahfidzFlow step, Claude picks one small file with the exact lines (5 to 15 lines). My job is to say which line uses today's concept and what it does. If there is no example (for example alert), this step is skipped.
8. **Target per session:** a normal day 2 sub-chapters with all their tasks, a busy day at least 1 sub-chapter. If I go past the target, I report it.
9. **Which tasks:** all of them.
10. **Recording help:** one line per task where I used a hint or the solution button, for example "2.3 no.2: hint level 2". That task is redone the next day and goes into the quiz.
11. **New English words:** written in [`kosakata.md`](kosakata.md) with the meaning and an example sentence from where I found it, then reviewed through the vocabulary quiz with spaced repetition (rules below).
12. **Where these rules live:** this section, read by buka-sesi every morning.

### Vocabulary quiz (spaced repetition)

Agreed on 25 Dec 2026, started 26 Dec. The main quiz has no vocabulary questions anymore.

```
review schedule  tomorrow, then 3 days, 7 days, 14 days
wrong            back to "tomorrow" (besok)
right at 14 days counted as memorized, shows up rarely (about once a month)
the quiz         multiple choice, about 10 questions (about 5 minutes), after the main quiz
question types   mixed: the meaning of an English word, and picking the right word in a sentence
which words      words due today or overdue, the most overdue first;
                 more than 10 move to tomorrow, fewer than 10 makes a shorter quiz
```

The word list and its schedule are in [`kosakata.md`](kosakata.md), updated at tutup sesi.

## What is in this folder

```
pengamanan-tahfidzflow.md    backup, restore, error log, rollback, sslmode
javascript.md                step 1: JavaScript and how the web works (since Hari 12)
murojaah.md                  murojaah fase 2, every Saturday 05.20
kosakata.md                  new English words and their review schedule
```

One file per topic, split by Hari. New files come in roadmap order.

## Weekly murojaah

```
Saturday 05.20   murojaah fase 2, one procedure from a blank screen   fase-2/murojaah.md
Sunday 05.20     murojaah CS50P, one old problem from a blank screen  cs50p/murojaah.md
```

Both with no notes, no AI, Copilot off, documentation allowed. The daily one (after the quiz) is called pemanasan (warm-up), not murojaah.

## Daily quiz

About 14 multiple-choice questions:

```
~10 questions   phase 2 material I just learned
~4 questions    old CS50P, the two weeks whose turn it is
```

Vocabulary is no longer in this quiz. Since 26 Dec there is a separate vocabulary quiz after it (see How I learn JavaScript).

Turns of old CS50P weeks, rotating since Quiz #38:

```
#38   Week 3 and Week 8
#39   Week 4 and Week 9
#40   Week 0 and Week 5
#41   Week 1 and Week 6
#42   Week 2 and Week 7
#43   back to Week 3 and Week 8, and so on
```

A wrong question comes back in the next two quizzes in a different form.

## Posisi terakhir (last position)

Updated at every tutup sesi. Last: 29 December 2026, after Hari 16.

```
last quiz             #48, 12/14, wrong: 3 and 6.
                      3: tail -n +8 on 9 dumps (ls -1r, newest on top) -> only lines 8 and 9 go to
                         rm = the 2 OLDEST dumps (seq 9 | sort -r | tail -n +8 -> 2 1)
                      6: echo "Hari $(date +%Y)" -> Hari 2026 (alive);
                         echo 'Hari $(date +%Y)' -> Hari $(date +%Y) (frozen)
                      repeats RIGHT and DONE: type hints (gandakan("ab") with teks: int -> abab),
                      >> makes a new FILE when the folder exists
                      also right: HEAD = newest, HEAD~1, 2&>1 exit 127, semicolon trap, x = 5 without
                      "use strict" -> 5, const 30 then TypeError, UPPERCASE const, int(" 5 ") -> 5,
                      print object without __str__, setter runs inside __init__
next quiz             #49, turn of Week 4 and Week 9
                      mix: ~10 phase 2 + ~4 CS50P, no vocabulary
vocabulary quiz       Wed 30 Dec, after the main quiz: 10 words due (see kosakata.md Jadwal).
                      Result 29 Dec: 10/10 (all 10 moved to "7 hari")
must repeat           in #49 and #50, a NEW form:
                      tail -n +8 (from line 8) vs tail -n 8 (last 8), how many dumps get deleted
                      quotes with $( ): "..." alive vs '...' frozen
                      last time in #49:
                      git HEAD = the NEWEST commit, HEAD~1 = one step back (right in #48)
                      Azka's request, in EVERY quiz/pemanasan/practice until it sticks:
                      double quotes (alive: $VAR, $(cmd)) vs single quotes (frozen: date '+%Y ...')
                      vs no quotes (patterns *-pooler*, tahfidzflow-*.dump)
                      "$FILE" not $"FILE"; $(date +%Y-%m-%d) not $("date ...")
                      flag meanings: set -e -u, pg_dump -Fc -d -f, ls -lh, ls -1r, tail -n +8,
                      xargs -r, rm -v, rm -f, --, mkdir -p
                      2>&1 not 2&>1 (exec: 2: not found, exit 127)
                      new quiz material from Hari 16 (javascript.info 2.5 and 2.6):
                      NaN is a NUMBER (typeof NaN "number"), NOT Python None; "abc" * 2 -> NaN
                      (Python "abcabc"); 1 / 0 -> Infinity (Python ZeroDivisionError);
                      NaN + 1 -> NaN (propagates); Number.MAX_SAFE_INTEGER 9007199254740991,
                      bigger -> BigInt with n; typeof null -> "object" (old bug);
                      typeof alert -> "function"; typeof 1 + 2 -> "number2", typeof (1 + 2)
                      -> "number"; `hello ${1}` -> hello 1, `hello ${"name"}` -> hello name;
                      Map.get(missing key) -> undefined, ?? null -> null;
                      prompt: OK untouched -> default, emptied + OK -> "", Cancel/Esc -> null
                      (NOT 0), typed -> always a string; confirm -> true/false
pemanasan next        new from Hari 16 (javascript.info 2.5 and 2.6):
                      NaN vs None vs null vs undefined, in my own words
                      why math in JS never crashes (at worst NaN), and NaN propagates
                      null ("checked, really empty") vs undefined ("nothing put here yet")
                      typeof 1 + 2 -> "number2": why (typeof is an operator, runs first)
                      TahfidzFlow fill-derived-summative.ts lines 238/241: what ?? null and
                      === null do there
                      prompt results: what Cancel gives, what an emptied OK gives; why alert,
                      prompt, confirm do not work in node; what "modal" means
                      still from today's pemanasan:
                      xargs without -r (5th time half): rm DOES run with an empty list ->
                      missing operand -> 123 -> set -e stops. The dump is FINE, only "selesai"
                      is missing. With -r, rm does not run (exit 0)
                      why the "use strict" error is GOOD: a mistyped name stops at once,
                      without it the typo silently becomes a new variable (like set -u)
                      habit: write the guess BEFORE running every experiment
roadmap position      step 1 JavaScript and how the web works IN PROGRESS (since 25 Dec):
                      javascript.info Part 1, rules in How I learn JavaScript.
                      2.1 DONE 27 Dec. 2.2, 2.3, 2.4 DONE 28 Dec (2.4 task 2 with let and
                      "use strict" fixed 29 Dec). 2.5, 2.6 DONE 29 Dec (all tasks, no help).
                      Parked: short side lesson on bits (why 53), after part 2
continue from         javascript.info 2.7 Type Conversions with the tasks (then 2.8 Basic
                      operators if time)
murojaah fase 2       #1 DONE 27 Dec: backup.sh from a blank screen, passed (fase-2/murojaah.md).
                      Next: #2, Sat 2 Jan 05.20
murojaah CS50P        #15 DONE 27 Dec: Felipe's Taqueria (cs50p/murojaah.md).
                      Next: #16, Sun 3 Jan 05.20, suggested camelCase (Pset 2)
```
