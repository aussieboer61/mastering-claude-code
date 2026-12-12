# Week 29 — 2026-12-07

## Headline

**Said in one place, read in another.** Seven changes. Every one is about something that was
true where it was said, and wrong by the time it reached where it was read: a decision settled in
one job and unknown in the next, an exception recorded as a channel instead of a reason, a
correction filed beside the fact it corrected, a machine's reading of speech quoted as a person's
words, the user's own dictated words carried into an email as copy, a draft edited while the user
had the old one open, and a drafts folder used as a scratch pad while the user was still deciding.

## Why

The week ran across a small crew starting a job far from home, a voice app the user drove most of
the week from the road (each request starting its own background job), a supplier delivery that
arrived short, and a stack of client paperwork, all at once.

Early in the week a hazard on the site was confirmed clear and recorded as a newer line in the job
note, while the older lines and the job's safety plan still said it was open. A day later a
session read the plan and put the cleared hold point into a draft for the client. The user had
said three times that morning that it was clear.

The user asked for every crew member whose first language isn't English to get their documents
translated too, and an hour later said that nothing in his own voice was to be translated. That
exception was recorded as "emails written as him stay English". Sessions sending texts from his
own number, signed with his name, followed the broad rule and sent translated copies; a sibling
job caught it, and two hours later a third job scheduled translated texts again.

With several voice jobs running at once, the user settled a point in one of them (leave a
particular person off an email, stop raising a client approval, a damaged conduit is made safe)
and the others kept ending their results with the same question. Three of these came in one
evening, each answered more sharply than the last.

Drafts to the same client were corrected for stating an order as placed when it was still being
chased, for naming a relative the reader had never heard of, and for opening a complaint with a
sarcastic line taken straight from the user's dictation. One draft was reported updated while the
user had it open, and his mail program saved the old copy back over the change. Another email was
rewritten three times in the drafts folder while the user was still working out the decision.

And at the end of the week, speech recognition's best guess at what a worker said on a recording
went into a formal letter inside quotation marks. The user listened to the recording himself; the
worker had said something different.

## What changed in the guide

### Chapter 1 — CLAUDE.md

- **New behavioural default: an email in the user's name is not a transcript of them.** What the
  user tells you is the content, not the copy. Word each fact at the certainty they gave it
  ("trying to order" stays "trying to order"), leave out people and arrangements the reader has
  no context for, and don't carry dictated anger into the text: let the facts and a deadline carry
  the firmness. Re-read the thread before writing.

### Chapter 2 — Memory

- **New failure mode: a correction filed beside the fact it corrects.** A newer line added under
  older lines that still say the opposite leaves the next reader to pick, and the source document
  built from the old lines keeps saying it. Change the stale lines and the source in the same
  step, and give a "don't raise this again" decision a home that loads before the topic comes up.
- **New failure mode: an exception written as a channel, not as its reason.** "Nothing in my own
  voice is translated", written down as "emails stay English", says nothing about texts, and the
  broad rule wins on the next channel. Write the exception as its reason with channels as
  examples, and check standing exceptions against any new channel before the first send.

### Chapter 6 — Persistence

- **Extended: a one-shot instruction that quietly became a standing job.** The same pile of
  drafts builds with no schedule when every turn of a discussion is drafted. While the user is
  still deciding, keep the working text in your own notes; put one draft where they send from
  once they say it is decided, and update that one.

### Chapter 8 — Multi-agent patterns

- **New failure mode: a closure said to one job does not reach its siblings.** Parallel jobs
  share no conversation. Write each settled point to the shared notes for that piece of work in
  the same turn, have every job check those notes before ending with a question, and when a job
  has already taken the safe reading, say so in one line instead of asking.

### Chapter 9 — Tool discipline

- **New failure mode: a machine transcript is not a quotation.** Speech recognition, OCR and
  image reading return readings, not words. Keep them labelled as machine readings; quote a person
  only from words a human has confirmed against the original, otherwise describe what happened
  without quotation marks.
- **Extended: the saved copy is not what the user sees.** A second way the gap opens: the user
  has the item open while you change it, and their program saves the old copy back over yours.
  After changing something the user may have open, read it back from the store a minute later,
  quote the changed line, and tell them to close without saving and reopen.
