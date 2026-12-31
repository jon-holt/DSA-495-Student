# DSA 495: Project Rubrics and Checklists
### P0–P4 and the lightning talk · Spring 2027

---

## How scoring works

Each criterion gets one score from 1 to 4. The levels are the same as in the Lab Rubric.

| Level | What it means |
|---|---|
| **4 · Excellent** | Correct and complete, and it shows judgment: a check that could have failed, or a stated reason for choosing one approach over another |
| **3 · Proficient** | Every required part is there and is a real attempt. A wrong number gets a note from me, not a lower score |
| **2 · Developing** | A required part is missing, or a value is made up (the data cannot produce it) |
| **1 · Limited** | The work for this criterion is missing, or present but cannot be used |

Criteria have weights of ×1, ×2, or ×3. The milestone score is the weighted average,
converted with one formula: **percentage = 88 + (weighted average − 3) × 12**, rounded
to the nearest whole number.

| Weighted average | Percentage | | Weighted average | Percentage |
|---|---|---|---|---|
| 4.0 | 100 | | 2.4 | 81 |
| 3.8 | 98 | | 2.2 | 78 |
| 3.6 | 95 | | 2.0 | 76 |
| 3.4 | 93 | | 1.8 | 74 |
| 3.2 | 90 | | 1.6 | 71 |
| 3.0 | 88 | | 1.4 | 69 |
| 2.8 | 86 | | 1.2 | 66 |
| 2.6 | 83 | | 1.0 | 64 |

A 3 on every criterion converts to 88, a B+. Correct and complete work earns that grade.
The A range needs judgment as well.

| Milestone | Due | Criteria | Weight in course grade |
|---|---|---|---|
| P0 · Workspace | Thu Jan 21 | Completion | Part of in-class credit |
| P1 · Your question and your data | Thu Feb 4 | 4 | 5% |
| P2 · Pixels to places | Thu Feb 25 | 5 | 10% |
| P3 · Places to people | Thu Apr 1 | 5 | 12% |
| P4 · Final report and repository | Tue Apr 27 | 7 | 18% |
| Lightning talk and peer feedback | Apr 16 or Apr 23 | 6 | 10% |
| **Project total** | | | **55%** |

The other 45% is in-class work (15%) and the Lab take-homes (30%).

### What "a real attempt" means

The same rules apply as in the Lab Rubric:

- **A wrong answer is not a missing answer.** Work that uses your data and gets a wrong
  number scores 3 on that criterion, with a note.
- **A skipped part scores 2.** Each milestone below has a checklist. A checklist item that
  is missing, or a section that is still a placeholder, makes the criterion it belongs to
  a 2. A section that has only a heading and nothing under it scores 1.
- **A made-up value scores 2.** A number, place, or source that your data cannot produce,
  and that your own output contradicts, scores 2.

### Put your repository link inside the notebook

From P1 on, write the web address of your `dsa495-project` repository in the first text
cell of every milestone notebook. Moodle submission comments do not come with the files
when I download them, so a link written only in a comment can get lost. If a milestone
has no link anywhere, I grade the repository you gave me in P0 and tell you.

### Self-assessment

With each milestone from P1 to P4, submit a self-scored copy of its rubric: your score
for each criterion, and one sentence for each criterion you scored below 4, naming what
another week of work would fix. It is not graded and takes about ten minutes. It helps
you find missing parts before I grade the work.

### Revision

**P1, P2, and P3 may each be revised once**, within one week of getting feedback, with a
short note saying what changed. The revised score replaces the original.

- My feedback on each criterion names what to fix. **Fixing everything the feedback names
  for a criterion raises that criterion to 3.** Fixing only some of it leaves the score
  where it was.
- **A 4 on a revision is scored the same way as a 4 on a first submission:** the revised
  work must meet the Excellent description in the rubric. Doing what the feedback
  suggested is not enough on its own.
- A criterion that first scored 1 can rise to at most 3.
- A revision never lowers a score. If a revision removes a required part, the original
  score stays, and my note names the part that was removed.
- The filename rule does not apply to revisions.

P4 and the lightning talk cannot be revised, because the term ends. Each milestone builds
on the one before it, so a problem left in P2 is still there in P3.

### When a data source stops working

Public data can move or disappear during a semester. Several federal datasets did in
2025 and 2026. If a source you named in P1 stops working through no fault of yours,
**tell me within 48 hours**, with what you planned, what happened, and what you will use
instead. I score a documented change of plan as a strength. A pipeline that stopped
working weeks earlier and is submitted with no note is scored as it is.

---

## P0 · Workspace
**Due Thursday, Jan 21, 11:59 PM · Completion-graded · Part of in-class credit**

P0 has no rubric. It is complete when the notebook contains the four items below. A step
that did not work, with its error message and one or two sentences about what you tried,
also counts as complete.

