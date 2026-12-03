# Design

Why the project is built the way it is, including approaches rejected.

## Why scaffolding, not exercise delivery

The project began as "find an exercise that improves focus, deliver it in an
app." Ten sources did not support that. Three findings killed it:

1. The best-evidenced modality cannot be delivered by software. Zhu et al.
   (2023) ranked open-skill activity highest for executive function
   (SUCRA 98.0%, SMD 1.96). The paper defines open-skill as requiring
   participants "to react in a dynamically changing and externally paced
   environment." The active ingredient is an unpredictable opponent in
   physical space. A phone cannot supply one.

2. The most software-like modality was the only failure. In the same network,
   "all types of physical exercise interventions except exergaming were
   superior to non-physical exercise controls."

3. In adults there is no pooled chronic evidence to build on. Xu, Zhao and Hu
   (2026): "the limited number of studies precluded quantitative synthesis."

What the trials consistently identify is adherence as the binding constraint,
and they solve it with human staff. That is the gap this project occupies.
Rejected approaches in full on the [[Appendix]] page.

## Why no human subjects

Testing whether the tool improves adherence in real users would require IRB
approval: CITI training, a faculty Principal Investigator, and submission
through Cayuse HE at least four weeks before recruiting. Experimental work
must be complete by 2026-11-13. Not feasible, and collecting human data
without approval is a research-integrity violation, not a shortcut.

Consequence for the design: the measurable object is the instrument, not
the users. Phase one stopped after collecting 360 candidate papers; they
were not screened (decided 2026-10-22). The measurement is whether the
prototype delivers what it claims, starting with whether its reminders
arrive (Milestone 3). Neither needs a participant.

## The artifact: what gets built

A scheduler for adults with ADHD. Four capabilities, each traceable to a
practice the trials supplied with human staff.

### Capabilities

