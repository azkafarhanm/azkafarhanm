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
12. **Links when I move on:** every time I move to the next chapter, material or task, Claude gives the direct link (for example the javascript.info chapter URL), so I can tap it straight away. Azka's request, 31 Dec 2026.
13. **Where these rules live:** this section, read by buka-sesi every morning.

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
murojaah.md                  murojaah fase 2, every Saturday 05.20 (JavaScript and bash in turn)
kosakata.md                  new English words and their review schedule
```

One file per topic, split by Hari. New files come in roadmap order.

## Weekly murojaah

```
Saturday 05.20   murojaah fase 2, JavaScript and bash in turn         fase-2/murojaah.md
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

Updated at every tutup sesi. Last: 2 January 2027, after Hari 20.

```
last quiz             #52, 13/18. Wrong: 1 (' ' == 0 true, ' ' == '' false, ' '.length 1),
                      7 (console.log(console.log('a') ?? 'b') -> a then b),
                      9 (let i = 5; for (i = 0; i < 3; i++) -> i is 3, ONE variable),
                      10 (+prompt + if (!value) break: 7 goes on; 0, empty OK, Cancel break),
                      11 (if (k % 2) -> 1 3 5, truthy remainder).
                      Right: prompt/confirm and NaN repeats (1st of 2), spaced items a, b, c
next quiz             #53, turn of Week 3 and Week 8
                      mix: ~10 phase 2 + ~4 CS50P, no vocabulary
vocabulary quiz       Sun 3 Jan, after the main quiz: 27 words due; the rule takes 10 (the
                      most overdue first: widespread and the 8 at "3 hari" that moved from
                      2 Jan, then the 28 Dec/31 Dec ones), the rest move on.
                      Result 2 Jan: 10/10 (see kosakata.md)
must repeat           in #53 AND #54, a NEW form each time:
                      1. ' ' (one space) vs '': ' ' == 0 true, ' ' == '' false, length 1
                         (wrong twice now: #51 and #52)
                      2. console.log(...) inside ?? or ||: the inner print happens first,
                         it gives undefined
                      3. for (i = 0; ...) without let reuses the outer i (ends at 3);
                         for (let j ...) -> j not defined after the loop
                      4. if (!value) break with +prompt: which inputs stop it
                      5. if (k % 2): truthy remainder, odd numbers pass
                      6. murojaah table misses: true + false -> 1; undefined == 0 -> false
                         (undefined only == null); false == " " -> true
                      in #53 only (last time): prompt ESC null / OK empty '' / confirm
                      Cancel false; typeof NaN "number", NaN === NaN false
                      Azka's request, in EVERY quiz/pemanasan/practice until it sticks:
                      double quotes (alive: $VAR, $(cmd)) vs single quotes (frozen)
                      vs no quotes (patterns *-pooler*, tahfidzflow-*.dump)
                      flag meanings: set -e -u, pg_dump -Fc -d -f, ls -lh, ls -1r, tail -n +8,
                      xargs -r, rm -v, rm -f, --, mkdir -p
                      2>&1 not 2&>1
spaced items          2 Jan ALL RIGHT (murojaah #2 + quiz #52 no. 4, 5, 6).
                      Next days: Mon 5 Jan, then 12 Jan; wrong = back to the next day:
                      a. primes: nested loop, let j = 2 resets each time, j < i, a failed
                         if does NOT log, continue cek, console.log(i) AFTER the inner loop
                      b. while (i++ < 5) prints 1..5 vs while (++i < 5) prints 1..4
                      c. while: continue before number++ = infinite loop
new quiz material     from Hari 20 (2.14, 2.15 first half):
                      switch uses === ("3" does not match case 3); without break it falls
                      through into the next cases; grouped cases (case 2: case 3:)
                      test every branch: 2.14 task 2 had console.log(b) in case 1, hidden
                      because only a = 0 and a = 2 were run
                      outer variables: JS function reads AND changes an outer variable with
                      no keyword; let inside = new local variable (shadowing); Python needs
                      global to change one; a label is NOT that (label = loop name)
                      parameter (name in the declaration) vs argument (value in the call)
                      default values: missing or undefined -> default; null -> no default;
                      the default expression runs only when the value is missing
                      return gives a value back and stops the function (print != return)
                      left from Hari 19: ?? mixed with || or && without brackets ->
                      SyntaxError; 7 % 4 = 3; do..while runs at least once; break outer
pemanasan next        (skipped on 2 Jan, covered by murojaah #2)
                      1. trace: a switch without break, which lines run for a = 2?
                      2. " " == 0, " " == "", undefined == 0, null == undefined, say why
                      3. function with a default: showMessage("Ann", null) vs
                         showMessage("Ann") vs showMessage("Ann", undefined)
                      4. let inside a function vs changing the outer variable: what is the
                         outer value after the call?
                      habit: write the guess BEFORE running every experiment
roadmap position      step 1 JavaScript and how the web works IN PROGRESS (since 25 Dec):
                      javascript.info Part 1, rules in How I learn JavaScript.
                      2.1 to 2.13 DONE (27 Dec to 1 Jan).
                      2.14 DONE 2 Jan (task 1 right; task 2: fix console.log(b) in case 1
                      to console.log(a), then test a = 1 and a = 5).
                      2.15 Functions: read up to and including "Returning a value" on 2 Jan.
                      After 2.15, look at one function in TahfidzFlow (read only).
                      Parked: short side lesson on bits (why 53), after part 2
continue from         javascript.info 2.15 Functions, from "Naming a function", then the 4 tasks
                      https://javascript.info/function-basics#function-naming
murojaah fase 2       #2 DONE 2 Jan (JavaScript): parts 1-4 right (primes from blank, postfix
                      guess, official name, evens), guess table 9/12 (fase-2/murojaah.md).
                      Saturday 05.20 alternates JavaScript and bash.
                      Next: #3, Sat 9 Jan 05.20 = bash, one procedure from "Prosedur yang
                      siap dimurojaah"
murojaah CS50P        #15 DONE 27 Dec: Felipe's Taqueria (cs50p/murojaah.md).
                      Next: #16, Sun 3 Jan 05.20, suggested camelCase (Pset 2)
```