### P0 checklist
- [ ] Smoke test output, ending in `SMOKE TEST PASSED`
- [ ] The web address of your public `dsa495-project` repository
- [ ] The Earthdata check cell and its output
- [ ] The Earth Engine check cell and its output

---

## P1 · Your question and your data
**Due Thursday, Feb 4, 11:59 PM · 5% · Weighted average of 4 criteria**

| # | Criterion | Wt | 4 · Excellent | 3 · Proficient | 2 · Developing | 1 · Limited |
|---|---|---|---|---|---|---|
| 1 | **Question and places** | ×1 | A specific question that names a place, a satellite measurement, and a group of people, with a reason it matters to someone besides me and what an answer would change. The geography (counties, tracts, or another set of places) is chosen for a stated reason. | A clear question that the named data can answer, with a plausible reason, and a named geography. | The question is vague, cannot be answered with the named data, or names no geography. | A topic in place of a question. |
| 2 | **Data and loading evidence** | ×2 | One satellite product and one people dataset, each named precisely: publisher, product name, version, resolution, years covered, license, and web address. Shows output from loading each one (a shape, a row count, a first map) and names the part of the plan most likely to fail. | Both datasets named with version, resolution, and license, and output that shows each one loads. | A dataset named vaguely, a required detail missing (version, resolution, or license), or loading stated without output. | One of the two datasets is missing, or neither can be loaded. |
| 3 | **Fit between the data and the places** | ×2 | Compares the satellite resolution with the size of your places (for example, a 1 km pixel against city tracts that can be smaller than 1 km²) and says what that means for the question. Checks that both datasets cover the same places and years. Quotes the license terms that apply and certifies the project against every Project Rule in the syllabus. | States the resolution and the size of the places, checks that the coverage matches, and addresses every Project Rule. | The fit or coverage check is missing or generic, or a Project Rule is not addressed. | No check, or the plan breaks a Project Rule (data behind a login, data that identifies people). |
| 4 | **Plan** | ×1 | A step-by-step plan from loading to the first map, with the step most likely to fail and what you would do instead. | A plan from loading to the first map. | A plan that skips a step (for example, never says how the satellite data reaches the places). | No plan. |

### P1 checklist
- [ ] Repository link in the first text cell
- [ ] The question in one sentence, naming a place, a satellite measurement, and a group of people
- [ ] The geography, and why you chose it
- [ ] One satellite product: publisher, version, resolution, years, license, web address
- [ ] One people dataset: publisher, version, years, license, web address
- [ ] Output showing that each dataset loads
- [ ] The satellite resolution compared with the size of your places
- [ ] Every Project Rule addressed by name
- [ ] A plan from loading to the first map, with the step most likely to fail
- [ ] Self-scored rubric attached

---

## P2 · Pixels to places
**Due Thursday, Feb 25, 11:59 PM · 10% · Weighted average of 5 criteria**

| # | Criterion | Wt | 4 · Excellent | 3 · Proficient | 2 · Developing | 1 · Limited |
|---|---|---|---|---|---|---|
| 1 | **The summary** | ×2 | The satellite product is summarized correctly to every one of your places (for example, mean tree canopy for each tract). Where more than one method was reasonable (mean or median, all pixels or only pixels whose center falls inside the place), states which one and why. | One value for each place, computed with a correct method, and the places with no value are counted. | The summary covers only some places, uses layers in different CRSs, or the method is not stated. | No summary, or a summary the code cannot produce. |
| 2 | **Checks on the summary** | ×3 | At least three checks that could have failed, with output: the CRS of both layers, the number of places before and after, the number of valid pixels in each place, and the range of values. Also compares a few places with a value you can check another way (a map of the raw pixels, a published number), and says what you checked for and did not find. | At least three checks that could have failed, with output, covering the CRS, the number of places, and the range of values. | Fewer than three checks, or checks that could not fail (printing `.head()`). | No checks. |
| 3 | **Data record** | ×2 | For each dataset: who made it, what it measures, product name and version, resolution, dates covered, license, web address, and download date, plus a short paragraph (200 words or fewer) that a person with no background could read and correctly describe what the data is and what it can support. | Every item in the record is present for each dataset, and the paragraph says what the data measures and who made it. | An item is missing from the record, or the paragraph uses technical terms without defining them. | No record. |
| 4 | **Resolution and coverage** | ×1 | Says how many of your places are smaller than one pixel and what that does to their values, names the places or dates with missing or unreliable data (clouds, water, edges) and why, and states how this limits the question. | States the resolution relative to the places and reports the places with no value or few pixels. | Mentions resolution in general terms without numbers for your places. | Not discussed. |
| 5 | **Reproducibility** | ×2 | The notebook runs top to bottom on a fresh Colab runtime, downloads or loads every file itself, and saves the summary table. The README says where each dataset came from and how to rerun the notebook. | The notebook runs top to bottom on a fresh runtime, and the README says where each dataset came from. | The notebook runs only if someone fixes something first, or the README is missing or thin. | The notebook does not run, or files are missing. |

