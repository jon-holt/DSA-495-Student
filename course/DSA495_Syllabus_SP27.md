# DSA 495: Geospatial Data Science: Linking Satellite Data to People & Places
### Course Syllabus · Spring 2027

| | |
|---|---|
| **Semester** | Spring 2027 |
| **Instructor** | Jonathan Holt |
| **Email** | Listed on the Moodle course page. Put DSA495-002 in the subject line |
| **Office Hours** | Fridays, 2:00–3:00 PM, on Zoom, plus by appointment (Zoom link on Moodle) |
| **Preferred contact** | Email; expect a reply within one business day |
| **Peer Support** | [DSA Course Collaboration Leaders Peer Support Hours](https://datascienceacademy.ncsu.edu/courses/course-collaboration-leaders/) |
| **Section** | 002 |
| **Class Meetings** | Fridays, 50 minutes; the time and room are listed in MyPack and on Moodle. Attendance required |
| **First / last meeting** | Friday, Jan 15 / Friday, Apr 23, 2027 (14 meetings) |
| **Credit hours** | 1 |
| **Last updated** | December 31, 2026 |

---

## Course Description

Students will learn to use existing satellite products as data for analysis. Applications include finding, loading and summarizing satellite data for places such as counties or census tracts, using Python. Students will join satellite data summaries to social, health, or economic data to answer applied questions.

**Skill-based prerequisite:** basic familiarity with a programming language (for example, Python or R).

**The language of this course is Python.** Everything I teach, show, and grade is in Python, using Google Colab. If you know R better than Python, that is fine. Week 0 (below) includes a short guide for reading Python when you already know another language.

**What we do every week.** Satellites measure things about every place on Earth, many times a year: how much of the ground is covered by trees, how hot the ground surface is, how much pollution is in the air above it, how bright it is at night. Government agencies and universities turn those measurements into free data products. This course teaches you to use those products to answer questions about people and places, such as:

- Do wealthier neighborhoods have more tree cover?
- Who lives on the hottest blocks in Raleigh?
- Do poorer counties have more fine-particle air pollution?
- Which western North Carolina communities lost power longest after Hurricane Helene?

Every week we answer a question like these with the same five steps. Each week uses a different satellite product and a different question, but the steps stay the same:

1. Load the **places**: a table of counties or census tracts with their boundaries.
2. Load a **satellite product**: a grid of values, one value for each small square of ground.
3. **Summarize** the satellite values to each place, for example the average tree cover inside each census tract.
4. **Join** data about the people who live there, such as income or asthma rates from the Census Bureau and the CDC.
5. Make one **map** and one **scatterplot**, and write two sentences: what you found, and one thing the data cannot tell you.

By the end of the semester you will have run these five steps on about ten questions, and you will run them on a question of your own for the course project.

---

## Learning Outcomes

Upon completing DSA 495, students will be able to:

1. Find existing satellite data products and describe what each one measures, at what resolution, and for which years.
2. Load satellite products in Python from files, from online catalogs, and from Google Earth Engine.
3. Summarize satellite data to places such as counties and census tracts, and check that the summary is correct.
4. Join satellite summaries to social, health, and economic data using geographic identifiers.
5. Answer an applied question with a map, a comparison, and a plain statement of what the data cannot show.
6. Document data sources, versions, and steps so that another person can reproduce the work.

### Outcome → Assessment Alignment

| Outcome | Where it is taught | Where it is assessed |
|---|---|---|
| 1. Find and describe satellite products | Wk 1, 3, 5 | A3, A5, P1 |
| 2. Load satellite products in Python | Wk 3, 5, 7, 8 | A3, A5, A7, A8, P2 |
| 3. Summarize to places and check it | Wk 4, 5, 7 | A4, A5, A7, P2 |
| 4. Join to people data | Wk 2, 4, 9, 11 | A2, A4, A9, A11, P3 |
| 5. Answer an applied question | every week | every take-home, P4, lightning talk |
| 6. Document and reproduce | Wk 1, 2, 12 | P0, P2, P4 |

---

## What This Course Does *Not* Cover

So that you can plan your semester and your minor:

- **Processing raw satellite images.** We use finished products that agencies have already processed. We do not correct images for the atmosphere or classify land cover ourselves. A remote sensing course teaches those skills.
- **ArcGIS.** Everything here is Python. Many government jobs also ask for ArcGIS, and I will point you to free training for it at the end of the term.
- **Spatial statistics and spatial regression.** We compute averages, compare groups, and make scatterplots. Methods that account for nearby places being similar to each other are introduced by name only.
- **Machine learning on images.** In Week 12 you will see one AI-derived data product. You will not train image models.
- **Map design as a craft.** You will make clear maps to check your work and to show a result.

---

## About the Data Science and AI Academy

Welcome to an NC State Data Science and AI Academy course. In July 2021, the university-wide and interdisciplinary Data Science and AI Academy launched to meet the growing needs of data science research, education, and expertise in North Carolina and beyond. At NC State, Data Science and AI is for Everyone. DSA courses are designed so that each student can pursue appropriate-level challenges through opportunities to make choices and pursue projects of interest. Whether you have never thought about data science before or bring experience and expertise, we welcome you. Our goal is that after each DSA class you want to learn more.

### How This Course Implements ADAPT

DSA courses follow the **ADAPT Education Model** (All-Campus Data Science and AI Project-Based Teaching and Learning). In this course, that means:

**Project-Based Learning.** One project with four milestones. Each milestone adds one of the weekly steps to your own question: choose the question and the data, summarize the satellite data to your places, join the people data, and report what you found. **There are no quizzes, tests, or exams in this course.**

**Session structure.** Every meeting has three parts, **Launch → Explore → Discuss**:

| Segment | Time | What happens |
|---|---|---|
| Launch | 12–15 min | I write and run the code for the week's first task live, including my mistakes |
| Explore | 25–30 min | You work Part 1 of the week's Lab in the room, with me and your classmates |
| Discuss | 8–10 min | We compare results across the room and look at the take-home part of the Lab |

**Student agency.** You choose the question, the places, and the data for your project. Your project can be about any place in the United States.

**Common Learning Elements addressed.** This course targets: practicing data curation, wrangling, and cleaning; assessing the validity of data, methods, and results; investigating ethical issues in data science; recognizing data as information rather than truth, with error, variability, and degrees of inclusion and exclusion; and communicating with data.

**Workforce preparedness.** You finish with a public GitHub repository that contains a working analysis: a satellite product summarized to places, joined to people data, with a map, a short report, and a record of every data source and version. In Week 14 we spend ten minutes on how to describe that project in a job interview.

**Peer support.** The DSA Course Collaboration Leaders hold peer office hours, in person and on Zoom. They took DSA courses themselves, and you can bring them any question about the course.

**About our research.** To make sure we are providing an appropriate collection of courses with a variety of challenge levels, we collect data to build a practice of continuous improvement. The purpose is to evaluate the DSA and how well we serve our students. We hope to share what we learn with other universities and researchers, and we will ask your permission at the beginning of the course to share your anonymized data. You will complete three brief DSA Student Feedback Questionnaires in class, in Weeks 1, 7, and 14.

---

## Your Time

This is a 1-credit course. The university expects about **three hours per week in total**: 50 minutes in class and about two hours on your own. My plan for a typical week:

| | Time |
|---|---|
| Class meeting | 50 min |
| Finish the week's Lab at home | 45–60 min |
| Reading (at most 12 pages, always used in the Lab) | 20 min |
| Project work (more in the weeks before a milestone) | 20 min–2 h |

The project row changes from week to week. The milestone handouts estimate 2–3 hours for P1, 4–5 for P2, 5–7 for P3, and 8–10 for P4. Spread over their windows, that is 20–40 minutes in most weeks and one to two hours a week in the two or three weeks before a milestone is due. Weeks 6, 10, and 12 have no take-home Lab, so that you can spend that time on the project.

**If you routinely spend more than three hours a week on this course, please tell me.** That means my plan is wrong, not that you are working too slowly, and I would rather fix it in Week 4 than read about it in an evaluation in May.

---

## Course Materials

**Everything required is free.** There is no textbook to buy.

**Software.** Google Colab, a free notebook service that runs Python in your web browser. Every Lab opens in Colab with one link, and the first cell installs what the Lab needs. You do not need to install anything on your laptop.

**Accounts.** You will create two free accounts in Week 1, as part of P0:

- a **NASA Earthdata Login**, which gives access to NASA satellite data, and
- a **Google Earth Engine** project for noncommercial use, which lets you run calculations on Google's copy of many satellite products.

Both accounts work as soon as you finish signing up. The P0 handout lists the steps for each one and gives you a short code cell that checks the account works. If an account does not work, you can still finish every Lab, because each Lab also loads its data from the course data pack.

**The course data pack.** Some public datasets were moved or removed from government websites in 2025. To make sure every Lab works on the day we use it, I have saved a copy of each file the Labs need, clipped to North Carolina, in the course GitHub repository. Each file is listed in the data pack's README with its source, version, the date it was downloaded, and its license. Labs teach you to get the data from the original source and also load the same data from the pack.

**References**

- **[R1]** Tenkanen, Heikinheimo & Whipp, *Python for Geographic Data Analysis*, free at <https://pythongis.org/>. Our general reference for maps and spatial data in Python.
- **[R2]** Dorman, Graser, Nowosad & Lovelace, *Geocomputation with Python*, free at <https://py.geocompx.org/>. Chapter 5 covers summarizing a grid of values to areas, which is the main skill in this course.
- **[R3]** Rey, Arribas-Bel & Wolf, *Geographic Data Science with Python*, free at <https://geographicdata.science/book/>. Used for the weeks on scale and on comparing places.
- **[R4]** The Carpentries, *Introduction to Geospatial Raster and Vector Data with Python*, free at <https://carpentries-incubator.github.io/geospatial-python/>.
- **[R5]** NASA Applied Remote Sensing Training (ARSET) recordings, free at <https://appliedsciences.nasa.gov/what-we-do/capacity-building/arset>. Used as short "guest lectures" in the heat and air quality weeks.
- **[R6]** Documentation we use every week: [geopandas](https://geopandas.org/), [rioxarray](https://corteva.github.io/rioxarray/), [exactextract](https://isciences.github.io/exactextract/).

### Where Our Data Comes From

We work through the same questions in class so that we can help each other. You choose your own data for the project.

| Data | Used in | What it is |
|---|---|---|
| Census tracts and counties, with American Community Survey data | every week | Places, plus income, age, race, and housing for the people who live there |
| CDC PLACES | Wk 2, 9 | Estimated rates of asthma and other health conditions for each census tract |
| Annual NLCD land cover and impervious surface | Wk 3 | What covers the ground in each 30 m square, and how much of it is pavement or roof, every year since 1985 |
| USFS Tree Canopy Cover | Wk 4 | The percent of each 30 m square covered by tree crowns |
| Landsat surface temperature | Wk 5, 6 | How hot the ground surface was on a summer morning |
| Mapping Inequality (HOLC redlining maps) | Wk 6 | Neighborhood grades drawn by a federal agency in the 1930s |
| Satellite-derived PM2.5 (Washington University in St. Louis) | Wk 7 | Estimated fine-particle air pollution near the ground |
| CDC/ATSDR Social Vulnerability Index | Wk 7, 9 | A score for how much support a community may need in a disaster |
| Sentinel-5P TROPOMI NO2 | Wk 8 | Nitrogen dioxide, a pollutant from traffic and power plants, in the air above each area |
| NOAA Hazard Mapping System smoke | Wk 9 | Daily outlines of wildfire smoke drawn by NOAA analysts |
| NASA Black Marble | Wk 10 | How bright each area is at night |
| NASA OPERA surface water; Overture building footprints | Wk 11 | Where water covered the ground after a flood, and the outline of every building |
| AlphaEarth satellite embeddings | Wk 12 | An AI-made summary of each 10 m square, as a list of 64 numbers |

---

## Week 0: Getting Ready (optional, before Jan 15)

Posted on Moodle before the term starts:

- **Skills self-check notebook.** About twenty minutes, not graded. It tells you which parts of Python to review before Week 2. You report your result in A1.
- **Python essentials notebook.** The Python this course uses and nothing else: lists and dictionaries, functions, f-strings, and reading an error message.
- **Reading Python when you know R.** A one-page guide that shows the R version of each Python step we use.

These are optional. If the self-check is difficult for you, please work through the Python essentials notebook before Week 2.

---

## Assessment

DSA courses are project-based. The project grows out of the weekly Labs.

| Component | Weight |
|---|---|
| **In-class activities & participation** | 15% |
| **Labs, take-home half** | 30% |
| **Project** | 55% |
| · P1: Your question and your data | 5% |
| · P2: Pixels to places | 10% |
| · P3: Places to people | 12% |
| · P4: Final report and repository | 18% |
| · Lightning talk & peer feedback | 10% |

**Final Mark** = In-class (0.15) + Labs (0.30) + Project (0.55)

**One Lab per week, graded in two parts.** You start the Lab during Explore and submit the Checkpoint before you leave. That is your in-class credit. To earn it, you must be in class (write your name on the attendance board) and submit the Checkpoint. **Your two lowest in-class scores are dropped**, so missing two classes does not lower your in-class grade. You finish the second half of the Lab at home; that half is the take-home, and its number matches the week: A1 in Week 1, A4 in Week 4, and so on. Weeks 6, 10, and 12 have no take-home, so there is no A6, A10, or A12.

**Why the weights are set this way.** A language model can produce a finished-looking notebook very quickly. It cannot tell you whether your tract averages are correct, whether your join matched every tract, or what your data cannot show. The milestones ask you to show those checks, so they carry more of the grade.

### Rubrics and Revision

Every rubric in this course is posted in **Week 1**, in two documents: *DSA 495 Project Rubrics* covers P1 through P4 and the lightning talk, and *DSA 495 Lab Rubric* covers the take-homes with four criteria that are the same every week. Each criterion is scored from 1 to 4:

| Level | What it means |
|---|---|
| **4 · Excellent** | Correct, complete, and shows judgment about *why* this choice and not the alternatives |
| **3 · Proficient** | Correct and complete |
| **2 · Developing** | Attempted, but incomplete or partly wrong, or a required part is missing |
| **1 · Limited** | Missing, or present but unusable |

The score is the weighted average of the criteria, converted with one formula: **percentage = 88 + (average − 3) × 12**. Proficient on every criterion is an 88, a B+. Correct and complete work earns that grade. The A range requires judgment: a check that could have failed, and a stated reason for your choice.

Submit a self-scored copy of the rubric with each milestone. It is not graded, takes about ten minutes, and helps you find missing parts before I grade the work.

**P1, P2, and P3 may each be revised once**, within one week of getting feedback, with a note saying what changed. The revised score replaces the original. A criterion that first scored 1 can rise to at most 3. P4 and the lightning talk cannot be revised, because the term ends.

### Grading Scale

Standard NC State letter grading:

| | | | |
|---|---|---|---|
| 97 ≤ A+ ≤ 100 | 93 ≤ A < 97 | 90 ≤ A- < 93 | |
| 87 ≤ B+ < 90 | 83 ≤ B < 87 | 80 ≤ B- < 83 | |
| 77 ≤ C+ < 80 | 73 ≤ C < 77 | 70 ≤ C- < 73 | |
| 67 ≤ D+ < 70 | 63 ≤ D < 67 | 60 ≤ D- < 63 | 0 ≤ F < 60 |

**Credit-only (S/U).** To receive an S, complete all assignments and earn a C- (70%) or better. Conversion is subject to university deadlines; see the [Registration and Records calendar](https://studentservices.ncsu.edu/calendars/academic/) and [REG 02.20.15](http://policies.ncsu.edu/regulation/reg-02-20-15).

**Auditors (AU).** The DSA has a no-auditing policy. You may take DSA courses pass/fail instead. See [REG 02.20.04](http://policies.ncsu.edu/regulation/reg-02-20-04).

**Incomplete grades.** If an extended deadline is not authorized, an unfinished incomplete automatically changes to F after either the end of the next regular semester in which you are enrolled (excluding summer) or 12 months if you are not enrolled, whichever is shorter. Incompletes that change to F count as an attempted course on transcripts. Fulfilling an incomplete is the student's responsibility. See [REG 02.50.03](http://policies.ncsu.edu/regulation/reg-02-50-3).

---

## The Course Project

One project, four milestones. You choose the question, the places, and the data.

**The core requirement:** answer a question about places using **at least one satellite product summarized to a set of places** (counties, census tracts, or another geography) and **at least one dataset about the people in those places**, joined to it.

A strong question names a place, a satellite measurement, and a group of people. For example: "In Mecklenburg County, do census tracts with more residents over 65 have higher summer surface temperatures?"

### Milestones

| Milestone | Due | What you turn in |
|---|---|---|
| **P0** · Workspace | Thu Jan 21 | Colab working, a GitHub repository for the project, the Week 1 setup check output, and both data accounts set up and tested |
| **P1** · Your question and your data | **Thu Feb 4** | Your question; your places; one satellite product and one people dataset; the version, resolution, and license of each; evidence that you can load each one |
| **P2** · Pixels to places | **Thu Feb 25** | Your satellite product summarized to your places, with a data record (product, version, resolution, dates, license) and the checks that show the summary is correct |
| **P3** · Places to people | **Thu Apr 1** | The join to your people data, with row counts before and after; one map, one scatterplot, and one comparison between groups of places |
| **P4** · Final report and repository | **Tue Apr 27** | A report, a notebook that runs from start to end, a `README.md`, and your AI use log, all in your public repository |
| **Lightning talk** | Apr 16 or Apr 23 | A short talk from your working notebook, plus peer feedback for the talks you are assigned |

From P2 onward, every milestone must include a working `README.md` that says where each dataset came from.

The P4 report is due after both talk days, so that you can use the feedback from your talk.

### P4 Report Sections

Use these headings.

1. **Question and motivation.** What you asked, and why it matters to someone.
2. **Places.** Which geography you used (for example, census tracts in two counties) and why.
3. **Data sources, versions, and terms.** For each dataset: who made it, what it measures, its version and resolution, the years it covers, its license, and how you got it.
4. **Pixels to places.** How you summarized the satellite data to your places, and the checks that show the summary is correct.
5. **Places to people.** How you joined the people data, how many places matched, and what you did with places that did not match.
6. **Findings.** What you learned, with a map and at least one chart.
7. **What this data cannot tell you.** Limits from resolution (a satellite square larger than some of your places), from modeled data, and from comparing areas rather than people. Which people or places your data leaves out.
8. **AI use log and reflection.** What tools you used, for what, what they got wrong, and how you found out.
9. **Reproducibility.** The repository link and steps another person can follow to get your results.

### Lightning Talk

Cover your question, your data, the hardest data problem you had and how you solved it, how you checked your result, what you found, and one thing your data cannot tell you. You present from a working notebook, not a finished report. Attending both talk days is part of your grade, and you will complete peer feedback forms.

### Project Rules (read before P1)

- Use only data that is free and public, and follow each dataset's license. Some licenses require you to name the source; some require that anything you publish from the data uses the same license.
- **Never** use data behind a login that you were not given for this course, or data that identifies individual people.
- **Never** put passwords, keys, or tokens in your notebook or your repository. Store them in Colab Secrets. Week 1 shows you how.
- Record the version and download date of every dataset. Public data can change or disappear, and your record lets you and others see exactly what you used.
- If a data source you planned to use disappears or stops working, tell me within 48 hours with what changed. If you document how you changed your plan, I score that as a strength.
- If you are unsure whether a dataset is allowed, ask me before you use it. Changing your plan in Week 3 is easy. Changing it in Week 11 means redoing several weeks of work.

---

## Course Schedule

*Subject to change. Materials for each week are posted in the matching Moodle week. Work is due the Thursday after class at 11:59 PM unless noted.*

Naming convention for all submissions: `DSA495_002_SP27_A1_[yourUnityID]`

### Week 1 · Jan 15: Pixels, Places, People
**Topics**
- 1.1 See the five weekly steps from start to finish on one finished example: tree cover and income in Wake County
- 1.2 Set up Colab, GitHub, and the course data accounts
- 1.3 Make a first map of North Carolina census tracts

**Do** · DSA Questionnaire 1 (in class) · **A1** About You and Your Questions · **P0** Workspace (due Thu Jan 21)

We start with a finished result so that you can see what every week produces. Then we set up the tools, so that from Week 2 on, we can spend class time on the questions.

### Week 2 · Jan 22: Places as Data
**Question** · Which Wake County census tracts report the most asthma, and are they lower-income?
**Topics**
- 2.1 Describe census geographies: counties, tracts, and block groups
- 2.2 Join two tables by a geographic identifier (GEOID), and count the rows that match
- 2.3 Read a margin of error in Census survey data
- 2.4 Explain why a pattern across tracts does not describe any one person

**Data** · American Community Survey income; CDC PLACES asthma estimates
**Do** · Lab 2 · **A2** · P1 handout posted
**Read** · [R1] chapter on geographic data tables

There is no satellite data this week. We start with the people data because the join step is where many mistakes happen that produce no error message, for example a GEOID that lost its leading zero.

### Week 3 · Jan 29: Pixels as Data
**Question** · How much of Wake County was paved over between 1985 and 2024, and where?
**Topics**
- 3.1 Explain the difference between raster data (a grid of squares) and vector data (points, lines, and shapes)
- 3.2 Describe resolution: what one 30 m square can and cannot show
- 3.3 Check and match coordinate reference systems, so that two layers line up on the map

**Data** · Annual NLCD land cover and impervious surface
**Do** · Lab 3 · **A3**
**Read** · [R4] raster lessons

### Week 4 · Feb 5: Pixels to Places
**Question** · Do wealthier neighborhoods have more tree cover?
**Topics**
- 4.1 Compute zonal statistics: the average (or sum, or share) of the grid squares inside each place
- 4.2 Compare counting whole squares with counting the part of each square inside a place, and see how the answer changes for small tracts
- 4.3 Compare your results with a published measure, the Tree Equity Score

**Data** · USFS Tree Canopy Cover; American Community Survey income; Tree Equity Score
**Do** · Lab 4 · **A4** · **P1 due Thu Feb 4** · P2 handout posted
**Read** · [R2] Chapter 5

This is the most important skill in the course. From this week on, every Lab uses it.

### Week 5 · Feb 12: Finding Data in a Catalog
**Question** · Who lives on the hottest blocks in Raleigh?
**Topics**
- 5.1 Search an online catalog of satellite images by place, date, and cloud cover
- 5.2 Convert stored values to degrees Celsius, and remove cloudy squares
- 5.3 Explain the difference between ground-surface temperature and air temperature

**Data** · Landsat surface temperature from the Microsoft Planetary Computer catalog
**Do** · Lab 5 · **A5**
**Read** · NASA ARSET urban heat training, selected segment

Landsat passes over North Carolina at about 10:30 in the morning, so these images do not show the hottest part of the day. We look at what that means for our results.

### Week 6 · Feb 19: Redlined and Hot
**Question** · Are Durham's redlined neighborhoods hotter today?
**Topics**
- 6.1 Repeat a published finding with our own data: researchers found formerly redlined neighborhoods about 2.6 °C warmer on average across U.S. cities
- 6.2 Compare satellite surface temperature with measured air temperature from the NC Heat Watch campaign

**Data** · Mapping Inequality redlining maps; Landsat surface temperature
**Do** · Lab 6 (in class only, no take-home) · P2 work time · **P2 due Thu Feb 25**

### Week 7 · Feb 26: Air Quality I: Particles
**Question** · Do poorer counties have more fine-particle air pollution?
**Topics**
- 7.1 Open a NetCDF file, a common format for satellite and climate data
- 7.2 Average over several years and compare with the EPA standard of 9 µg/m³
- 7.3 Compare area-weighted and population-weighted averages: the pollution over the land versus the pollution where people live
- 7.4 Explain the difference between measured data and modeled data

**Data** · Satellite-derived PM2.5; CDC/ATSDR Social Vulnerability Index
**Do** · Lab 7 · **A7** · DSA Questionnaire 2 (in class)

### Week 8 · Mar 5: Air Quality II: Gases from Space
**Question** · Do Charlotte's majority-minority census tracts have more nitrogen dioxide in the air above them?
**Topics**
- 8.1 Run a calculation in Google Earth Engine from Python
- 8.2 Count how many satellite squares fall in each tract before comparing tracts
- 8.3 Compare results at the tract level and the county level, and explain why they differ
- 8.4 See hourly pollution data from TEMPO, a satellite launched in 2023

**Data** · Sentinel-5P TROPOMI nitrogen dioxide; American Community Survey race and ethnicity
**Do** · Lab 8 · **A8**
**Read** · [R3] chapter on scale and areal units

### Week 9 · Mar 12: Wildfire Smoke
**Question** · Which North Carolina counties had the most smoke in June 2023, and are those counties more vulnerable?
**Topics**
- 9.1 Overlay two sets of shapes: daily smoke outlines and county boundaries
- 9.2 Count the days with heavy smoke in each county
- 9.3 Join the counts to social vulnerability and asthma data

**Data** · NOAA Hazard Mapping System smoke outlines; Social Vulnerability Index; CDC PLACES
**Do** · Lab 9 · **A9 (due Thu Mar 25, after spring break)** · P3 handout posted

### Spring Break · Mar 19: no class

### Week 10 · Mar 26: Lights Out
**Question** · Which western North Carolina communities lost power longest after Hurricane Helene?
**Topics**
- 10.1 Compare nighttime brightness before and after a disaster
- 10.2 Describe what clouds and moonlight do to nighttime images
- 10.3 Describe what happens to data when a satellite is retired

**Data** · NASA Black Marble nighttime lights; American Community Survey age and housing
**Do** · Lab 10 (in class only, no take-home) · P3 work time · **P3 due Thu Apr 1**

### Week 11 · Apr 2: Floodwater
**Question** · Whose homes were in Hurricane Helene's floodwater?
**Topics**
- 11.1 Use a satellite map of surface water to outline a flood
- 11.2 Count the buildings inside the flood outline in each tract, using a short SQL query with DuckDB
- 11.3 Describe which floods a satellite cannot see, such as fast floods under cloud cover

**Data** · NASA OPERA surface water; Overture Maps building footprints; American Community Survey
**Do** · Lab 11 · **A11** · Lightning talk sign-up opens

### Week 12 · Apr 9: What's New
**Question** · Can an AI-made data product find neighborhoods like this one?
**Topics**
- 12.1 Describe a satellite embedding: a list of 64 numbers that summarizes each 10 m square
- 12.2 Find tracts similar to a chosen tract, and predict income from embeddings
- 12.3 Explain why an accurate prediction does not explain a cause
- 12.4 Describe what happened to EJScreen and other federal tools in 2025, and how copies were saved

**Data** · AlphaEarth satellite embeddings; American Community Survey income
**Do** · Lab 12 (in class only, no take-home) · P4 work time

### Week 13 · Apr 16: Lightning Talks, Day 1
**Do** · Lightning talks (first half) · Peer feedback forms · Bring a working notebook

*This session also has extra time. If we lose a Friday to weather or a closure, we use the rest of this session to catch up.*

### Week 14 · Apr 23: Lightning Talks, Day 2, and What to Learn Next
**Do** · Lightning talks (second half) · Peer feedback forms · DSA Questionnaire 3 (in class) · **P4 due Tue Apr 27, 11:59 PM**

We close with a one-page list of what to learn next and where: ArcGIS, spatial statistics, and image classification. Then we spend ten minutes on how to describe your project in a job interview.

**Spring 2027 calendar notes.** No university closure falls on a Friday this term: MLK Day (Mon Jan 18) · Wellness Day (Tue Feb 16) · **Spring break Mar 15–19, no class Fri Mar 19** · Tue Apr 27 last day of classes. Our section meets 14 times, Jan 15 through Apr 23.

---

## Course Policies

### Attendance
**Attendance is required.** We meet once a week for fifty minutes. That is about twelve hours of class for the whole course, so missing one session means missing a large part of it. In-class credit for a week requires that you attend that class and submit its Checkpoint.

**You can miss two classes without losing in-class credit.** At the end of the semester, your two lowest in-class scores are dropped. You do not need to explain or document these two absences. Please save them for illness, travel, interviews, or emergencies.

If you miss more than two classes for a reason the university excuses under [REG 02.20.03](https://policies.ncsu.edu/regulation/reg-02-20-03/), talk to me and we will arrange a way to make up the in-class credit. Missing a lightning talk day also affects your lightning talk grade, which is part of the project and is not dropped.

### Absences
Tell me in advance if you will miss class, and schedule time to catch up. I will not repeat a whole session by email, but I will help you with the specific part you are stuck on.

### Contingency
If we lose a session to weather or a closure, that week's Lab is done online: I post a recorded Launch, and you complete the Lab on your own. We use the extra time in Week 13 to catch up. The lightning talks are never cut. I will announce any change on Moodle within 24 hours.

### Late Work and Extensions
Work is due at the date and time listed in Moodle.

If you need more time, contact me more than 24 hours before the deadline with a valid reason, and I will consider an extension. **P4 and the lightning talk are not eligible**, because the semester ends and other students' grades depend on the talk schedule. Work submitted late without an approved extension receives 0%.

If something serious happens, please talk to me early. I can do much more to help you in Week 9 than in Week 14.

### Collaboration
Work with other students. Use every resource you have. Name your collaborators and sources in every submission. You are responsible for understanding everything you submit.

---

## AI Use Policy

**You may use generative AI tools in this course, and I expect that you will.** Examples are Copilot, Claude, ChatGPT, and Gemini in Colab. Employers expect you to know how to use them.

Conditions:

1. **Disclose.** Every submission includes a short AI note: which tools you used, for what, and what you changed. One or two sentences is enough. P4 requires a longer log.
2. **Explain.** You must be able to explain any line of code you submit, if I ask you about it.
3. **Own it.** The correctness of your work is your responsibility. AI tools often make mistakes that produce no error message in this kind of work: they join tables on a number column that lost its leading zeros, or they average two map layers that do not line up. If an AI tool makes a mistake like that, it is still your submission.

Undisclosed AI use is an academic integrity violation and is handled as one.

---

## Academic Integrity

Students must comply with the university policy on academic integrity in the [Code of Student Conduct 11.35.01](https://policies.ncsu.edu/policy/pol-11-35-01/), sections 8 and 9, and uphold the Pack Pledge: *"I have neither given nor received unauthorized aid on this test or assignment."* Violations are handled under the Student Discipline Procedures. See the [Academic Integrity](https://studentconduct.dasa.ncsu.edu/academic-integrity/) page.

**Honor Pledge.** Your submission on any assignment indicates: "I have neither given nor received unauthorized aid on this test or assignment."

---

## Digital Course Components

Students may be required to disclose personally identifiable information to other students via digital tools such as email or web postings, where relevant to the course. Examples include online discussion of class topics and posting of student coursework. All students are expected to respect each other's privacy by not sharing or using such information outside the course.

**Moodle.** Our main place for communication outside class. Check it for announcements, assignments, and materials. Assignments and the project are submitted there.

**GitHub.** Course materials and the data pack are posted in a public GitHub repository, and your project is stored in your own public GitHub repository. Your project repository should contain your code, your report, and data you are allowed to share. It should never contain passwords or keys.

**Class Recordings.** In-class sessions may be recorded in a way that also records students. These recordings MAY be used beyond the current semester or outside the course. Contact me with concerns.

**Technology Requirement.** This course requires a laptop and internet access. Bring the laptop every week. If you need one, the Libraries' [Technology Lending Service](https://www.lib.ncsu.edu/devices) lends them. All coursework runs in **Google Colab**, in your web browser. P0 in Week 1 confirms that your setup works.

---

## Additional Policies

Students are responsible for reviewing the NC State PRRs pertaining to their course rights and responsibilities:

- [Equal Opportunity and Non-Discrimination Policy Statement](https://policies.ncsu.edu/policy/pol-04-25-05/)
- [Code of Student Conduct](https://policies.ncsu.edu/policy/pol-11-35-01/)
- [Grades and Grade Point Average](https://policies.ncsu.edu/regulation/reg-02-50-03/)
- [Credit-Only Courses](https://policies.ncsu.edu/regulation/reg-02-20-15/)
- [Audits](https://policies.ncsu.edu/regulation/reg-02-20-04/)

---

## Student Resources

Academic and Student Affairs maintains a site with links for student support including academic support, community support, health and wellness, and financial hardship: [Find Help on Campus](https://dasa.ncsu.edu/students/).

**Disability resources.** Reasonable accommodations will be made for students with verifiable disabilities. To use available accommodations, register with the [Disability Resource Office](https://dro.dasa.ncsu.edu/). See also [REG 02.20.01](https://policies.ncsu.edu/regulation/reg-02-20-01/).

**Safe at NC State.** We take the health and safety of students, faculty, and staff seriously. The Office of Equal Opportunity provides services and resources to support and guide individuals in obtaining help. See [Safe at NC State](https://oied.ncsu.edu/safe-at-nc-state/).

**Supporting Fellow Students in Distress.** As members of the Wolfpack community we share a responsibility to look out for one another. If a classmate's behavior concerns you, for their well-being or yours, report it through [NC State CARES](https://prevention.dasa.ncsu.edu/nc-state-cares/). You may report anonymously, though sharing your contact information lets them follow up with you.

---

## Syllabus Modification Statement

This syllabus may be modified according to course needs.
