# Week 26 — 2026-11-16

## Headline

**What the user is left holding.** Four changes. Each one is about a reply or a build that left
the user doing work the assistant should have done: scrolling back to find a question, undoing
an edit nobody asked for, checking captions against photos they had taken, and operating a tool
that had been built instead of the result they asked for.

## Why

The week ran across site inspections and quotes for building work, hiring a field crew, a
questionnaire for job applicants, a 3D model built from site videos, legal documents for a
business website, and a filter for short videos.

Late one evening a reply ended by saying a message was "still waiting on your yes or no". The
question had been asked one reply earlier and was by then seven screens up, behind tool output.
The user reads the bottom of the terminal and had to ask what the question was. A memory note
covering self-contained questions already existed, but it sat in a topic file the session never
opened. The rule now lives in the file that loads every session, and a stop hook blocks replies
that point back at an earlier question.

The applicant questionnaire was built for people who would answer it on a phone. Asked to drop
the "Other" choice from one question, with the remark that it was a simple yes-or-no question,
the assistant rewrote that question and a dozen others as bare Yes and No, discarding the time
ranges the user wanted. The user had to say it again, more forcefully.

An inspection report for a building job captioned its photos in one pass. Several captions
named things that were not in the picture, including a meter box that was really an isolation
switch. The user, who had been on site, caught them and asked for an agent to verify the work.

And the 3D model: asked to fit a floor plan inside the measured structure, the assistant built a
box tool, then a fit button the user had to press, then a matching window without its toolbar.
Asked "do you really need me?", the answer was "not really, no".

## What changed in the guide

**Chapter 1 — CLAUDE.md.** Two new behavioural defaults. *The open question goes at the bottom,
in full:* a pending decision is restated at the bottom of every reply until it is answered,
never pointed back to. *Change the thing that was named:* the words around an edit request are
its reason, not a second change.

**Chapter 9 — Tool discipline.** Two new failure modes. *A caption is a claim about a picture:*
check each caption against its own image with a second reader that sees only the two.
*Building the user an instrument is not doing the task:* use the tool yourself, and put a real
human judgement as one question in words.

## Housekeeping

Week 16 rolled off the ten-week archive and is now a one-line summary in the updates index.
