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

Consequence for the design: the measurable object is the literature and the
instrument, not the users. Phase one codes published trials. Phase two
measures whether the prototype delivers what it claims. Neither needs a
participant.

## Planned architecture

    harvest.py    query PubMed E-utilities, save raw XML
    parse.py      XML to structured records (PMID, title, year, abstract)
    screen.py     apply inclusion criteria, record decisions for PRISMA
    code.py       score each included trial on the scaffolding rubric
    analyse.py    scaffolding intensity vs attrition; reporting completeness

Each stage writes to disk so the next can re-run without repeating the
previous. Raw API responses are gitignored: reproducible from harvest.py,
and they would otherwise bury the repository.

## The scaffolding rubric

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
  widens the sample but weakens comparability.
- What the prototype is built in. The review determines which components it
  needs before the stack matters.
