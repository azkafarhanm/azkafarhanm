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

Updated at every tutup sesi. Last: 30 December 2026, after Hari 17.

```
last quiz             #49, 14/16, wrong: 10 and 13.
                      10: typeof 1 + 2 -> "number2" (typeof runs first on 1, then
                          "number" + 2 joins); typeof (1 + 2) -> "number"
                      13: statistics.mean([100, 90, 80]) -> 90 (sum / count; never above the
                          biggest, never below the smallest). Old Week 4 miss came back
                      right: tail -n 8 (8 deleted), single quotes for literal $(date), * inside
                      quotes, mkdir -p, HEAD~2 (HEAD repeats DONE), typeof NaN, "abc" * 2,
                      1 / 0 and NaN + 1, typeof null, prompt emptied OK -> "", backticks
                      for ${ }, __name__ when imported, set {"Ali","ali","Ali"} -> 2, {} = dict
next quiz             #50, turn of Week 0 and Week 5
                      mix: ~10 phase 2 + ~4 CS50P, no vocabulary
vocabulary quiz       Thu 31 Dec, after the main quiz: 10 words due (see kosakata.md Jadwal).
                      Result 30 Dec: 10/10. Note: 2 Jan has 18 due (most overdue first)
must repeat           in #50 and #51, a NEW form:
                      typeof 1 + 2 vs typeof (1 + 2)
                      mean = sum / count (statistics.mean, a list of 3 or 4 numbers)
                      last time in #50:
                      tail -n +8 (from line 8) vs tail -n 8 (last 8)
                      quotes with $( ): "..." alive vs '...' frozen
                      xargs without -r (finally right in pemanasan 30 Dec, confirm once)
                      Azka's request, in EVERY quiz/pemanasan/practice until it sticks:
                      double quotes (alive: $VAR, $(cmd)) vs single quotes (frozen)
                      vs no quotes (patterns *-pooler*, tahfidzflow-*.dump)
                      flag meanings: set -e -u, pg_dump -Fc -d -f, ls -lh, ls -1r, tail -n +8,
                      xargs -r, rm -v, rm -f, --, mkdir -p
                      2>&1 not 2&>1 (exit 127)
                      Azka's request 30 Dec: today's wrong and forgotten points go into the
                      next quiz AND pemanasan so they stick:
                      2.8 type conversions: true + false -> 1 (booleans become 1 and 0);
                      "  -9  " + 5 -> "  -9  5" (+ with a string JOINS, spaces stay);
                      "  -9  " - 5 -> -14 (minus converts, spaces dropped)
                      2.9: "2" > "12" -> true (string vs string = dictionary order, "2" > "1");
                      null === +"\n0\n" -> false (=== never converts; null vs number)
                      NaN is a NUMBER (typeof NaN "number"), a failed math result, not "empty"
                      undefined = declared, no value yet; never declared -> ReferenceError
                      new quiz material from Hari 17 (javascript.info 2.7 to 2.9):
                      "6" / "2" -> 3, "6" + "2" -> "62", "6" - "2" -> 4 (Python TypeError)
                      Boolean("0") true, Boolean("") false, Boolean(" ") true; Python same
                      Number("") 0, Number("123z") NaN, Number(null) 0, Number(undefined) NaN
                      ternary roles: cond ? value-if-TRUE : value-if-FALSE
                      (JuzFilteredSurahInput.tsx line 206: value === "all" ? "all" : Number(value))
                      "30" === 30 false (dropdown and prompt always give strings)
                      Number is a function (brackets), typeof is an operator
                      precedence: 2 + 3 * 4 -> 14; unary + higher than binary +;
                      +apples + +oranges -> 5 vs apples + oranges -> "23"
                      % = remainder (5 % 2 -> 1), not percent; 16 ** 0.5 -> 4, 8 ** (1/3) -> 2
                      assignment returns a value in JS; Python needs the walrus :=
                      postfix counter++ gives OLD value, prefix ++counter gives NEW
                      binary: 101 = 5, 011 = 3, 5 & 6 -> 4
                      "a" > "A" true, "Bee" > "Be" true, "Bob" > "Alexander" true
                      '01' == 1 true vs '01' === 1 false; 0 == "0" true but Boolean differs
                      null == 0 false vs null >= 0 true; null == undefined true;
                      undefined > 0 false (NaN)
pemanasan next        Azka's request: today's wrong and forgotten points first
                      true + false and "  -9  " + 5: what comes out and why (guess first,
                      then node -e)
                      "2" > "12" and null === +"\n0\n": why each is true/false
                      NaN is a number: say it in my own words, with typeof
                      undefined vs never declared (let x; vs y)
                      new from Hari 17:
                      when JS converts by itself, and why + is the exception
                      the ternary in JuzFilteredSurahInput.tsx line 206, read it aloud
                      in plain words (which part runs when)
                      null == 0 false but null >= 0 true: why the two rules differ
                      postfix vs prefix: which gives the old value
                      habit: write the guess BEFORE running every experiment (good on 30 Dec)
roadmap position      step 1 JavaScript and how the web works IN PROGRESS (since 25 Dec):
                      javascript.info Part 1, rules in How I learn JavaScript.
                      2.1 DONE 27 Dec. 2.2 to 2.4 DONE 28 Dec. 2.5, 2.6 DONE 29 Dec.
                      2.7, 2.8, 2.9 DONE 30 Dec (2.7 has no tasks; 2.8 all tasks, type
                      conversions first try 12/14; 2.9 task first try 5/7, both fixed).
                      Parked: short side lesson on bits (why 53), after part 2
continue from         javascript.info 2.10 Conditional branching: if, '?' with the tasks
                      (it explains the ternary from today), then 2.11 Logical operators
murojaah fase 2       #1 DONE 27 Dec: backup.sh from a blank screen (fase-2/murojaah.md).
                      Next: #2, Sat 2 Jan 05.20. Azka asked 30 Dec for a murojaah system for
                      the JavaScript material too: decide it at the next session (candidates
                      in fase-2/murojaah.md "JavaScript material to murojaah")
murojaah CS50P        #15 DONE 27 Dec: Felipe's Taqueria (cs50p/murojaah.md).
                      Next: #16, Sun 3 Jan 05.20, suggested camelCase (Pset 2)
```
