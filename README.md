# Marian Grade 8 English Baseline Test

An online version of the Grade 8 English Home Language baseline test (comprehension and language skills) for Marian Roman Catholic Secondary School.

**Address (once set up):** https://marianrcs.github.io/Gr8Baseline27/

- **Learners** open the link, type their name and class, and answer 50 multiple-choice questions in 60 minutes. The story and the poster stay on screen next to the questions.
- **Results** go straight into a Google Sheet called **Marian Baseline Results**, with item analysis and class averages worked out for you.
- **PDFs:** for every learner, two one-page PDFs are saved in Google Drive, in a folder per class, and linked from the Results tab: an **evidence PDF** for school records (with the answer key) and a **learner copy** the teacher can print or send (no answer key).
- **The answer key is never in the web page.** Marking happens in the Apps Script attached to the Sheet, so learners can't find the answers in the page code.
- This test is separate from the Teacher Administration Tool. It has its own repository, its own Sheet and its own Apps Script.

```
index.html            the test (questions, story, poster; no answers)
config.js             the Apps Script link that connects the test to the Sheet
og-image.png          preview picture shown when the link is shared
favicon.ico, icons/   browser tab icon
```

**Code.gs is not in this repository on purpose.** It contains the answer key, and this repository is public. Keep Code.gs on the school computer or in Google Drive, and only paste it into Apps Script. Never upload it to GitHub.

---

## Setting it up (about 15 minutes)

Use the school's Google account for every step.

### 1. Google Sheet and Apps Script

1. Create a new Google Sheet called **Marian Baseline Results**.
2. Go to **Extensions > Apps Script**. Delete everything in `Code.gs` and paste in the contents of the separate **Code.gs** file (not from GitHub).
3. Click **Save**. In the function list next to **Run**, choose **setup**, then click **Run**.
4. Allow the permissions Google asks for (Sheets, Drive for the PDFs, and running in the background every 5 minutes). If it says the app isn't verified, click **Advanced > Go to project (unsafe) > Allow**. "Unsafe" only means Google hasn't reviewed this private script.
5. The Sheet now has five tabs: **Results**, **Settings**, **Answer Key**, **Item Analysis** and **Class Summary**. A Drive folder called **Marian Baseline Evidence** appears next to the Sheet.
6. Open **Settings** and check the class list (cell B5), for example `8A, 8B, 8C, 8D, 8E`.

### 2. Deploy Apps Script

1. Click **Deploy > New deployment**. Click the gear icon next to "Select type" and choose **Web app**.
   - Execute as: **Me**
   - Who has access: **Anyone**
2. Click **Deploy** and copy the **Web app URL** (it ends in `/exec`).

"Anyone" lets learners send answers without signing in. It does not let anyone read the results: the script only accepts answers and never sends results back, apart from a learner's own score.

### 3. GitHub

1. In the **MarianRCS** GitHub account, create a new **public** repository called `Gr8Baseline27`.
2. Upload every file in this folder (**Add file > Upload files**). Drag the `icons` folder in as a folder.
3. Edit `config.js` (pencil icon) and paste the Web app URL between the quote marks:
   ```js
   apiUrl: 'https://script.google.com/macros/s/AKfycb.../exec'
   ```
4. Go to **Settings > Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
5. After a minute or two, open https://marianrcs.github.io/Gr8Baseline27/. The "Preview mode" banner should be gone.

### 4. Test it

Write the test once yourself as a pretend learner (for example "Test Learner" in class 8A). Check that a row appears in **Results**, then delete that row.

---

## On the day

| Before the test | During the test | After the test |
| --- | --- | --- |
| Settings: **Test open** = Yes | Learners open the link on a phone, tablet or computer | Settings: **Test open** = No |
| Optional: type a **Test code** and write it on the board | Answers save on the device as they go, so a closed page or flat battery doesn't lose work | Open **Results**, **Item Analysis** and **Class Summary** |
| Decide if learners see their score: **Show learners their score** = Yes or No | The 60-minute timer warns at 5 minutes and sends the answers when time runs out | Sort or filter the Results tab by class |
| Choose what learners see afterwards: **Show learners their mistakes** (see below) | | When every class has written, set it to **Correct answers** if it wasn't already |

