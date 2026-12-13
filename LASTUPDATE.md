# Last update — 2026-12-13

## Builder choices (H70)

When the task and project leave a choice open and it matters outside the code,
the builder should record it on the spot — what was open, what they chose and why.
The owner sees it in plain words, even without a review. The reviewer checks
the choices against the work and looks for any the builder missed.

New hero picture, `media/builder-handoff-hero-v2.jpg`: two glass boards, the
owner's five lines in front and the reviewer's proof behind.

---

# Earlier — 2026-11-26

## No review: the owner's lines stand alone

When the owner has said there will be no independent review, nobody reads the
reviewer's part. The handoff is now the owner's lines alone (H69):

- **Checked by me** says what only the builder checked.
- **Not checked** says what nobody checked.
- **Your next step** names the owner's own decision: keep it, try it first, or
  ask for a review after all.

No status line, no START and STOP lines, no reviewer's part. The full report is
written only if the owner asks for it.

Whether there is a review is best asked once, at the start of the work, by an
always-loaded instruction. When nobody has said, the builder assumes there is
one, so nothing changes for projects that do not ask.

---

# Earlier — 2026-11-18

## The owner's lines: every handoff opens in plain words (H69)

A handoff is written for the reviewer: labels, paths, exact counts. The owner
reads it first, and may not be an engineer. Until now there was nothing in it
for them.

Every handoff now opens with a few plain lines for the owner, above the status
line and outside any REVIEW PROMPT block:

```
FOR YOU
What I did: <the change, in one everyday sentence>
Checked by me: <what ran, and what it showed>
Not checked: <what nobody has checked yet> | nothing left out
Your next step: <the one thing the owner does now> | nothing
```

## What changed

- **New section in `SKILL.md`** — *The owner's lines (H69)*: plain words, two
  to five lines, no code marks and no capital status phrases.
- **A summary, never an addition.** Each line repeats something the handoff
  says and never says it more strongly. A check that failed or did not run is
  said here too.
- **Never a verdict.** The builder does not tell the owner to accept the work;
  the last line names the owner's next step at the gate.
- **The handoff below is unchanged.** Nothing is cut from the reviewer's part.
- **Relay mode:** the owner's lines sit above the block and are never pasted
  to the reviewer.
- **Ordinary text, never a code block,** with bold labels: code blocks show in a
  pale colour many owners cannot read.
- **A start line and a stop line** in bold frame the reviewer's part, so the
  owner sees where it begins and ends.
- **Final quality gate** gains item 19.

## Also on 2026-11-18: no agent is named

The skill no longer says which agent builds and which reviews. People pair
agents in different ways, so the text now says "the builder" and "the
reviewer", and the handoff names the reviewer the project or the owner names.

- The next gate `DELIVERED FOR CODEX REVIEW` is now `WAITING FOR INDEPENDENT REVIEW`.
- "Codex handoff" is now "Reviewer handoff"; `references/codex-review-handoff.md`
  is now `references/reviewer-handoff.md`.
- New hero picture, `media/builder-handoff-hero.png`; the old poster is removed.

## Earlier — 2026-09-29

Relay mode (H67, H68): a handoff the owner carries to a reviewer in another
session ships inside a paste-ready `REVIEW PROMPT` block, with the reviewer's
reply instructions inside it and the rounds numbered.