1. Daily tasks with alerts and reminders.
2. Weekly and monthly goals, decomposed into daily actions. A goal that
   exists only as "exercise more this month" is not actionable; the system
   breaks it into tasks that appear on specific days.
   **Not built yet:** deferred past 2026-11-13 (#17); needs approval.
3. Completion logging - whether a task was done, not whether it was
   scheduled. Those are different, and the difference is the measurement.
4. Follow-up on a missed task: re-prompt, or reschedule with a reason;
   dismissal was removed (#17).
   A missed task must not silently vanish, because silent disappearance is
   the failure mode the trials describe.

### Mapping to trial practice

| Capability | Trial practice replaced |
|---|---|
| Scheduling | Physiotherapist-led appointments, 2 x 50 min per week |
| Alerts and reminders | Automated email plus "a reminder text message to their smartphone" |
| Catch-up prompts | Make-up rules: a missed session could be taken another day that week, or at home with self-monitored reporting |
| Completion logging | Attendance tracked against a 50% minimum participation floor |
| Goal decomposition | Occupational-therapist-led training in "time management skills, planning and organization", six 60-minute sessions |

All five from the START protocol (Arvidsson Lindvall et al., 2023). The last
row is the arm that was registered and never delivered as a randomised arm.

### Why these four and nothing else

Svedell et al. (2023) found attrition concentrated entirely at initiation:
33% dropped out before attending a single session, none after starting. That
locates the failure at planning and initiation, not at motivation and not at
the activity. Every capability above targets that point. Anything that does
not target it stays out.

### Deliberately absent

- No gamification, streaks or points. Exergaming was the only category in
  Zhu et al.'s network that failed to beat control.
- No cognitive exercises, puzzles or training tasks. See [[Appendix]].
- No claim of symptom or attention improvement. The outcome is task
  completion.
- No social or sharing features. Nothing in the reviewed trials supports
  them, and each one adds privacy exposure for a clinical population.

### Open

- Platform and stack. The review decides which capabilities matter before
  the technology does. **Answered: see [Platform](#platform).**
- Whether device-verified dose (START used Polar H10 chest straps paired to
  participants' own phones) is in scope, or excluded as hardware-dependent.

## Platform

**Decided in [#10](https://github.com/jmartinez953/adhd-exercise-adherence/issues/10):
a phone app built with Expo (React Native), demonstrated on my own iPhone.
Approved by the professor.**

Reminders are the core of the artifact, and they must reach the person
without the app being open. A sandbox test showed that a reminder scheduled
with `expo-notifications` arrives with the app fully closed, because iOS
delivers it, not the app. That was one trial; reliability is what
Milestone 3 measures.

Rejected: a website and an installable web app. The scheduler exists to
remind the user and keep them on track, so its reminders have to reach them
reliably; a phone app was chosen for that. The web options were not tested.

Being online is for showing the project in the final presentation, not for
testing it with other people or collecting data. See
[Why no human subjects](#why-no-human-subjects).

Limits: development uses Expo Go, which does not fully support
`expo-notifications`; the final demonstration depends on one phone; and
connecting from WSL needs a tunnel and an Expo account.

## Data storage

**Decided in [#16](https://github.com/jmartinez953/adhd-exercise-adherence/issues/16):
data is stored on the phone in a SQLite database (`expo-sqlite`). No hosting
and no authentication.**

- **Database:** `expo-sqlite`. Goals break into daily tasks, tasks have
  reminders, and each reminder gets a completion record. That is linked
  tables, which SQLite handles with queries. The same queries can count
  scheduled against delivered reminders for Milestone 3.
- **Hosting:** none. Nothing leaves the phone.
- **Authentication:** none. One user, on their own phone, with no server to
  log in to.

Rejected:

- **A server we run with a database, and a hosted backend service.** Both
  add hosting, logins and data in transit, which a demonstration on one
  phone does not need, and each adds privacy exposure for a clinical
  population.
- **AsyncStorage.** Key-value storage; the data is relational.
- **expo-secure-store.** Encrypted, but for small values: the SDK 58 page
  warns that "Large payloads can be rejected" and against relying on it "as
  a single source of truth for irreplaceable, critical data".

Limitation: the database is not encrypted by the app. Encryption needs
SQLCipher, and "SQLCipher is not supported on Expo Go". If SQLCipher is used
later, it must be tested, because without it "`PRAGMA key` has no effect and
does not throw an error".

Sources (Expo SDK 58 documentation, opened 2026-11-07):
[expo-sqlite](https://docs.expo.dev/versions/v58.0.0/sdk/sqlite/),
[AsyncStorage](https://docs.expo.dev/versions/v58.0.0/sdk/async-storage/),
[expo-secure-store](https://docs.expo.dev/versions/v58.0.0/sdk/securestore/).

## How the scheduler behaves (as built)

Built in #17 and #24. Decisions made while building:

- **One task at a time.** Today shows only the current task, by design:
  a full list can discourage or overwhelm the user.
- **No dismissal.** A task is resolved only as Completed, or Rescheduled
  with a required reason or progress note.
- **Rescheduling.** After the end of the last timed task today (its time
  plus its length), or now if later; if it does not end by bedtime, the
  next day at wake time.
- **Sleep window.** The user sets a bedtime; the 8 hours after it are
  protected. Any time earlier than wake time counts as after midnight
  (rule B', which replaced rule B).
- **Order of the day.** Ideal time; otherwise the median of past
  completion times of tasks with the same name; otherwise after the timed
  tasks, in entry order.
- **Task length.** Optional (15 to 120 minutes); "Not sure" assumes 2
  hours.
- **Unfinished tasks from earlier days** come back first, oldest first
  (#24). Rejected: moving them to today automatically (no reason would be
  recorded) and a separate "missed" list (a second list).
- **Reminders.** A heads-up 10 minutes before and one at the time, with
  generic text only, so nothing personal shows on the lock screen.
- **Profile.** First name and bedtime, on the phone only; both can be
  viewed and changed in Edit profile.

Known gaps are open issues: #19 to #23.

## Planned architecture

**Not pursued past `parse.py`.** Screening was dropped on 2026-10-22, so
`screen.py`, `code.py` and `analyse.py` were not built. The plan is kept
below as a record.

    harvest.py    query PubMed E-utilities, save raw XML
    parse.py      XML to structured records (PMID, title, year, abstract)
    screen.py     apply inclusion criteria, record decisions for PRISMA
    code.py       score each included trial on the scaffolding rubric
    analyse.py    scaffolding intensity vs attrition; reporting completeness

Each stage writes to disk so the next can re-run without repeating the
previous. Raw API responses are gitignored: reproducible from harvest.py,
and they would otherwise bury the repository.

## The scaffolding rubric

**Not used.** The trials were never screened or coded, so the rubric was
not applied. The draft is kept below as a record.

Not yet finalised. Candidate dimensions, drawn from what trials describe
providing:

- supervision (none / remote / in-person)
- scheduling support (none / fixed appointments / flexible with make-up rules)
- reminders (none / email / SMS / both)
- group presence vs solo
- dose verification (self-report / device-verified)
- human contact hours per participant per week
- explicit executive-function training (yes / no)

Each trial also coded for attrition rate, attrition timing (before vs after
first session), and whether adherence was reported at all.

## Open design decisions

- Which databases beyond PubMed.
- Whether to include non-exercise behavioral interventions in ADHD, which
  widens the sample but weakens comparability. **Answered 2026-10-07: yes.**
  Scope is defined by the role of the support, not the activity: any
  assistant-type support (scheduling, prompting, checking in, teaching
  planning skills), from a human or from software alone, including exercise.
  Software-only trials are labelled so human and software support can be
  compared. Criteria and query:
  [notes/inclusion-criteria.md](https://github.com/jmartinez953/adhd-exercise-adherence/blob/main/notes/inclusion-criteria.md) (#9).
- What the prototype is built in. The review determines which components it
  needs before the stack matters. **Answered: see [Platform](#platform).**
