# Log

Dated entries. What was tried, what happened, what was decided.

Entries begin in week 4. Weeks 1–3 were spent choosing a topic and were not
logged at the time; recording that gap rather than back-filling it.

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
