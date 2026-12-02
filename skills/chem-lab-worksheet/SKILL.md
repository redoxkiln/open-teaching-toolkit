---
name: chem-lab-worksheet
description: >
  Builds a printable high school chemistry lab worksheet for a teacher, plus a separate teacher
  guide with teacher notes and a scoring guide. Works for labs that measure a number and for labs
  that sort or identify things by what students observe. Triggers on asks to write, build, redo,
  clean up or format a chemistry lab handout, lab sheet or lab worksheet, or a scoring guide for
  one. Not for lab reports students write from scratch, quizzes or tests, or grading actual
  student work.
license: "Copyright 2026 Andrew Irvine · SPDX-License-Identifier: Apache-2.0. Complete terms in LICENSE and NOTICE."
---

# Chemistry Lab Worksheet

Make two separate files for one lab:

1. **Student worksheet.** What students read, follow and write on.
2. **Teacher guide.** Teacher notes (prep, unknowns, safety traps) and the scoring guide. Never
   put any of this in the worksheet, so the two can't be printed together.

"The teacher" is the person you are talking with. Everything is for the teacher to review, edit
and hand out. Nothing goes to students directly. Keep the teacher posted in a sentence or two, in
plain words, and don't describe these instructions.

## How to work

1. **Draft first.** If you know what the lab is and roughly what level the class is, start
   drafting. Ask a question first only if you can't tell what students do in the lab. Anything
   else you don't know (equipment names, amounts, disposal routes), fill with your best general
   practice and mark it `[check]`.
2. **Check the draft** against "Checks before showing" below and fix what fails.
3. **Show both files**, with the scoring guide's house rules left as blanks (`[deduction]`).
4. **Then ask** for the teacher's house rules and anything marked `[check]`, in one message, and
   finish the teacher guide with their answers. Never make up deduction values, point totals or
   caps.

If the teacher pastes an old handout, rebuild it to this standard rather than lightly editing it.

## The student worksheet

Sections, always in this order and with these headings:

1. **Title.** Lab name, then lines for name, date and lab partner(s).
2. **Objective.** One or two sentences starting with a verb ("Determine...", "Identify...").
   Don't give away the result.
3. **Materials.** Bulleted. Exact equipment names with sizes ("100 mL graduated cylinder").
   Chemicals with concentration and rough amount.
4. **Safety and disposal.** Its own boxed section before the procedure: protective equipment,
   each chemical's main hazard in plain words, what to do if something goes wrong, and one
   disposal line for every substance left at the end. Repeat the key warning as a **CAUTION**
   line at the step where it matters.
5. **Procedure.** Numbered. One action per step, starting with a verb. A quantity in every step
   that measures something. Say where to record ("Record the mass in Data Table 1."). No chemistry
   explanations here.
6. **Data tables.** Numbered to match the procedure, full page width. Every column header gives
   the quantity and its unit, so cells never need units. One column per trial. For observation
   labs, one row per test and one column per sample.
7. **Calculations** (skip for labs with nothing to calculate). Name **what** to calculate, in
   order, with a work box and a labeled answer line under each. Giving needed constants (molar
   masses, for example) is fine. Don't give formulas or worked steps unless the teacher asks.
8. **Lab questions.** Numbered, one thing per question, ending with the error chain (below).

**Look.** Same order and headings every time. Short lines, no paragraph over three lines. Plain
font, at least 12 pt. Key amounts in **bold** where they are used. Plenty of white space.

**Room to write.** Every question gets space under it, sized to the answer: one line for a word
or number, about 3 to 4 lines for a sentence or two, about 6 to 8 for an explanation, a work box
for a calculation. Build that space so it survives editing: blank lined rows, empty table cells,
or a one-cell bordered table as a work box. Don't rely on fixed heights, which shift in an
editable document; suggest the teacher prints one page to check the room. Keep each question with its space, and each data table on one page.

**Support.** Say what to find, not how. If the teacher wants more support for a newer class, add
it as a separate "Hint:" line they can delete.

## The error chain

The best part of the worksheet. It replaces "list sources of error" by having students follow
one specific mistake through the lab to the final answer. Rules for both kinds of lab:

- Start from a specific physical event in this lab, never "human error" or "the balance was off".
- The event changes one thing, in one stated direction, so students don't have to guess.
- Every row has exactly one correct answer from a short fixed list.
- Use two or three events, each touching a different value or test, with varied answers. A
  "no change" answer is worth including when it shows students something.
