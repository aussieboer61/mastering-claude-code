# Week 28 — 2026-11-30

## Headline

**What the user already gave you.** Nine changes. Almost all of them are about something the
user had already supplied (an instruction, a purpose, a limit, a fact only they could see, their
own half of an email thread, a remark meant for the assistant alone) and the assistant either
not using it, or using it in the wrong place. Two more are about trusting your own readings:
a guard that tripped over its own description, and estimates made without looking at the work.

## Why

The week ran across getting a small field crew ready for a remote job, a payment dispute with a
builder, a voice app that kept failing, a voice-cloning experiment, insurance renewals, and a
3D-printing run that went late into the night.

A request for an interactive page came back as something static three days running: a page of
choices that said "reply 2A", an interview sheet whose notes stayed in the browser behind a
copy button, and a plain document link. Each time the user had to say it again.

Asked to stamp sample documents so none could be mistaken for a real record, the assistant
marked two of six and listed the rest as exceptions. It took two more requests, with the user
short of time, before every page carried the stamp.

A voice message named a crew member who did not exist; the assistant replied as if it knew who
that was. In the payment dispute it told the user a promise was "never in writing" and that their
stand made them the party in breach, without having read the user's own sent email, which showed
the promise was the condition the start date rested on.

In the voice-cloning session the user said at the start that he couldn't judge his own voice,
and replies still ended "does it sound like you?" for five hours. In the print run, "start the
next piece" was met twice with "is the plate clear?".

A critic loop's leftovers were passed up to the user as decisions, including two the record
already answered. An offhand remark the user made to the assistant turned up in a client's safety
document as a written control signed off as "the director's decision". A new guard blocked its
own memory note and test script because they named what it protects. And three estimates for
agent work already in progress were ten to twenty times too long, because nobody looked at how
far the agents had got.

## What changed in the guide

**Chapter 1 — CLAUDE.md.** Six new behavioural defaults and two extended ones.
*A name that matches nobody is a question:* a name from speech-to-text that matches no one in
the records is probably a mishearing; say so in the first reply. *Read the user's side of the
record before you rate their position:* put both halves of the exchange in date order before
any risk call. *Don't ask for a judgement the user has said they can't make:* give a reference
to compare against and measure the rest. *Interactive means it answers back on its own:* each
submit starts a background run that files the answers; a copy button is not delivery. *What the
user tells you while working stays out of what others read:* write the neutral outcome, never
their words or reasons. *The purpose sets the scope* now extends "ship everything the ask
specified": a stated purpose covers every item, and exceptions are offered, not taken.
*"Now" is not yours to reschedule* now covers a go that rests on a physical fact only the user
can see: the instruction is their word that it is done.

**Chapter 4 — Hooks.** One new failure mode. *A guard that matches text fires on writing about
itself:* match the action rather than the prose, keep tests in a fixture file the guard skips,
and fix a self-match in the guard instead of treating it as an incident.

**Chapter 7 — Async.** One new failure mode. *Look at the worker before you estimate it:* read
a running agent's latest output before saying how long it will take.

**Chapter 8 — Multi-agent.** One new failure mode. *A reviewer's findings are not questions for
the user:* filter a blind critic's output against memory and the decision record, and pass up
only what is genuinely open, with a recommendation.

## Housekeeping

Week 18 rolled off the ten-week archive and is now a one-line summary in the updates index.
