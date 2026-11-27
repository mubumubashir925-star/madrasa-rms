# Result Publisher - multi-institution guide

One website, many institutions. Each institution has its own address, admin login and private data.

| Address | What it is |
|---|---|
| `https://YOURSITE/super` | **Your** platform console (create / suspend / renew institutions) |
| `https://YOURSITE/<name>` | An institution's public results page (share this with students & parents) |
| `https://YOURSITE/<name>/admin` | That institution's admin login (give to their staff only) |
| `https://YOURSITE/` | Landing page - or one institution if you choose a "Main address" |

## 1. Upgrade your live site (Cloudflare Pages)
1. **Add two secrets** in your Pages project -> Settings -> Variables and Secrets (Production):
   `SUPER_USER` (Text, e.g. `owner`) and `SUPER_PASSWORD` (Secret, a strong password only you know).
   Keep `JWT_SECRET`. (`ADMIN_USER` / `ADMIN_PASSWORD` are only used once, during the automatic upgrade.)
2. **GitHub**: replace/add these files, commit, wait for the build:
   `src/worker.js` · `public/index.html` · `public/sw.js` · `public/styles.css` · `public/manifest.webmanifest` · `public/_routes.json` (new) · `schema.sql`
3. **Deployments -> Retry deployment** so the new secrets apply.
4. Open any page once. The database upgrades itself: your current institution becomes institution #1 with all its data, its admin login, and keeps working at your existing link (it is set as the "Main address").
   D1 keeps 30 days of Time Travel history, so you can always roll back from the D1 dashboard.

## 2. Adding a customer
1. Go to `/super`, log in, tap the **+** button.
2. Enter the institution name (the web address is filled in for you), admin username and password (one is generated), plan, "paid until" date, student limit.
3. Tap **Create institution**. A ready-made message appears with their public link, admin link, username and password - tap **Copy / Share** and send it on WhatsApp.
4. Their admin logs in, sets up classes/subjects/students, and **turns the Public Portal ON** (Setup -> Public Portal).

## 3. Running the business
- **Paid until** date passed, or **Suspend** -> their public page and admin page are replaced by a blocking message (no results, no login form). Set a new date / Activate to reopen. **Login as admin** from `/super` still opens their panel for support.
- **Suspend / Activate** any time. **Student limit** blocks adding more students (shows a message to upgrade).
- **Login as admin** opens their admin panel to help them (it works even if suspended).
- **Reset password** gives a new password + a fresh message to send. Old sessions are signed out.
- **Make main address**: the institution shown at `https://YOURSITE/`. Remove it to show the landing page instead (do this once you stop using the root link for your first institution).
- **Delete** needs you to type the address; it permanently erases all that institution's data.
- Admins see an amber reminder inside their panel 14 days before the paid-until date.

## 3b. Result day (v12): scheduled opening + toppers
- **Setup -> Public Portal**: switch the portal ON and set **Open automatically at** (e.g. today 8:00 PM). Until then parents only see a countdown (no results, no exam list, no toppers). At the set time the page opens by itself; each visitor's page reloads at a random moment within 10 seconds, so everyone does not hit the server in the same second. The server clock decides, not the parent's phone.
- Leave the time empty to open immediately when the portal is switched ON (as before).
- **Top 3 toppers** are shown under the search box, for the selected exam, across the whole institution (by overall percentage; only students who passed every subject and whose result is complete). Everyone with the same percentage shares a place and no place is skipped: two students on 1st place -> the next one is 2nd, then 3rd. All students on 1st, 2nd and 3rd are shown, however many. Switch off with "Show Top 3 students" in the same panel.
- Parents can **Download image** or **Share** the toppers as a picture (made on their phone; Share opens WhatsApp etc. where the phone supports it).
- In the admin panel, open any exam card (Exams tab) to see its toppers, even before publishing.
- Toppers and class positions are calculated once, right after you publish (and never per visitor), so the first wave of parents is served from ready data.
- Tip: set the time, press Save, and open the public link once yourself before the announced time to see the countdown.

## 3c. Student list PDF (admin only)
Students tab -> **PDF** button (next to the search box): tick the classes (all, some or one) and the details you want (Sl. No, admission no, name, gender, father/guardian and any extra fields), then **Create PDF** and choose "Save as PDF" (or print it for the class teachers). Every class starts on a new page with its heading and student count. Teacher links do not show or export any of this.

