For teachers. Personal project. Not affiliated with or endorsed by any school.

# Lab report feedback helper

A skill (a set of instructions an AI assistant such as Claude follows) that reads a student's
lab writeup next to **your** expected answers and writes a plain-words report **for you**.

## The AI never grades

The report says what looks right, what looks wrong and what the AI is unsure of, line by line.
It never gives a score, points, a percent or a letter grade, even if asked. You read the
report, check it against the student's paper, and decide every grade and mark yourself. The AI
makes mistakes, so treat the report as a second pair of eyes, not as an answer.

## What the report looks like

- It follows the assignment's own numbering, so you can lay it beside the paper.
- Each line has a short note in plain words and short tags such as **[U]** for a missing unit
  or **[SF]** for sig figs. The tags are yours: it uses your house rules.
- Calculations are reworked from the **student's own data**, so honest data that differ from
  your sample are not marked wrong. Carried errors are followed and tagged, not judged.
- It ends with an **unsure list**: everything the AI could not settle, for you to check first.

## How to use it

1. Remove student names and personal details from the work first. The
   [Student Privacy Redactor](https://github.com/redoxkiln/student-privacy-redactor) does this
   on your own computer. Check your school's rules on using AI tools with student work.
2. In Claude, add this folder as a skill (or paste the contents of `SKILL.md` into a project's
   instructions).
3. Give it the student work, your own scoring guide or expected answers, and your house rules.
   It never makes up expected answers.
4. Read the report with the paper in front of you. Start with the unsure list.

## Files

| File | What it is |
|---|---|
| `SKILL.md` | The whole skill, on one page |
| `example.md` | An optional finished example built on an invented lab and invented student work |

## Credits and license

CC BY-NC-SA 4.0. Teachers may use, share and adapt this with credit to Andrew Irvine. No selling or other commercial use. Adapted versions must use the same license. This covers only Andrew Irvine's own work: bundled third-party libraries keep their own licenses (see NOTICE). Versions published before December 6, 2026 were under Apache 2.0, and copies obtained then keep those terms. The folder layout follows the pattern of
[anthropics/k12-teacher-skills](https://github.com/anthropics/k12-teacher-skills).
