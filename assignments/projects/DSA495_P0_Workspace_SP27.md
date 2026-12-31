# P0: Workspace

**DSA 495 · Spring 2027 · Project Milestone 0**

| | |
|---|---|
| **Introduced** | Week 1 (Friday, Jan 15), in class |
| **Due** | **Thursday, Jan 21, 11:59 PM** |
| **Weight** | Completion-graded, no rubric. P0 counts as part of your in-class credit |
| **Submit** | One notebook to the **P0** dropbox on Moodle. Filename `DSA495_002_SP27_P0_[yourUnityID].ipynb` |
| **Time** | About 45–60 minutes: Colab and the smoke test ~10, GitHub ~15, the two data accounts ~20–30 |

---

## Purpose

P0 checks that every tool and account you need for this course works, before any graded
work depends on it. You finish with five things:

1. a working Colab notebook in a `DSA495` folder in Google Drive,
2. a smoke test that passes,
3. a public GitHub repository for your project,
4. a NASA Earthdata Login, with its username and password stored in Colab Secrets, and
5. a Google Earth Engine project that you have tested from Colab.

Accounts cause more problems in the first weeks of a course like this one than anything
else, and most problems are easy to fix if we find them now. **If any step fails, submit
what you have and describe the problem in one or two sentences. A reported problem still
receives full credit**, and we fix it together. A problem that nobody reports becomes a
real obstacle in Week 8, when the first lab uses Earth Engine.

---

## 1. A P0 notebook in a `DSA495` folder