## 3d. Toppers & Posters (v16, admin only)
Reports tab -> **Toppers & Posters**. Nothing here is shown on the public page; it is calculated on the admin's device and the poster is drawn there too.
- **Toppers by**: *Marks* (academic) or *Attendance*.
- **Level**: *Whole institution* (one poster) or *Class-wise* (one card + poster for every class, or pick a single class).
- **Examination**: any one exam, or *Overall (all exams together)*.
- **Names shown per place** (5 / 10 / 20 / all): attendance often has many students tied on 100%. All of them share 1st place; the poster lists the first N (alphabetically) and adds "+ N more with the same attendance".
- Each card has **Download poster** and **Share** (WhatsApp etc.), with the institution name/logo and a "Congratulations!" closing, in the same design as the public Toppers poster.
- Rules: Marks = complete result and every subject passed. Attendance = days present / the class's working days (percentage, so classes with different working days are comparable). Equal percentage = same place, no place skipped. *Overall* counts a student only if he/she has a result (or attendance) in every exam that has data for the class.

## 3e. How places / positions are numbered (everywhere)
Equal percentage = same place, and the next place is **never skipped**: three students on 1st -> the next students are 2nd, then 3rd. This applies to the public Toppers, admin toppers and posters, the class result sheet (Pos column), the marksheet PDFs and the public result page (Class Position).

## 3f. Student-friendly results: wording, colours and "did not appear" (v18)
**Setup -> Grading -> Result wording & colours.** The admin chooses what students and parents see instead of a blunt "Failed": the *Passed* word, the *Not passed* word (default **NEEDS IMPROVEMENT**), the *subject not passed* word, the *Absent* word and note, an optional encouraging line, and two colours (not passed / absent) with a live preview. It applies to the public result page and to marksheet PDFs / images (single and bulk). Admin reports, class result sheets and the overview keep saying Failed, because staff need the exact figures. Set the **Fail grade title** (just above) to something gentle too; a bare "Fail" title is never shown to students.

**Students who did not appear** (AB in every subject of the exam) are treated as a separate case, not as failed:
- Public result / marksheet: a grey **ABSENT** tile with the note, no percentage, grade or class position.
- Not counted in the class position, toppers, pass %, fail % or averages (admin class sheet and overview show them separately as *Did not appear*).
- In the all-exams table the exam shows ABSENT and is left out of the overall total.
- A student who missed only some subjects still gets the *not passed* wording, with a small note "Absent in N subject(s)".
- On the mark-entry screen, **Absent in all subjects** ticks AB for every subject in one tap.
Wording is stored inside the existing grades setting, so no database migration is needed. Old data works with the defaults.

## 3g. Marks PDF on the teacher link (v19)
On a teacher's private marks-entry page there is a **Download marks PDF** button (under the Exam / Class / Subject selectors).
- Choose the exam, then either **All classes & subjects (one PDF)** or **one class at a time**.
- Same look as the admin class sheet: institution heading, exam + class, date; every class starts on a new A4 landscape page.
- Each class lists its students with the marks of **only the subjects (and attendance) that teacher may enter**: entered marks, absent (AB), and marks not entered yet as shaded blank cells. Marks below the pass mark are red. A footer counts entered vs. not entered.
- The PDF shows what is **saved**. If the sheet on screen has unsaved marks the button asks the teacher to tap Save first.
- It opens the phone's print dialog: choose **Save as PDF** (the file is named `Marks_<institution>_<exam>_<class>`).
- Server side: `GET /entry/<token>?exam=<id>&all=1` returns all marks inside that teacher's scope in one call; a link can never reveal another teacher's subjects. No database change.

## 3h. Names & signatures on every printed document (v20)
One rule everywhere: **class teacher** (class sheets, student lists, teacher PDFs) + every **assistant head ticked "Show name & signature on the result certificate"** (Setup -> Overview) + the **head** (title, name, signature). Unticked assistants never appear.
Applies to: student marksheets (public page, image, PDF, bulk), the Class Result Sheet PDF, the Overview PDF (no class teacher there), the Student List PDF, and the teacher's Marks PDF. Up to 4 signatures sit in one row; more wrap to a second row.

## 3i. Platform (super) admin: change username / password (v21)
Platform Admin -> **Change login** (top right). Shows the current username; you can change the username, the password, or both. Asks for the new password twice and for the **current password** to confirm. Passwords are used exactly as typed. After saving, every other device logged in as platform admin is logged out. Once changed here, the new login is stored in the database and the `SUPER_USER` / `SUPER_PASSWORD` values in Cloudflare are no longer used for login (they only matter until the first change). There is no email reset for this account, so keep the new details safe.

## 4. Good to know
- Data is fully separated: every database query is locked to the logged-in institution.
- Addresses: 3-40 letters/numbers/hyphens. Changing an address changes the link, so tell the client.
- Installed phone apps are per institution (each opens its own address).
- Add a Cloudflare rate-limiting rule on `/api/login` and `/api/super/login` for extra protection.
- Payments are manual for now (you note "paid until"). Custom domains per institution and online payments can be added later.
