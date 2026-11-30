---
name: chem-lab-worksheet
description: >
  Builds a printable high school chemistry lab worksheet for a teacher, plus a teacher-only scoring
  guide: title, objective, materials, safety and disposal, procedure, large data tables, a
  calculations section, and lab questions that end in an error-analysis chain. The worksheet is
  laid out so students find what they need at a glance and always have room to write. Triggers on
  asks to write, build, redo, clean up or format a chemistry lab handout, lab sheet or lab
  worksheet, or a scoring guide for one. Not for lab reports students write from scratch, quizzes
  or tests, or grading actual student work.
license: "Copyright 2026 Andrew Irvine · SPDX-License-Identifier: Apache-2.0. Complete terms in LICENSE and NOTICE."
---

# Chemistry Lab Worksheet

Build two things for one lab: a **student worksheet** and a **teacher scoring guide**. "The
teacher" is the person you are talking with. Everything you make is for that teacher to review,
edit and hand out. Nothing goes to students directly.

A good lab worksheet does three jobs:

1. **A student can find what they need at a glance.** Clear headings, the same section order
   every time, short lines, and nothing buried in a paragraph.
2. **A student never runs out of room.** Every question that needs an answer has space under it.
   No one should have to squeeze tiny writing between questions or into the margin.
3. **Any teacher grades it the same way.** The scoring guide shows what a correct submission looks
   like and applies the teacher's own house rules (sig figs, units, other deductions) so two
   teachers reach the same score.

Keep the teacher posted in a sentence or two as you go, in plain words. Don't describe this
file, its steps, or the reference files.

---

## Step 1. Gather what you need

Ask only for what you can't work out. Ask everything in one message.

**Needed before drafting:**

- **The lab.** What students do and measure. A short description, a rough procedure, or an old
  handout the teacher pastes in as text is all fine.
- **Level.** For example first-year, honors, or AP-level chemistry. This sets vocabulary and how
  much the calculations section spells out.

**Needed before writing the scoring guide (ask, don't invent):**

- **House rules.** How the teacher's department handles significant figures, units, labels,
  showing work, and any other deductions, with the deduction for each and any cap. If the teacher
  has none written down, offer the checklist in `references/scoring-guide.md` and let them fill in
  the values. Never make up deduction values or point totals. If the teacher wants the worksheet
  first, leave clearly marked blanks (`[deduction]`) in the guide and finish it later.

**Use if given, otherwise ask once or leave for the teacher:**

- Equipment names the class actually uses (for example "250 mL Erlenmeyer flask" vs "flask").
- Chemicals, concentrations and amounts.
- The school's disposal routes (drain with water, labeled waste container, solid waste). If not
  given, write the safest general practice and flag it for the teacher to check against their SDS
  and chemical hygiene plan.

If the teacher pastes an existing handout, rebuild it to this standard rather than lightly
editing it.

---

## Step 2. Draft the worksheet

Read `references/worksheet-standard.md` now and follow it. It sets the section order, the layout
and spacing rules, and how much guidance to give.

Sections, always in this order:

1. Title
2. Objective
3. Materials
4. Safety and disposal
5. Procedure
6. Data tables
7. Calculations
8. Lab questions, ending with an error-analysis chain

For the error-analysis questions, read `references/error-chain.md`.

The calculations section names **what** to calculate, not **how**. Students should already know
how to process the data. Don't give formulas, worked steps or fill-in-the-blank setups unless
the teacher asks for that level of support.

---

## Step 3. Review pass for a teenage reader

Read `references/teen-readability-review.md` and run every procedure step and every question
through it before showing the teacher anything. The two tests that matter most:

- **Easy to follow.** Correct equipment names and chemistry terms, in short sentences a teenager
  can act on the first time they read them.
- **Exactly one correct answer.** Each question can only be read one way, asks one thing, and
  does not repeat another question. If two careful students could give different answers and both
  be reasonable, rewrite it.

Fix what the review finds. Don't show the teacher the review notes unless they ask; do tell them
in one line if you had to make a judgment call they should check.

---

## Step 4. Write the scoring guide

Read `references/scoring-guide.md`. The guide is teacher-only and includes:

- The expected answer for every blank, calculation and question, worked from sample data so the
  teacher can see what a correct submission looks like.
- The teacher's house rules, applied line by line, with their deduction values.
- Acceptable ranges where real data varies, and common wrong answers with what each one shows.

If the teacher hasn't given house rules yet, leave every deduction as a marked blank.

---

## Step 5. Deliver

Give the teacher two separate files so the guide is never printed with the worksheet:
`lab-worksheet` and `lab-scoring-guide`, in the format they prefer (an editable document is
usually best for printing). Follow the print layout rules in `references/worksheet-standard.md`.

Then, in two or three lines: what to check first (disposal routes, any flagged judgment calls,
the house-rule blanks), and an offer to adjust spacing or difficulty.

An invented example of a finished worksheet and guide is in `references/example.md`. Use it to
see the standard in action. Don't reuse its content for a different lab.