### P2 checklist
- [ ] Repository link in the first text cell
- [ ] One summary value for each of your places, and a count of places with no value
- [ ] The summary method stated
- [ ] The CRS of both layers printed
- [ ] The number of places before and after the summary
- [ ] The range of summary values
- [ ] A data record for each dataset, with the download date
- [ ] A paragraph of 200 words or fewer about the satellite product
- [ ] Resolution compared with your places, with numbers
- [ ] Notebook restarted and run top to bottom
- [ ] `README.md` updated in your repository
- [ ] Self-scored rubric attached

---

## P3 · Places to people
**Due Thursday, Apr 1, 11:59 PM · 12% · Weighted average of 5 criteria**

| # | Criterion | Wt | 4 · Excellent | 3 · Proficient | 2 · Developing | 1 · Limited |
|---|---|---|---|---|---|---|
| 1 | **The join** | ×2 | The key (usually the GEOID, stored as text) and the expected result are written down **before** the merge: how many places you expect to match, and why. Explains why the join type is right here, and handles the places that did not match on purpose (names them and says why they did not match). | Correct join on a correct key, with the number of places before and after, and the unmatched places counted. | The join runs, but the key was not checked first (for example, a GEOID stored as a number that lost its leading zero), or the unmatched places are not counted. | No join, or a join whose result you cannot explain. |
| 2 | **Verification** | ×3 | At least three assertions that test real assumptions (the number of rows, one row per GEOID, no unexpected missing values, values in a possible range), each with a comment saying what mistake it would catch. **Shows one assertion failing on a deliberately changed copy of your own data**, with the error output. | At least three working assertions covering the number of rows, one row per GEOID, and a value range. | Fewer than three assertions, or assertions that could not fail. | No verification. |
| 3 | **Map, scatterplot, and comparison** | ×2 | A map and a scatterplot that answer your question: titles, axis labels with units, a legend, and places with no data shown as missing rather than hidden. One comparison between groups of places (for example, the top and bottom quarter of tracts by income) with the numbers for both groups. Says why each design choice suits the question. | A labeled map, a labeled scatterplot, and one comparison between groups of places with numbers. | One of the three is missing, or a figure has no labels or units. | None of the three. |
| 4 | **Interpretation** | ×2 | Says what the figures show, with numbers, at the level of places. Says what they cannot show, including that a pattern across places does not describe any one person. Names one specific explanation besides the one you expected. | Says what the figures show, with numbers, about places, not people. | Repeats the figures without saying what they mean, or makes a claim about individual people. | No interpretation, or interpretation the figures contradict. |
| 5 | **Reproducibility** | ×1 | Runs top to bottom on a fresh runtime; steps named; no unexplained numbers in the code; README updated with the people dataset. | Runs top to bottom, readable, README updated. | Runs only if someone fixes something first, or hard to follow. | Does not run. |

### P3 checklist
- [ ] Repository link in the first text cell
- [ ] The key and the expected number of matches, written **before** the merge
- [ ] The number of places before and after the join, and the unmatched places counted
- [ ] Three or more assertions, each with a comment saying what mistake it would catch
- [ ] One assertion shown failing on a deliberately changed copy of the data (for a 4)
- [ ] A labeled map and a labeled scatterplot
- [ ] One comparison between groups of places, with numbers
- [ ] A paragraph saying what the figures show and what they cannot show
- [ ] `README.md` updated
- [ ] Self-scored rubric attached

---

## P4 · Final report and repository
**Due Tuesday, Apr 27, 11:59 PM · 18% · Weighted average of 7 criteria**

P2 and P3 already scored the summary, the join, and the checks. P4 does not score them
again. P4 scores the project as a whole: what you found, whether the report reads as one
argument, what the data cannot tell you, and whether another person can reproduce it.
One row checks that your data record was updated to match the final project. A strong P2
does not raise a weak P4. The report uses the nine headings listed in the syllabus.

