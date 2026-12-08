For teachers. Personal project. Not affiliated with or endorsed by any school.

# Teacher tools that work with no internet

Four small tools for a teacher's own prep. Each is one file. Download it, then double-click it
to open it in your browser. There is nothing to install.

| File | What it does |
|---|---|
| `chem-toolbox.html` | Molar mass, dilution, solution from a solid, a stoichiometry checker (balance check, limiting reactant, percent yield) and sig figs |
| `lab-prep-calculator.html` | Type class sizes and what each lab group uses. Get a printable prep sheet: how much to make, how to make it, what to set out, and safety and waste checklists |
| `seating-and-lab-groups.html` | Paste a class list and make a seating chart or lab groups, with keep-apart and near-the-front rules. Swap by hand, print, or save to your own computer |
| `student-work-combiner.html` | Drop in the zip file you get when you download a whole class's submissions at once from your learning platform. Get back one PDF with every student's work in order, each student's name on every page, and a short report of anything it had to skip |

## Privacy

Each file has a built-in lock that stops the browser from loading or sending anything online.
Nothing is loaded from the internet. A class list you paste into the seating tool, and student
work you drop into the combiner, never leave your computer. You can check this by turning off
Wi-Fi and using them.

## Using the student work combiner

1. Download `student-work-combiner.html` and double-click it.
2. In your learning platform, download all the submissions for one assignment. You get one zip file.
3. Drop the zip file on the first box. If you like, drop a class list (a spreadsheet saved as CSV) on the second
   box to put students in that order and to list who has nothing turned in.
4. Click Combine. Then download the combined PDF and the report.

What to know:

- It expects one folder per student, named like "Last, First - something". If there are
  "Revision 1", "Revision 2" folders inside, it uses the latest revision unless you tick the box to include every revision.
- The first page of each student's work gets a line that reads "Name: First Last", taken from the
  folder name. Later pages get the name and a page count in small type.
- The combined PDF also carries a hidden page map: a list of who owns which pages. The
  [Student Privacy Redactor](https://github.com/redoxkiln/student-privacy-redactor) follows that
  map, so every student gets one clean copy with no guessing, and you do not need a class list
  there.
- The name sits on a small white box in the top-left corner. It covers anything written in that
  exact spot.
- PDFs and photos (JPG, PNG, GIF, BMP, WebP) go in. Word files, HEIC photos and locked or damaged
  PDFs are skipped and listed in the report.
- Letters the built-in font cannot print are stamped as "?" and listed in the report.
- A student's own page can still fool a name-covering tool, for example a page of theirs with a
  different "Name:" line at the top. Look over the redactor's check list before you trust a batch.
- The combined PDF (its pages and its bookmarks) and the report hold student names and student
  work. Keep them private.

## Cautions

- These are checking aids for a teacher. Confirm any number before it goes on a key or a label.
- The lab prep calculator does arithmetic only. It does not know the hazards of your chemicals
  or your disposal rules. Check each safety data sheet and your chemical hygiene plan.
- A chart saved from the seating tool holds your class list and rules. Keep that file private.

## License

Copyright 2026 Andrew Irvine. Software (code and apps) is under the PolyForm Noncommercial License 1.0.0. Written materials (guides, worksheets, prompts, docs) are under CC BY-NC-SA 4.0. See LICENSE, LICENSE-CC-BY-NC-SA-4.0.txt and NOTICE at the top of the repository. Teachers, schools (public or private), districts, nonprofits and students may use, share and adapt all of it for free, with credit to Andrew Irvine. No selling and no paywalls. If you have a use that doesn't fit, open an issue and ask. This covers only Andrew Irvine's own work: bundled third-party libraries keep their own licenses (see NOTICE). Versions published before December 6, 2026 were under Apache 2.0, and copies obtained then keep those terms. The combiner includes two open-source libraries, JSZip
and pdf-lib. Their license notices are in `NOTICE`, in this folder.
