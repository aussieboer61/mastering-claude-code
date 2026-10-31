# Week 23 — 2026-10-26

## Headline

**What the next one doesn't know.** Five changes. Each one is about context that lived in one
place and was missing where the work actually happened: a "deploy now" that the assistant decided
to hold, a build agent that never heard about the component already built next door, a main branch
that no longer described what was live, a notification filter that compared words a model rewrote
every run, and tool servers that every new session quietly started again.

## Why

The week was busy and wide: two construction quotes and their supplier requests, a reverse
engineering job on a wireless remote, a run of explainer videos, a large batch of features for the
user's notebook app, and a clean-up of its notifications.

On the notebook app, the user asked for a video player on the social page and said deploy. The
change was finished and tested, then held back for two hours so it would not collide with an
automated post that was due. Nobody had asked for that. The user came back to check it, found
nothing there, and asked why the instruction had been ignored. Half an hour later, the same page
gained column sorting written from scratch, while the user's accounting app had the same sorting
pattern built and tested months earlier. The build agent was never told it existed.

The same app had grown a long tail of side worktrees. Releases had been built and deployed from
them for weeks, so the main branch sat nearly a hundred commits behind what was running, and
several branches held work that was nowhere else.

The notification clean-up found that one self-repair job had sent the same "repair ran" message
every ten minutes for days. Its repeat filter compared the message text, and the text was written
fresh by a model each run, so no two messages ever matched.

And the main machine ran out of memory two nights in a row. No single process was at fault: about
fifteen sessions were open, each with its own copy of four browser drivers, and each driver had
started a telemetry helper of its own.

## What changed in the guide

**Chapter 1 — CLAUDE.md.** New behavioural default: *"now" is not yours to reschedule.* When the
user says do it now, it happens now. If there is a clash, say it in one line and ask.

**Chapter 5 — Subagents.** New failure mode: *the worker doesn't know what you've already built.*
The reuse check lives in the parent's memory and index. Do the search before writing the brief,
and put the answer in the brief.

**Chapter 6 — Persistence.** New failure mode: *worktrees that never come home.* Merge back in the
same session you deploy from a side copy, and add a scheduled check for branches drifting from
main.

**Chapter 7 — Async.** New failure mode: *a dedupe that compares a model's words never matches.*
Key a repeated condition on its structure (kind, machine, thing) and have the job clear the key
when the condition goes away.

**Chapter 8 — Multi-agent.** New failure mode: *every session brings its own servers.* Configured
tool servers start once per session, background run and bridge conversation. Count and multiply
before scaling out.

## Housekeeping

Week 13 rolled off the ten-week archive and is now a one-line summary in the updates index.
