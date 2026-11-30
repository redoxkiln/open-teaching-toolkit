For teachers. Personal project. Not affiliated with or endorsed by any school.

# Chemistry lab worksheet skill

A skill (a set of instructions an AI assistant such as Claude follows) that builds a printable
chemistry lab worksheet and a separate teacher-only scoring guide.

## What it makes

- **Worksheet:** title, objective, materials, safety and disposal, procedure, large data tables,
  calculations, and lab questions ending in an error-analysis chain. Every question has room to
  write under it, so students never have to squeeze answers into the margin.
- **Scoring guide:** the expected answer for every blank, worked from sample data, with your
  department's house rules (sig figs, units, other deductions) applied line by line, so different
  teachers grade the same way.

Before you see a draft, the skill checks every procedure step and question for a teenage reader:
easy to follow, correct equipment names, and only one correct answer to each question.

## What you supply

- The lab: what students do and measure.
- The level of the class.
- Your department's house rules and deduction values. The skill never makes these up.
- Your disposal routes, if you have them.

## How to use it

In Claude, add this folder as a skill (or paste the contents of `SKILL.md` into a project's
instructions), then ask something like "Build a lab worksheet for this lab: ...".

## Files

| File | What it is |
|---|---|
| `SKILL.md` | The main instructions |
| `references/worksheet-standard.md` | Layout, spacing and section rules |
| `references/teen-readability-review.md` | The review pass for a teenage reader |
| `references/error-chain.md` | How to write error-analysis chain questions |
| `references/scoring-guide.md` | How the scoring guide works, and the house-rules checklist |
| `references/example.md` | A complete example built on an invented lab |

## Credits and license

Apache-2.0. See `LICENSE` and `NOTICE`. The folder layout follows the pattern of
[anthropics/k12-teacher-skills](https://github.com/anthropics/k12-teacher-skills).
