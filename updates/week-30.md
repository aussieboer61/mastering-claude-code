# Week 30 — 2026-12-14

## Headline

**Where the job really stands.** Six changes. Each one is about a gap between the state of a
piece of work as reported and its real state: a payment one press from done reported in a way that
sounded done, a yes the user had already given turned back into a question, a job announced
finished every time it paused to wait for its helpers, a dispatcher's guesses carried out as if the
user had asked for them, two steps the user had ordered run side by side, and a search of the
record a trigger had written reported as a search of everything.

## Why

The week was a heavy one: a remote job winding down for the holidays, a crew to bring home and a
stream of supplier paperwork, much of it handled by voice from the road, with a fast front model
briefing a background job for each request.

A supplier payment the user asked for was filled in on the bank's site and left at the final
button, with the question to press it at the end of a long reply while the user was busy with other
papers. Nobody asked again. Two later jobs mentioned the bill as overdue, a third recorded it as
paid on the user's word, and the user learned it had never gone when the supplier asked for the
remittance.

Twice in one afternoon a job came back with a question the user had already answered: sound on a
site camera (built, then left switched off pending a yes already given) and which microphone a
voice app should use. The user's reply was to ask why they had to repeat themselves.

The voice app's job runner announced one job "finished" about fifteen times in an evening. The
job was running critics in the background; every time it ended a turn to wait for them, the runner
took that as the finish.

A "tell him" went out at once as a text from the user's number, because the front model's brief
had said "reply by text"; the user had meant an email. Another brief added a question the user
never asked, and a third put a footage search on the wrong day. One spoken request, "payslips in
my drafts so I can look first, then log into the bank", became two parallel jobs, and the bank
login finished first.

At the end of the week a dash camera search for a stop on a long drive looked only at the clips
the camera saves when something triggers it, and reported no stop. It took four corrections
before it followed the continuous footage, and the page put up for the user to check it was the
same highlights again.

## What changed in the guide

### Chapter 1 — CLAUDE.md

- **New behavioural default: one press short is not done, and it says so first.** When a task
  stops at the irreversible step for a final yes, the first sentence says it is not done ("NOT
  paid yet: this amount, from this account. Shall I press pay?"). No answer is neither a no nor
  done: record it as open where the next session sees it, ask again when the topic returns, and
  check the bank or receipt before anything marks it paid.
- **New behavioural default: a yes already given is not a question again.** A catch found after
  the yes is handled by building the version that deals with it, switching it on and naming the
  condition in one line. Read the user's own words in the job before ending with a question.

### Chapter 7 — Async

- **New failure mode: the end of a turn is not the end of the job.** A runner that reads each
  turn's result event as the finish announces "finished" every time a job pauses for background
  helpers. Track background tasks too: a turn ending with tasks out is a pause; the job is done
  when a turn ends with none outstanding, with a quiet-period timeout for jobs that leave a
  process running.

### Chapter 8 — Multi-agent patterns

- **New failure mode: the dispatcher's brief is a reading, not the request.** A front model's
  brief adds channels, dates and questions, and workers act on them. Pass the user's words
  verbatim beside the brief, drop what only the brief asks for, take permission to send, pay or
  choose a channel only from the user's words, and write "first" and "then" into the later job's
  brief so a split message keeps its order.

### Chapter 9 — Tool discipline

- **New failure mode: a triggered record holds only what triggered it.** Event clips, error-level
  logs and alert history only answer questions about what set them off. Search the record that
  could hold the event, say how far back it goes, and when the user wants to look for themselves,
  give them the source in time order with the gaps marked, not the highlights.
