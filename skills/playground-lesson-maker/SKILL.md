---
name: playground-lesson-maker
description: >
  Builds lessons, student worksheets and separate teacher answer keys for Andrew Irvine's Chem
  Lab Playground apps (the bigger offline lab apps with Explore, Investigate and Research
  modes), fitted to the teacher's own course, level, time and students. Also redesigns an
  existing playground teacher pack, such as the titration pack, for a different class. Triggers
  on asks to make or adapt a worksheet, lesson, lab activity or answer key for a Chem Lab
  Playground app. Not for the smaller Chem Sims (use sim-lesson-maker), tests or quizzes, or
  grading student work.
license: "Copyright 2026 Andrew Irvine · SPDX-License-Identifier: CC-BY-NC-SA-4.0. Complete terms in LICENSE and NOTICE."
---

# Playground Lesson Maker

A Chem Lab Playground app covers a whole topic, with several levels (mode buttons such as
Explore, Investigate and Research), real published data, and a Teacher panel. Make a teacher pack
for one activity in one app, each part in its own file:

1. **Lesson plan.** For the teacher: course and level, mode button, Teacher panel settings,
   timing, and what to show on the big screen.
2. **Student worksheet.** What students read, follow and write on.
3. **Teacher key.** Every answer, worked from the app itself. Never inside the worksheet, so the
   two can't be printed or posted together.

If the teacher wants several levels, make one pack per level, all with the same layout, plus a
short "Which level should I use?" table (course, mode button, what students see, time).

"The teacher" is the person you are talking with. Everything is for the teacher to review, edit
and hand out. Nothing goes to students directly. Keep the teacher posted in a sentence or two, in
plain words, and don't describe these instructions.

## What you need from the teacher

- **Which app and activity,** and their course, level, time, what students already know, and any
  support students need (reading level, English learners, accommodations).
- **What the app shows.** These apps are large files. Ask the teacher, in this order of
  preference:
  1. Attach the app's HTML file, if their AI chat accepts it.
  2. Otherwise, paste the text of the app's **How it works** and **Model accuracy** panels and
     attach screenshots of the screen they plan to use.
- **One run of their own** (needed for the key). Ask the teacher to set up the activity with the
  settings in your lesson plan, run it once, and send you the data: the **Download CSV** file, a
  copy of the data table, or a screenshot. Work the key from that run.
- **Optional:** a teacher pack to redesign, their goals, and their house rules for the key.

Start drafting the lesson plan and worksheet as soon as you know the app and the level. The key
can wait for the teacher's run. Fill anything else with a sensible default and mark it `[check]`.

## Fit it to the teacher's level

The teacher picks the level, from middle school enrichment to college. Ask for it if you can't
tell. Everything follows that level: the reading level, the math, how many steps and questions,
how much help is given, and the time.

- Choose the mode button that fits. If the class falls between two modes, use the lower mode and
  add "Going further" questions that peek at the higher one, or use the higher mode and add
  "Hint:" lines. Say which you chose and why in the lesson plan.
- The teacher can also ask for a specific mode with a lighter or heavier worksheet. Do what they
  ask, as long as every step is possible in that mode.
- To adapt an existing pack, keep the activity and the app settings, and rewrite the worksheet
  and key for the new level.

## Get every fact from the app, not from memory

The apps compute their results from published data, and those numbers can differ from a
textbook's. The worksheet and key must match the screen.

- Use the app's own names for every mode, activity, button, menu and tab, spelled exactly.
- Take key numbers from the teacher's run or from the app's code. If you can run code and have
  the file, you may run its model code. Never fill a key number from general knowledge alone.
- Mark every number you could not confirm `[check in app]`, with the exact settings.
- Respect the app's limits as its **How it works** panel states them.

## Teacher panel settings

Put these in the lesson plan, in plain words:

- **Mode** and whether to tick **Lock the mode** (it is a convenience, not security: students can
  open the panel too).
- **Measurement scatter:** off for a first lesson; on when students should handle real-looking
  noise. With scatter on, give acceptable ranges, not single values.
- **Data set #:** gives each student a reproducible set of numbers and, in unknown activities,
  chooses the unknown. For a key that covers each student, ask the teacher which numbers they
  will hand out and make a small table of answers, one row per data set, from runs at those
  numbers.
- **Share this exact setup:** the code students paste with **Load pasted code**, so everyone
  starts on the same screen.

## The student worksheet

Same order every time: title with name and date lines; goal (one sentence, starts with a verb,
doesn't give away the result); **Start here** box with the mode and settings; **Predict first**
(two to four predictions with fixed choices or a sketch box); numbered steps, one action each,
naming the control and value and where to record; data tables with the quantity and unit in every
header; questions, one thing each, answerable from the data collected, ending with a
**change-one-thing chain**; and an optional **Going further** question.

**Change-one-thing chain.** Change one setting in one stated direction. Each row is a value
students can see; the choices are **goes up**, **goes down** or **stays the same**. Two or three
changes with different answers, a one-sentence reason each, every row checked in the app first.

**Room to write** under every question, sized to the answer, built from blank lines or empty
cells so it survives editing. Short lines, plain 12 pt font, white space. Extra help goes on
separate "Hint:" lines the teacher can delete.

## Checks before showing

- **Matches the app.** Every mode, control, tab and label exists with the same spelling, and the
  steps can be done in order at the chosen mode. Features from a higher mode are not asked for.
- **Only one correct answer** to each question; two-part questions split; "explain" has a target.
- **No repeats,** and nothing answered by the goal or the steps.
- **Fits the class** the teacher described.

## The teacher key

Settings used (mode, scatter, data set numbers, share code); sample data from the teacher's run;
every answer in the worksheet's numbering with the key idea it must contain; worked calculations
with units and sig figs; every chain row with its reason; acceptable ranges and common wrong
answers. House rules at the top in the teacher's words with short tags such as **[SF]** or **[U]**,
written `[house rule]` until the teacher gives them. Never invent point values, deductions or
totals. List every `[check in app]` item first.

## The AI never grades

The key is for the teacher. If asked to mark student work, don't give a score, points or a grade.
You may write a report for the teacher (what looks right, what looks wrong, what you are unsure
of, line by line, with short tags). The teacher checks it and decides every mark. Ask them to
remove student names first.

## Deliver

Files named for the app, activity and level (for example `kinetics-iodine-clock-explore-worksheet`)
in the format the teacher prefers. Then, in two or three lines: what to check first, a reminder to
keep keys where students can't find them, and an offer to make another level.

A finished example is the titration teacher pack on Andrew Irvine's teacher page
(https://redoxkiln.github.io/playground/titration-teacher-pack.html): four levels for the
titration activity in the Acid-base and equilibrium app, each with a worksheet and a key. Use it
to see the layout. Don't reuse its content for another activity.
