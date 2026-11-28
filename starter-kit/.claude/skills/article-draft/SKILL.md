---
name: article-draft
description: Produce a publish-ready article draft from a brief, following our channel and voice rules. Use when asked to write, draft, or outline a blog post, article, newsletter piece, or long-form content.
---

# Article draft

Work through these phases in order. Stop at each ⏸ and wait for me.

## Phase 1 — Load context
1. Read the brief.
2. Read `knowledge/channels/<the target channel>.md`.
3. Read `knowledge/voice/house-voice.md`, plus the author file if it's bylined.
4. Search `knowledge/library/articles/` for anything we've published on this
   topic. List what you found and say how this piece differs.

If the brief doesn't name a channel, a target reader, or a length: ask. Don't
guess. ⏸

## Phase 2 — Angle
Propose three angles. For each:
- the promise to the reader, in one sentence
- who exactly it's for
- why we're credible on it
- what evidence we'd need to make it stand up

Recommend one and say why. ⏸ Wait for me to choose.

## Phase 3 — Evidence
Collect what the piece needs:
- Web sources: link, publication date, and the exact claim each supports. Prefer
  primary sources. Skip anything you can't date.
- Product claims: only from `knowledge/entities/products.md`. Nothing else.
- Internal link targets from `knowledge/library/articles/`.

Save to `research.md` in the project directory. Anything you can't source:
`[NEEDS SOURCE: what's needed]`. Never fill a gap with a plausible-sounding
number. ⏸

## Phase 4 — Outline
H2 headings with one line each on what that section does for the reader, plus
**the opening paragraph written out in full**. The opening sets the voice and is
the cheapest thing to fix now. ⏸

## Phase 5 — Draft
Write it. Save to `drafts/<slug>.md`. Follow the channel file's format rules
exactly — length, heading frequency, where the CTA goes.

## Phase 6 — Review
Start a subagent with a fresh context as the reviewer. Give it only the draft,
`knowledge/voice/house-voice.md` and the channel file. The reviewer reports and
changes nothing. For each finding it quotes the sentence, names the rule, and
labels it must-fix (breaks a rule or gets a fact wrong), should-fix (breaks no
rule, but makes the piece worse) or nitpick (a matter of taste). If you cannot
start a subagent, tell me, and I will run the review in a fresh session.

Check specifically:
- banned words and phrases
- sentences over 25 words
- paragraphs over three sentences
- passive voice
- em dashes
- any claim without a source or a `[NEEDS SOURCE]` marker
- anything that sounds like a vendor rather than a colleague

Then decide from the report what to fix. Fix every must-fix, unless it is
wrong, and then say why. Fix a should-fix only if you agree it is a real
problem. Leave the nitpicks. Tell me what you
fixed and what you left, and why. A report with no findings is a fine result.

## Phase 7 — Package
Add at the top of the file:
- three headline options
- meta description under 155 characters, written as a promise
- suggested slug
- two internal links
- one image brief describing a real scene

Add at the bottom:
- open questions
- every `[NEEDS SOURCE]` and `[NEEDS PRODUCT INPUT]` marker, collected in one list

Then tell me in three lines: what's done, where it is, what you need from me.
