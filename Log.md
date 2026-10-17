# Log

Dated entries. What was tried, what happened, what was decided.

Entries begin in week 4. Weeks 1–3 were spent choosing a topic and were not
logged at the time; recording that gap rather than back-filling it.

---

## Weeks 7 and 8 — 2026-10-07 to 2026-10-16

**Wrote the inclusion criteria before any search (#9).** Scope is set by the
role of the support, not the activity: adults with a formal ADHD diagnosis
receiving assistant-type support from a human or from software alone,
reporting attendance, dropout or task completion. Software-only trials were
added because the project's question is whether software can stand in for the
human. The PubMed query was built block by block (61,246 → 18,906 → 990 → 359
on 2026-10-12) and committed with its date.

**Topic approved 2026-10-12.** At the professor's suggestion, added a
Prototype design milestone (due 2026-10-23) to choose the scheduler's platform
before building (#10). The prototype goes online only to show it at the final
presentation; no one else's usage is collected.

**Built the pipeline.** harvest.py (#11) fetched 360 records on 2026-10-16
UTC, matching the PubMed website the same evening. parse.py (#13) turned them
into a CSV of 360 candidates: 56 are labelled reviews, and 172 have a free
full text. The XML parser is tested against billion-laughs and
external-entity attacks.

**Review caught a real bug the tests missed.** The first parse.py took the
first element with a matching name anywhere in a record. In real PubMed data
that returns the indexing date instead of the publication year, and a cited
reference's DOI instead of the paper's own. The hand-made test files were too
tidy to show it. Confirmed in the raw data, reproduced with a realistic test,
and fixed before any commit. Passing tests only prove what the tests contain.

**What went wrong.** Issue #8 (pointing Claude Code at AGENTS.md) rested on a
misunderstanding of which tools are in use, and was closed as not planned. A
known flaw in harvest.py's email handling is deferred to #12.

Milestone 2 closed 2026-10-16, on time. Tagged `run-2026-10-16`.


---

## Week 6 — 2026-10-04

Read Yang et al. (2025) in full. It was the one unread paper that could have
reopened the original direction, and it did not: the -1.77 chronic effect
pools three studies and 105 participants, one null (yoga, SMD 0.01) and one
non-significant (Tai Chi, CI -6.25 to +1.8). The authors report an
asymmetric funnel plot and run no correction. No real conflict with Xu et
al.; both looked at the same three studies and only one pooled them.

**Decided the artifact.** A scheduler for adults with ADHD: daily tasks with
alerts and reminders, weekly and monthly goals broken into daily actions,
completion logging, and follow-up when a task is missed rather than letting
it vanish. Every capability maps to something the trials paid human staff to
provide - see [[Design]]. Recorded in README (#5) and on the Design page so
the repository and the presentation say the same thing.

Built a 14-slide progress deck for the week 6 update. Structured as an
argument rather than a status list: the original premise, the three findings
that killed it, what the trials do agree on, the abandoned START arm, the
new question, what is deliberately not claimed, current state, and three
named risks.

**Did the two spot-checks owed since 2026-09-22** (#6). Zhu SUCRA 98.0% and
SMD 1.96 (95% CI 1.15-2.77) confirmed against the source. Mehren 9.8-minute
flanker timing confirmed. The Mehren check found a real precision problem:
the 33.2-minute T2 measurement was fMRI brain activation from a passive
checkerboard task, not a cognitive measure, so "the effect is gone by 33
minutes" is not supported. The deck said "the 33-minute probe was negative"
and was corrected to "imaging probe".

The evidence table turned out to already state that distinction, so it was
left unchanged and the issue was narrowed with a comment explaining why -
rather than making a cosmetic edit so the commit would match the issue text.

First time the review process caught a substantive error rather than a
cosmetic one.

---

## Week 6 — 2026-10-02 and 2026-10-03

Read the two outstanding reviews. Xu, Zhao and Hu (2026) is paywalled;
abstract and introduction only, and they state that for chronic exercise in
adults "the limited number of studies precluded quantitative synthesis."
Read Yang et al. (2025) in full — the paper a secondary source claimed
contradicted that, reporting a chronic SMD of -1.77. It does not contradict
it: the estimate rests on three studies and 105 participants, one null
(yoga, SMD 0.01, p = 0.97), one non-significant (Tai Chi, CI -6.25 to +1.8),
and one female-only Pilates RCT carrying the whole effect.

**Decided to change direction.** The original premise — an app delivering
brain-training exercises to improve focus — is not supported. Open-skill
activity ranks highest for executive function but works because it is
externally paced, which software cannot supply. Exergaming was the only
category in Zhu et al.'s network that failed to beat control. The constraint
these trials identify is adherence, not exercise selection.

New question targets the scaffolding itself. See [[Design]].

Set up the project management the course requires: five dated milestones,
labels, issues #1 and #2 closed with the findings recorded, issue #3
rewritten into the four-part format. README rewritten on a branch and merged
(#4). Literature record committed to notes/literature/ (#3). Milestone 1
closed, late, with the reasons recorded on the milestone itself.

Moved Milestone 2 from 2026-10-09 to 2026-10-16 — the wiki is owed before
pipeline work starts.

---

## Week 5 — 2026-09-22

First commit pushed. Repository scaffolding: README, AGENTS.md with the
version-control and research-integrity rules, .gitignore, AGENT-LOG.md, and
the notes/sandbox/paper directory tree.

The research-integrity section of AGENTS.md was written in response to a
specific failure: the coding agent had reported study counts and participant
numbers taken from search-engine snippets rather than from the papers. The
access-tag scheme ([VERIFIED] / [PARTIAL] / [UNVERIFIED]) in the evidence
table exists to make that kind of error visible rather than plausible.

Lost most of the week to a file-transfer problem — see week 4.

---

## Week 4 — 2026-09-15

Repository created on GitHub. SSH key generated and verified against
GitHub's published fingerprint before accepting the host key. gh installed
and authenticated over SSH.

Literature pass: five papers read in full (Zhu 2023, Dinu 2023, Mehren 2019,
Svedell 2023, Lim 2019) plus the three START papers. Key finding: Mehren's
reaction-time improvement was measured 9.8 minutes after exercise stopped,
and the ~33-minute probe was negative. Dinu, the best-powered adult attention
trial, is flatly negative.

Blocked for roughly a week and a half on file transfer. Every copy from the
assistant's output folder failed with "No such file or directory."
**Root cause**, diagnosed 2026-09-28: the Claude desktop app is a packaged
Windows application, so Windows presents it a virtualised
`AppData\Roaming\Claude\...` path that does not exist on the filesystem WSL
sees. The real location is
`AppData\Local\Packages\Claude_pzs8sxrjxfjjc\LocalCache\Roaming\Claude\...`.
A path that is real from inside the application and fictional from outside
it — both parties reading correct information and still disagreeing.
