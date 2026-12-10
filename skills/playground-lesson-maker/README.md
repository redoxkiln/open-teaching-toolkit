For teachers. Personal project. Not affiliated with or endorsed by any school.

# Playground lesson maker

**Needs an AI chat tool.** This is a skill: a page of instructions an AI assistant follows. It was
designed with and tested only on Claude. The Chem Lab Playground apps themselves need no AI and
no internet. This helper does.

It makes teacher packs (lesson plan, student worksheet and a separate answer key) for any
activity in the [Chem Lab Playground](https://redoxkiln.github.io/playground/) apps, at the level
you teach, from intro high school to college. It can also rework an existing pack for a
different class.

## A finished example

The [titration teacher pack](https://redoxkiln.github.io/playground/titration-teacher-pack.html)
shows what a full pack looks like: four levels for the titration activity, each with a worksheet
and an answer key. It is the one pack with public keys.

## Why the other apps have no ready-made keys

Answer keys posted on the open web end up in students' hands. So instead of publishing more
keys, this helper lets you make your own, privately, in your own AI chat. Keep the key where
students can't find it.

## Any level you want

You choose the level, from middle school enrichment to college. The helper picks the app's mode
button to match and writes the reading level, math, number of questions and amount of help to
fit your class. Ask for any mix, such as "Investigate mode, but a lighter worksheet for my
honors class".

## What it makes

- **Lesson plan:** which mode button to use, the Teacher panel settings (lock the mode,
  measurement scatter, data set numbers, a share code so everyone starts on the same screen),
  timing, and supports for your students.
- **Student worksheet:** predict first, steps that use the app's own names, data tables,
  questions with one clear answer each, and room to write.
- **Teacher key (separate file):** worked from a run **you** do in the app, so the numbers match
  what students will see. Includes acceptable ranges, one row per data set number when students
  get different unknowns, and common wrong answers.

It never makes up point values. Your grading rules stay yours.

## How to use it

1. In Claude, add this folder as a skill (or paste the contents of `SKILL.md` into a project's
   instructions).
2. Say which app and activity, and describe your class: "Kinetics app, iodine clock, AP class,
   two 50-minute periods."
3. It drafts the lesson and worksheet, then asks you to run the activity once with its settings
   and send the data (the **Download CSV** file or a screenshot). It builds the key from that.
4. Check everything marked `[check]` or `[check in app]` by trying it in the app.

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
