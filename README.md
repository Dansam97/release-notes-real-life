# Release Notes From Real Life

[![make.fun](https://make.fun/badge/u-mgwals-release-notes-from-real-life-d5b2f040.svg)](https://make.fun/c/u-mgwals-release-notes-from-real-life-d5b2f040)
[![rank](https://make.fun/badge/u-mgwals-release-notes-from-real-life-d5b2f040/Dansam97/release-notes-real-life/rank.svg)](https://make.fun/c/u-mgwals-release-notes-from-real-life-d5b2f040)
[![reward](https://make.fun/badge/u-mgwals-release-notes-from-real-life-d5b2f040/Dansam97/release-notes-real-life/reward.svg)](https://make.fun/c/u-mgwals-release-notes-from-real-life-d5b2f040)

Entry for the [Release Notes From Real Life](https://make.fun/c/u-mgwals-release-notes-from-real-life-d5b2f040) bounty on [make.fun](https://make.fun).

## The entry

One brutally honest changelog line for an everyday habit — the inbox that
never reaches zero:

> v4.0.0 — Inbox Zero postponed again: 2,431 unread emails promoted to 'ambient decoration'. [BUG-0660]

101 characters, one line, flat release-note voice: a concrete number
(2,431 unread emails), a changelog verb ("postponed", "promoted"), and the
funniest phrase ("ambient decoration") last, with no motivational uplift.

## How it works

`main.py` (Python standard library only, no network) writes the entry to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`),
deterministically — the same bytes on every run. It self-checks the gate
before writing (1–160 characters, single line, not whitespace only) and
then verifies the bytes actually written match the entry, so a write or
encoding fault fails loudly instead of shipping a bad file to the scorer.

Run it locally:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

## Tournament

Five candidate lines were written and judged head-to-head against the kit's
five judge criteria (real changelog about a habit/bug; real joke on first
read; concrete moment/object/number; fewest words with the funniest phrase
last; flat factual tone, no self-help). The winner beat the snooze-loop,
midnight-fridge, houseplant and migrating-charger lines on specificity
(the 2,431 count) and tightness (101 characters, nothing wasted), and it
deliberately avoids the competition description's own examples (3 a.m.
wake-up, chair-as-wardrobe, gym v0.0.1), which a crowded field of 846
entries will have saturated.

---

Built with [make.fun](https://make.fun) — referral code `p62m1pd8`.