| # | Criterion | Wt | 4 · Excellent | 3 · Proficient | 2 · Developing | 1 · Limited |
|---|---|---|---|---|---|---|
| 1 | **Findings** | ×2 | Findings are supported by numbers, stated with care, and interpreted in context. Separates what the data shows from what you suspect. | Findings are clearly presented, with numbers, and interpreted. | Findings are stated with little interpretation, or the claims go beyond the evidence. | Findings are unclear, unsupported, or missing. |
| 2 | **One argument** | ×2 | Reads as one argument from question to conclusion. A reader can follow how pixels became a value for each place and how that value became a finding, without opening the notebook. Says how the question changed because of what the data turned out to be. | The sections connect, and a reader can follow how the data became the finding. | Sections that do not refer to each other. | Separate pieces with no connecting argument. |
| 3 | **What this data cannot tell you** | ×2 | Names specific limits and traces their effect on the conclusions: places smaller than a pixel, modeled values, comparing areas rather than people, and the people or places the data leaves out. Names at least one question this data cannot answer, however carefully it is analyzed. | Names real limits for this project, with some effect on the conclusions stated. | General statements such as "the data could be better." | No discussion of limits. |
| 4 | **AI use log and reflection** | ×2 | A specific account of tools, tasks, and output. Reports at least one thing an AI tool got wrong, how you found out, and what that changed about how you use these tools. | Names the tools and tasks, and says how you checked the output. | A vague statement such as "used ChatGPT for help." | No log, or a log that the work contradicts. |
| 5 | **Maps and charts** | ×2 | The final map and chart answer the question directly. Titles state the finding, axes and legends have units, colors are readable for color-blind readers, and places with no data are shown as missing. Each figure is referred to in the text. | A labeled map and a labeled chart that support the findings and are referred to in the text. | A figure is missing labels, units, or a legend, or is not connected to the text. | No map or no chart. |
| 6 | **Repository and reproducibility** | ×2 | Another person clones the repository, follows the README, and gets your results. No passwords, keys, or tokens anywhere in the repository. Every dataset is downloaded by code or included with its source. | The repository runs with the README. | The repository is there, but another person would need to ask you questions to reproduce it. | No repository, or it does not run. |
| 7 | **Data record carried forward** | ×1 | The data record for every dataset is present and **updated to match the final project**, including anything that changed after P3. | Present and consistent with the final data. | Present but out of date. | Missing. |

### P4 checklist
- [ ] Repository link in the first text cell
- [ ] All nine report headings present (see the syllabus)
- [ ] The report reads from start to end as one argument
- [ ] Every claim can be traced to something in the notebook
- [ ] Specific people or places the data leaves out, named
- [ ] One question the data cannot answer at all, named
- [ ] AI log includes something an AI tool got wrong and how you found out
- [ ] A labeled map and a labeled chart, each referred to in the text
- [ ] Data record updated to the final state
- [ ] Repository cloned into a new folder and run from the README alone
- [ ] No passwords, keys, or tokens in the repository
- [ ] Self-scored rubric attached

---

## Lightning talk and peer feedback
**Week 13 (Fri Apr 16) or Week 14 (Fri Apr 23) · 10%**

The length of each talk depends on how many students are enrolled. I will post it on
Moodle once enrollment is final. You present from your working notebook, not a finished report. Attending both
talk days is part of this grade.

| # | Criterion | Wt | 4 · Excellent | 3 · Proficient | 2 · Developing | 1 · Limited |
|---|---|---|---|---|---|---|
| 1 | **Question, data, and findings** | ×2 | Within the first thirty seconds the audience knows what you asked and which satellite product and people data you used, and they leave knowing what you found. | States the question, the data, and the findings clearly. | Slow to become clear, or one of the three is vague. | The audience cannot tell what you asked or found. |
| 2 | **The hardest data problem** | ×2 | Picks a hard problem, shows the evidence of it, and explains the fix well enough that the audience could do it themselves. | Describes a real problem and how you solved it. | Names a problem without showing it, or picks a minor one. | No problem discussed. |
| 3 | **How you checked** | ×2 | Explains how you knew the result was right, including a check that could have shown you were wrong. | States what you checked and how. | States the result is right without saying how you know. | No checks mentioned. |
| 4 | **One limit** | ×1 | Names a specific limit and states what your conclusion cannot claim because of it. | Names a real limit. | A general statement. | None. |
| 5 | **Clear and on time** | ×1 | Finishes within the time limit. Figures can be read from the back of the room. The audience can repeat the main point afterward. | Close to the time limit, readable figures, and the audience understands the main point. | Runs long, figures cannot be read, or the main point is unclear. | Far over time, or the talk cannot be followed. |
| 6 | **Peer feedback** | ×2 | Every assigned presenter gets one real question and one useful suggestion about *their* project. | A relevant, respectful question and comment for each assigned presenter. | Incomplete, or general enough to fit any project. | Little or none, or dismissive. |

**On Criterion 5.** This criterion scores whether the audience understood the talk, not
how it was performed. Reading from notes, being nervous, an accent, or slides written in
another language first and then translated do not lower the score. If presenting is
difficult for you for any reason, email me by Week 11, and we will find a format that
works.

**On Criterion 2.** Spend about a third of your time on this problem. A specific account
("312 tracts had no value because the raster was in a different CRS") is more useful to
the audience than a summary of everything you built.
