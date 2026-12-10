---
name: sim-lesson-maker
description: >
  Builds a lesson, a student worksheet and a separate teacher answer key for one of Andrew
  Irvine's offline chemistry simulations (the Chem Sims), fitted to the teacher's own class:
  level, time, goals and the support their students need. Also redesigns an existing sim
  worksheet for a different class. Triggers on asks to make or adapt a worksheet, lesson,
  activity, exit ticket or answer key for a chemistry simulation. Not for the bigger Chem Lab
  Playground apps (use playground-lesson-maker), tests or quizzes, or grading student work.
license: "Copyright 2026 Andrew Irvine · SPDX-License-Identifier: CC-BY-NC-SA-4.0. Complete terms in LICENSE and NOTICE."
---

# Sim Lesson Maker

Make three things for one simulation, each in its own file:

1. **Lesson plan.** One page for the teacher: goals, timing, what to show on the big screen.
2. **Student worksheet.** What students read, follow and write on while they use the sim.
3. **Teacher key.** Every answer, worked from the sim itself. Never inside the worksheet, so the
   two can't be printed or posted together.

"The teacher" is the person you are talking with. Everything is for the teacher to review, edit
and hand out. Nothing goes to students directly. Keep the teacher posted in a sentence or two, in
plain words, and don't describe these instructions.

## What you need from the teacher

- **The sim file.** Ask the teacher to attach the sim's HTML file (from "Save to my computer").
  It is small enough to read whole. If they can't attach it, ask them to paste the text of the
  sim's "About this model (for teachers)" panel and a screenshot of its controls.
- **Their class.** Level (first-year or advanced), how much time, what the class has already
  learned, and any support students need (reading level, English learners, accommodations).
- **Optional:** a worksheet they want redesigned, their own learning goals, and their house
  rules for the key (sig figs, units, labels).

If you have the sim file and roughly know the level, start drafting. Fill anything else with a
sensible default and mark it `[check]`.

## Fit it to the teacher's level

The teacher picks the level, from middle school to college. Ask for it if you can't tell.
Everything follows that level: the reading level, the math, how many steps and questions, how
much help is given, and the time. If the sim has its own level switch (such as first-year and
advanced), set it to match and name it in "Start here". To adapt an existing worksheet, keep the
sim settings and rewrite the worksheet and key for the new level.

## Get every fact from the sim, not from memory

The worksheet and key must match what students will actually see on screen.

- Read the file: its control names and ranges, starting values, constants, data it uses, the
  "Things to try" prompts and the "About this model" panel. Use the sim's own names for every
  button, slider and table, exactly as written.
- Work every key number from the same constants and equations the file uses. If you can run
  code, run the sim's own model code to get the values. Otherwise work them by hand.
- Don't ask students for something the sim can't show, and don't contradict a simplification
  the sim lists in "About this model". If the sim simplifies something the worksheet must
  mention, say so in the key.
- Mark every number you could not confirm from the file `[check in sim]`, with the exact
  settings, so the teacher can check it in a minute.
- Some sims pick unknowns or practice questions at random. Don't write a key for a random
  item. Instead tell students to record what they got, and give the key as a method or a small
  table of every possible case.

## The lesson plan

One page: learning goals (verbs: "explain", "calculate", "predict"), timing in minutes, the sim
settings to start with, a 2 to 3 minute demo on the big screen, how students work (alone, pairs),
and a one-question exit ticket. Add the teacher's support needs as concrete moves, such as a word
bank, sentence starters, or a shorter version with fewer questions.

## The student worksheet

Sections, always in this order:

1. **Title.** Sim name, then lines for name and date.
2. **Goal.** One sentence starting with a verb. Don't give away the result.
3. **Start here.** A boxed list of the exact settings to begin with, using the sim's labels.
4. **Predict first.** Two or three predictions written before touching the sim, each with a
   fixed choice (higher / lower / the same) or a quick sketch box.
5. **Explore.** Numbered steps, one action each, starting with a verb. Name the control and the
   value ("Set **Temperature** to **400 K**."). Say where to record ("Record the pressure in
   Table 1.").
6. **Data tables.** Numbered to match the steps. Every column header gives the quantity and unit.
7. **Questions.** Numbered, one thing per question, each answerable from the data students just
   collected. End with a **change-one-thing chain** (below).
8. **Going further** (optional). One harder question for students who finish early.

**Room to write.** Space under every question, sized to the answer: one line for a word or
number, 3 to 4 lines for a sentence or two, 6 to 8 for an explanation, a bordered box for a
calculation. Build the space from blank lines or empty table cells so it survives editing.

**Look.** Short lines, no paragraph over three lines, plain font of at least 12 pt, white space.

**Support.** Say what to find, not how. Put extra help on separate "Hint:" lines the teacher can
delete.

## The change-one-thing chain

Instead of "what would happen if...", students follow one change through the sim. Pick a single
setting, change it in one stated direction, and give a short table: each row is a value students
can see in the sim, and the choices are **goes up**, **goes down** or **stays the same**. Use two
or three changes with different answers, end each with a one-sentence reason, and check every row
in the sim's model first. Students can then test their answers in the sim.

## Checks before showing

Read every step and question as a careful 15-year-old.

- **Matches the sim.** Every control, label and value named exists in the file, with the same
  spelling. Every step can be done in the order given.
- **Only one correct answer.** If two careful students could give different reasonable answers,
  rewrite it. Split two-part questions. Give "explain" a target.
- **No repeats.** No two questions share an answer, and none is answered by the goal or steps.
- **Fits the class.** Matches the level, time and support the teacher asked for.

## The teacher key

- **Settings used,** so the teacher can reproduce every number.
- **Sample data** with the values the sim gives at those settings. Say where student data can
  differ (random unknowns, rounding, reading a graph) and give acceptable ranges.
- **Every answer** in the worksheet's numbering, with the key idea it must contain, worked
  calculations with units and sig figs, and every chain row with its reason.
- **Common wrong answers** and what each one shows.
- **House rules** at the top in the teacher's words with short tags such as **[SF]** sig figs or
  **[U]** units. Until the teacher gives them, write `[house rule]`. Never invent point values,
  deductions or totals.
- Every `[check in sim]` item listed first, so the teacher knows what to confirm.

## The AI never grades

The key is for the teacher. If the teacher asks you to mark student worksheets, don't give a
score, points or a grade. You may write a report for the teacher (what looks right, what looks
wrong, what you are unsure of, line by line, with short tags). The teacher checks it and decides
every mark. Ask them to remove student names first.

## Deliver

Three files, `lesson-plan`, `worksheet` and `teacher-key`, in the format the teacher prefers (an
editable document is usually best). Then, in two or three lines: what to check first (`[check]`
and `[check in sim]` marks), a reminder to keep the key where students can't find it, and an
offer to change the level, length or support.
