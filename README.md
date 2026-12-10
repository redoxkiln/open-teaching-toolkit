For teachers. Personal project. Not affiliated with or endorsed by any school.

# Open Teaching Toolkit

Methods for science teachers who want to build chemistry teaching materials with an AI
assistant. It shows **how to build** materials. It does not contain finished classroom
materials, and nothing here is meant to be handed to students.

## Before and after

Three small examples of what the methods here change. Everything in them is invented.

### 1. An error question with one right answer

**Before.** The kind of question many lab handouts end with:

> List two sources of error in this lab and explain how they affected your results.

Every student writes "human error", and no two teachers grade the answers the same way.

**After.** The lab worksheet skill writes an *error chain*: one specific mistake, followed
step by step to the final answer, with a fixed choice on every row. This one is from an invented
lab where students identify a white powder:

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

Each row has exactly one correct answer, so it is quick to check and fair to grade.

### 2. A procedure step a teenager can follow

**Before.**

> Next you will want to carefully add some of the acid to the flask containing the sample you
> massed earlier, swirling as you go, and it is important to note down what the balance says
> afterwards once it has finished reacting.

**After.** One action per step, an amount in every step that measures something, and a place
to record it:

> 4. Add **25 mL** of 1.0 M hydrochloric acid to the flask.
> 5. Swirl the flask gently until the bubbling stops.
> 6. Measure the mass of the flask and its contents. Record the mass in Data Table 1.

### 3. AI that reports, and a teacher who grades

**Before.** Pasting student work into an AI tool and asking:

> Grade this lab report out of 20.

The AI makes up a number, with nothing a teacher can check, and it may have the student's name.

**After.** Names are removed first, on the teacher's own computer. The AI is given the
teacher's own expected answers and writes a report, never a grade:

> | Item | What the student wrote | Note | Tags |
> |---|---|---|---|
> | Calculation 2 | 53.84 ÷ 6.0 = 8.973 g/mL | **Partly there.** Method and unit are right. Answer shows 4 sig figs; the volume has 2. | [SF] |
> | Question 3 | "They are too [?] to tell..." | **Unsure.** One word can't be read. | |
>
> **Unsure list:** Question 3. The unreadable word decides this one. Please read it on the paper.

The teacher reads the report with the paper in hand and decides every mark.

## What's here

| Folder or file | What it is |
|---|---|
| `METHODS.md` | The methods this toolkit covers, now and planned |
| `skills/chem-lab-worksheet/` | An AI skill that builds a printable lab worksheet and a separate teacher guide |
| `skills/lab-report-feedback/` | An AI skill that writes a line-by-line report on a student's lab writeup for the teacher. It never grades |
| `skills/sub-plan-builder/` | An AI skill that turns a simulation and a topic into a ready-to-leave substitute plan |
| `skills/sim-lesson-maker/` | An AI skill that makes a lesson plan, worksheet and separate answer key for any of the Chem Sims, at the level the teacher picks. Needs an AI chat tool |
| `skills/playground-lesson-maker/` | An AI skill that makes teacher packs (lesson plan, worksheet, separate answer key) for the Chem Lab Playground apps, at the level the teacher picks. Needs an AI chat tool |
| `teacher-tools/` | Four one-file tools that work with no internet: a chemistry calculation checker, a lab prep calculator, a seating chart and lab group maker, and a combiner that turns a bulk download of student work into one PDF |
| `guides/faculty-ai-workshop.md` | How to plan and run a hands-on AI workshop for colleagues |
| `guides/admin-summary.md` | A one-page summary for a school leader who wants to know what this is and whether it is safe |
| `SCRUB-CHECKLIST.md` | The privacy check every change passes before it is published |
| `review/student-red-team.md` | A review that reads the toolkit as a student would, to catch anything that gives students an edge |
| `tools/` | The script that runs the privacy check |

## Ground rules

- **Teachers only.** Nothing here is a student-facing tool.
- **AI never grades.** If an AI tool is used with student work, it only writes a report. A
  teacher checks that report and decides every grade and mark.
- **Privacy first.** Student names are removed before any text goes into an AI tool.
- **Everything is invented.** All examples, labs, data and student work in this toolkit are made up.

## Related tools

[Student Privacy Redactor](https://github.com/redoxkiln/student-privacy-redactor): a one-file tool for teachers that replaces student names and other personal details with labels like [Student 1] before text is pasted into an AI tool. It runs in your browser with no internet connection, so nothing leaves your computer.

[Teacher Privacy Scrub](https://github.com/redoxkiln/teacher-privacy-scrub): the privacy check this toolkit uses, packaged so any teacher can add it to their own repository. It stops a save if anything could point back to a school, its people or its tests.

[Exam Study Coach](https://github.com/redoxkiln/exam-study-coach): a teacher's setup guide and copy-and-paste prompts for an AI-assisted exam review. Students fill in a diagnostic sheet from their own graded tests, then an AI coach helps them write their own diagnosis, a study plan and a "coach card" for a unit study bot. Works in Flint or any AI chat tool your school allows. The AI never grades.

[Chem Sims](https://github.com/redoxkiln/chem-sims): 52 offline chemistry simulations, one file each, for demonstrations and class use.

[Chem Sim Maker](https://github.com/redoxkiln/chem-sim-maker): make your own offline simulations with an AI assistant, to your own preferences.

[Sharing your teaching tools on GitHub safely](https://github.com/redoxkiln/teacher-privacy-scrub/blob/main/PUBLISHING-SAFELY.md): a one-page guide to the routine behind this toolkit.

## License

Software (code and apps) is under the PolyForm Noncommercial License 1.0.0. Written materials (guides, worksheets, prompts, docs) are under CC BY-NC-SA 4.0. See LICENSE, LICENSE-CC-BY-NC-SA-4.0.txt and NOTICE at the top of the repository. Teachers, schools (public or private), districts, nonprofits and students may use, share and adapt all of it for free, with credit to Andrew Irvine. No selling and no paywalls. If you have a use that doesn't fit, open an issue and ask. This covers only Andrew Irvine's own work: bundled third-party libraries keep their own licenses (see NOTICE). Versions published before December 6, 2026 were under Apache 2.0, and copies obtained then keep those terms.
