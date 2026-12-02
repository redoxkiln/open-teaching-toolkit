For teachers. Personal project. Not affiliated with or endorsed by any school.

# Chemistry lab worksheet skill

A skill (a set of instructions an AI assistant such as Claude follows) that builds a printable
chemistry lab worksheet and a separate teacher guide.

## What it makes

- **Student worksheet:** title, objective, materials, safety and disposal, procedure, data
  tables, calculations, and lab questions ending in an error-analysis chain. Every question has
  room to write under it.
- **Teacher guide (a separate file):** teacher notes on prep, choosing unknowns and safety traps,
  plus a scoring guide with the expected answers worked from sample data and your department's
  grading rules tagged line by line, so different teachers grade the same way.

It works for labs that measure a number and for labs that sort or identify things by what
students see. Before you see a draft, it checks every step and question for a teenage reader:
easy to follow, and only one correct answer to each question.

## How to use it

In Claude, add this folder as a skill (or paste the contents of `SKILL.md` into a project's
instructions), then ask something like "Build a lab worksheet for this lab: ...". You'll get a
draft first. It then asks for your grading rules and anything it had to guess, and finishes the
teacher guide. It never makes up point values.

## Files

| File | What it is |
|---|---|
| `SKILL.md` | The whole skill, on one page |
| `example.md` | An optional finished example built on an invented lab |

## Credits and license

Apache-2.0. See `LICENSE` and `NOTICE`. The folder layout follows the pattern of
[anthropics/k12-teacher-skills](https://github.com/anthropics/k12-teacher-skills).
Thanks to a fellow chemistry teacher whose feedback shaped this version.