1. Go to [colab.research.google.com](https://colab.research.google.com) and sign in with a
   Google account.
2. Open a new notebook (**File > New notebook in Drive**) and rename it
   `DSA495_002_SP27_P0_[yourUnityID]`, with your Unity ID in place of `[yourUnityID]`.
3. In Google Drive, make a folder named `DSA495` and move the notebook into it
   (in Colab: **File > Move**). Save every notebook for this course in this folder.

You will add cells to this notebook in the steps below and submit it at the end.

## 2. The smoke test

You ran the smoke test in class, in Task 1.1 of Lab 1. It imports every Python package the
course uses and loads one file from the course data pack.

1. Copy the whole output of the smoke test cell from your Lab 1 notebook. If you were not in
   class, open Lab 1 from Moodle and run its first two code cells.
2. In your P0 notebook, add a text cell (**+ Text**), type `Smoke test output:` and paste the
   output below it.

The last line must be `SMOKE TEST PASSED`. If it says `SMOKE TEST FAILED`, paste the output
anyway and write which package failed.

## 3. A GitHub account and your project repository

Your course project is submitted at the end of the semester as a public **repository** on
GitHub. A repository (a "repo" for short) is a project folder that GitHub stores online,
with a record of every change. This step creates an empty one.

1. Create a [GitHub](https://github.com) account if you do not have one. Choose a
   professional username, because the repository will be public and you may want to show it
   to employers.
2. Click **New repository**. Name it `dsa495-project` and set it to **Public**.
3. On the same screen, check **Add a README file**, and under **Add .gitignore** choose the
   **Python** template. Click **Create repository**.
4. In your P0 notebook, add a text cell with the repository's web address, for example
   `https://github.com/yourname/dsa495-project`.

Two rules apply from now on, because the repository is public: **never put a password, key,
or token in it**, and **never put data that identifies individual people in it**.

## 4. A NASA Earthdata Login

NASA publishes many of the satellite products we use (night lights in Week 10, flood water
in Week 11). Downloading them requires a free **Earthdata Login** account.

1. Go to [urs.earthdata.nasa.gov/users/new](https://urs.earthdata.nasa.gov/users/new).
2. Choose a username (lowercase letters, numbers, periods, and underscores only) and a
   password of at least 12 characters with an uppercase letter, a lowercase letter, a
   number, and a special character.
3. Fill in your name, email, and country.
4. Under **Affiliation**, choose **Education**, and type `NC State University` under
   **Organization**. Do not skip the affiliation: some NASA download services refuse
   accounts without one.
5. Submit the form, then open the confirmation email from NASA and click the link in it.
   Your account works as soon as you confirm the email.

Keep your password somewhere safe, such as a password manager. Never type it into a code
cell, as the next step explains.

## 5. Store your Earthdata username and password in Colab Secrets

Code in a notebook is visible to anyone who opens the notebook, and so is anything you type
into a code cell. **Colab Secrets** is a place in your Google account where Colab stores
passwords and keys, so that your code can use them without showing them. You set it up once,
and every notebook you open can use it after you allow access.

1. In your P0 notebook, click the **key icon** in the left sidebar.
2. Click **Add new secret**. In the **Name** field type `EARTHDATA_USERNAME`, and in the
   **Value** field type your Earthdata username. Turn on **Notebook access**.
3. Add a second secret named `EARTHDATA_PASSWORD` with your Earthdata password as its value.
   Turn on **Notebook access** for it too.
4. Add a code cell to your P0 notebook with the code below, and run it. It reads the two
   secrets and uses them to log in to NASA Earthdata. It prints your username, but never
   your password.

```python
# Read the Earthdata username and password from Colab Secrets
import os
from google.colab import userdata

os.environ["EARTHDATA_USERNAME"] = userdata.get("EARTHDATA_USERNAME")
os.environ["EARTHDATA_PASSWORD"] = userdata.get("EARTHDATA_PASSWORD")

# Log in to NASA Earthdata with them, and report whether the login worked
import earthaccess
auth = earthaccess.login(strategy="environment")
print("Earthdata username:", os.environ["EARTHDATA_USERNAME"])
print("Earthdata login worked:", auth.authenticated)
```

**Expected output:** your username, then `Earthdata login worked: True`. If Colab asks
whether this notebook may use your secrets, click **Grant access**. If you get an error, see
*Common problems* below.

## 6. A Google Earth Engine project

Google Earth Engine is a Google service that stores many satellite products and runs
calculations on them for you. We use it in Weeks 8 and 12. Earth Engine is free for
students, but every user needs a **Google Cloud project** registered for noncommercial use.
A Cloud project is a record in your Google account, with a name and an ID, that lists
which Google Cloud services you use and how much of each you use.

1. Go to the Earth Engine registration page in the Google Cloud Console,
   [console.cloud.google.com/earth-engine/configuration](https://console.cloud.google.com/earth-engine/configuration),
   and sign in with the same Google account you use for Colab. If this is your first time
   in the Cloud Console, Google asks you to accept its terms of service.
2. When asked to select a project, choose **New project**. Give it a name such as
   `dsa495-earth-engine` and click **Create**. Google shows a **project ID** under the
   name; it may be slightly different from the name. Write the project ID down, because you
   need it in step 6.
3. If the page asks you to enable the Earth Engine API, click **Enable**.
4. On the registration form, choose **noncommercial** use and an **academic institution**
   as your organization type, then answer the short questions about your eligibility.
   Coursework at a university is noncommercial use.
5. When asked to choose a tier, choose the **Community Tier**. It is free, it needs no
   billing account or credit card, and it gives far more computing time than this course
   needs. Do not choose the Contributor Tier, which requires a billing account.
6. Add a code cell to your P0 notebook with the code below. Replace `your-project-id` with
   your project ID, and run it. The first line opens a Google sign-in window; allow access.

```python
# Sign in to Earth Engine and connect to your Cloud project
import ee
ee.Authenticate()
ee.Initialize(project="your-project-id")

# Ask Earth Engine to send back a short piece of text, to check that the connection works
print(ee.String("Earth Engine is working").getInfo())
```

**Expected output:** `Earth Engine is working`.

If Google says that your organization does not allow you to create a Cloud project, your
NC State Google account may block it. In that case, use a personal Gmail account for Earth
Engine (and sign in to Colab with the same account), and say so in your submission.

---

## Submit

Download your P0 notebook (**File > Download > Download .ipynb**) and upload it to the **P0**
dropbox on Moodle by **Thursday, Jan 21, 11:59 PM**. It should contain:

- [ ] A text cell with your smoke test output, ending in `SMOKE TEST PASSED`
- [ ] A text cell with the web address of your public `dsa495-project` repository
- [ ] The Earthdata cell and its output, ending in `Earthdata login worked: True`
- [ ] The Earth Engine cell and its output, `Earth Engine is working`

If a step failed, include the cell and its error message anyway, plus one or two sentences
saying what you tried. That counts as complete.

**Check before you submit:** open the downloaded file and make sure your Earthdata password
does not appear anywhere in it. It will not appear if you used Colab Secrets as described.

---

## Common problems

| What you see | What it usually means | What to do |
|---|---|---|
| `FAILED` next to a package in the smoke test | The package did not install | Click **Runtime > Restart session**, run the setup cell again, then the smoke test. If it still fails, include the output and tell me |
| `SecretNotFoundError` | A secret's name does not match, or **Notebook access** is off | Check that the names are exactly `EARTHDATA_USERNAME` and `EARTHDATA_PASSWORD` (capital letters, underscores) and that **Notebook access** is on for both |
| `Invalid user credentials` | Earthdata rejected the username or password | Log in at [urs.earthdata.nasa.gov](https://urs.earthdata.nasa.gov) to test them, confirm your email if you have not, then fix the secret's value |
| `ee.Initialize` error about a project that is not registered or not found | The project ID is misspelled, or registration did not finish | Copy the ID from the [Cloud Console](https://console.cloud.google.com) and finish the registration page |
| The sign-in window uses the wrong Google account | You are signed in to more than one Google account | Sign in with one account only, or use a private (incognito) browser window |

If none of these match, email me the error message with DSA495-002 in the subject line, or
bring it to office hours (Fridays, 2:00–3:00 PM, on Zoom).
