# Week 25 — 2026-11-09

## Headline

**Where it lands.** Four changes. Each one is about something that meant one thing to the
assistant and something else where it landed: a checkpoint that existed only in the assistant's
plan, a repository nickname that pointed somewhere different on another machine, a sweep rule
that could not see a missing feature, and a saved draft that looked right in storage and wrong
on the user's screen.

## Why

The week ran across a large construction budget and payment schedule, a payroll feature for
seasonal workers, battery pack design, a gate drive on the bench, a printer that kept stopping,
a UPS battery test, and a run of explainer films.

An explainer film was scripted and narrated in the evening, then held at the script stage
overnight, because the plan the assistant had written said the user approves the script before
the film is built. The user had wanted to review the whole thing at once, as a film, and asked
the next day why it had not been made. The week before, a change the user had asked for was
parked "until the new piece is proven", a condition the user had never heard.

Build agents working on one project were told to push their branches to `origin`. On the
machine they ran on, `origin` in that checkout was the project's public repository, not the
private one it is on the main workstation. Fifteen branches carrying the full private history
went public. They were deleted within hours and the public repository was rebuilt clean the next
day, but the first test of the new guard repeated the leak: the hosting service rejected the
branch, and kept the uploaded commits, readable by hash.

Earlier that week, a multi-agent sweep of an app had been run to find what was broken. Its
brief said a bug is a concrete defect with a file and line. The user then found that a supplier
credit could not be applied to a bill and did not appear on the supplier's record, and asked why
the sweep had not caught "so many little things like this".

And email drafts were reported fixed twice, after the saved markup was read back and found
correct. In the desktop mail client the user opens, they still showed the wrong font, and then
uneven line spacing. The fix that held copied the paragraph structure of the user's own sent
mail.

## What changed in the guide

**Chapter 1 — CLAUDE.md.** New behavioural default: *a gate you added is a gate you announce.* A
checkpoint the user did not ask for is said in one line when it is set, or it does not exist.

**Chapter 5 — Subagents.** New failure mode: *a remote name is not a destination.* Name the exact
URL in a worker's brief, put the never-public guard in the tool's configuration rather than the
prompt, and test a leak guard with material that would be harmless if it leaked.

**Chapter 8 — Multi-agent patterns.** New failure mode: *a sweep's evidence bar decides what it
can see.* A missing feature has no line number, so absences need their own pass: walk each user
journey against a named baseline and mark every step.

**Chapter 9 — Tool discipline.** New failure mode: *the saved copy is not what the user sees.*
Check the result in the program the user opens, and take its house style from something the user
made in it.

## Housekeeping

Week 15 rolled off the ten-week archive and is now a one-line summary in the updates index.
