For teachers. Personal project. Not affiliated with or endorsed by any school.

# Sim lesson maker

**Needs an AI chat tool.** This is a skill: a page of instructions an AI assistant follows. It was
designed with and tested only on Claude. The simulations themselves need no AI and no internet.
This helper does.

It makes a lesson plan, a student worksheet and a separate answer key for any of the
[Chem Sims](https://github.com/redoxkiln/chem-sims), shaped to **your** class: your level, your
time, your goals and the support your students need. It can also rework a worksheet you already
have for a different class.

## Why there are no ready-made answer keys for the sims

Answer keys posted on the open web end up in students' hands. So instead of publishing keys,
this helper lets you make your own, privately, in your own AI chat, in a few minutes. Keep the
key where students can't find it.

## Any level you want

You choose the level, from middle school to college. The reading level, math, number of
questions and amount of help all follow your class.

## What it makes

- **Lesson plan:** goals, timing, starting settings, a short demo for the big screen, an exit
  question, and your students' supports as concrete steps.
- **Student worksheet:** predict first, step-by-step instructions that use the sim's own button
  names, data tables, questions with one clear answer each, and room to write.
- **Teacher key (separate file):** the settings used, sample data, every answer worked from the
  sim itself, acceptable ranges and common wrong answers. Anything the AI could not confirm is
  marked `[check in sim]` so you can check it in a minute.

It never makes up point values. Your grading rules stay yours.

## How to use it

1. Open the sim and press **Save to my computer** to get its file.
2. In Claude, add this folder as a skill (or paste the contents of `SKILL.md` into a project's
   instructions).
3. Attach the sim file and say something like: "Make a worksheet and key for this sim. 45-minute
   first-year class, several English learners, we just started gas laws."
4. Check everything marked `[check]` or `[check in sim]` by trying it in the sim.

## The AI never grades

The key is for you. If you ask the AI to look at student work, it writes a report for you (what
looks right, what looks wrong, what it is unsure of) and never gives a score or grade. You check
the report and decide every mark. Remove student names first.

## Files

| File | What it is |
|---|---|
| `SKILL.md` | The whole skill, on one page |

## Credits and license

CC BY-NC-SA 4.0. Teachers may use, share and adapt this with credit to Andrew Irvine. No selling
or other commercial use. Adapted versions must use the same license. See `LICENSE` and `NOTICE`.
The folder layout follows the pattern of
[anthropics/k12-teacher-skills](https://github.com/anthropics/k12-teacher-skills).
