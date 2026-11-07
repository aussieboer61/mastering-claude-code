# Week 24 — 2026-11-02

## Headline

**Where it came from.** Three changes. Each one is about passing something on without checking
where it came from: a price that was an old figure with inflation added, a logo treated as part
of the design rather than a fixed thing to place, and a tool description that said the tool did
something it did not.

## Why

The week ran across two steel construction quotes, a gate drive commissioned on the bench,
hardware reverse engineering on a home battery unit, a set of business cards, and a lot of
research into buying local AI hardware.

On one of the quotes, the steel line was priced from a rate that had come from a job months
earlier and been nudged forward with an inflation index. The reply gave the per-tonne figure as
if it were today's price. The user said it looked low and asked whether any real figures had
been fetched. They had not: the cost service had read three months of supplier emails and found
no structural steel price at all. That should have been the first thing said.

On the business cards, the user's logo was hard to read on the dark background. The fix applied
was to recolour the logo, citing an old remark the user had made about lighter colours on a
website. The user had to say, for the last time, to leave the logo alone. The right fix was the
background.

And when a quote had been emailed by hand, the assistant said it had not marked the quote as sent
in the accounting app, because marking it sent would also email the customer. That was what the
tool's description said. The user, who knew the app had never emailed quotes, asked why it had
started doing so. It had not. The call only changed the status, and its one-line description had
been wrong since it was written.

## What changed in the guide

**Chapter 1 — CLAUDE.md.** Two new behavioural defaults. *Say where a number came from, and how
old it is:* any figure in something the user will send carries its source and date, and an
indexed old figure is labelled as an estimate. *The user's own marks are fixed:* a logo,
signature, brand colour or chosen wording is placed, never edited; change what is around it, or
ask.

**Chapter 9 — Tool discipline.** New failure mode: *a tool's description is a claim about the
tool.* Before telling the user what a tool will do when the side effect matters, read the code
or test it harmlessly, then fix the description so the next session is not misled.

## Housekeeping

Week 14 rolled off the ten-week archive and is now a one-line summary in the updates index.
