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

Updated at every tutup sesi. Last: 1 January 2027, after Hari 19.

```
last quiz             #51, 16/19. Wrong: 3 (false == ' ', '' == ' ', 0 == ' '),
                      5 (confirm Cancel, prompt ESC), 11 (typeof NaN, NaN === NaN).
                      typeof (1 + "1") and the mean: repeats DONE (last time).
                      Hari 18 misses 1, 2, 4, 6 to 10: right
next quiz             #52, turn of Week 2 and Week 7
                      mix: ~10 phase 2 + ~4 CS50P, no vocabulary
vocabulary quiz       Sat 2 Jan, after the main quiz: 19 words due (odd, 8 at "3 hari",
                      6 at "7 hari", 4 at "besok"); the rule takes 10, the rest move on.
                      Result 1 Jan: 10/10, all 10 moved up to "3 hari" (next 4 Jan)
must repeat           in #52 AND #53, a NEW form each time:
                      1. false == ' ' true, '' == ' ' false (string vs string, no
                         conversion), 0 == ' ' true; ' ' is one space, NOT empty
                      2. confirm Cancel -> false, prompt ESC -> null, prompt OK empty -> ''
                      3. typeof NaN "number", NaN === NaN false
                      Azka's request, in EVERY quiz/pemanasan/practice until it sticks:
                      double quotes (alive: $VAR, $(cmd)) vs single quotes (frozen)
                      vs no quotes (patterns *-pooler*, tahfidzflow-*.dump)
                      flag meanings: set -e -u, pg_dump -Fc -d -f, ls -lh, ls -1r, tail -n +8,
                      xargs -r, rm -v, rm -f, --, mkdir -p
                      2>&1 not 2&>1 (exit 127)
spaced items          Azka's plan 1 Jan (the 3 hardest parts of 2.13), trace-style questions
                      in pemanasan AND the quiz. Days: 2 Jan (with murojaah #2), 5 Jan,
                      12 Jan; wrong = back to the next day:
                      a. primes: nested loop, let j = 2 resets each time, j < i, a failed
                         if does NOT log (the inner loop goes on), continue cek (label on
                         the outer loop), console.log(i) AFTER the inner loop.
                         "at i = 9, which j stops it?" (j = 3)
                      b. while (i++ < 5) prints 1..5 (compare OLD value, log sees NEW)
                         vs while (++i < 5) prints 1..4
                      c. while: continue before number++ = infinite loop ("does this loop
                         stop?"); put the step before continue (for does it by itself)
new quiz material     from Hari 19 (2.12, 2.13):
                      console.log(console.log(1) || 2) -> prints 1, then 2 (the inner print
                      happens first; pemanasan miss)
                      0 ?? 5 -> 0 vs 0 || 5 -> 5; null ?? undefined -> undefined (no else,
                      the last value); a ?? b ?? c short-circuits
                      ?? mixed with || or && without brackets -> SyntaxError
                      for header order vs run order (begin once; condition, body, step)
                      let i outside + for (i = 0; ...) = ONE variable, i is 3 after;
                      for (let j ...) -> j not defined after (ReferenceError);
                      Python loop var survives (range(3) -> 2)
                      if (!value) break with value 5 -> no break; '', Cancel, NaN, 0 -> break
                      if (i % 2) = truthy remainder (odd numbers)
                      no break/continue inside ? : (expression vs statement)
                      break outer stops BOTH loops; break label only inside its block
                      odd is NOT prime (9 = 3 x 3, 2 is even and prime)
                      7 % 4 = 3 (remainder, not the 1.75 decimal)
                      do..while runs at least once; for(;;) = endless, stopped by break
                      missing } -> SyntaxError: Unexpected end of input
                      comment without // -> SyntaxError: Unexpected identifier
                      still from Hari 18, mix in when there is room:
                      quotes inside a JS string; ternary for a VALUE; variables without let;
                      && returns the first falsy, || the first truthy; ! precedence
                      (!age >= 14 wrong); between = &&, outside = || or !( && )
pemanasan next        the 3 spaced items first (a, b, c above), as traces, then:
                      console.log(console.log(1) || 2) output, said aloud step by step
                      '' == ' ' and false == ' ', say why
                      null ?? undefined ?? "tamu" and 0 ?? 5 vs 0 || 5, guess then node
                      habit: write the guess BEFORE running every experiment
roadmap position      step 1 JavaScript and how the web works IN PROGRESS (since 25 Dec):
                      javascript.info Part 1, rules in How I learn JavaScript.
                      2.1 DONE 27 Dec. 2.2 to 2.4 DONE 28 Dec. 2.5, 2.6 DONE 29 Dec.
                      2.7, 2.8, 2.9 DONE 30 Dec. 2.10, 2.11 DONE 31 Dec.
                      2.12 DONE 1 Jan (no tasks, self-check in node). 2.13 DONE 1 Jan
                      (all 7 tasks; task 7 with a skeleton, rewritten from a blank file
                      the same day: RIGHT).
                      Parked: short side lesson on bits (why 53), after part 2
continue from         javascript.info 2.14 The "switch" statement with the tasks
                      https://javascript.info/switch
murojaah fase 2       #1 DONE 27 Dec: backup.sh from a blank screen (fase-2/murojaah.md).
                      Saturday 05.20 alternates JavaScript and bash.
                      Next: #2, Sat 2 Jan 05.20 = JavaScript, only in ~/belajar-js:
                      primes from a blank file (n = 10 and n = 20), guess while (i++ < 5)
                      vs while (++i < 5) then node, rewrite 2 passed tasks, guess-first
                      conversion/comparison table checked with node. #3 Sat 9 Jan = bash
murojaah CS50P        #15 DONE 27 Dec: Felipe's Taqueria (cs50p/murojaah.md).
                      Next: #16, Sun 3 Jan 05.20, suggested camelCase (Pset 2)
```
