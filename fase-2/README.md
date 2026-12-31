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

Updated at every tutup sesi. Last: 31 December 2026, after Hari 18 (closed on 1 Jan).

```
last quiz             #50, 17/17, nothing wrong.
                      tail -n +8 and $( ) quotes: repeats DONE (last time)
                      xargs without -r: confirmed
next quiz             #51, turn of Week 1 and Week 6
                      mix: ~10 phase 2 + ~4 CS50P, no vocabulary
vocabulary quiz       Fri 1 Jan, after the main quiz: 11 words due (the 10 new ones from
                      Hari 15 + occupy); the rule takes 10, the 11th moves to 2 Jan.
                      Result 31 Dec: 9/10, wrong: occupy. 3 Jan now has 18 due
must repeat           in #51, a NEW form (last time):
                      typeof "5" + 1 -> "string1" vs typeof ("5" + 1)
                      mean = sum / count (statistics.mean)
                      Azka's request, in EVERY quiz/pemanasan/practice until it sticks:
                      double quotes (alive: $VAR, $(cmd)) vs single quotes (frozen)
                      vs no quotes (patterns *-pooler*, tahfidzflow-*.dump)
                      flag meanings: set -e -u, pg_dump -Fc -d -f, ls -lh, ls -1r, tail -n +8,
                      xargs -r, rm -v, rm -f, --, mkdir -p
                      2>&1 not 2&>1 (exit 127)
                      Azka's request 31 Dec: ALL of Hari 18's misses go into quiz #51 AND
                      pemanasan so they stick:
                      1. quotes inside a JS string: "What is the "official" name" ->
                         SyntaxError; outer single quotes fix it
                      2. ternary is for choosing a VALUE: let result = cond ? 'A' : 'B';
                         not for running alert (side effects); if..else when asked
                      3. login == ' ' (space) vs ''; false == ' ' -> true (0 == 0)
                      4. variables without let = implicit global; always let/const
                      5. confirm -> true/false, prompt -> text, ESC -> null (not '')
                      6. alert/console.log RETURN undefined (falsy):
                         alert(alert(1) || 2 || alert(3)) -> shows 1 then 2
                         alert(alert(1) && alert(2)) -> shows 1 then undefined
                      7. between 14 and 90 needs && (|| is always true)
                      8. ! precedence: !age >= 14 is wrong -> !(age >= 14 && age <= 90);
                         Python not is LOWER than comparisons, JS ! is HIGHER
                      9. outside without !: age < 14 || age > 90 (&& is never true)
                      10. nested if: the password check goes INSIDE the Admin branch
                      also: NaN is a NUMBER (typeof NaN "number"), still vague 31 Dec
                      new quiz material from Hari 18 (2.10, 2.11):
                      if ("0") runs ("0" truthy); ternary = 3 operands
                      chained ternary cond1 ? a : cond2 ? b : c
                      "" || 0 || null -> null (last operand); 0 || "0" || 5 -> "0"
                      && returns the first falsy, || the first truthy, original value
                      !! = Boolean(x); the first ! already converts
                      && before ||: null || 2 && 3 || 4 -> 3
                      prompt/alert don't exist in node (ReferenceError)
                      still from Hari 17 (2.7 to 2.9), mix in when there is room:
                      "6" / "2" -> 3, "6" + "2" -> "62", "6" - "2" -> 4 (Python TypeError)
                      Number("") 0, Number("123z") NaN, Number(null) 0, Number(undefined) NaN
                      "30" === 30 false (dropdown and prompt always give strings)
                      % = remainder, ** power; postfix counter++ old value, ++counter new
                      '01' == 1 true vs '01' === 1 false; undefined > 0 false
pemanasan next        Azka's request: Hari 18's misses first (pick 5 of the 10 above):
                      fix the quotes in prompt("What is the "official" name...") and say why
                      guess alert(alert(1) || 2 || alert(3)) and alert(alert(1) && alert(2)),
                      then check with console.log in node
                      write "outside 14..90" two ways (with ! and brackets, without !)
                      prompt + ESC gives what? and false == ' ' gives what, why?
                      rewrite (a + b < 4) ? result = 'Below' : result = 'Over' the right way
                      plus NaN is a number: say it plainly with typeof
                      habit: write the guess BEFORE running every experiment
roadmap position      step 1 JavaScript and how the web works IN PROGRESS (since 25 Dec):
                      javascript.info Part 1, rules in How I learn JavaScript.
                      2.1 DONE 27 Dec. 2.2 to 2.4 DONE 28 Dec. 2.5, 2.6 DONE 29 Dec.
                      2.7, 2.8, 2.9 DONE 30 Dec. 2.10, 2.11 DONE 31 Dec (all tasks,
                      in the Chrome console; several fixed after review, see javascript.md).
                      Parked: short side lesson on bits (why 53), after part 2
continue from         javascript.info 2.12 Nullish coalescing operator '??' with the tasks
                      https://javascript.info/nullish-coalescing-operator
                      then 2.13 Loops: while and for https://javascript.info/while-for
murojaah fase 2       #1 DONE 27 Dec: backup.sh from a blank screen (fase-2/murojaah.md).
                      DECIDED 31 Dec: Saturday 05.20 alternates JavaScript and bash.
                      Next: #2, Sat 2 Jan 05.20 = JavaScript (rewrite 2 passed tasks from a
                      blank screen + guess-first conversion/comparison table, checked with
                      node, only in ~/belajar-js). #3 Sat 9 Jan = bash
murojaah CS50P        #15 DONE 27 Dec: Felipe's Taqueria (cs50p/murojaah.md).
                      Next: #16, Sun 3 Jan 05.20, suggested camelCase (Pset 2)
```
