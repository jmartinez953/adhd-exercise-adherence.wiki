# Appendix

Side research, and approaches considered and rejected. Each entry dated.

## Considered and rejected: brain-training app (2026-10-02)

The original project idea was an app of puzzles, problem solving and
interactive games to improve focus. Rejected: this is the brain-training
category, the most comprehensively negative area of the literature. Zhu et
al. (2023) found exergaming the only intervention category that failed to
beat control. Lim et al. (2019), the best-run digital attention-training RCT,
produced a 1.6-point clinician-rated effect with no sham control, no
objective outcome measures, and an effect size that grew as rater blinding
weakened.

What would have to be true for it to work: a trial with an active sham
control and objective outcomes showing durable far transfer. Second-order
meta-analysis puts far transfer at approximately null. Recorded in issue #1.

## Considered and rejected: app-delivered exercise intervention (2026-10-02)

Second version of the idea: identify the exercise the evidence supports and
have the app deliver it. Rejected on the structure of the evidence rather
than its absence. The top-ranked modality is defined by external pacing,
which requires another person. The equipment-free closed-skill subset
(running, jumping, rope skipping) is deliverable, but those effect sizes come
from children and adolescents, and Svedell et al. (2023) found adults could
not execute an unsupervised protocol even when motivated.

What would have to be true for it to work: evidence that a self-paced,
unsupervised, software-prompted protocol produces effects comparable to the
supervised group version. No such study was located. Recorded in issue #2.

## How a sparse literature gets over-synthesised (2026-10-02)

A secondary source cited Yang et al. (2025) and its chronic-exercise SMD of
-1.77 as contradicting Xu et al. (2026). Read in full: the estimate pools
three studies totalling 105 participants, of which one is null (yoga, SMD
0.01, p = 0.97) and one non-significant (Tai Chi, CI -6.25 to +1.8). A single
52-person female-only Pilates trial carries the result, and it measured
set-shifting and sustained attention rather than inhibition. The authors
report an asymmetric funnel plot and run no Egger's test or trim-and-fill.
Internal participant totals appear variously as 373, 372, 404 and, from their
own Table 1, 353.

For scale: stimulant medication produces executive-function effects around
d = 0.3 to 0.5 in adult ADHD. No real contradiction with Xu et al.; both
reviews looked at the same three studies and only one pooled them.

Lead not yet followed: Kouhbanani et al. (2022), the Pilates trial, had a
6-month post-intervention follow-up that Yang et al. did not extract. It is
the only located study measuring whether an effect persisted.

## SSH host key verification and trust on first use (2026-09-15)

First connection to github.com prompted to accept an ED25519 host key with
fingerprint SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU. Verified
against GitHub's published fingerprints before accepting, rather than typing
yes. SSH uses trust on first use: that prompt is the only point at which a
man-in-the-middle presenting its own key would be caught, and out-of-band
comparison is the only defence. Once accepted the key is written to
~/.ssh/known_hosts and any change triggers a loud warning.

sandbox/ssh-host-verification/ owed.

## WSL path virtualisation in packaged Windows apps (2026-09-28)

File transfer from the assistant's output folder failed for roughly a week
and a half. Every cp from /mnt/c/Users/jmart/AppData/Roaming/Claude/...
returned "No such file or directory" while the same path was valid from
inside the application.

Cause: the Claude desktop app is a packaged (MSIX) Windows application.
Windows presents packaged apps a virtualised view of AppData\Roaming, while
the bytes live under AppData\Local\Packages\<package-id>\LocalCache\Roaming\.
The path was real from inside the container and absent from outside it. A
failure mode where both parties hold correct information and still disagree.

sandbox/wsl-path-virtualisation/ owed.

## gh CLI: GraphQL staleness versus REST stability (2026-10-03)

gh issue view failed with "Projects (classic) is being deprecated...
(repository.issue.projectCards)". The Ubuntu-packaged gh is 2.46, built
before GitHub retired Projects classic, and its GraphQL query still requests
a field the server no longer serves; the server rejects the whole query.

gh api repos/OWNER/REPO/issues/N works, because REST serves fixed resources
and never mentions project cards. GraphQL's per-client field selection is
what allows a stale client to request a dead field and fail entirely, where
REST degrades gracefully.

sandbox/gh-graphql-vs-rest/ owed.
