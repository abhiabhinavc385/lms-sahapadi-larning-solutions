# Sahapaati-The Learning Solutions LLP LMS – what changed

## Login pages (one per role)
- `index.html` – chooser page linking to each login
- `login-admin.html`, `login-coordinator.html`, `login-student.html`, `login-faculty.html`
- Each page only accepts its own role. A student signing in on the coordinator page is signed out with a message pointing to the right page.
- Every portal now sends logged-out users to its own login page.

## Research faculty (new role: `faculty`)
- **Coordinator → Research → Research faculty**: add (creates the sign-in account), edit, activate/deactivate. Faculty are tied to the coordinator's state.
- **Coordinator → Research → Research registrations**: see every student registration in the state, approve/reject with remarks, add or delete one.
- **Student → Research faculty**: lists active research faculty in the student's state; student registers (topic + note). One registration per student; can change it until approved.
- **faculty.html**: portal for research faculty – dashboard, their registered students, state announcements, profile.
- **Admin**: also has Research faculty and Research registrations modules.

## Branding
"LMS" replaced with "Sahapaati-The Learning Solutions LLP" in titles, sidebars and login pages.

## Database nodes added
- `users/{uid}` with `role: "faculty"`
- `researchFaculty/{uid}`: name, email, phone, department, specialization, state, status
- `researchRegistrations/{studentUid}`: student, studentName, studentCode, studentEmail, faculty, facultyName, topic, notes, status (pending/approved/rejected), remarks, state

## Firebase Realtime Database rules – you must update these
The new features read/write nodes your current rules don't know about. Add, in the same style as your existing `students`/`enrollments` rules:
1. `researchFaculty` and `researchRegistrations`: `".indexOn": ["state","student","faculty"]`.
2. `researchFaculty`: read for signed-in users of the same state (students, coordinators, admin); faculty may write only their own `name/phone/department/specialization`; coordinator (same state) and admin may write.
3. `researchRegistrations/$uid`: a student may write only their own key while status is not `approved`, and may only set `status` to `pending`; coordinator (same state) and admin may write anything; the linked faculty may read.
4. `users/$uid`: allow a coordinator to create a user whose `role` is `faculty` and `state` equals the coordinator's own state.
Until these rules are added, the new pages will show "Not allowed / permission denied".

## Schools & divisions (new top level of the catalog)
Hierarchy: **School → Course → Subject → Module → Lesson** (→ Materials).
- **Admin → Learning → Schools & divisions**: add/edit schools; "Load the 8 default schools" seeds all 8 Sahapaati schools/divisions in one click (skips ones that already exist).
- **Courses** now require a School. Existing courses show under "Courses without a school" in the catalog until you edit them and pick one.
- Forms cascade: Module → Subject list follows the chosen Course; Lesson → Module follows Course; Materials → Lesson follows Course.
- **Admin → Learning → Course catalog**: expandable tree of the whole hierarchy.
- Student "My courses" and coordinator "Courses" show the school name.
- Database: new node `schools` (read: any signed-in user; write: admin). `database.rules.json` is updated; publish it in Firebase.

## Student register / login on index.html, entry MCQ test, self-enrolment
Flow: **index.html → Register or Sign in → Browse & enroll → pick a course → entry MCQ test → pass → Enroll now → course opens.**

- `index.html` is now the student page (Sign in / Register tabs). Staff logins (Administrator, Coordinator, Research faculty) are links under the form. A signed-in user is sent straight to their own portal. Student log-out returns to `index.html`.
- Registration creates the Firebase Auth account, `users/{uid}` (role student) and `students/{uid}` (auto student ID, chosen state). The student's coordinator is the one for that state.
- **Student portal → Browse & enroll** (new): active courses grouped by school. Each card shows the student's state: test required, last score, passed, or enrolled.
- **Entry test**: all questions in one dialog, scored instantly. Pass mark is per course (default 50%). Students can retake until they pass. After passing, "Enroll now" writes `enrollments/{uid}_{courseId}`.
- **Admin → Learning → Courses**: new fields *Entry MCQ test before enrolment* (required / none) and *Entry test pass mark (%)*. "none" lets students enroll without a test. A course set to "required" with no questions shows "Entry test not ready".
- **Admin → Assessment → Entry test questions**: add MCQs per course (A–D, correct answer). Correct answers are stored separately in `entryKeys`, never beside the question.
- **Admin → Assessment → Entry test results**: every attempt; delete a row to reset it. Coordinators can still enroll students manually as before.

### Database nodes added
`entryQuestions`, `entryKeys/{course}/{qid}`, `entryAnswers/{uid}_{course}`, `entryResults/{uid}_{course}`.

### Rules – publish `database.rules.json` again
New rules: `states` readable without sign-in (names only, for the register form); a student may create only their own `users`/`students` record (role student, active); a student may create `enrollments/{uid}_{course}` only for an active course and only when `entryResults/{uid}_{course}.passed` is true (or the course has no test); entry-test nodes as above.

### Security note (please read)
The entry test is scored in the student's browser, and the answer key becomes readable to a student once they submit an attempt. Firebase rules cannot add up marks. This stops casual skipping (the database refuses enrolment without a "passed" record and checks the percent against the course pass mark), but a technically skilled student could forge a result. If enrolment must be tamper-proof, move scoring to a Cloud Function (needs the Blaze plan).

## HTML learning material (Unit 01)
- `materials/unit-01-becoming-a-researcher-in-the-ai-era.html` is your uploaded unit, unchanged. Upload the whole `materials/` folder with the site.
- Lessons have a new field **Learning material page** (`htmlUrl`). When set, the student's lesson view shows the page inside the lesson (sandboxed frame, its quiz still works) plus an "Open in a full page" link. Accepts `materials/<file>.html` or an `https://` address.
- **Admin → Learning → Lessons → "Add Unit 01…"** creates, in one click, the course *AI-Integrated Academic Mentoring Programme* under School of Academic Research, a subject *Research Foundations*, a module and the lesson. The course is active with no entry test, so students can enroll straight away. Change that on the course if you want a test.
- To add Unit 02 and later: put the file in `materials/`, add a lesson, and type its path in that field.
