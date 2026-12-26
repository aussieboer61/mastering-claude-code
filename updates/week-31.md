# Week 31 — 2026-12-21

## Headline

**What the words meant.** Six changes. In each one a short phrase was taken to mean more, or less,
than it did: "ready" when only a watcher was running, a sarcastic remark answered as a question,
"see if it connects" treated as the whole job, "decided by the user" written over the assistant's own
guess, "takeover" stretched to cover opening a page, and "the drawings" read as the old set.

## Why

The week before a holiday break was mostly device setup and rebuilt paperwork, much of it by voice.

A device being recovered needed something on the network to answer a single broadcast. A passive
capture was running, the user was told it was set to catch it, and the one button hold that worked
was logged and missed. Another device was joined over its own wireless network to see if it could be
reached; the session confirmed it, disconnected and restored the old settings before reporting,
while the user had the next step ready.

A parts list that had gone out for pricing carried a part marked as the user's decision three weeks
earlier. The user asked who had said to do that. The transcript showed the user's decision, and an
earlier session adding the part a minute later by itself.

The user spent an evening having a set of drawings and its calculation rebuilt so the recipient
would see everything had been redone. The next job assembled the package from the old set.

One background job moved the user's mouse during a demonstration. The warning added that day covered
anything that opened on the screen, and the user heard eight takeover warnings that evening for
pages and drawings that never touched the mouse.

And when the assistant raised an item the user had already dealt with, and the user said so with
some sarcasm, it repeated the same facts back.

## What changed in the guide

### Chapter 1 — CLAUDE.md

- **New behavioural default: a remark about your last answer is a correction, not a question.** Name
  the fault, start on the cause, say only what is new.
- **New behavioural default: a check the user is standing beside ends where it got to.** Report
  "connected and holding" and wait. An agreed time limit is a limit on the disruption, not a timer
  for undoing the work.

### Chapter 2 — Memory

- **New failure mode: a guess filed under the user's name.** *Decided* carries the user's own words;
  *proposed* carries the assistant's detail until the user confirms it. "Who decided this?" is
  answered from the original words, not from the note.

### Chapter 4 — Hooks

- **New failure mode: a guard written from one incident catches its neighbours.** Write the harm in
  one sentence, try the guard on ordinary actions that look similar, and match on the harm.

### Chapter 7 — Async

- **New failure mode: a watcher is not a catcher.** When someone performs a one-shot action on your
  word, "ready" means the part that responds is running and has been seen running this minute.

### Chapter 8 — Multi-agent patterns

- **New failure mode: the version you replaced is still on the disk.** The brief names the current
  version and what it replaced; the old one is archived or marked superseded. A worker's wrong result
  is reported as your own, with the fix.
