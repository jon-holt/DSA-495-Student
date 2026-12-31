# DSA 495: Lab Rubric
### The take-home half of the weekly Lab (A1–A11) · Spring 2027

---

## What this rubric covers

Each week has **one Lab** in two halves.

- **Part 1** is in-class work. You submit the Checkpoint to the "AN [PART 1 - IN CLASS]"
  dropbox before you leave class. This rubric does not score Part 1. Part 1 earns 100 if
  you were in class (your name is on the attendance board) and you submitted the
  Checkpoint, and 0 otherwise. Your two lowest in-class scores are dropped. In-class work
  is 15% of the course grade.
- **Part 2** is the take-home. Its number matches the week: A1 in Week 1, A4 in Week 4,
  and so on. There are nine take-homes: A1–A5, A7, A8, A9, and A11. Weeks 6, 10, and 12
  have no take-home, so that you can work on the project, and Weeks 13 and 14 are
  lightning talks. You submit each take-home to the "AN [PART 2 - AT HOME]" dropbox by
  the Thursday after class at 11:59 PM. The one exception is A9, which is due Thursday,
  Mar 25, because of spring break. **This rubric scores Part 2.** The take-homes together are 30% of the course
  grade.

The take-home should take about **45–60 minutes**, because it continues the work you
started in class. If it often takes you longer, please tell me, so I can fix the Lab.

Name every file `DSA495_002_SP27_AN_[yourUnityID].ipynb`, with the week number in place
of N and your Unity ID in place of `[yourUnityID]`.

---

## The four levels

Each criterion gets one score from 1 to 4.

| Level | What it means |
|---|---|
| **4 · Excellent** | Correct and complete, and it shows judgment: a check that could have failed, or a stated reason for choosing one approach over another |
| **3 · Proficient** | Every required part is there and is a real attempt. A wrong number gets a note from me, not a lower score |
| **2 · Developing** | A required part is missing, or a value is made up (the data cannot produce it) |
| **1 · Limited** | The work for this criterion is missing, or present but cannot be used |

### What "a real attempt" means

I write these rules down here so that you know them before you start.

- **A wrong answer is not a missing answer.** If you worked on a question with the data
  and got the wrong number, you get a 3 on that criterion and a note with the right
  number. You do not lose points for it.
- **A skipped part scores 2.** Each Lab lists what Part 2 asks for: every number, table,
  map, scatterplot, and paragraph. If one of those parts is missing, or still shows the
  placeholder text such as *Answer here.*, the criterion that part belongs to scores 2.
- **A made-up value scores 2.** A number, place name, or column that your data cannot
  produce, and that your own output contradicts, scores 2 on Correctness. A small copying
  mistake (writing 56.7 for 56.37) is a slip, not a made-up value, and gets a note.
- **If a question can be read in two ways, either reading counts.** An answer that is
  true for the data under a reasonable reading of the question gets full credit.
- **A missing AI use note scores 2 on Documentation.** The note can be one sentence, and
  "none" is a complete answer when you used no AI tools.

### From scores to a percentage

The four criteria have weights (×2, ×2, ×2, ×1). Your score is the weighted average,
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
The A range needs judgment as well: a check that could have failed, and a stated reason
for your choice.

---

## The four criteria

| # | Criterion | Wt | 4 · Excellent | 3 · Proficient | 2 · Developing | 1 · Limited |
|---|---|---|---|---|---|---|
| 1 | **Correctness** | ×2 | Every answer matches the data. Where the data allowed more than one reasonable result, you say which one you chose and why. | Every required answer is there and comes from the data. Your tract summaries and joined values match what the code produces. Wrong numbers get a note. | A required answer is missing, or a value is made up. | Answers are missing, or have nothing to do with the data. |
| 2 | **Verification** | ×2 | You ran a check that could have failed and show its output, and you say what you checked for and did not find. Examples: the number of tracts before and after a join, the CRS of both layers printed side by side, the number of valid pixels or days in each tract. | At least one real check for each major step, with its output shown. | You state that the result is right without showing evidence, or the only checks could not have failed. | No checks anywhere. |
| 3 | **Interpretation** | ×2 | You say what the result shows, what it cannot show, and name something specific that the data leaves out. Every claim has a number. | You say what the numbers show at the tract (or county) level, in plain language, with numbers. You do not claim the result is true for individual people. | You repeat the output without saying what it means, a required paragraph is missing, or the claims go beyond the evidence (for example, a claim about individual people from tract averages). | No written answers, or written answers that the output contradicts. |
| 4 | **Documentation** | ×1 | Another person could rerun and follow it: steps labeled, data source and version stated, and an AI use note that says what you used and what you changed. | The notebook runs from top to bottom on a fresh Colab runtime, the steps are labeled, and the AI use note is there. | The notebook runs only if someone fixes something first, or the AI use note is missing or still a placeholder. | The notebook does not run, or the saved output does not match the code. |

**On Criterion 2.** "2,660 tracts in, 2,660 matched, 0 without a value" is a check. "The
join worked" is not. Printing the first five rows with `.head()` is not a check, because
it cannot fail.

**On Criterion 3.** Every result in this course compares places, not people. "Tracts with
more tree cover have higher median incomes" is a statement about tracts. "Richer people
have more trees" is a statement about people, and tract data cannot support it. This
mistake is common, and the Labs point it out each time.

**On Criterion 4.** Before you submit, choose **Runtime > Restart session and run all**,
and check that every cell runs without an error. A notebook that runs only in the order
you happened to write it does not meet this criterion.

**On the filename.** A small slip in the filename (a missing underscore, the wrong case)
gets full credit and a reminder. A file that ignores the naming pattern completely gets
at most a 3 on Documentation.

**On A1.** Tasks 2.1 and 2.2 have correct answers and are scored as written. Tasks 2.3 (a
paragraph about you) and 2.4 (a first project question) have no wrong answers. For those
two tasks, Correctness means complete and specific: every part of the question is
answered, about a real place and real data.

---

## What your feedback looks like

Your feedback on Moodle has one line for each criterion, with its score, its level, and,
where there is something to fix, a short note: one problem and one next step. For
example:

- Correctness: 3 (proficient). Your county has 38 tracts, not 36. Two tracts had no
  income, and `dropna()` removed them before you counted.
- Verification: 4 (excellent).
- Interpretation: 3 (proficient).
- Documentation: 2 (developing). The AI use note still says *Answer here.* Write one
  sentence, or "none."