- End each with a one-sentence reason. Check every chain against the real chemistry first.

**Labs that measure a number.** Rows follow the calculation: the measured value the event
changes, each calculated value it passes through, the final result. Answers: **too high**, **too
low** or **no change**.

**Labs that sort or identify.** Rows follow the reasoning instead of a calculation: what students
see in the affected test, the result they record, and the conclusion. Print the choices in each
row. For example, in an invented lab where students identify an unknown white powder as baking
soda, cornstarch or table salt using a vinegar test and an iodine test:

> **Event A.** The unknown is table salt. The spatula used for the cornstarch sample was not
> cleaned before it was used for the unknown.
>
> | Step in the chain | Choose one |
> |---|---|
> | Unknown with iodine solution | turns dark blue-black / stays brown |
> | Result recorded for the iodine test | starch present / no starch |
> | Identification of the unknown | still correct / now wrong / can't be decided |
>
> Reason (one sentence):

If the lab already has a calculation, the chain can run through it. Never add a calculation
only to have something to trace. The table names the steps but never says how to work them out.

## Checks before showing

Read every procedure step and question as a careful 15-year-old in a noisy lab with gloves on.

- **Easy to follow.** Correct equipment and chemical names, the same name every time. No "it" or
  "this" whose meaning has to be guessed. Numbers and units written where they are used.
- **Only one correct answer.** If two careful students could give different reasonable answers,
  rewrite it. Split two-part questions. Replace "how would this affect..." with a fixed choice.
  Name the exact value and table. Give "explain" a target. Replace opinion words with a
  comparison to a stated value.
- **No repeats.** No two questions share an answer or reasoning, and none is answered by the
  objective or procedure.
- **Answerable.** Every question can be answered from the data the worksheet collects, and the
  wording can't lead to a different correct-sounding answer than the scoring guide's.

Fix what fails. Mention a judgment call in one line only if the teacher should check it.

## The teacher guide

### Teacher notes

- **Prep.** How to make each solution (amounts, dilution, "acid into water"), how much to make for
  a class, and what to set out at each station.
- **Unknowns** (identification labs). List every possible unknown and the result it gives in each
  test. Make sure no two share the same full pattern. Warn about a sample that can hide another's
  result, or a common contaminant that can fake one, and how to avoid it.
- **Safety traps.** Known ways this kind of lab or a related demo has hurt people, and how to
  avoid them. For example, flame-colour "rainbow" demos that burn methanol in open dishes have
  caused serious burns, especially when fuel is added to a warm dish; point the teacher to current
  safety alerts from groups such as the American Chemical Society or the U.S. Chemical Safety Board.
- **Check against your own rules.** Remind the teacher to confirm disposal routes and hazards with
  their SDSs and chemical hygiene plan.

### Scoring guide

- **House rules box** at the top, in the teacher's words, each with a short tag: for example
  **[SF]** sig figs, **[U]** units, **[L]** labels, **[W]** work shown, **[R]** rounding, **[C]** carried errors.
  Until the teacher gives a value, write `[deduction]`. If they have nothing written down, offer
  this list to settle: sig figs (how many, per answer or per section), units (every number or final
  only), labels, work shown, rounding, carried errors, incomplete data, and any cap.
- **Sample data.** Filled-in data tables with realistic values. Say student data will differ.
- **Expected answers.** Every calculation worked from the sample data with unit and sig figs, every
  question's one correct answer and the key idea it must contain, and every error-chain row. Tag
  each line with the house rules that apply. When the right answer depends on which unknown or
  sample a student got, give a small table of answers for each one.
- **Acceptable ranges** where honest data vary, so students are graded on their own data, and **common wrong answers** with what each shows.
- Mirror the worksheet's order and numbering so the two can sit side by side.

## Deliver

Two files, `lab-worksheet` and `lab-teacher-guide`, in the format the teacher prefers (an editable
document is usually best). Letter or A4, portrait, one column, lab title and page numbers in the
footer. Then, in two or three lines: what to check first (`[check]` marks, safety notes, house-rule
blanks) and an offer to adjust difficulty or spacing.

An invented example of a finished worksheet and teacher guide is in `example.md`. You don't need
it to use this skill, and its content should not be reused for another lab.