**Shared computers:** after a learner finishes, they click **Finish** and the next learner can start. If a learner's session is left open, the next learner can choose **Start again as someone else**.

## Evidence PDFs and learner copies

Every learner who sends their answers gets two one-page PDFs:

| PDF | Shows | Who it's for | Where |
| --- | --- | --- | --- |
| Evidence PDF | Details, score, sections, cognitive levels, and every answer with the **key** and Correct, Wrong or Blank | School records only | Marian Baseline Evidence > class folder (for example 8B) |
| Learner copy | Details, score, sections, cognitive levels, and every answer marked **Correct**, **Incorrect** or **Not answered**. No answer key | The learner (the teacher prints or sends it) | Marian Baseline Evidence > class folder > **Learner copies** |

- **Links:** the Results tab's last columns are **Reference**, **Evidence PDF** and **Learner PDF**.
- **When:** PDFs are made in the background every 5 minutes, so a full class sending at the same moment never slows the test down. Right after the test, some rows may still be waiting.
- **Straight away:** use the menu **Baseline Test > Make PDFs now (any missing)**.
- **Fix one:** if you corrected the answer key or a learner's name, click their row in Results, then **Baseline Test > Remake both PDFs for selected row**.
- **Giving learners their copy:** open the class's **Learner copies** folder, then print the PDFs, or share a single file with a learner or parent (Share > add their email, Viewer only). Never share the whole Marian Baseline Evidence folder, because the evidence PDFs show the answer key.
- **Reference number:** each submission gets a reference (for example BL-261207-101530-482) on both PDFs.

## Letting learners review their mistakes

After sending their answers, learners can click **Review my answers**. It lists the questions they got wrong, and can show all 50. What they see depends on **Settings, cell B6**, which starts as **Wrong answers only**:

| Setting | What learners see |
| --- | --- |
| Correct answers | Their wrong answer in red and the correct answer in green |
| Wrong answers only | Which answers were wrong, with a reminder to look at the story or poster again, but not the correct answer |
| No | No review, only the "sent" message (and their score, if B4 is Yes) |

The correct answers are only sent to a learner after their own answers have been saved, so they can't be used to change them. But a learner could share them with friends. **If classes write on different days, use Wrong answers only or No until the last class has written**, then switch to Correct answers.

## Reading the results

- **Results:** one row per learner: score out of 50, percentage, Sections A, B and C, the four cognitive levels, time taken, and each answer (green = correct, red = wrong). **Attempt** shows "2 (repeat)" if the same name and class wrote again.
- **Item Analysis:** for every question, the percent who got it right and how many chose A, B, C or D. Red (under 50%) shows what to re-teach. A popular wrong option shows a common misunderstanding.
- **Class Summary:** the average for each class, per section and per cognitive level.

If **Item Analysis** or **Class Summary** ever looks wrong, use the menu **Baseline Test > Rebuild Item Analysis and Class Summary**.

## Changing things

- **The answer key:** marking uses the **Answer Key** tab. Change an answer there only if the key is wrong. Rows already in Results keep their old scores.
- **Classes:** edit Settings, cell B5.
- **Review after the test:** edit Settings, cell B6.
- **Already set up before an update?** Paste the new Code.gs and run **setup** once more. It adds new settings, columns and the background PDF timer without touching your results.
- **Code updates:** paste the new Code.gs, then **Deploy > Manage deployments > pencil icon > Version: New version > Deploy**. The link stays the same. Never use **New deployment** for an update, as it creates a new link.

## Privacy (POPIA)

The Results tab holds learners' names and marks. Keep the Sheet in the school account and share it only with the English teachers and SMT, never with "Anyone with the link".
