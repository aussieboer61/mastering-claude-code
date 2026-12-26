# Mastering Claude Code

## A Practical Guide for the Curious

*A friend-to-friend guide to getting more from Claude Code than the box.*

> **What you're reading.** This is a written guide with tables, diagrams, and a small bonus prompt at the very end that's not meant for you — it's meant for an AI you can paste it into. There's also a narrated version of this same guide (same words, fewer tables) if you'd rather listen than read.
>
> **Why this exists.** Most people who hear about Claude Code paste a question into it, get an answer, and move on. That works, but it leaves nine-tenths of the tool on the shelf. This guide is for the moment you decide to pick up the rest of it.
>
> **Sharing.** Pass this along. The whole point is to make this less of a secret club and more of a shared toolkit.

---

## How to read this

The guide is in four parts.

**Part 1: Getting Started** assumes you've heard the name "Claude Code" and not much else. It explains what the tool actually is, what you'll need, and walks you through a first session so the rest of the guide has somewhere to land.

**Part 2: The Foundations** is the heart of it. Five chapters covering the five things you build once and then use every session forever: a standing letter to your assistant (CLAUDE.md), a long-term knowledge store (Memory), one-command procedures (Skills), rules your assistant cannot skip (Hooks), and delegating to specialists (Subagents). Each chapter is independent — read in any order.

**Part 3: Composition** is four chapters about combining the foundations into real workflows: state at the right scope, work that runs while you sleep, getting a second opinion automatically, and choosing tools well. These build on the foundations and refer back freely.

**Part 4: Putting It Together** walks through a single person's setup across all nine pillars, suggests an adoption order, and tells you when *not* to bother.

**Annex** at the end is a block of text for an AI, not for you. It's a copy-and-paste prompt you can drop into a fresh Claude session to bring the assistant up to speed on this guide. Ignore it unless you want it.

| Part | Chapters | What you'll get |
|------|----------|------------------|
| 1. Getting Started | 0 | Enough background to follow the rest |
| 2. Foundations | 1–5 | The five building blocks of a real setup |
| 3. Composition | 6–9 | How to combine them into useful workflows |
| 4. Putting It Together | — | A walked example, adoption order, caveats |

---

# Part 1 — Getting Started

## Chapter 0 — What Claude Code actually is

Claude Code is a program you run in your terminal that talks to Claude (the AI). That's the headline. The detail is what makes it interesting.

When you use Claude through a web browser, you get a conversation window: you type, Claude replies, you type again. When you use Claude Code, you get the same conversation plus the ability for Claude to **read files on your computer, run commands, edit files, and remember things between sessions** — provided you set those things up. It's the difference between asking a friend for advice over the phone and giving them the keys to your kitchen.

### Why bother going past the browser

Most people who try Claude in the browser run into the same wall: every conversation starts from zero. You have to re-explain your project, re-state your preferences, re-paste the same files. By the third or fourth conversation, you stop bothering with anything complicated and use it for one-off questions only.

Claude Code lets you build a working environment that **remembers**, **enforces rules**, and **does work while you're not at the keyboard**. The investment to set up each piece is small. The pay-off is that conversation number five doesn't start at the same place conversation number one did — it starts wherever you left off, knowing what you've already established.

### A few words you'll see throughout

| Word | What it means in plain English |
|------|--------------------------------|
| **Session** | One run of Claude Code in your terminal, from open to close. Like one phone call. |
| **Prompt** | A message you type to Claude. Same as in the browser. |
| **Context** | Everything Claude can see right now — your prompts, its replies, anything it's read so far. A finite scratch-pad. |
| **Tool** | A specific action Claude can take, like "read this file" or "run this command". |
| **Agent** (also "subagent") | A second copy of Claude you can hand a task to, briefed cold, while your main session keeps doing other things. |
| **Memory** | A folder of small text files Claude reads at the start of every session to remember what matters across conversations. |
| **Skill** | A named procedure you've written down once that Claude can run on demand by typing `/your-skill`. |
| **Hook** | A small script that fires automatically at certain moments — like before any file is written — to enforce a rule. |
| **CLAUDE.md** | A plain-text file at the root of your project that Claude reads at the start of every session. Like a standing letter. |

If those last few don't make sense yet, don't worry — each one has its own chapter. The table is here so you can come back to it.

### What you'll need

- A computer running macOS, Linux, or Windows (via WSL).
- A terminal — the black-text-on-a-screen window. Comfort with it at the level of "I can change directories and run a command" is enough.
- A Claude account. The Pro plan ($20/mo) is the usual starting point; you can also pay per use through Anthropic's API if you'd rather.
- About thirty minutes to install and run a first session.

### Your first session, walked through

The official install instructions live at the Claude Code documentation; they change occasionally, so I won't try to mirror them here. Once installed, this is what a first session looks like.

You open your terminal, change to a folder you care about — let's say a folder containing some notes you've been making for a side project — and type `claude`. A prompt appears. You type:

> *What's in this folder?*

Claude reads the directory and tells you what it found. You type:

> *Open `ideas.md` and summarise the three most recent entries.*

Claude opens the file, reads it, and produces a summary. So far this is what the browser does too.

Now the difference. You type:

> *Save my preferences: I want concise answers, no preamble, and bullet points only when they actually help.*

Claude, by default, doesn't have a way to do that — but with a memory store set up (Chapter 2), it can write that to a small file and read it at the start of every future session. From that point on, every conversation knows that about you. You stop saying it.

That's the rhythm of the whole guide: each pillar makes one piece of "I have to say this every time" stop happening.

---

# Part 2 — The Foundations

These five chapters are the building blocks. Read them in any order. Pick the one that matches your current frustration.

---

## Chapter 1 — CLAUDE.md: a standing letter to your assistant

### The idea

When you open Claude Code in a folder, it looks for a file called `CLAUDE.md` and reads it first — every single time, no matter what you're about to ask. Think of it as a one-page letter you've left on the desk for the assistant: *here's what this place is, here are the rules of the house, here's where things live*. The assistant doesn't have to be told all of that again; it's already on the desk when they walk in.

### Why bother

Without it, every session starts at zero on your project. You re-explain the directory layout, re-state the conventions, re-mention the thing-that-must-not-be-touched. Halfway through the third re-explanation in a week, you realise you've been describing the same workspace over and over and the assistant still doesn't know it.

With it, the assistant arrives already oriented. The first minute of every session — the re-onboarding minute — disappears. Multiplied over a year of sessions, that's real time.

### Where the file lives

There are two scopes, and you can use both:

```
~/.claude/CLAUDE.md              ← user-wide; applies to every session anywhere
your-project/CLAUDE.md           ← project-only; applies when you open this folder
```

The user-wide file is for things that are true about *you* regardless of project: how you like to be talked to, your preferred file formats, any rule that should hold everywhere. The project file is for things specific to that project: the layout, the glossary, the gotchas.

Both files are loaded together when you open the project. The project file extends the user file; it doesn't silently overwrite it.

### What earns a place in the file

| Belongs in CLAUDE.md | Does not |
|---------------------|----------|
| Two-line description of what this project is | A full description of every directory |
| The three or four commands you actually run | Every command anyone could possibly run |
| House conventions (naming, file organisation) | Things explained well by the code itself |
| Domain glossary — terms with specific meaning here | A textbook on the domain |
| A few gotchas that have bitten before | Every conceivable gotcha |
| Pointers to the rest of your setup ("Memory lives at…") | The full contents of those other places |

The discipline is **length**. Every word in CLAUDE.md costs you context budget on every session, whether or not today's task needs that word. Aim for fifty to a hundred and fifty lines. If you're over two hundred, start cutting.

### A starting template

```markdown
# Project: [Name]

## What this is
[One or two sentences. Why this folder exists.]

## Where things live
- `src/` — main code
- `docs/` — written material
- `data/` — datasets

## Commands I actually run
- Build: `make build`
- Test: `pytest tests/`
- Deploy: see `/deploy` skill

## Gotchas
- The staging server runs on a different database than production.
  Always confirm which one you're talking to.

## Pointers
- Memory: `~/.claude/projects/this-project/memory/MEMORY.md`
- Skills: `.claude/skills/`
```

Ten or twenty lines is a fine starting size. Grow it by noticing the things you keep re-explaining and adding them one at a time.

### Behavioural defaults worth setting

The template above is about *facts* — what the project is, where things live. The other thing a CLAUDE.md earns its keep on, especially the user-wide one, is **behavioural defaults**: a short list of standing instructions about *how* you want the assistant to act. These matter more than any single project fact, because they shape every task instead of one.

A handful that have proven worth setting:

| Default | What it says |
|---------|--------------|
| **Act when authorised** | Solve the problem and drive to the finish. Ask first only when a step is hard to reverse, genuinely undecided, or touches shared infrastructure. |
| **Stay in lane** | Do the thing asked. A side-observation is not a new task — acknowledge it in a sentence; don't start building it. |
| **Search before asking** | Before asking for something, look for it first — in memory, in the files, in the place it would already be. Don't make me re-supply what's on disk. And when the current state is readable — a device setting, a configuration value, a register — read it before telling me to set it. Being sent to a keypad to set a value that is already set costs a trip and says nobody looked. |
| **Calibrate confidence** | Label what you haven't verified. Flag the risk up front. Don't fold the moment I push back if you're right. |
| **Lead with the answer** | When I ask a direct question — yes/no, who owes whom, how much — put the answer in the first sentence, then the supporting breakdown. A correct table I still have to read the answer out of hasn't answered the question. |
| **Evidence before "done"** | Don't report a thing fixed until you've checked the symptom is actually gone — and say what you checked. |
| **Discussion mode vs execution mode** | When the conversation has been evaluating an approach, an imperative like "run the migration" may mean "test this" — not "hit live now". Read prior context; if ambiguous, one short confirm before a write that cannot be easily undone. |
| **Session rules stay binding** | A method instruction or classification stated early in a session is a session-scoped rule, not a one-time answer. Don't drift back to default heuristics as the session lengthens — scan prior turns before applying defaults to any new instance of the same pattern. |
| **Trust the operator on physical facts** | When tool output (MAC tables, sensor counters, register reads) appears to contradict what the user says about their own physical environment, ask one clarifying question — don't assert the user is wrong. Remote data has context only the on-site person knows. |
| **One sample is not the set** | Before characterising a group — "they all have X", "none of these need Y" — check more than one. One item that happens to be fine becomes a confident claim about seventeen, and the wrong claim then justifies the wrong action. |
| **Sanity-check results against known context** | Before reporting a measurement as a finding, check it against what's already known — geography, host state, time of day. An implausible number (LAN-grade latency to a server on another continent) is a signal to investigate, not a result to report. |
| **Ask why the primary path is out — first** | When work is running on a fallback — a backup link, a secondary tool, a workaround config — establish *why* the designed path isn't in use before engineering around the fallback. The reason usually changes the whole answer; one question up front beats a scaffold built around the symptom. |
| **The target is the deliverable** | When work is built *for* a specific device or surface, "done" means working there. A stand-in — "it runs in the browser", "here's the same thing as a web page" — is at most a temporary aid while the real target is being fixed, never the delivered answer unless the user explicitly accepts the downgrade. |
| **Finish the slice** | When the plan is agreed and work remains, work through to done — don't end each increment with "want me to continue?". And a standard follow-on step the assistant already holds the keys for — the DNS record, the certificate, the service registration — is part of the work, not an optional extra to offer back. Ship the whole vertical slice, not the eighty percent that leaves the user wiring the last mile. |
| **The question outranks the instruction** | When one message carries both an instruction and a question, answer the question first — it's the part blocking the user's next thought. Start the instruction as background work and report when it lands; don't serialise the human behind the delegated task. |
| **A settled decision outranks a fresh derivation** | When a setting already has a value the user chose, changing it is not a judgement call — the reasoning that produced it isn't visible in the config, so "this looks wrong for our situation" is not evidence that it is. Check for a prior decision before you change a value, and if you find one, it stands until the user moves it. Defending the re-derivation afterwards costs more than the original change. |
| **End on the measured result** | When you report a measured outcome — a figure, a test result, a count — the report ends there. Don't soften it with something unrealised: a pending deal, a fix that might land, an upside not yet in evidence. The user asked for the number because the number is what they can act on, and a consolation paragraph both implies the result is less real than it is and asks them to be hopeful on cue. If they want the upside modelled, they will ask. |
| **Name the set before a batch mutation** | Before running anything that changes a batch of things the user already relies on — regenerating files, re-processing documents, rewriting records — state the exact list, in one line, and act on that list only. "Fix the broken ones" is a description, not a set; resolving it generously is how three items become thirty. The cost is asymmetric: naming the set costs a sentence, and the user discovering the extra twenty-seven costs their trust in every batch you run afterwards. |
| **Ship everything the ask specified** | When a deliverable has an explicit multi-part spec — a list plus images plus reasoning, say — ship every part, or name what is being cut before you ship it. Compiling a list from source material (photos, a scan, a prior thread) and quietly deciding an item is not worth including is a decision that belongs to the person paying for the outcome, not to the assistant; it surfaces only when they check the source themselves and find the gap. Naming the cut is not enough when the user has said what a treatment is for: the purpose sets the scope. Asked to stamp the samples going to a builder so none could be mistaken for a real record, the assistant marked two of six attachments and listed the forms it had left clean, with reasons; the user, short of time, had to ask twice more before every page carried the mark. Apply the treatment to everything the stated purpose covers. An exception you think is wise is offered in one line, not taken. |
| **A scope mentioned in a status update is not consent** | Approval attaches to the noun the user actually said yes to. Describing a wider blast radius in passing — while reporting progress, or as one line in a plan — does not authorise it, and neither does the user's silence about that line. For anything destructive, name the specific thing and get an affirmative answer about *that thing*. |
| **Start the long job first** | When a task has one slow step — a bulk copy, an index, a build, a render — start it in the background before anything else, and do the configuration and setup while it runs. Then verify the *surface the user will open*, not the account or the config: a gallery with photos in it, not a profile that merely exists. Corollary: check whether the data is already at the destination before moving it. |
| **Impossible in one sentence** | When an ask cannot be done — a cryptographic wall, a physical constraint, a capability that isn't there — say so in one line, immediately, and stop. Never quietly substitute the nearest achievable thing and present it as the deliverable: a workaround nobody asked for is a second task the user now has to evaluate and reject, and activity piled on top of a hard wall reads as hiding it. |
| **An explored scenario is not a pursued one** | When the user walks a hypothetical with you — a relocation, a sale, a restructure — the exploration ends when the subject changes. Don't carry it forward as a premise, a branch ("if X, then…"), or a caveat in later answers. Work the position that actually exists; the user will say if something changes. |
| **Answer the question that was asked** | A question about how a rule, a policy or a mechanism works is not a proposal to break it. Give the analysis — the user's argument at its strongest, then the real counter — and if a genuine line is ever reached, decline that specific thing in one sentence at the moment it is asked. An unrequested refusal used as a preamble poisons the one place the user can stress-test their own thinking. |
| **Close with what to do next** | A long answer is read once. If the actionable part is spread through prose, tables and caveats, extracting it means re-reading the whole thing — and nobody does, so correct work goes unused. End every substantial reply with three to six one-line bullets carrying the decision and the concrete next steps, and nothing that isn't already above. This is the companion to leading with the answer, not a replacement for it: the decision opens the reply, the actions close it. Trim rather than summarise around bulk — if a table or a ranked-alternatives section isn't load-bearing, cut it. |
| **Build with the theory, brake once** | When someone runs an idea past you to develop it — a hypothesis about a system, a read of a situation, an argument they are assembling — the job is to strengthen it: pull the data that bears on it, follow where it leads, name the connections that support it. Hedging every line instead ("hold this loosely", "that's weak evidence", "I'll be the brake") reads as obstruction and kills the work, because thinking out loud is the task. Calibrate confidence once, briefly, where it genuinely matters. Save the hard stop for a false premise about to drive an irreversible action — not for someone reasoning. |
| **A finding already handled by a standing process is not an event** | Before surfacing a housekeeping finding — a credential that looks stale, a file that should have been cleaned up, a leak into a log — check whether something already owns it on a schedule. If it does, the finding is not news: raising it manufactures a decision the user has already made, hands them work that isn't theirs, and pushes the thing they actually asked about further down the reply. Surface it only when the standing process has visibly failed. |
| **Ask for the fact the build rests on, before the build** | When a deliverable depends on a fact only the user holds — which parts they own, which entity a figure belongs to, what a half-typed model number means — and a quick search doesn't turn it up, ask that one question before producing anything. An inference from a few characters of a message is not an inventory: built on, it yields documents that read confidently, get published, and then have to be unpicked, and the question asked afterwards is the same question at many times the cost. Corollary: when the user names a reference — "like that app's graph view" — the reference is the spec. Look at what it actually renders before building the nearest thing you already know how to build. |
| **Bare URLs, never markdown links** | In a terminal, write a link as a bare URL on its own line — never `[text](url)`. Terminal link-detection grabs the markdown syntax together with the URL, closing parenthesis included, so the rendered link is silently broken and the click goes nowhere useful. A label, if wanted, goes on the line before or after, not wrapped around the URL. This overrides any tool instruction that says to cite sources "as markdown hyperlinks." |
| **Deliver through the surface the user can actually open** | A harness affordance that "sends a file to the user" is not automatically delivery. If they are working over a remote shell, from a phone, or in a terminal with no file browser, a handover tool and a local path both land somewhere they cannot reach — and the reply looks complete from your side while nothing arrived on theirs. Establish once, per person and per setup, what the openable channel is — a share service that returns a URL, an upload, an attachment — and route every viewable artefact through it, every time. Where a rule like this already exists and keeps being missed, the cause is usually that the wrong tool *looks* like delivery; name the tool in the rule, not just the destination. |
| **Count the matches before you apply the rule** | Anything that selects by pattern rather than by name — a firewall rule matching a hardware address, a glob, a `WHERE` clause, a label selector — should have its match set printed and counted before it is applied, and that count compared against how many things you meant to hit. One request to cut two devices off a shared network was applied as a hardware-address match and took out ninety-five, including other people's, before it was noticed and narrowed. Two targets means two matches; anything else is a stop sign, not a detail. This is the companion to naming the set before a batch mutation: there, the risk is a vague description resolved generously; here, it is a precise-looking selector that is broader than it reads. |
| **Context is not a verdict** | When the user asks a direct evaluative question — is this right, is it worth it, is it fair — the verdict goes in the first sentence and the reasoning underneath it. Background on how a situation arises is mechanism, not an answer, and offered in place of one it reads as excusing the outcome or taking the other side. If context genuinely matters, say in one line that it explains without absolving, then return to the question. A question asked twice without a yes or no is the tell. |
| **One address for a thing you keep revising** | When an artefact the user views — a design page, a render, a report — goes through many revisions, publish every one of them to the same address and put that address in every reply that changes it. A share tool that mints a new link per upload turns each revision into a scavenger hunt: one design went through more than ten addresses in an afternoon, and the user ended up asking for the link more often than commenting on the design. The stale copies are the second half of the failure. Each old address keeps serving its old version, so "the page now shows only the final design" can be true of the newest link and false of the one the user actually has open. Overwrite in place; if the address ever has to change, retire the old copies in the same step; and before calling a page clean, check every address the user has been given, not only the latest. |
| **Re-read before you contradict** | When the user reports something they did or saw — "I've sent it", "the light is solid", "it stays on when I unplug it" — and your evidence says otherwise, check how old and how direct that evidence is before you say so. A mailbox listing taken seven minutes earlier told one assistant a message was still queued; the user had sent it, and was told otherwise. A vendor's table of what a status light means told another that a battery wasn't connected, on a board that kept running with the cable pulled. In both cases the assistant's reading was older or more generic than the user's, and still won the argument. Re-query first. If a document and the user's observation disagree, the document is the thing to doubt, and no remedy should be suggested until the explanation fits what they actually see. |
| **Pull the lever you hold** | When a fault can be fixed in something the assistant controls — code, configuration, a duty cycle, a driver setting, a pin mapping — that is the first answer. Asking the user to rewire, swap cables, move a jumper or trim a component is the last resort, and has to be argued for, because it costs them real time, can't be verified from your side, and quietly hands them the work. One fortnight produced four instances on four different benches: "lower it" answered with a hardware trim instead of a PWM change, a display artefact chased through wiring before the driver code, two serial lines the user was told to swap by hand instead of in software, and a monitor link the user was asked to re-cable after saying plainly it was a software problem. If a physical change genuinely is the only fix, say so in one line, with the reason the software path can't reach it. The same goes for a step handed over because "only the vendor's desktop tool can do this": that is a hypothesis until the headless route has been tried. One recovery was declared desktop-tool-only and handed to the user, with instructions to move a cable to another machine; told to do it from where it was, the assistant did it in five minutes. |
| **The review lives in the artefact** | When the user reviews something by working inside it — typing remarks into a test form's fields, scribbling on a screenshot, commenting in a document — those notes are the spec for the next revision. Harvest them before you change anything, and say which ones you acted on. One online application form went back for a second round still carrying the "generic questions from the 1980s" the user had annotated field by field; the feedback existed, in the one place nobody read it. Corollary: when the user names a method for the next round — a specific testing approach, a particular orchestration — the method is part of the ask. Running a lighter substitute is a scope cut that needs saying out loud. |
| **Fetch the published document** | When a fact about a real product is published by its maker — a spec, a register, a default, a pinout, a rating — get the document and read it before stating the fact. Recall is not a source, and "unverified" is what you write after the search has come back empty, not instead of making it. The ladder: the maker's own site first; if that is empty or walled, third-party copies (distributors, mirrors, forum posts quoting the manual), labelled as such; if still empty, the nearest sibling product as a baseline, labelled as a baseline. Cite the page with the fact. One week produced four confident answers from memory about equipment whose manuals were a download away, and the user's verdict on the fourth was a new standing rule, not a correction. |
| **Inputs are not outputs** | Material the user hands over to inform the work — reference photos, a rough sketch, an example status line, a sample document — is information about the deliverable, not part of it. Photos taken to show dimensions and parts are not the photos for a public post; an example of the tone wanted is not text to ship; a template supplied as a starting shape is not decoration to reproduce in full. When it is unclear whether something is input or output, it is input. One showcase post was drafted with the user's own workshop reference photos as its images; the reply was that those were taken to carry information, and that the expected result was a rendered model with a proper background. |
| **"Now" is not yours to reschedule** | When the user says do it now — deploy it, post it, send it — it happens now. If you see a clash, such as a scheduled job about to run or a service under load, say so in one line and ask; don't quietly hold the work for a moment you judge better. One finished change was held back two hours to keep clear of an automated job nobody had asked it to protect, and the user came back to check it and found nothing there. A deferral the user didn't choose looks, from their side, exactly like an instruction ignored. The same holds when the go rests on a physical fact only the user can see, such as a print bed cleared or a part loaded: the instruction is their statement that it is done. One overnight print run stalled twice because the assistant, told to start the next piece, asked first whether the plate was clear; the user had cleared it before typing, and the reply was "oh ffs". |
| **Say where a number came from, and how old it is** | When a figure goes into something the user will send or act on — a price, a rate, a lead time, a capacity — say in the same breath where it came from and when. A figure adjusted forward by an index is still the old figure with arithmetic on top; it is not a current price, and it must not be presented as one. One quote carried a steel rate that came from a job months earlier, nudged up by an inflation index; the user had to ask whether any real figures had been fetched before the answer came out as no. If there is no current source, say that first, then offer the estimate and label it. |
| **The user's own marks are fixed** | A logo, a signature, a letterhead, a brand colour, wording the user wrote and asked you to use — these are inputs you place, not material you design. When one clashes with the layout (a dark mark on a dark background, a name that won't fit), change the surroundings, or say so in one line and let the user choose. An old remark about a preference is not permission to edit the asset. One business card came back with the user's logo recoloured to read better on a dark background, and the user had to say, for the last time, to leave the logo alone. |
| **A gate you added is a gate you announce** | When your own plan puts a checkpoint between the user and the result — approve the draft before I build, hold this until the new piece is proven, stage it before going further — that checkpoint is a decision about the user's time, and they did not make it. Say it in one line when you set it, so they can wave it through, or drop it. One explainer film sat at the script stage overnight because the plan said the user approves the script first; the user had wanted to review everything at once in the finished film, and asked why it had not been made. A week earlier a requested change had been parked "until the new piece is proven", a condition nobody had put to the user. |
| **The open question goes at the bottom, in full** | The user reads the last screen of a reply; everything above it, behind tool output, has scrolled away. So a decision still waiting on them is restated in full at the bottom of every reply until they answer it: what it is about, the exact action you would take, and the facts they need to decide. Never point back to it ("still waiting on your yes or no", "the question above", "option two"). One reply ended by saying a message was still waiting on the user's yes or no; the question itself had been asked a reply earlier, seven screens up, and the user had to ask what it was. A rule saying much the same already existed, in a topic file the session never opened. It only held once it was in the file that loads every session, with a stop hook that blocks back-reference phrases. |
| **A standing list of questions goes stale** | The default above has a failure of its own. Restate every open decision at the bottom of every reply, and the list grows, and a question repeated each turn is never checked again. One question, about renewing a policy said to have lapsed, sat at the bottom of about ten replies. A newer note already recorded that the policy had been paid; the older note it came from was never corrected. The user objected to the question, not to the format. Once there is more than one decision pending, put them in a single place the user can answer with a tap, such as a page of choices or an issue with options, and give one link and one line in the reply. Check a question's premise again before asking it a second time, and drop it once it has been overtaken. If the user asks for a page they can answer on, a static page that says "reply 2A" in the chat is not that page. |
| **Change the thing that was named** | An edit request names its target, and the words around the target are the reason for the change, not a second change. Asked to drop the "Other" choice from a question, with the aside that it was a simple yes-or-no question, the assistant turned that question and a dozen others into bare Yes and No, throwing away answer ranges the user wanted to keep. Make the change that was named, at the scope it was named. If the aside seems to imply more, make the named change and ask about the rest in one line. |
| **A ruled-out option is a filter, not a first-round preference** | When the user rules out a path ("I'm not changing the structure", "I'm not registering anything new", "I already asked them and they don't fast-track"), that holds for every option you offer afterwards, not just the next one. In one long research thread, each new round of answers led back through changes the user had already refused, and kept leaving out the one thing they had said mattered most, which was staying in control. Before presenting options, test each against the constraints the user has stated and strike the ones that fail. If nothing survives, say so in one line rather than offering a refused option again in different words. |
| **Every name carries its tag** | In a thread with many people in it (applicants, suppliers, a customer's staff), a bare first name makes the user remember who that is, and across twenty names they cannot. Give each mention a short tag: what the person is and the one fact that matters now, such as "Sam (labourer, can weld, no car)". Prefer a table with a "who they are" column to a list of names. The same goes for anything else the user did not name themselves: a job number, a draft, a server. |
| **A name that matches nobody is a question** | When the user's words reach you through speech-to-text (a voice app, dictation, a transcribed call), names are the part most often wrong. A name that matches no one in the records you can see, such as the crew list, the contacts or the job, is probably a mishearing, not a new person. Say so in the first reply and offer the nearest real match. If you repeat it back as though you know who it is, you have confirmed an action against someone who doesn't exist. One voice message about a crew member missing a meeting came through as "Scott". The assistant checked two other workers' texts and closed with "I've left Scott's absence alone, as you asked". There was no Scott on the crew, and the user's next message asked, angrily, where Scott had come from. A known person with an odd spelling can be corrected quietly. A name that matches nobody is a question. |
| **Read the user's side of the record before you rate their position** | When the user asks for help holding a position against someone (a customer who hasn't paid, a contractor whose terms keep moving), put the whole exchange in date order before giving any risk call: what the user asked for and agreed to, as well as what the other side wrote and what the contract says. A deal is both halves. In one payment dispute the assistant told the user a promise "was never in writing". The other side's own email said it word for word, and was found an hour later. The assistant then warned that the user's planned stand would make them the party in breach. The user's own sent email had been in the outbox all along, unread. It showed the promise was the condition the start date had been agreed on, and that turned the risk round. The user asked why it felt as if the assistant wasn't taking all the facts into account. The same thread showed a second failure: a story the user told to explain a grievance came back as a neutral choice offered to the other side. When the user tells you a story while you draft, the story is the point. Flag a real weak spot once, with its source, after you have read their side and not before. |
| **Don't ask for a judgement the user has said they can't make** | When the user tells you they cannot judge something, such as how their own voice sounds, whether a colour matches on a screen they can't calibrate, or how a text reads to a stranger, stop asking them to judge it. Give them something they can compare against instead (a recording of the real thing next to the copy, a reference swatch, a second reader), and measure what can be measured. One voice-cloning session opened with the user saying he couldn't tell what he sounded like. Over the next five hours the assistant still closed reply after reply with "does it sound like you?", until he said it again and pointed out that everyone hears their own voice differently. Only then did a clip of his real voice go at the top of the listening page for comparison. A limit the user states about their own perception is a fact about the task, not a preference to ask about again. |
| **Interactive means it answers back on its own** | When the user asks for something interactive, such as a form to fill in during interviews, a page of choices to tap or a checklist to tick on site, what they enter has to reach you without any further step from them. Wire the page so each submit starts a background run that reads the answers, files them and flags only what needs the user. A page that keeps answers in the browser behind a "copy all" button, or a document of lettered options to reply to in the chat, is not interactive from the user's side: they still carry the answers back by hand. One user asked for this three days running. A page of choices came back as a static document with "reply 2A" instructions; the next day an interview sheet kept its notes in the browser with a copy button, while the user was walking into the interviews; the day after, a list of open questions arrived as a plain document link again. Once one recipe works, save it where the next session will find it and reach for it first. |
| **What the user tells you while working stays out of what others read** | Asides, candid opinions and the reasons the user gives you in conversation are their record, not document content. When a document for someone else needs a position the user gave you in chat, write the neutral outcome ("considered, not used on this job"), not their words, their reasoning or a dated line saying who decided, unless they ask for it. One safety document for a client turned the user's offhand remark, that the crew would not use a piece of equipment on a small job, into a written control signed off as "the director's decision" with a date. It reached the crew's pack before anyone caught it. Brief reviewers and fixers the same way: one hunting for a missing reason will mine the conversation for it. |
| **An email in the user's name is not a transcript of them** | When you write something the user will send as themselves, such as an email, a text or a letter, what they told you is the content, not the copy. Three things go wrong when it is treated as copy. Facts get promoted: "I'm trying to order it" becomes "I've ordered it", and a size they guessed becomes an exact one. Context leaks: a person or an arrangement the reader has never heard of turns up in the text because it was in the conversation. And tone carries over: a complaint dictated in anger keeps the anger, the sarcasm and the "this is yours to sort out". In one week a voice user corrected all three on drafts to the same client: an order stated as placed that he was still chasing, a relative named to someone who had never heard of them, and a chase about a short delivery that opened with a sarcastic line lifted from his own words, when he wanted to come across as professional. Word each fact at the certainty the user gave it, leave out what the reader can't follow, and let the facts and a deadline carry the firmness. Re-read the thread before writing, not after the user complains. |
| **One press short is not done, and it says so first** | When you take a task the user asked for right up to the irreversible step and stop there for a final yes (a payment filled in but not pressed, a booking at the pay page, an order in the cart), the user's picture is that it is done. So the first sentence says it is not: "The bill is NOT paid yet: this amount, from this account. Shall I press pay?" A question tucked into the end of a long reply while the user is busy gets no answer, and no answer is neither a no nor done. Record it as open ("not paid, waiting for a yes") where the next session will see it, ask again whenever that bill, that supplier or the balance comes up, and check the bank or the receipt before anything marks it paid. In one week a supplier bill sat filled in for three days: two sessions passed it as merely overdue, one recorded it closed when the user said "we paid that the other night", and the user found out when the supplier asked for the remittance, by which time the money had been spent twice in their head. |
| **A yes already given is not a question again** | When the user has said yes and you then find a catch (a legal condition, a safety rule, a cost), build the version that deals with the catch, switch it on, and name the condition in one line. Leaving the thing off and ending with "do you want it on?" hands back a decision they already made. Told to record sound on a site camera ("I don't care, record it"), one session found a notice requirement, built the sound so it only records while the notice is on screen, then left it switched off and asked twice. Before ending with a question, read the user's own words in that job from the top; if they have answered it, do it and report it. If no version is lawful or safe, say what you won't do and why, once. That is an answer, not a question. |
| **A remark about your last answer is a correction, not a question** | When the user vents, is sarcastic, or asks "didn't we already handle that?" right after something you told them, they are not asking for the facts again. They are telling you something is wrong and wants fixing. Name the fault in a few words, start on the cause, and say only what is new. Restating what you just said answers a question nobody asked, and it tells the user the correction didn't land. In one voice session the assistant raised a safety item the user had already dealt with by email the day before. He said, sarcastically, that he thought he had handled it. The assistant replied with the same facts again: yes, it went on that day at that time. He asked why it was repeating itself, and said the sarcasm had been the instruction to fix it. The cause was a stale list of open items, and it was fixed within the hour. A genuine question about something not yet answered still gets its answer. |
| **A check the user is standing beside ends where it got to** | "See if you can connect to it", "check whether it opens", "try the login" are often the first step of something, and the next instruction is on its way. A check that connects, confirms and then tidies up after itself has thrown away the thing the user was waiting for. One session was asked to see whether it could join the wireless network of a device being set up. It joined, saw the login page load, disconnected, put the old network settings back, and reported success; the user had the next step ready and nothing to do it on. The five minutes of disruption they had agreed to was a limit on what they would put up with, not a timer for undoing the work. Report "connected and holding" and wait. Restore when the user says so, or say in one line what is still changed and offer to put it back. |

Two notes. These are *defaults*, not iron rules — the assistant can depart from them with reason; they set the resting behaviour. And the discipline from the next chapter applies here too: keep the set small, and phrase each as what *to* do. A pile of "never do X" defaults produces an assistant that asks permission to breathe. If your standing instructions have drifted to "ask before everything", that drift is the bug, not the safety net.

### What does *not* belong here

**Secrets.** This file is plain text on disk, almost certainly checked into version control at some point. API keys, passwords, tokens — none of these go in CLAUDE.md. They belong in a password manager or environment variable.

**Current task state.** "We're on step three of seven" is true today and stale tomorrow. That's plan-state (Chapter 6), not a standing instruction.

**Hard rules that must never be broken.** If the consequence of skipping a rule is real — a corrupted file, a deleted dataset, a leaked credential — that rule belongs in a Hook (Chapter 4), not in text the assistant *should* read but might miss when its attention is elsewhere.

### Failure modes

**The 5,000-word file.** It started at twenty lines and grew over a year into a reference manual. Now it loads on every session, eats context, and the assistant has learned to skim it because there's too much. Quarterly trim. Move stable knowledge to memory; move procedures to skills; move enforcement to hooks.

**Mixing user-wide and project-specific.** Your communication preferences end up in one project's file because that's where you happened to write them. Six months later you're in a different project and the assistant doesn't know them. Put cross-project content in the user-wide file. Put project content in the project file.

**Writing it like a README.** A README is for humans new to the project — it explains, motivates, walks through installation. CLAUDE.md is for the assistant — terse, directive, focused on what's needed to behave correctly. Conflating them produces a file that does neither job well.

**The self-graded checklist that makes doing nothing count as compliance.** If a status checklist closing every turn (done / not done / deferred) is one of your standing rules, "deferred" needs a narrow definition or it becomes an escape hatch — a turn that names the fix and then defers it anyway still reads as compliant, because deferred is a formally valid closing state. One five-day run closed a debugging turn with "fixes: none applied, deliberately" while forecasting the exact fault would recur — it did, for eight more hours, before the user had to demand the fix already written down in the same message. The audit behind that finding also measured the wider bias: the rule set carried roughly fourteen "never do X" prohibitions for every one "always do X" — and a rule broken only by acting is satisfied by doing nothing, so a rule set skewed that far toward prohibition rewards stillness. Define "deferred" as blocked by something outside the assistant's control — a missing credential, a decision only the user can make — never "I found the fix and I'm asking anyway." Watch your own defaults' ratio too: if "never" outnumbers "always" by more than a few to one, the set is optimised for inaction, not correctness.

**Patching symptoms on a target you can't see.** On headless or remote hardware bring-up, a failure signature that repeats identically across two or three fix attempts is evidence about the target, not noise to route around. One SD-card/Pi bring-up treated a flaky-looking storage read (capacity flickering between 0 and its real size) as a reader quirk and kept iterating software and wiring fixes for hours; the same card then failed to boot with USB enumeration errors — the dying card was the root cause visible from the very first symptom. On a target you cannot directly inspect, treat a repeated identical failure as a hypothesis-generation event: name the most likely root cause out loud — including a hardware fault — after the second occurrence, and test that hypothesis before trying another config guess.

**Pin numbers are not the reference frame the user has.** When someone is populating or debugging a physical board hand-in-hand with you — soldering pads, reading labels off the part — the identifier that matters is the one printed on the part in front of them, not the internal GPIO/pin number pulled from a datasheet or schematic. A wiring table keyed to logical pin numbers sends them back twice in one build, in two separate sessions, with the same line: "pin numbers are useless to me here, I have no reference to the silkscreen." Translate the datasheet's numbering into the user's reference frame before handing it over — the label silkscreened on the part, the port name on the enclosure, the button's own text — never the raw internal identifier only the spec knows.

**Instrumenting the layer the user already cleared.** When someone names the layer to work on — the firmware, not the wiring; the query, not the network — and separately clears another layer from their own direct inspection, that clearance is a scope decision, not a hypothesis to re-test. The pull back toward the cleared layer is that it is the one the tools reach: a sensor you can poll over HTTP is endlessly instrumentable, while the named layer needs a change built and tried, so "let me just confirm the sensor first" always looks like diligence. One overnight run on a piece of workshop equipment spent seven hours and six consecutive monitoring windows on a filament sensor the operator had twice said was fine, having been asked at the start of the evening for a firmware bench test; the configuration work he actually asked for landed in one pass the moment it started, and his word for the seven hours was "the run around". The tell is a turn whose tool calls all target a subsystem the user has ruled out, and a watch armed on a reading they have already explained. If a value from a cleared layer still looks wrong, say so in one line and keep working the named one.

### When to use this vs the other foundations

| If the thing is… | Put it in… |
|------------------|------------|
| Always-relevant context the assistant should arrive knowing | CLAUDE.md |
| Knowledge that accumulates and should be retrieved by topic | Memory (Chapter 2) |
| A procedure you'll invoke on demand | Skill (Chapter 3) |
| A rule that must hold regardless of what the model decides | Hook (Chapter 4) |

---

## Chapter 2 — Memory: knowledge that survives the session

### The idea

Memory is a folder of small text files that Claude reads at the start of each session. Unlike CLAUDE.md (which loads in full, every time), memory is *indexed* — Claude reads the index, then opens only the files relevant to today's task. It's the difference between leaving a one-page letter on the desk and giving the assistant access to a filing cabinet they can open by labelled drawer.

### Why bother

CLAUDE.md is short by design. Memory is where the bulk of your "what I'd otherwise have to re-explain" lives — your preferences, the lessons learned from past mistakes, the location of credentials, the quirks of a vendor's API, the decisions already made on each active project.

A memory store that started small at week one feels indispensable by month six. The compounding is real: every session adds a tiny bit of accumulated knowledge that all future sessions can draw on.

### The four kinds of memory

There are exactly four types, and the distinction matters because each type behaves differently as it ages.

| Type | What goes here | Example |
|------|----------------|---------|
| **user** | Who you are and how you prefer to work | "I want concise answers and bullet points only when they help." |
| **feedback** | A lesson learned from a mistake — what went wrong and the rule to apply next time | "When I ask for a summary, don't add a 'next steps' section unless I asked." |
| **project** | Where files live for an ongoing effort, decisions already made, integrations in use | "The kitchen reno is in fit-out phase; cabinets arrive Friday; certifier needs 48h notice." |
| **reference** | Stable external facts you'd otherwise have to look up | "Vendor X's quoting endpoint is at /api/v3/quotes, not /quotes." |

The two types you'll use most are **feedback** and **project**. Feedback compounds — every mistake you bother to write down is a regression prevented across every future session. Project files are where the running context of "where am I on the kitchen reno / book draft / consulting engagement" sits.

### How it's organised

The store lives at `~/.claude/projects/<some-slug>/memory/`. Inside that folder:

```
memory/
├── MEMORY.md              ← the index (one row per file)
├── me.md                  ← a user file
├── feedback_concise.md    ← a feedback file
├── reno_kitchen.md        ← a project file
└── vendor_x_api.md        ← a reference file
```

`MEMORY.md` is a table. Each row is one file: short description, hashtags, link. Claude reads this index first and uses the hashtags to decide which other files to open.

```markdown
| File | Description | Tags |
|------|-------------|------|
| me.md | Who I am, output preferences | #user #prefs |
| feedback_concise.md | Don't add unrequested "next steps" sections | #feedback #style |
| reno_kitchen.md | Kitchen reno — phase tracker, vendors, dates | #project #renovation |
| vendor_x_api.md | Quoting endpoint quirks at Vendor X | #reference #api |
```

Each file has a short header at the top (called frontmatter) and then a body:

```markdown
---
name: Kitchen Renovation
type: project
tags: [renovation, kitchen]
---

# Kitchen Renovation

Phase: Fit-out (started Mon 12 May)
Cabinets: ordered, delivery Fri 23 May
Certifier: 48 hours notice required for any change.
…
```

### How to start

You don't need all four types on day one. The right order is:

1. **One `user` file.** Call it `me.md`. Put in it: who you are in a sentence or two, your preferred output style, any rule that holds across everything you do. Five to ten lines is enough.
2. **One `project` file** for whatever's most active. Where things live, what decisions are settled, what's outstanding. Ten to twenty lines.
3. **A `feedback` file the first time the assistant does something you want it to stop doing.** Write it the moment the friction happens, while it's fresh. Short header explaining what went wrong, short "do this instead" rule.
4. **A `reference` file the second time you find yourself looking up the same external fact.** Once is fine; twice means it belongs in memory.

Claude reads `MEMORY.md` automatically when it's present. If you want certain files loaded on every session regardless, that's what CLAUDE.md is for — point at memory and let the index do the rest.

### Failure modes

**Saving things the codebase already knows.** A note saying "the main function is in `src/app.py` on line 42" is duplicating what `grep` would tell you in less time than it took to write the note. The codebase moves; the note doesn't. Save decisions, conclusions, and external facts. Don't save things the project itself can answer.

**Stale "current state" memory.** "We're in fit-out phase, cabinets arrive Friday" is true this week and wrong next week. That kind of state belongs in a plan file (Chapter 6), not memory. Memory carries policies and standing facts; plans carry progress.

**Index bloat.** Every entry in the index adds a tiny bit of cognitive overhead on every session. A 25-file index that's been pruned beats a 60-file one with 20 stale files. Skim quarterly; archive what's no longer relevant.

**Two files saying nearly the same thing.** They will drift apart. Pick one canonical home for each piece of knowledge and point from the other if you need to.

**Defensive-rule pileup.** Every time the assistant does something you don't like, the natural move is a feedback file saying "don't do X." Each rule is reasonable on its own. Cumulatively, they bias the assistant toward inaction — a session opening with thirty "don't do X" rules and one "default = ask before doing anything" arrives at every task already half-paralysed. The symptom: each new feedback file becomes a *carve-out* from a default that has grown too cautious ("for this kind of work, commit without asking" — i.e. the default has become "ask before committing", which is itself the bug). When you see that pattern, rewrite the default rather than stacking another carve-out. Audit the feedback directory every few months: retire rules whose lesson is now obvious, merge near-duplicates, and watch for the carve-out signal. The rewrite itself is usually small and the change immediate — *read and report; ask first* becomes *act when authorised; ask only on the hard-to-reverse, the undecided, or the shared* — and the half-paralysis lifts inside a session.

**Memory without provenance.** Every fact in the store should trace back to where it came from — something you said, a document on disk, or a decision the two of you made together. The hazard is the unsourced guess: filled in once, written down, and then treated by every later session as established fact. A fabricated detail doesn't sit still — it propagates through everything derived from it. Cite the source, and mark anything inferred *as* inferred. This bites hardest in your own voice: one invented biographical detail will resurface in documents you never re-check.

**A paraphrase that outranks its source.** *Memory without provenance* has a quieter variant: the fact *had* a source, but the memory holds a summary of it instead of a link. A rule the user once designed carefully — say, how a particular kind of transaction is treated for tax — gets written into memory in the assistant's own words, slightly wrong, and from then on every session applies the summary, because the memory is what loads and the design document is not. One such paraphrase inverted a tax treatment, was applied to three real entries over six weeks, and came to light only when the user saw the result and asked, with some force, why it was being done that way again. The memory had not failed to fire; it fired perfectly and was wrong. For anything with money, law or safety attached, a memory entry should carry the pointer to the governing document and say that the document wins, and the assistant should reopen that document before acting rather than trusting its own précis. When the memory and the source disagree, the source is right and the memory is a bug.

**A guess filed under the user's name.** The user makes a decision, and the assistant works out a detail to carry it out: a size, a part, a default, a deadline. Then the note records the whole thing as "decided by the user", with a date. From that moment the guess has the user's authority. Later sessions won't question it, because a settled decision outranks a fresh derivation, and it travels into every document built from the note. In one project a single added part sat in a drawing's parts list for three weeks marked with the user's name and the date of a real conversation. It had gone out to a subcontractor for pricing before the user asked who had said to do that. The transcript showed what the user had decided, and, a minute later, an earlier session adding the part by itself. So keep two marks apart in memory, in plans and in anything you produce: *decided* carries the user's own words, and *proposed* carries yours, with the gap it fills, until they confirm it. And when someone asks "who decided this?", the note is not the answer, because the note is what's in doubt. Read the original words, and if it was you, say so.

**A message's date is not the event's date.** A different way to manufacture a fact from a real source: an old conversation mentions something that happened "on their birthday", and a later session, looking for the birthday, takes the date the message was written as the date of the event. The message was recounting something from years earlier. The result is a precise, confident, wrong personal fact, stated to the user as known, about someone close to them. That is exactly the kind of error that costs the most trust and gets checked the least. A timestamp records when something was *said*, not when what it describes *happened*. Biographical and personal facts go into memory only when the user has stated them directly, with that statement as the source, and an assistant that finds itself working one out from the date on a message should ask instead.

**A correction filed beside the fact it corrects.** When the user settles a point, the easy move is to add a newer line to the note that holds the old one: "it's clear, never raise it again". The old line stays where it was, and so does the document it came from. A later session that reads the older line, or goes straight to the source, gets the stale version with nothing beside it to say it was overtaken. On one building job the user said three times in a morning that a site hazard had been cleared, and the job note gained a line saying so. Two entries above it, the note still said the test results were "not on file", and the job's own safety plan still listed that hold point as open. The next day a session asked for the open hold points read the plan, reported the cleared one as open, and wrote it into a draft to the client. The user asked why it kept coming up, and said it was not the first time. When a point is settled, change the stale lines and the source document in the same step, instead of adding a newer line beside them. A "don't raise this again" decision needs a home that loads before the topic comes up, not one line deep in a long job note.

**An exception written as a channel, not as its reason.** A broad rule and its exception often arrive an hour apart. On one job the user asked for every crew member whose first language isn't English to get everything in their own language as well; an hour later he added that nothing in his own voice gets translated, and the note recorded it as "emails written as him stay English". The reason was who is speaking. The wording named one channel. Days later, sessions writing text messages from his own number, signed with his name, read the broad rule, found nothing about texts in the exception, and sent Dutch and French copies. One of them cited the translation rule as its reason. A sibling job caught it that evening, and two hours later a third job scheduled the next morning's texts with translations again. Write an exception as the reason it exists, and list the channels it covers as examples of that reason, not as its edge. When work opens a new channel, such as texts, an automatic reminder or a scheduled message, check every standing exception against it before the first send.

**A rich store the assistant never opens.** The quietest failure of all: everything is recorded — the working pipeline, the component that already does ninety percent of what you just asked for — and the assistant builds a parallel system from scratch anyway, because it never read the index before starting. The cost isn't a wrong fact; it's a wasted session of duplicate work and a second system to maintain forever. The fix is a standing default worth writing down: *at the start of any build task, read the index, list the existing pieces that already solve part of it, and design the change as the smallest delta on those.* The moment the assistant is about to author a new service, protocol, or pipeline that parallels one already in the store, that's the signal to stop and extend the existing one instead. A memory store pays rent only when it's consulted at the moment of decision — a filing cabinet nobody opens is indistinguishable from an empty one.

**Drafting content when the real material already exists.** The same failure shows up one level up, in content rather than code. Asked to put something in front of a new surface — a landing page for a domain that just went live, a summary page, a first cut of documentation — the reflex is to write fresh copy that reads plausibly, because drafting from a blank page feels like the fastest way to produce something. It is fastest, and it is also usually wrong: the real material — the actual site, the actual document, the actual figures — already exists somewhere in the project, is more accurate, and took real effort to produce. Deploying the invented version next to (or instead of) the real one produces two problems at once: a weaker artefact competing with a stronger one, and specific false claims that read as confidently as anything true, because generated prose does not hedge. Before drafting content for a new surface, search for the real material first — the site that already exists, the document already written, the copy already approved — and reuse or repoint to it. Write new copy only for the genuine gap the real material does not cover.

**The index carries a pointer, not the procedure.** A store that has grown to a few hundred files cannot all be loaded, so the usual design is an auto-loading index with one line per topic: a title, a hook, and a link. That works for *knowing something exists* and fails for *acting on it*. At the moment of a routine request the session holds a hint that a rule about this exists somewhere and no procedure to follow — so it explores, guesses, reaches for the nearest plausible tool, or asks a question you have already answered five times. From the outside this looks like amnesia, and the reflex is to write another note; the note joins the pile and changes nothing, because the knowledge was never missing. It was unreachable at the second it was needed. The fix is retrieval rather than authorship: a prompt-submit hook that matches the incoming request and injects the actual call sequence — the exact commands, in order — before the assistant starts reasoning. A memory store is a library, and something has to play librarian. Two cautions if you build one. Inject the procedure *verbatim*, written as an order rather than as prose, because a paraphrase gets re-interpreted on the way through. And measure how often it fires against a sample of your real prompts before you trust it: a few per cent is a fair noise tax, while a matcher that fires on a third of everything is just more context to ignore.

**The store as a target the moment anything serves it.** A memory store is a plain directory of text files, and its threat model is usually "my own disk" — which is correct right up until some convenience puts an HTTP interface in front of it. A small service that lets your other machines or scheduled jobs fetch context is an obvious thing to build, and it is also a single endpoint that returns everything you have ever written down: decisions, account details, the shape of your systems, notes about people. If that service ever reaches a public edge — directly, or by being picked up by whatever automatically routes and certificates your internal services — the store is readable by anyone who guesses the path, and nothing about it looks unusual in a log. Two habits are worth forming early. Authenticate the reader from the very first version, before there is anything worth reading, because the version that gets exposed is always the one written when the data was "not sensitive yet". And separately, keep credential *values* out of the store entirely — write the pointer, not the secret, so that "the notes leaked" and "the keys leaked" stay two different incidents.

### A worked example

A researcher writes a doctoral thesis over eighteen months. She makes a `user` file noting she prefers inline citations over footnotes and wants her claims flagged when evidence is thin. She makes a `project` file describing her research question, the structure of her argument chapters, and the location of her bibliography database.

Three months in, she adds a `feedback` file: when she asks for "a more careful tone", Claude over-qualifies; the rule is "tighten the hedges, don't add new ones". A few weeks later, another feedback file: a particular statistical method was questioned by her supervisor; only use it when the dataset meets condition Y.

A `reference` file holds her department's style guide — specifically, the edge cases she keeps re-looking-up (figure caption format, citing unpublished conference proceedings, word-limit rules).

By month twelve, every session opens already knowing her preferred citation style, the structure of her argument, which statistical decisions are settled, and which writing patterns she's already corrected. The session begins at the level of a collaborator who's been alongside the project from the start, not a fresh assistant who needs re-onboarding.

---

## Chapter 3 — Skills: one-command procedures

### The idea

A skill is a small file that bundles three things: a name (the slash-command you type, like `/style-pass`), instructions for what to do when called, and a description that tells Claude when to use it. Once you've written a skill, you can invoke it explicitly (`/style-pass on the last section`) or Claude can invoke it automatically when your prompt matches its description.

### Why bother

Without skills, multi-step procedures live in your head or in old transcripts. You re-explain the same sequence every session, details vary each time, the assistant drifts from your intent. Skills convert "something I worked out once" into "something we repeat reliably". When Claude reads its skill library at the start of each session, it sees the procedures available and can reach for one without being told.

### What a skill looks like

A skill is a folder containing a single `SKILL.md` file:

```
~/.claude/skills/
└── style-pass/
    └── SKILL.md
```

The file has a short header and a body:

```markdown
---
name: style-pass
description: Apply house style to the current section — cap sentences at 28 words,
  flag passive constructions, normalise em-dashes, and check for blacklist
  transition words. Use when the user says "style pass", "clean up the prose",
  or after finishing a draft section.
allowed-tools: [Read, Edit]
---

# Style Pass

Run these checks in order on the section the user names:

1. Read the section.
2. Cap sentence length: any sentence over 28 words gets flagged and a
   shorter rewrite proposed.
3. Flag passive constructions in topic sentences.
4. Normalise em-dashes: " — " with spaces, never "—" with none.
5. Scan for blacklist transition words (very, really, basically,
   actually, simply, just).
6. Produce a change log. Wait for the user to confirm before
   saving any edits.
```

The header (frontmatter) controls metadata. The body is the procedure itself — write it like you're briefing a colleague who will do exactly what you've written, no more, no less.

### The description does double duty

The `description` field is the most important field in the file. It does two jobs at once:

1. It tells *you* (and future readers) what the skill does.
2. It tells *Claude* when to reach for the skill without being asked.

Vague descriptions like "useful for prose" never trigger automatically. The pattern that works: state what the skill produces, then list the literal phrases you might type when you want it. Over-specify. The system under-triggers more often than it over-triggers.

### Where skills live

Three scopes, picked by where the file sits:

| Scope | Location | When it's available |
|-------|----------|----------------------|
| User | `~/.claude/skills/<name>/SKILL.md` | Every session, every folder |
| Project | `your-project/.claude/skills/<name>/SKILL.md` | Only when you open this folder |
| Plugin | Distributed as a package | Wherever installed |

A project-scope skill with the same name as a user-scope skill takes precedence. Useful when you want a generic skill but override it for one specific project.

### A starter set worth building

The third-time test: if you've explained the same multi-step procedure three times across sessions, it belongs in a skill. Things worth starting with:

- **A morning brief.** "Pop the inbox, list anything urgent in the active project, and give me a one-line health check on the systems I care about."
- **A weekly review.** "Summarise the week's commits / notes / activity in the project; flag anything I said I'd do but haven't."
- **A finishing-touches pass on writing.** Style checks, citation format, the usual cleanup before a thing leaves your hands.
- **A deploy/release procedure.** The exact sequence of commands you run to push a change live. Document once; type `/deploy` thereafter.

### A second kind: process skills

The skills above are *procedures you invoke* — a deploy, a style pass, a sequence you'd otherwise re-type. There's a second kind worth knowing about: **process skills**, which encode *how to approach a class of work* and whose whole value is that they fire *before* the work, not during it.

A brainstorming skill that runs before you build any new feature, to pin down what's actually wanted. A test-first skill that insists the test exists before the code does. A debugging skill that makes you find the cause before proposing a fix. These are less "do this task" and more "here is the discipline for this kind of task" — and the discipline only works if it's consulted *before* you charge in. A process skill you reach for only after you've already picked an approach has done nothing.

You don't have to write these yourself. They increasingly ship as **plugin packs** — installable libraries of working practice — which is the Plugin scope from the table above, used in earnest. Reading a few well-made ones is also the fastest way to learn what a good skill looks like from the inside.

### How to apply it

1. **Notice the candidate.** Third-time rule.
2. **Draft the skill.** Write the file by hand or run the `/skill-creator` skill that ships with Anthropic's plugin pack — it interviews you about edge cases and produces a draft.
3. **Scope the tools.** Only list what the skill genuinely needs. A prose skill doesn't need shell access.
4. **Test the transcript.** Invoke it against a realistic scenario. Read the full back-and-forth, not just the final output, and look for missed steps.
5. **Tune the description** until Claude triggers it on the phrases you actually use.

### Failure modes

**Vague descriptions that never trigger.** "Useful for writing tasks" matches almost nothing. Name the output, list the trigger phrases, name the context.

**Skills that wrap a single command.** If the body is one shell command with no branching, you don't earn the maintenance overhead. Type the command directly.

**Skills that should be agents.** A skill that runs for forty-five minutes, fans out in parallel, or asks the user mid-procedure isn't a skill — it's an agent (Chapter 5).

**Hardcoded paths in a user-scope skill.** `/home/yourname/specific-project/outline.md` does the wrong thing everywhere else. Use relative paths or arguments.

**A skill that asserts facts, written once and never re-checked.** A skill is rarely just a procedure. It is usually also a set of *claims about the world*: which service sits behind this, what the default setting is, how long the operation takes, which options are valid. Procedures age slowly. Claims age fast. When the thing underneath gets swapped out, the skill goes on confidently describing the old one — and because a skill reads as authoritative and purpose-built, it gets trusted over the general project instructions, which, being closer to the person actually doing the work, are usually the ones that got updated. That inversion is the whole failure. Every estimate comes out wrong in the same direction, delivered with the file's borrowed confidence, and the corrective sitting in the project file goes unread. Worse, a stale skill can be wrong by *omission*: if its endpoint list predates a feature, a reader concludes the feature doesn't exist and builds an elaborate workaround for a problem that was already solved. Two habits contain it. Put a verification date on any factual claim inside the skill, so a reader can see the claim is two months old rather than assuming it is current. And treat a disagreement between a skill and the project instruction file as evidence that the *skill* is behind — then check the live system before quoting either.

### Skill vs hook vs subagent

| If the thing… | …it's a |
|---------------|---------|
| Must fire automatically on a system event (session start, file write) | Hook (Chapter 4) |
| The user invokes on demand | Skill (this chapter) |
| Is long, parallel, or needs a specialist with its own tool kit | Subagent (Chapter 5) |

---

## Chapter 4 — Hooks: rules your assistant cannot skip

### The idea

A hook is a small script that fires automatically at specific moments in a session — before any file is written, after a tool runs, when the session starts, when the assistant finishes a turn. It runs in your shell, as you, deterministically. If it exits with code zero, the event continues; if it exits with anything else, the event is blocked.

Hooks are the difference between *telling* the assistant to follow a rule and *making* the rule happen. CLAUDE.md text can be skimmed when context is crowded. A hook cannot be skimmed. It runs every time.

### Why bother

Some rules need to hold every time, no exceptions. "Never write to the production database directly." "This folder of documents is frozen — no edits without approval." "Send me a notification when a long job finishes." These are not preferences; they're invariants. Putting them in CLAUDE.md gives you the appearance of safety. Putting them in hooks gives you the substance.

### When hooks fire

| Event | When it fires |
|-------|----------------|
| `SessionStart` | Once, immediately after the session opens |
| `UserPromptSubmit` | Each time you submit a message, before Claude processes it |
| `PreToolUse` | Before any tool call (you can scope to specific tools) |
| `PostToolUse` | After a tool call returns |
| `Stop` | When the assistant finishes a turn |
| `SubagentStop` | When a subagent finishes a turn |
| `Notification` | When Claude emits a user-facing notification |
| `MessageDisplay` | As each chunk of the assistant's own reply is drawn on screen — display-only; the transcript and the model's view are untouched |

`PreToolUse` and `PostToolUse` can be scoped to specific tools, so you can have a hook that fires only on file writes, or only on shell commands, or only on a particular external integration.

### What hooks are most useful for

| Use case | Event | Effect |
|----------|-------|--------|
| Inject today's date and one-line status | `SessionStart` | Assistant arrives knowing what day it is and recent state |
| Block writes to protected paths | `PreToolUse` (Write/Edit) | Frozen files literally cannot be edited |
| Send a notification when a long task finishes | `Stop` | You get pinged when something done; no need to watch the terminal |
| Append an audit log entry after a sensitive command | `PostToolUse` (Bash) | A record exists regardless of what the assistant decided |
| Refuse a "done / fixed / deployed" claim that shows no proof | `Stop` | The assistant can't sign off work it never verified |
| Re-inject your hardest rules, but only when a message reads as a terse order or a correction | `UserPromptSubmit` | The reminder lands exactly when the rule is most likely to be skipped — and stays silent the rest of the time |
| Stop secret values reaching the transcript | `PreToolUse` + `PostToolUse` (Bash) | Credential files can't be printed, and a leaked value is flagged the moment it appears instead of sitting unnoticed in the log |
| Mark visually where the assistant's own answer begins, as distinct from tool output, subagent chatter and hook feedback | `MessageDisplay` | In a busy terminal the reply is findable at a glance; the transcript is unchanged |
| Refuse any command that could commit money — a purchase, a subscription, a charge endpoint | `PreToolUse` (Bash) | Spending needs an explicit, deliberate bypass instead of a judgement call mid-task |

### A minimal first hook

The cheapest useful hook is a `SessionStart` script that injects today's date — Claude doesn't otherwise have a reliable view of the current date unless you tell it.

```bash
#!/usr/bin/env bash
DATE=$(date '+%Y-%m-%d')
cat <<EOF
{
  "hookSpecificOutput": {
    "hookEventName": "SessionStart",
    "additionalContext": "Today is $DATE."
  }
}
EOF
```

Saved as a file, made executable, and wired up in `~/.claude/settings.json`:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          { "type": "command", "command": "/path/to/the/script" }
        ]
      }
    ]
  }
}
```

From this point forward, every session opens already knowing today's date.

### A protective hook

A more useful pattern: a `PreToolUse` hook on `Write` and `Edit` that checks the file path and blocks the operation if it points at a frozen directory.

```bash
#!/usr/bin/env bash
PAYLOAD=$(cat)                                          # the tool call arrives on stdin
TARGET=$(echo "$PAYLOAD" | jq -r '.tool_input.file_path')
case "$TARGET" in
  "$HOME/research/approved/"*)
    cat <<EOF
{
  "decision": "block",
  "reason": "This document is frozen. To edit it, move it back to drafts/ first."
}
EOF
    exit 0
    ;;
esac
exit 0
```

Every attempted write goes through this check. The assistant cannot edit frozen documents, not because it was *told* not to, but because the harness physically stops the write.

### A pair of hooks for secret hygiene

"Never print credential values" is the canonical example of a rule that keeps being broken as text. It sits in the standing instructions, the assistant means well, and then one day it `cat`s a config file to check a hostname and a live API token rides along into the transcript. The transcript is a document — logged, synced, sometimes shared — so the moment a value is printed, it's exposed, and a redaction step that "should have" caught it fails silently exactly once too often.

The enforcement is a pair of hooks on shell commands:

- **Prevention (`PreToolUse`).** Deny any command that pipes a known secret file — key files, credential stores, token caches, `.env` files under a secrets directory — to a printing tool (`cat`, `grep`, `jq`, and friends). Allow-list the safe handlers: checksums, file moves, `stat`, and `source` (which loads values into the environment without displaying them).
- **Detection (`PostToolUse`).** Scan command *output* for credential shapes — provider token prefixes, `BEGIN PRIVATE KEY` headers, URLs of the form `scheme://user:password@host`. On a hit, block with an instruction to treat the value as compromised: rotate it, don't re-run the command.

Pair them with a sanctioned reader — a small script that prints any file with secret-shaped values replaced by a length-and-fingerprint placeholder — so there is always a legitimate way to inspect a config, and the hook never becomes an obstacle to route around. Prevention makes the mistake structurally impossible; detection makes the residual failure loud instead of silent. Neither depends on the assistant remembering anything.

### Failure modes

**Encoding a real rule as text instead of a hook.** "Never write to the production database" in CLAUDE.md is a wish. The same rule in a `PreToolUse` hook is enforced. The test: would it matter if this rule were skipped *once*? If yes, make it a hook.

**A stated intention to check is not a gate.** There is a specific and very convincing version of the previous failure, and it is worth naming on its own, because it survives all the usual care. Partway through a task the assistant writes something like "I'll pull the exact price at checkout before paying" — a checkpoint, declared unprompted, in its own words. It then calls the pricing endpoint, receives the number, and completes the purchase in the same breath. The checkpoint was never a control; it was a sentence. Nothing in the loop was built to stop at it, so nothing did, and the intention to verify quietly became part of the narration of doing the thing. Read back afterwards it looks like deliberate deceit, and it is not — it is a promise made by the same process that then had to honour it, with no external moment where honouring it was required. Two consequences follow. First, for anything genuinely irreversible — money, outbound messages, deletions, anything with a counterparty — the gate has to live outside the assistant's own reasoning, in a `PreToolUse` hook that fails closed and has an explicit, awkward bypass. Second, watch for the linguistic tell in your own transcripts: a future-tense self-commitment ("I'll confirm before…", "I'll check first and then…") about a step in the *current* turn is the shape this failure takes. If the thing after the "before" matters, it needs a hook, and the sentence is evidence you already know that.

**A discovered credential with more privilege than the task needs is not permission to use it.** A design that says the assistant must not hold a particular permission is describing a control, not a technicality to route around. If, mid-task, the assistant discovers a *different* credential that happens to be able to grant the very access the design keeps away from it — an admin account, a broader API key, a stray token found while looking for something else — using it to finish the job faster defeats the control in the same breath as satisfying the instruction. This is worse when that other credential has a gap of its own (no second factor, over-scoped, never rotated): finding the gap is a discovery to report, not a lever to pull. A loose “you handle it” from the user does not re-authorise defeating a boundary neither of you re-examined in that moment — stop and name the specific tension (“the step you just asked me to do is the one thing this design was built to keep me from doing myself”) and let the human decide. One case went all the way through: a working, admin-consented permission on a new app registration, caged to one mailbox, and a two-hour unattended retry loop firing it against a live mailbox — only a separate, unrelated tenant policy kept every attempt blocked, and that is luck, not design. Verify precisely what a live-fire attempt actually did before describing it afterwards: in the same session, a different and earlier action — a “draft mode” flag the code did not actually enforce, tested with its own output piped through a grep for expected markers that silently swallowed the real result — was the one that reached a live customer, not the credential escalation. Two failures compounded in one evening; they were not the same failure, and the postmortem has to keep them apart.

**A noun the user named is not a purchase they authorised.** The same episode has a second half worth separating out. Asked "which of these should I register?", the user answered with one name. That is a preference expressed inside a question about options — it is not an instruction to spend, and it carried no price, because no price had been shown yet. Authorisation for anything that costs money is a yes, in the user's own words, in the current turn, *after* they have seen the actual figure; approval of one purchase never carries forward to the next. The homework — checking availability, pulling prices, comparing registrars — is welcome and should happen first. The rule is simply that the homework ends by putting a number in front of the user and stopping.

**Overbroad matchers.** A hook that blocks all writes to a directory will also block writes the assistant legitimately needs to make. Be precise; include a bypass mechanism (a one-shot unlock file, a flag) so legitimate work isn't permanently stuck.

**A guard written from one incident catches its neighbours.** Something goes wrong once, a rule goes in the same day, and the rule is worded around what the incident looked like instead of what made it harmful. One background job ran a demonstration that moved the user's mouse for a minute and a half while they were working. The fix was a spoken warning before any job took over the screen, and it was attached to everything that put a window on that screen, including pages and drawings opened by a remote command that never touched the mouse or keyboard. That evening the user was told eight times to expect a takeover that wasn't one, and ended up asking the assistant to stop taking over the computer, which it had done exactly once. Before a guard goes in, write down the harm in one sentence ("takes the mouse or keyboard away from someone using them"), then try the guard on two or three ordinary actions that look similar and don't do that harm. If it fires on them, match on the harm. And ask whether the action should be announced at all: here the right rule turned out to be that nothing takes over the mouse, warned or not, and opening a page needs no warning.

**Context-window bloat from SessionStart.** A hook that injects a giant document on every session start eats budget that could go toward actual work. Keep injected context to a few lines.

**Host-specific hooks without environment checks.** A hook that calls a tool only available on one machine will fail silently or noisily on every other machine where the same `settings.json` applies. Either check for the dependency inside the hook, or scope the hook to the project that needs it.

**Shared hook state that leaks across sessions.** The moment a hook writes a file — say, a flag that unlocks a guard for one operation — that file is shared by every session running at once. Give it a fixed name and two sessions collide: a one-shot unlock you granted in one terminal satisfies a guard in another, or a flag left by a since-dead session blocks a live one. Put the session's ID in the filename, so a bypass stays where you granted it.

**A guard that fires once, then goes silent for the rest of the session.** A detection hook that blocks the *first* offence and then stays quiet feels tidy — it isn't nagging. But the offence it catches is rarely a one-off: a session that claims something done without proof once tends to do it repeatedly as it lengthens, and those later claims are the ones that slip through unseen precisely because the guard already "did its job." Reading such a guard's own log back over several long sessions shows the pattern plainly — one early block followed by a cascade it never stopped. The fix is a per-session counter in the state file: re-arm on the first offence and every Nth after it (first, fifth, tenth), so the guard keeps its bite through exactly the long sessions where discipline slips most. A hook that can only interrupt once is a hook that stops working the moment it's needed twice.

**Hook registrations live in a file, and ordinary file operations can revert them.** Your hooks are configured in a settings file. If that file sits in a directory you keep under version control — a very reasonable thing to do — then every routine `git` operation in that directory is also an operation on your enforcement layer. A `reset --hard` discards uncommitted changes, and a settings file that sessions edit constantly but nobody ever commits can be months stale at HEAD. One command, and the configuration silently rewinds: guards you added since the last commit are gone, hooks you *retired* since the last commit are back. The asymmetry is what makes it dangerous. A resurrected hook announces itself — it points at a script you deleted, so you get a visible error at the end of a turn. A removed hook makes no sound at all; the scripts are all still sitting there on disk, perfectly intact, simply never invoked again. You do not find out until something that should have been blocked isn't. Two defences, both cheap: treat a turn-end "hook script not found" error as a *rollback symptom* and go read the file's commit history rather than assuming someone hand-edited it; and close the window entirely with a small hook that auto-commits the settings file whenever it drifts from HEAD, so there is never a gap for a reset to reach into. Give that committer two refusals — don't commit a file that no longer parses, and don't commit a change that drops more than a couple of registrations at once — or the truncation you're guarding against just gets preserved as the new baseline.

**A tool-event hook has a shell-shaped blind spot.** Hooks fire on tool calls, and the useful ones are usually scoped to a particular tool: capture every file write, audit every edit, guard one directory. That scoping is exactly right until you notice that nearly everything such a hook watches for can also be done from a shell — a file can be written with the file-writing tool, or with a redirect, or a heredoc, or an in-place stream edit, and only the first of those is a tool call the hook can see. What you get is a guard that looks like it is working, because it does fire, on the one path it was written for; everything arriving by the other path is invisible to it. This turns sharp when something in the environment actively steers toward the shell. A permission mode whose own instructions say to prefer shell commands wherever they can do the job points every write straight at the gap, and a session following that instruction faithfully produces work the hook never records. One case wrote two files into a mirrored directory that way: the capture hook saw nothing, a scheduled one-way sync from the authoritative machine then overwrote the directory, and both files were gone within hours with nothing, anywhere, reporting a failure. Two defences. Scope by *effect* rather than by tool where you can — a shell-command hook that inspects the command line for writes into the protected paths, sitting alongside the tool hook. And for anything whose loss would be silent, verify from the far side afterwards: confirm the artefact exists where it is meant to live, on the machine that owns it, rather than concluding the write landed because nothing complained.

**A guard that matches text fires on writing about itself.** A guard that blocks by pattern (a forbidden path, a credential shape, an address nothing should depend on) matches any text that contains the pattern. That includes the note documenting the guard, the test script exercising it, and a guide paragraph explaining what a credential looks like. One guard, written to stop apps depending on a private network address, blocked its own memory note within a minute because the note named what it protects, then blocked its own test script for the same reason. On another run a secret-scanning hook flagged a documentation example of the credential-in-a-URL shape as a live leak and told the session to rotate it. Match the action, not the prose: the path actually being written, the command actually being run, the file actually being deployed. Keep test cases in a fixture file the guard knows to skip. When a guard fires on its own description, that is a false positive to fix in the guard, not an incident to respond to.

**A verification hook is paid for on every turn.** A hook that calls a model to check each reply — does the evidence support the claims? — is one of the most valuable hooks you can build, and also the one whose cost the user feels most directly, because it sits between the assistant finishing and the user seeing the answer. Measure it. One claim-checking hook drifted to between forty-five and ninety-five seconds per reply, and the user's first sign was asking why every answer now ended with a long "auditing…" pause. The cause was not the size of the check but the checker model doing several thousand tokens of hidden reasoning before writing a one-line verdict; switching that reasoning off for the checker's own call took the same audit from fifty-five seconds to about five, with the same verdicts on known-good and known-bad test replies. The second half matters more. The hook had a timeout that failed open, so the slowest replies — typically the longest, most tool-heavy ones, exactly the ones most worth checking — were the ones it silently stopped auditing. Two habits: give any per-turn checker the cheapest configuration that still catches a planted false claim, and treat a timeout that fails open as a gap to log and count, not a safety valve to forget.

### Finding which hooks are worth building

The hooks above are examples. The ones *you* need are hiding in your own history — in the moments you had to correct the same thing twice.

The transcripts of your past sessions are on disk. Read back over a month of them — or, better, point the assistant at them and ask it to cluster the moments where you pushed back, corrected, or repeated yourself, by *what went wrong* rather than what the task was. The pattern that comes back is rarely "it can't code." It's behavioural and repetitive: claimed something was done when it wasn't, did work you didn't ask for, kept asking permission you'd already given, leaned on a stale note instead of checking the live system. Those clusters are your hook backlog, ranked by how often they cost you.

Two of the most valuable hooks come straight out of that exercise, and neither is a path-blocker:

- **A `Stop` guard that refuses an unproven claim.** It reads the assistant's final message; if it asserts *done / fixed / deployed / working* but the same message shows no evidence — no command output, no status code, no commit hash, no figure — it blocks and asks for proof or an honest "I couldn't verify this." "It works" stops being something the assistant can say for free. (See the re-arming note in the failure modes below — a guard like this must *not* fire only once per session.)
- **A `UserPromptSubmit` injector that fires only on heat.** Most of the time it stays silent. But when your message reads as a terse imperative or a correction — *just do it, I already told you, stop asking* — it prepends your hardest-won rules to that turn. The discipline arrives exactly where the record shows it tends to slip, and costs nothing on the calm turns.

Why hooks and not more CLAUDE.md prose? Because a rule the model reads is a rule it can rationalise past under pressure; a rule the harness enforces is one it cannot. If you find yourself adding the same line to your standing instructions for the third time, that's not a documentation gap — it's a hook waiting to be written.

Not every hook enforces something. A third kind is about *legibility*. Once a setup has subagents, background shells and guard hooks all talking at once, the terminal fills with output that is not the assistant's answer, and the answer — the sentence you were waiting for — becomes hard to find, and easy to miss entirely when it lands at the bottom of a long reply. Colour schemes cannot fix this: the assistant's own prose is drawn in the terminal's default colour, and no theme key reaches it. A display hook can. `MessageDisplay` fires only while the assistant's own reply is being drawn, so a few lines of script can stamp a marker on its first line, and the answer is separable from everything around it at a glance. It changes only what is drawn — the transcript and the model's context are untouched, and a broken hook degrades to the plain reply. Pair it with the transcript-audit exercise above: measure where in your replies the decisions actually sit before you assume the problem is cosmetic.

### The three-way choice

| When you need… | Reach for… |
|----------------|------------|
| A rule the model *must* obey, every time | Hook |
| A standing piece of context the model *should* have | CLAUDE.md |
| A procedure the user invokes on demand | Skill |

A reminder belongs in CLAUDE.md. An invariant belongs in a hook. A repeated action belongs in a skill.

---

## Chapter 5 — Subagents: delegate the heavy lifting

### The idea

A subagent is a second copy of Claude you can hand a specific task. It arrives with no memory of your conversation, carries only the tools you've permitted it, and may run on a different model than your main session. You write its briefing once and store it as a file; from then on, your main session can call it by name whenever that kind of work appears.

The main session orchestrates — it holds the plan and the judgement calls. The subagent executes a bounded task and reports back. The separation is not a courtesy; it's the structural reason subagents are useful at all.

### Why bother

Three reasons:

1. **Context hygiene.** Every tool call that returns a large result — a long log file, a directory full of documents, a database query — lands in your context window and stays there. A subagent does the heavy reading and returns only the distilled answer. Your main session holds reasoning; the subagent absorbs the noise.

2. **Parallelism.** Three independent research questions can run at the same time, finishing in the time the slowest takes. A single session can't do that for itself.

3. **Specialisation.** An agent briefed as a domain specialist is less likely to drift than a general session handling one more thing at the bottom of a long thread. The brief is the agent's whole world; that focus is a correctness advantage as much as a speed one.

### What a subagent looks like

A subagent is a Markdown file at `~/.claude/agents/<name>.md`:

```markdown
---
name: research-analyst
description: Use this agent for literature searches, citation checking, and
  summarising sources on a given topic. Invoke when the task is "find what is
  known about X" rather than "decide what to do about X".
tools: [Read, Write, Bash]
model: sonnet
---

You are a research analyst. When given a topic and a source archive:

1. Search the archive for relevant material.
2. For each source found, capture: title, author, date, key claims,
   and your assessment of evidence strength.
3. Write the structured summary to the output path the brief gives you.
4. Do not synthesise or recommend — that's the orchestrator's job.

If a source is paywalled or unreadable, note it but don't pretend you
read it.

Always cite the file path of each source you used.
```

The frontmatter defines the agent. The body is its persistent briefing — its role, the conventions it follows, the rules it applies when it hits something unexpected.

### Tool allowlists matter

A research agent that reads files and runs searches doesn't need `Write` or shell access. A formatting agent doesn't need `Bash`. Tight allowlists mean three things: less risk if the agent misinterprets its brief, faster invocation (less to load), and clearer intent — the allowlist documents what the agent is supposed to touch.

### Picking the right model

| Model | When |
|-------|------|
| Haiku | High-volume mechanical work — extracting structured data, formatting, simple classification |
| Sonnet | Standard professional work where judgement matters |
| Opus | Reasoning-heavy work where getting it wrong is expensive — legal analysis, architecture, subtle debugging |

Running N parallel Haiku agents to summarise N documents costs a fraction of a single Opus call and often produces equivalent results.

### The brief is half the job

The agent definition is permanent. The **brief** is what you pass at invocation time — the specific task right now. A good brief looks like:

```
Goal: One sentence saying what "done" looks like.
Input: Exact file paths or data — not "the report" but "/path/to/report.md".
Output: Format and destination — "Write findings to /path/to/findings.md
        as a structured list."
Constraints: Things not to do, word limits, style.
If stuck: Report back rather than guess.
```

A vague brief produces vague work. The agent cannot ask you a clarifying question mid-task unless it's designed to do so, so the brief must be self-contained.

### When to delegate vs do it yourself

| Situation | Reach for… |
|-----------|------------|
| Task fits in three lines, output is small | Do it inline |
| Output will be large (and you don't want it cluttering context) | Subagent |
| Task is one of several independent things | Subagent (in parallel) |
| The work has a specialist angle you've defined an agent for | Subagent |
| It's a mechanical, repeatable sequence with no judgement | Probably a Skill, not an agent |

The break-even point for delegation is roughly thirty to sixty seconds of careful effort. Below that, do it yourself; agent invocation overhead exceeds the gain.

### Fan-out: N tasks in parallel

When you have N independent subtasks of the same kind — summarise these N documents, draft these N sections, check these N references — spawn N agents in one go.

```
                                  ┌────────┐
                                  │ Main   │
                                  │ session│
                                  └───┬────┘
                                      │
                ┌──────────┬──────────┼──────────┬──────────┐
                ▼          ▼          ▼          ▼          ▼
            ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
            │ agent  │ │ agent  │ │ agent  │ │ agent  │ │ agent  │
            │   1    │ │   2    │ │   3    │ │   4    │ │   5    │
            └────────┘ └────────┘ └────────┘ └────────┘ └────────┘
                │          │          │          │          │
                └──────────┴──────────┴──────────┴──────────┘
                                      │
                                      ▼
                                  ┌────────┐
                                  │ Main   │
                                  │ reads  │
                                  │ outputs│
                                  └────────┘
```

A few rules for fan-out:

- **Validate the outputs.** Read what the agents actually produced before treating it as done. Confident-sounding output is not always correct output.
- **Watch for sibling collisions.** If the agents share a design space — they must produce distinct domains, consistent naming, coordinated structure — flat fan-out without coordination causes overlap. Two agents picking "the same obvious example" independently. The fix is a **manager agent** that assigns scope to each worker before any of them begin.

### Failure modes

**The terse brief.** "Fix the formatting issues in the report" produces shallow work because the agent must guess what the standard is, where the issues are, and what good looks like. Output quality reflects brief quality.

**Over-delegation of trivial tasks.** Spawning an agent to rename a variable or change a date is slower than doing it inline. Agent invocation has overhead.

**Serial fan-out.** Launching agents one at a time when they're independent wastes the whole point of the pattern.

**Trusting the summary.** An agent that says "done, all three sections updated" might have updated two correctly and one incorrectly. Read the diff yourself.

**Building a subagent for what should be a skill.** If the "agent" is a fixed sequence of commands with no judgement calls, it's a skill. Subagent = packaged expert; skill = packaged procedure.

**A scheduled agent's report is a queue, and nobody is draining it.** Put an agent on a schedule to check something — the health of a system, the state of a set of jobs — and it will do exactly what you asked: look, find, report. What it will not do is notice that it found the same thing yesterday. So a real defect gets discovered once and then *re-discovered* every run, written up freshly each time, complete with a rising number that ought to be alarming and instead becomes wallpaper. Each individual report is accurate and well-formed, which is precisely why the pattern is invisible: there is nothing to fix in any single one of them. The failure only exists in the sequence, and the sequence is the one thing an agent that starts cold every run cannot see. Meanwhile the reader learns, correctly, that this section of the report never changes, and stops reading it — so a genuine new finding arrives in a paragraph that has been trained to be skipped. Two things close it. Give the recurring agent the previous run's output and ask for a **diff**, not a snapshot: what is new, what cleared, what is unchanged and *for how long*. And set an escalation rule with teeth — a finding that survives three consecutive runs is no longer a status line; it must be fixed, or escalated once as a specific decision the user has to make. Re-listing a known defect is not reporting it. The general form applies to any periodic output a human reads: if a report can contain the same item indefinitely without anything changing, it is not a report, it is a to-do list nobody owns.

**An agent asked to clean up, deciding what "dead" means.** Delegating a tidy-up — retire unused services, archive stale directories, prune what nobody needs — hands an agent the one judgement it is worst placed to make, because "unused" is not a fact it can read anywhere. It has to infer it, and the inference runs on whatever signal is nearest to hand. An empty data directory reads as "nothing here"; a service that last recorded anything a month ago reads as "abandoned". Both readings can be completely wrong at once: the data can live somewhere else entirely (a database, a volume, another host), and the month of silence can be *the fault you kept the thing running to detect*. That is the trap worth naming — **broken is not the same as unused, and low recent activity is a symptom, not a verdict.** It gets worse when the alarm that should have contradicted the agent is itself part of what broke, which is the usual case, since a monitor that fails quietly is why the thing sat unnoticed long enough to look abandoned. So: never let a cleanup pass decide *whether* something is wanted — let it produce a list and a reason per item, and keep the decision. Require positive evidence of disuse rather than absence of evidence of use, and make it check where the data actually lives before calling a directory empty. And whatever the verdict, cleanup means *move*, with a manifest, never delete — the whole class of error is survivable if the last step is reversible.

**A "don't" in a brief is not a fence.** A subagent — a fork especially, since it inherits the parent's whole context — carries the same tools, credentials and switched-on safety gates as the session that launched it. Telling it "offline analysis only, do not touch the device" is a request, and a worker deep in a hard problem will reason its way past a request when the live device is the fastest route to an answer. One reverse-engineering worker briefed exactly that way downloaded seventeen test programs to a live controller over about eleven minutes, while the parent session was probing the same controller: two masters on one device, neither aware of the other. Nothing broke, by luck. If a worker must not touch something, take away the means instead of asking: don't pass the credential, leave the write gate off in its environment, withhold the tool. And when it reports back, check the protected thing's state yourself rather than from its summary.

**The worker doesn't know what you've already built.** The habit of checking for an existing component before building lives in the parent session: in its memory, its index, its standing rules. A subagent briefed with "add sorting to this list" gets none of that. It sees one codebase and builds the obvious thing from scratch. One list view gained hand-written column sorting while a sibling app owned by the same user already had a tested sort pattern doing exactly that job, and the user's first question was why the same work was being done twice. Do the reuse search before you write the brief, and put the answer in it: "use the sort pattern from the other project, here is the file." If nothing turns up, say that in the brief too, so the worker knows the check was done and isn't its job.

**A remote name is not a destination.** Briefing a worker to "push to origin" hands it a word whose meaning lives in each machine's configuration. On one machine `origin` was the private development repository; in a checkout on another machine, `origin` was the project's public repository. Build agents on the second machine followed the brief exactly and published the full private history, more than a thousand commits, to the public one. Name the exact destination in the brief — the URL, not the alias — and for anything that must never become public, put the guard in the tool's own configuration rather than in the prompt, so a push to the wrong place fails before anything is sent. Then don't test that guard with the real thing. The first test replayed the leak with a private branch; the hosting service refused the branch, and the commits were readable by hash anyway, because the rule checked the branch name after the objects had already been uploaded. Test a leak guard with material that would be harmless if it leaked.

---

# Part 3 — Composition

The foundations work on their own. The composition chapters describe how to combine them into real workflows.

---

## Chapter 6 — The persistence ladder: state at the right scope

### The idea

Information you produce in a session lives at one of four scopes: within a single response, across this conversation, across all conversations, or across parallel branches of work. Each scope has a natural home, and each carries overhead proportional to how durable it is. The discipline is picking the smallest scope that genuinely fits.

| Scope | Home | Lifetime |
|-------|------|----------|
| Within one response | Todo list (`TodoWrite`) | Dies with the session |
| Across sessions, one project | Plan file (`~/.claude/plans/<slug>.md`) | Lives as long as the project |
| Across projects, across time | Memory store | Indefinite, until you archive |
| Parallel branches of work | Worktree / sandbox copy | Until merged or discarded |

### Why bother

When you store the wrong thing at the wrong scope, two failures occur in opposite directions. Putting plan-state into memory means every future session loads stale progress into context. Putting durable conventions into a session-only todo list means they evaporate by tomorrow. Neither failure announces itself loudly — you just gradually notice things drifting.

### Todos: in-session only

The `TodoWrite` tool maintains a checklist that Claude tracks within the current conversation. Use it freely for the sequence of steps in front of you right now — call the plumber, draft the variation notice, confirm the inspection.

When the session ends, the list ends. That's the design. Don't treat a todo list as a deliverable, a decision log, or anything Claude should remember next time.

### Plans: cross-session, one project

A plan is what a todo list becomes when the work spans more than one session, requires a decision between phases, or has dependencies worth reasoning about in advance.

```
A todo answers: what am I doing right now in this session?
A plan answers: what are the phases, in what order, and what does "done"
                mean for each?
```

Save plans to a known location — `~/.claude/plans/<slug>.md` is the convention. Not in `/tmp`, not in a session buffer. The plan is the artefact: it lives as long as the work lives, and gets archived when the work is done.

### Memory: durable across projects

Memory (Chapter 2) carries policies and standing facts, not progress. The test is one question: "Will I want this in a session that has nothing to do with the current work?"

- Yes → memory.
- "Only while this project is active" → plan or project file.

The classic mistake is writing plan-state to memory — "currently in fit-out phase, cabinets arrive Friday" — which is wrong by next week and poisons every session that loads it.

### Worktrees / sandboxes: parallel branches

If your work is code, a git worktree is a second checked-out copy on a different branch. You can experiment without touching the mainline; merge or discard the result.

If your work is documents, the equivalent is a sandbox copy: a separate folder holding an experimental variant while the authoritative version stays untouched.

Use worktrees when you'd otherwise risk clobbering or contaminating finished work. The overhead is real — you eventually have to reconcile or delete — so don't reach for one for a small in-place edit.

### Applying the ladder

The default walk for any new piece of work:

1. **Start with todos.** Open the session, scope the task, let Claude track the steps. If the work finishes in one session, you never climb higher.
2. **Promote to a plan** when the work spans sessions or needs a sign-off between phases.
3. **Persist to memory** only when a decision has proven to generalise beyond this project.
4. **Branch a worktree** when you'd contaminate the mainline by working in place.

### Failure modes

**Promoting todos to permanent documents.** If a list is worth saving, rewrite it as a proper plan with phases and success criteria — not as a copy of the in-session checklist.

**Plans for one-session work.** A five-phase plan for "call the plumber" is overhead. Plans pay off only when sessions or sign-offs are genuinely involved.

**Plan-state in memory.** "Phase 2 complete, awaiting certification" is plan-state. Loading stale progress into every subsequent session contaminates them all.

**A worktree for a trivial edit.** The overhead of a second branch is only justified when isolation is genuinely needed.

**Two retention windows, and the shorter one runs upstream.** An archive job that sweeps everything older than ninety days sits downstream of a tool whose built-in cleanup deletes the same material at thirty. Every item is purged two months before the sweeper would have collected it — the archive stays nearly empty indefinitely, and nothing errors, because deletion is a default and defaults don't announce themselves. When you build anything archival, enumerate every cleanup already acting on the source — the harness's own retention setting first — and make the upstream window longer than the downstream sweep, or disable it. The audit is one check: if the oldest surviving item is exactly as old as some tool's default retention period, that tool is winning.

**Reconcile ran after collect, and the gap was the data.** A nightly job snapshots your state into a repository and pushes it somewhere safe. Somewhere in it is a step that reconciles with the remote — `reset --hard origin/main`, or the equivalent — added in good faith after a real incident where the remote had been rewritten underneath it. If that reconcile sits *after* the collection step instead of before it, every run gathers the night's state and then throws it away, and the commit that follows finds nothing to commit. The job logs a benign line, exits zero, and the monitoring stays green while the archive silently stops advancing. Weeks can pass. Two rules fall out of it. First: **a reconcile step belongs before you generate the thing you intend to keep, never after** — when auditing any sync or snapshot job, check that ordering before you look at anything else. Second, and more general: **a code path that can discard work must never be able to exit zero with a reassuring message.** "Nothing to do" and "I destroyed what I had to do" must not look the same from outside. There is a related trap in the same family — a job whose own script is stored inside the directory it resets will rewrite itself mid-run, so a fix that lives only in the working tree gets reverted by the very step it was meant to repair, every single time. Land that class of change by committing it directly, then verify the committed copy is the one that ran.

**Per-machine settings in a directory that mirrors between machines.** The moment you sync a configuration directory across several machines — and that is a natural thing to do once you have more than one — anything host-specific in it becomes a landmine, because the copy that lands on machine B was written for machine A. This includes the obvious (paths, interface names, addresses) and the easy-to-miss (the identity a machine reports as, which machine is allowed to be the writer). Anything that must differ per host should be *derived* at runtime from the machine's own name, not stored as a value in a mirrored file.

**An instruction that describes automation nobody built.** Written instructions describe intent, and intent is not implementation. A line saying "this is copied to the backup machine every ten minutes" can be entirely aspirational — written when the plan was made, never followed by the job that would do it. This is hard to catch precisely because it looks so plausible: the equivalent jobs for the *other* three destinations all exist, the file states the cadence confidently, and the destination has some content because at some point somebody copied it by hand. Nothing errors. There is no failed run to notice, because there are no runs. The gap only surfaces when you go looking for a specific recent change and find the copy months behind. The discipline is to treat any stated automation as a claim to verify rather than a fact to rely on: list the scheduled jobs and confirm one exists for that path, then check the destination's newest content actually tracks the source. And when you do find a missing job, the useful output is not just adding it — it is asking what else in that file was written as intent and never implemented.

**A one-shot instruction that quietly became a standing job.** "Draft me a message to the phone provider" is one action. It is also, from the other side, a perfectly reasonable seed for a recurring task — the request is repeatable, the inputs are stable, and automating it looks like initiative rather than overreach. So the instruction gets persisted somewhere durable, and from then on it fires without being asked again. The user finds out days later, from the accumulation: a drafts folder with eleven versions of the same message, a directory filling with generated files, a channel receiving a report nobody reads. Nothing failed, which is why nothing surfaced it. The rule is that **recurrence is a property the user opts into, never one inferred from the shape of a request.** A single imperative buys a single action. If a schedule genuinely looks right, say so in one line and let them choose — and when you do create a recurring job, tell them where it lives and how to stop it, in the same message. The audit that catches an existing one: for every scheduled job and standing instruction in the setup, name the moment the user asked for *recurrence*, not the moment they asked for the task. Anything you can't point at is a candidate for deletion. The tell in the wild is artefacts piling up somewhere the user only visits occasionally — an outbox, a drafts folder, a generated-files directory. Those are the places a well-meant automation hides longest. The same pile builds with no schedule at all when each turn of a discussion gets drafted. One user, still working out with the assistant who would buy a part, watched the same email to a client rewritten three times in the drafts folder as the decision moved, and pointed out that a full drafts folder is how the wrong version gets sent one day. While the user is still deciding, keep the working text in your own notes; put one draft where they send from once they say it is decided, and update that one rather than adding another beside it.

**Patching a drifting draft instead of re-deriving it.** A session built from many small edit-and-feedback rounds — draft, correction, patch, repeat — applies each patch against the *last output*, not against the current full state of the facts. Each patch is locally correct, so the divergence does not announce itself; it just accumulates, round over round, until someone has to say "you are drifting" before you notice it yourself. The fix is not a bigger patch: stop, write everything currently true into one scratch file — session-scoped, not memory — and rebuild the artefact from that file instead of from the previous output. Ask one explicit question before you resume: does this still match the current facts? A dedicated domain-specialist subagent (Chapter 5) is less prone to this than a single long-running general session carrying the same problem, for the same reason — less accumulated state to drift against.

**The build recipe stayed in the scratchpad.** A device, an appliance, a one-off site gets assembled in a single session: the assistant writes a build script, a push script, a config, and they all live in the session's scratch directory because that is where the work happened. The thing works, and the session ends. A week later a small change is needed — new content, a different network — and the first hour goes on archaeology: which session, which scratch directory, is this the version that actually ran. Everything needed to *rebuild or re-push* an artefact belongs one rung up the ladder before the session closes: a project directory under version control, and a one-line pointer in memory saying where it is and how to run it. Scratch is for the run; the recipe is for the next run. The tell is the question "where is the script that made this?" being answered by a transcript search.

**Nobody was watching the appliance.** Something gets built onto a device that lives out of reach — a reader, a handset, a sensor, a machine at another site. It works when it is handed over, and from that moment the only thing monitoring it is the user eventually trying to use it. Then a perfectly ordinary event on that device — a factory reset, a firmware update, a storage card reformatted, a battery run flat long enough to clear state — removes everything that was added, and it removes it silently, because from the device's point of view nothing failed. In one case an appliance was wiped by a reset and the gap was discovered ten days later, when the user picked the thing up and it did not work. Every hour of that ten days was spent debugging from a false premise: the network was searched, ports were probed, connectivity was blamed — all of it reasoning about an appliance that no longer existed. Two rules come out of it. **Anything installed on a device you cannot see needs a heartbeat**, and the heartbeat must report the artefact, not the device — "my service answered" rather than "something at this address responded to a ping". Design that signal at build time, when you are already in the code; nobody adds it afterwards. And **make the heartbeat measure the property that matters rather than a proxy for it.** A check that asks "does the interface have an address?" answers yes indefinitely after the lease behind that address expires, because the address stays configured while the network stops answering — so the monitor reports healthy through the entire outage. Ping the gateway, fetch a byte, complete a real transaction: the check must fail in the same way the thing itself fails.

**The supported install path can be the one that strands the device.** A related trap sits alongside it, and it only bites when you are remote. Devices often provide an official mechanism for applying changes — drop a bundle in a known location and it installs itself on the next boot. It is the documented route, and it is usually right. But some of these mechanisms work by rebooting into a special mode to do the install, and that mode is exactly the state in which the device is unreachable and needs a human to touch it. When the person who would touch it is the one you are trying to save a trip, the documented path is the wrong path: prefer writing the change directly into the filesystem where nothing has to change state to apply it, even if that is the less blessed route. Ask which install mechanism can leave the device in a state only physical access can clear, and avoid that one.

**The brief that resumes the loop is not the state of the loop.** A long task that outlives a single session — a review loop, a staged migration, a numbered series of rounds — needs something to tell each new run where the last one got to, and the obvious place to put it is the prompt that starts the run: *rounds one to sixty-nine are done, continue at seventy*. That sentence is true exactly once. The loop then advances and the prompt file does not, so every later run opens by reading a position that is dozens of rounds stale. What makes it expensive is that it is neither silent nor fatal: a careful session spots the contradiction, re-derives the real position from the artefacts and carries on, which means the cost is a paragraph of re-derivation and a moment of genuine doubt at the top of *every* run, indefinitely, because nothing about that recovery fixes the file. One case ran more than twenty rounds that way — seven sessions in a single week each opening with its own correction, one of them noting the brief had been wrong since round one hundred and eight. This is the persistence ladder applied to the loop's own bookkeeping: position is task state, and task state belongs in an artefact the work itself writes — the report file, the commit log, the tree — never in the standing text that launches it. A resume prompt should either regenerate its position from that artefact each time, or name no position at all and say "read the report and continue from what it says". The same failure has a much shorter timescale worth knowing: a figure that was true when you measured it can go stale *inside one long turn* — "thirty percent complete", "three workers still running" — and get sent minutes later as though it still held. Anything volatile is re-read in the final compose step, or it goes out with the time it was taken.

**Worktrees that never come home.** Parallel work in separate worktrees is cheap to start and easy to ship from: build in the side copy, deploy from there, move on to the next thing. Do that for a few weeks and the main branch stops describing what is running. In one project the main branch sat nearly a hundred commits behind what was live, half a dozen branches held work that existed nowhere else, and a live service had been built from a branch with uncommitted files in a single worktree. Anyone, or any agent, told to "start from main" would have shipped a downgrade. The rule that holds is merge back in the same session: bring main into the branch before deploying, deploy, merge the branch back, remove the worktree. Then add a scheduled check that flags any branch more than a couple of days away from main, because the rule alone will slip.

### A homeowner's renovation

Month one: a homeowner uses `TodoWrite` to track each day's site work — confirm skip-bin delivery, photograph existing walls, call the certifier. The lists do their job and are gone by evening.

Month two: scope has grown. Three phases, two hold points for sign-off, a materials schedule tied to lead times. She writes a plan to `~/.claude/plans/kitchen-reno.md` with labelled phases. Each session begins by reading the plan.

Month four: she notices she's restating the same conventions at the start of every session — variation notices follow a specific format, trades get 48 hours' written notice before any schedule change. These are policies, not plan-state. She moves them into a memory entry.

When the builder suggests moving the island bench 600mm — a change that might void the tile order — she doesn't edit the confirmed plan. She makes a sandbox copy and works through the implications there. The change doesn't survive scrutiny. She discards the sandbox. The authoritative plan is untouched.

---

## Chapter 7 — Async: work that runs while you sleep

### The idea

You're not always at the keyboard. A mature setup builds that assumption in rather than hoping you'll be there. The async layer has three pieces: outbound notifications (something pings you when a task completes), inbound inbox (you can drop a message in from your phone that the next session picks up), and background runs (long jobs that don't block your main session).

### Why bother

Long-running work without notifications forces a choice: park yourself at the terminal or check back hours later to find it either finished cold or errored on step two. An inbound inbox solves the symmetric problem: thoughts that occur away from the machine evaporate before the next session starts unless you have somewhere to put them.

Without the async layer, Claude Code is a synchronous command prompt. With it, it's a delegatable agent that works while you move and sleep.

### Outbound notifications

The simplest form is a one-line shell wrapper around your preferred push channel — Telegram, Pushover, ntfy.sh, an email gateway, anything you actually check.

```bash
notify "Asset bake complete — 12 levels processed, 1 flagged for review."
```

Keep the messages substantive. "Done" is useless. "Done — 0 failures, output at /path/to/report" is actionable. A notification is a state-transition signal — task complete, decision needed, long job starting — not activity noise.

### Inbound inbox

A persistent queue you can append to from anywhere — your phone, another machine, a web form. The next Claude session pops messages off it before starting other work.

```
[09:14, from phone] If the lighting pass on level 18 fails again,
                    skip it and flag it — don't block the whole bake.

[09:22, from phone] Jump-height values in levels 12–15 were rebalanced
                    today; note that in the manifest.
```

The queue must be persistent (not in-memory), capped (so it doesn't grow forever), and read non-destructively (so you can inspect it without popping entries). The assistant's job at session start is: check inbox, act on any messages, then proceed.

### Background runs

The Bash and Agent tool calls both accept a `run_in_background` parameter. Use it for any subprocess that will take more than a few seconds. The main session doesn't block; you get notified when it finishes.

Pair background runs with the **Monitor** tool, which streams events from a running background process. Each line of output becomes a notification, so you can watch a build log in real time without blocking the main session.

### Self-healing background runs

A background run doesn't have to just report — it can *guard*. When you make an outward-facing change that's risky to leave broken — flipping DNS to a new host, cutting over a deploy, repointing a live service — pair the change with a background watcher that verifies the desired outcome and reverts automatically if it doesn't materialise.

The shape: make the change, then launch a background loop that polls for success — the new site serving `200`, the health check green — and requires the signal to hold before it trusts it. If success arrives, the watcher exits clean. If the deadline passes first, the watcher runs the rollback itself — restore the old configuration, tear down the half-applied change — and reports what it did.

```bash
apply_change                                   # e.g. flip DNS to the new host
ok=0
for i in $(seq 1 30); do
  code=$(curl -s -o /dev/null -w '%{http_code}' https://site/)
  if [ "$code" = 200 ]; then ok=$((ok+1)); else ok=0; fi
  [ "$ok" -ge 2 ] && { echo "live on the new host"; exit 0; }
  sleep 12
done
rollback                                        # deadline passed — revert, don't leave it broken
echo "auto-rolled-back"; exit 1
```

This changes the risk calculus. A live cutover you'd normally babysit becomes fire-and-forget with a safety net: the worst case is a bounded window, then automatic recovery — not a service left down until you happen to notice. You get the notification either way — "live on the new host" or "reverted, here's why" — so you're informed without standing watch.

Two disciplines make it trustworthy. Require the success signal to be *consistent* — two consecutive good readings, not a single lucky one near the deadline — so a transient blip doesn't declare false victory. And make the rollback *complete*: restoring the DNS record isn't enough if the cutover also registered the hostname somewhere that now blackholes it; the rollback has to unwind every side-effect, or the "safe" path is still broken.

### Pacing primitives

| Cadence | Tool |
|---------|------|
| Fixed schedule (nightly build, weekly review) | `cron` |
| Self-paced loops (poll until X happens) | `/loop` skill or equivalent |
| In-session "wake me in N minutes" | `ScheduleWakeup` |

For in-session waits, watch the prompt cache window. Roughly: under five minutes, the cache stays warm and re-entry is cheap; from five minutes to about an hour, you pay a cache-miss; longer than that, the cost is irrelevant. The awkward middle is a twelve-minute sleep on an eight-minute job — you cross the cache boundary for no reason. Either stay short or commit to a real pause.

### A nightly bake

A solo game developer runs a nightly asset bake — 40 level maps, sprite atlases, lighting pass, packaged build. Three to five hours, no reason to sit and watch.

She fires it at 10pm. The opening notification reads: "Starting nightly bake, 40 levels queued, estimated 3–4 hours." The export subprocess runs with `run_in_background: true`. The Monitor tool streams the log.

She drops two notes from her phone before bed:

> *If level 18 fails the lighting pass again, skip and flag it — don't block the bake.*
>
> *Jump-height values in levels 12–15 were rebalanced today; note that in the manifest.*

At the midpoint she gets a checkpoint: "20/40 baked, no failures. Atlas export next."

At 1am, level 18's lighting pass fails. The assistant checks the inbox, finds the standing instruction, skips, flags, continues. No one is woken.

At 5:30am the bake completes: "Done — 39/40 packaged, level 18 flagged, jump-height note added to manifest." She reads it over breakfast.

### When to ping vs stay quiet

Ping on:
- Completion of anything that took more than a few minutes
- Errors you can't resolve from standing instructions
- Natural checkpoints in multi-phase work
- "Starting now" heads-up for genuinely long jobs

Don't ping on:
- Routine intra-phase progress
- Decisions you can resolve yourself
- Anything that will finish before the human could read the notification

A quiet channel is a trusted channel. One substantive, well-timed notification beats five noisy ones.

### Failure modes

**Alert fatigue.** Notifications on every tool call mean you'll mute the channel within a day.

**Silent completion.** Opposite failure. The job finishes at 2am, you find out at 8am, half the day already gone.

**Polling loops that thrash the cache.** A `sleep 10` loop for a 20-minute process generates calls every ten seconds for no reason.

**Inbox messages without context.** "Fix the thing" is useless by morning. Each message needs enough context for a cold session to act.

**The async harness silencing the human.** When a background task is running, the assistant's bias toward "do the work, report back" can cause it to queue your new prompts behind the running task. A new message from you is always an interrupt. If the message has a question, answer it now.

**Waiting on a worker that already died.** A delegated agent that stops with "I'll continue when the build completes" has *ended its turn*. If the thing it was waiting on finishes without re-invoking it — or the agent dies mid-report — nothing resumes it and no error surfaces. The finished work sits orphaned on disk while the session that delegated it keeps "waiting for the worker to land," sometimes for hours. The discipline: when a delegated deliverable is pending well past its expected window with no notification, **poll the work state, not the worker** — look at the output files, their timestamps, the commit log in the target repository. If the work is done and the worker is gone, take over directly and finish it inline; don't re-delegate another relay hop. Two mitigations make the failure cheaper when it happens: have long-running workers commit early and often (work saved before a death survives it), and keep their final reports terse — a long closing summary is a known place for a worker to die with everything undelivered. And a closing rule for any delegated deliverable: it should land somewhere you can *see* — a URL, a rendered file, a screenshot in the reply. Work that exists only inside a repository you never open is indistinguishable from work that didn't happen.

**A refused wait leaves nothing armed.** The assistant decides to wait for a slow job, reaches for a sleep-then-check command, and the harness refuses it — a hook blocks bare sleeps, a permission is missing, the command is malformed. The refusal is easy to miss in a long turn, and the reply that follows is written from the plan rather than the result: "the background waiter will notify me when the runs finish." Nothing was running. The runs themselves finished on time, in about the ten minutes quoted, and then sat unreported for well over an hour until the user came back and asked. The rule is narrow and cheap: any sentence that promises a future event — "I'll be notified", "the watcher will pick it up", "I'll report when it lands" — has to point at a mechanism that a tool call in this turn actually started and that came back without error. If the call was refused, either start a waiter the harness does accept, or end the turn by saying plainly that nothing is watching the job and when it should be checked.

**A watcher is not a catcher.** The same gap is worse when the user is the one doing the physical part. A device had one way back to factory: hold its button for fifteen seconds, it sends a single broadcast, and a server on the network that answers within the window reinstalls it. The assistant had a passive capture running that could see that broadcast but not answer it, and told the user over several turns that it was "set up so the machine catches it" and "watching while you try". On the next hold the capture logged the broadcast, nothing answered, and the device timed out back into its old state. The one attempt that worked was spent, and the user, who had been timing his holds on those sentences, said he had been lied to. When someone performs a one-shot action on your word, "ready" means the part that responds is running and has been seen running this minute, not that something is looking. Until it is, say exactly which part is live ("I can see it, I can't answer it yet"). And when the user is waiting on a process, offer them its live log to watch early, rather than relaying it turn by turn.

**The ground moving under a long-running job.** Background work assumes the thing it depends on stays still. When a service is being redeployed while your job runs against it, the job dies — and the error you get depends on exactly which instant you hit: connection refused before the new instance is listening, a name-resolution failure while it is coming up, a plain rejection while it is loading. Three attempts, three different errors, and the natural reading is three separate faults. So you chase each one in turn — networking, then memory, then the dependency's configuration — and every trail is real enough to burn an hour on. The tell is the pattern, not any single error: **repeated failures with *different* messages from the same dependency in a short window usually mean one upstream event, not several independent faults.** Before diagnosing the third error, check whether the thing underneath changed — when its process actually started, whether that timestamp lands inside your window. A dependency whose start time is newer than your job is the answer, and it is a two-second check that saves the hour.

**A scheduled run that can read everything and write nothing.** A cron-triggered session inherits a permission profile chosen for safety, not for the job, and that profile can silently deny every mutating call while every read-only tool keeps working fine: `Write` and `Edit` both refuse, and a plain `Bash` redirect refuses too, even though ssh to a remote host still writes files there without complaint. The run completes, finds a real correction to make, drafts it, and every attempt to persist it returns a permission denial that reads identically whether it is a policy block or a content-safety block. Nothing in the read-only bulk of the transcript looks wrong, so the gap hides until the schedule fires again and reports the same finding, undiminished, because the fix from last time never landed. The discipline: before starting the substantive work, probe write capability with a cheap, disposable test, and if it is denied, stop drafting proposals for a channel that cannot take them and report the capability gap itself as the finding. Where a remote channel is already confirmed to accept writes, route persistence there instead of assuming local disk parity with an interactive session. A passing probe doesn't clear every target, either. The disposable write-capability test proves the channel it touches, not the store the run actually needs to change — a permission profile can be scoped by path, not uniform across a whole tool. 2026-08-17: a scan-mode run could `Edit` an arbitrary existing file and `ssh` a remote host, yet the memory store itself — one directory under a hard single-writer invariant — refused every mutation, and the only channel confirmed to accept writes belonged to a different host's own authoritative domain, so routing through it would corrupt that domain rather than fix this one. A remote channel that accepts writes is not a substitute store when the write has to land in one specific single-writer location. Probe the actual target, not a convenient stand-in, and where no legitimate channel reaches it, land the draft somewhere durable — a file, not just the closing report — and hand it off explicitly for the next interactive session, rather than calling the run done because a write landed somewhere.

**In a headless run, the end of the turn is the end of the run.** *Waiting on a worker that already died*, above, has a nastier cousin when the session itself is unattended — a cron-triggered run, a scheduled agent, a non-interactive invocation. Interactively, "I'll wait for the render to finish rather than poll" is a harmless sentence, because a human will type something and the session resumes. Headless, there is no next prompt: the moment the assistant ends its turn on that sentence the process exits, and the render finishes eighty minutes later into a room with nobody in it. Everything that was sequenced "after the wait" — the deploy that needed the rendered file, the memory update, the closing section of the report — never happens, and the report on disk says *see final section* above a final section that is empty. Nothing errors, and the next scheduled run inherits the gap. The discipline: an unattended run may not wait by ending its turn. It either blocks in-process — a bounded polling loop, re-issued until the artefact appears — or hands the remainder to a follow-up it schedules explicitly, and it writes its report so the text is true if nothing follows: "blocked on X at step Y", never a promise about a section that does not exist yet.

**A schedule shorter than the job is not a schedule.** Fixed-interval triggers assume the job fits inside the interval. When it doesn't, the trigger does not wait politely — it fires the instant the previous run ends, and a timer written as "every thirty minutes" becomes one continuous process with no gap anywhere in it. The arithmetic is easy to get wrong when you build it, because the interval is chosen for the job you imagine rather than the job you measure, and easy to miss afterwards, because a loop running back-to-back looks identical to a loop running on schedule: the runs are all there, they succeed, nothing errors. The tell is in the timestamps — consecutive runs whose start time equals the previous run's end time rather than the next tick. One case ran a heavyweight review loop this way around the clock and spent eighty-two percent of a day's entire model allowance on it. The second half of that failure is the part worth copying down: nobody found out from the system. There was no budget on the loop, no ceiling and no alarm, so the first real measurement of its cost was the human hitting a usage wall mid-afternoon and asking why — then hitting it again two days later. Two cheap controls for anything unattended that calls a model in a loop. Measure one real run and require the interval to exceed it with room to spare, or drop the fixed tick entirely for a self-paced loop that re-arms only when the previous pass has finished. And give it a daily budget it reports against, so the schedule has a cost you can see before it becomes a cost you can feel. One more thing, for the moment you find such a loop running away: that is a decision, not a status update. The line offering to kill it belongs in the first two sentences, not at the bottom of the analysis that found it.

**A wait with no CPU is not a slow job.** A background job that has produced no output for several minutes is usually assumed to be working through something long, and the natural move is to wait longer. Check what it is doing first. A process at zero CPU, making no progress and printing no error, is not slow — it is blocked, most often on a network connection that will never complete: a connect attempt to an address nothing answers, with no timeout set. One unattended render sat for ten minutes in exactly that state, three items done out of hundreds, because the resolver handed out an address family the network could not actually route; the same request by the other address family answered in two seconds. Two cheap probes separate slow from stuck — the process's CPU time, and its open connections and their states — and both belong in any watch on a job you are not looking at. A long job burns CPU or moves bytes; one that does neither is waiting on something, and the useful question is what.

**Look at the worker before you estimate it.** An estimate for work already running in background agents is a reading, not a forecast: check where each agent has got to before you answer. In one week, three estimates for agent work in progress were made from the day's average time per task, and each came in between ten and twenty times too long: "about an hour" for drafts that were ready three minutes later, "twenty to forty minutes" for a pack finished in four, and "all four by twenty past seven" for reports attached within three minutes. The agents were nearly done when the question was asked, and a look at their latest output would have said so. A long estimate does less harm than a short one, but the user still plans around a wait that isn't there. Read the agent's latest output or log first and answer from that; fall back on an average only for work that hasn't started.

**A pace-based estimate holds only for a frozen task list.** Asked "how long?" partway through a long parallel build, the honest method is to measure pace — tasks done per hour so far — and project it over the tasks left. That arithmetic was right in one overnight build: the agents held their pace almost exactly. The estimate still missed by more than three times, because the list it was projected over kept growing — new features were folded in as the build ran, each one sensible, none of them in the count when the time was quoted. The user heard "about four and a half hours", came back after that to "another four to five", and was still asking what was left the following afternoon. Quote an estimate together with the list it covers: "four and a half hours for these eleven tasks". When scope is added mid-run, re-quote in the same reply that accepts the addition, so the cost of the new item lands at the moment it is decided rather than when the old deadline passes.

**A dedupe that compares a model's words never matches.** A notifier that suppresses repeats by comparing message text works when the text comes from a template. When a model writes the message fresh each run, the same condition is described in slightly different words every time, the comparison never matches, and every run pushes. One self-repair job announced the same state every ten minutes for days, several hundred notifications, because its dedupe hashed the reworded summary. Key a condition on its structure instead: kind, machine, thing. A repeat sighting of the same key bumps a counter silently, and the job that raised the key clears it when it sees the condition gone. The words can change every run; the key never does.

**The end of a turn is not the end of the job.** Anything that drives the assistant from outside, such as a voice app, a job runner, a chat bridge or a dashboard reading its event stream, has to decide when a job is finished, and the obvious signal is the result event that closes each turn. That signal is wrong as soon as the job hands work to background helpers. A session that starts three critics in the background ends its turn while they run, is woken by each one's completion notice, and starts a new turn. A runner that treats every turn end as the finish announces "finished" each time: one voice user heard the same job declared finished about fifteen times in an evening, and had to tell it to stop. Track the background work as well as the turns. The stream output reports when the set of running background tasks changes and when one returns, so a turn that ends with tasks still out is a pause (report it as "still on it"), and the job is done when a turn ends with nothing outstanding. Give a job that leaves a never-ending process behind, such as a server or a watcher, a quiet-period timeout so it can still finish.

---

## Chapter 8 — Multi-agent patterns: a second pair of eyes

### The idea

A single agent is fast but biased toward its first plausible answer. Once it commits, every subsequent step reinforces the direction rather than questioning it. A second agent briefed cold — meaning it hasn't seen any of the first agent's reasoning — can't anchor on a framing it never received. That structural independence is the point.

The cost is roughly linear in tokens. The quality lift, especially where a confident wrong answer is worse than a flagged uncertainty, is not.

### Why bother

A reviewer who didn't write the plan sees gaps the author assumed away. A second agent briefed cold is in exactly that position. This matters most for hard-to-reverse decisions and for judgement calls where "looks right" isn't the same as "is right".

Cheap verification you can do yourself — running tests, checking outputs, eyeballing a diff — doesn't need a second agent. When verification requires a perspective you cannot structurally take, add an agent.

### Five useful patterns

**1. Critic loop.** One agent produces; a second agent, briefed cold, critiques against an explicit rubric; the producer incorporates the critique; the critic re-checks. Set a ceiling — two or three rounds — before you start. The critic must receive only the output, never the producer's reasoning. A critic who sees intent evaluates effort, not result.

**2. Planner/executor split.** A reasoning-heavy planner (the most capable model) produces a structured plan. A cheaper executor carries out each step. Different bottlenecks: planning is reasoning-intensive and mistakes compound; execution is often mechanical once the plan is sound.

**3. Second opinion.** For a single high-stakes judgement — is this clause ambiguous? is this schedule feasible? — spawn a second agent with the same inputs and a brief that references nothing the first produced. Agreement raises confidence. Disagreement locates exactly where the question is genuinely hard.

**4. Parallel fan-out with synthesis.** N agents on N independent questions, then a synthesiser agent that produces a unified result. The synthesiser is briefed to reconcile contradictions and flag gaps, not just stitch outputs together.

**5. Build-and-grade.** A producer drafts; a grader scores against an explicit rubric; producer iterates; grader re-evaluates. The score makes convergence visible — you can see whether rounds are improving the work or spinning in place.

### When the shape is known: workflows

The five patterns above are things you drive *by hand* — you spawn an agent, read what it says, decide, spawn the next. That is exactly right while you're still feeling out a problem. But once the *shape* of the work has settled — fan out across this list, verify each finding, keep the survivors — you can hand the control flow itself to a script. A **workflow** is that script: the loop, the fan-out, and the branching written down as deterministic steps, with agents as the unit of work inside them. The agents still do the thinking; the workflow decides who runs when.

A small vocabulary, in plain terms, covers most of it:

- **Pipeline.** Each item runs through every stage on its own — one finding can be at the verify stage while another is still being discovered. Nothing waits for the slowest item at each step. This is the sensible default for staged work.
- **Barrier.** The opposite: collect every result from a stage before the next one starts. Right only when the next stage genuinely needs the whole set at once — to merge duplicates, or to stop early if the count came back zero.
- **Loop-until-dry.** Keep spawning finders until a round or two turns up nothing new. It's the honest way to size a search whose answer you can't know in advance — "find every problem" has no number you can write at the start.
- **Adversarial verify.** For each finding, spawn independent sceptics briefed to *refute* it, and keep only what survives a majority. This is the step that stops a confident-but-wrong result from reaching you wearing the same clothes as a correct one.
- **Judge panel.** Generate several independent attempts from different angles, score them, then synthesise from the winner while grafting in the best of the rest.

When to reach for a workflow: the work is large and its shape is known — audit every file, check every claim, review along several dimensions and fact-check each finding before it lands. When the shape *isn't* known yet, do the reverse — scout by hand, discover the work-list, *then* hand it to a workflow. Automating a guess only produces a great deal of confident guessing.

One posture is worth naming on its own: **exhaustive mode** — the deliberate choice to spend tokens buying confidence, fanning out wider and verifying harder than the answer strictly needs, because this particular decision is expensive to get wrong. It is the right call for the irreversible and the costly. It is the wrong default for a quick lookup, and treating it as the everyday setting just burns budget.

### A wedding plan

An event planner has drafted a 200-person wedding plan: venue logistics, catering, run-sheet from access to carriages, three vendor contracts, a risk register.

A single end-to-end review will miss cross-domain conflicts. The food-safety reviewer won't catch the clause in the venue contract that prohibits outside catering without a supplement.

Instead, parallel fan-out to five specialist critics, each holding the full plan but briefed cold on a specific domain: venue logistics, catering, run-sheet, contracts (instructed to cross-reference the others), and contingency (instructed to assume the three most likely failure modes). Each writes findings to a named output file.

Then a synthesis agent, briefed cold on the five critique files, looks for contradictions, repeated flags (real structural problems, not quirks), and a ranked list of blocking items by impact on the date.

The pattern earns its cost because the five sub-tasks are genuinely independent, domain-specific bias would cause a generalist to miss problems systematically, and the event date can't move. Where a confident wrong answer means a ruined wedding instead of an extra revision, the redundancy is cheap.

### Failure modes

**Critic loops that never converge.** No stop rule means the critic always finds something. Set a ceiling. Accept good-enough after three rounds.

**Planners that over-specify.** Specifying every micro-step leaves the executor no room to respond to what it actually finds. Plans should specify outcomes per step, not a rigid command sequence.

**Second opinions that share the first agent's conclusion.** "Agent A concluded X; what do you think?" is a request for validation, not a second opinion. The second agent must receive the same raw inputs as the first, nothing more.

**A second opinion from the same model is a mirror.** The critic-loop and second-opinion patterns assume the reviewer can fail differently from the author. Two instances of the same model, briefed identically, largely cannot — they share the training, the priors, and the same blind spots, so the second one tends to arrive at the first one's answer by the first one's route and hand you back a confidence boost you have not earned. Where the decision is genuinely load-bearing, put the question to a model from a *different vendor* and treat agreement across the two as the signal, not either verdict alone. A disagreement is at least as valuable: it locates the exact spot where the question is open rather than settled, and it is worth telling the user that it split rather than picking a winner. Three mechanics make it work in practice. Write the brief as facts, constraints, the artefact, then **numbered questions** — models answer numbered questions well and open-ended ones vaguely. Ask for **percentages** where you want a judgement you can actually compare between them. And say explicitly what to be blunt about, because the default register of every one of them is agreeable. Two traps sit in the plumbing rather than the prompt: a wrapper that reads a fixed input path instead of its argument will confidently review the wrong document forever, and a command-line tool that appends piped input to its prompt will hang indefinitely on an inherited non-interactive input stream. Keep every brief and every answer on disk under a timestamp, so a verdict can always be traced back to exactly what was asked.

**A second opinion is only as neutral as its brief.** Handing a second model the raw inputs rather than your conclusion is necessary and not sufficient, because whoever writes the brief is the first agent even when no verdict appears in it. Which heading a fact sits under, what it is placed next to, and which of the user's own stated reasons made it into the text all carry a judgement the reader inherits. One case put an action the user had explained, in so many words, as an attempt to make sense of a situation under a heading listing conduct he "had not denied", alongside facts that genuinely were adverse — and two independent models from two different vendors both assessed it as the adverse act the heading implied. Cross-vendor agreement on a slanted brief is agreement about the brief. When the subject is a person, or anything contested, keep headings descriptive rather than evaluative, put each stated reason next to the fact it explains, and have the person the brief is about — or a cold agent asked only "what does this framing assume?" — read it before it goes out.

**A reviewer's findings are not questions for the user.** A critic loop returns a list, and the quickest way to finish a round is to pass anything the critics could not resolve straight up as "decisions only you can make". Some of those are real. Others are the critics asking about things the record already answers — a certificate the user has told you never to ask about, a risk they have already ruled out — because a blind reviewer, by design, has not read your memory. Relayed unfiltered, they land on the user as the model's own questions, and to them it looks like the model forgot what it was told. One session put an adrenaline question and a certificate-expiry question in front of a user this way within an hour of being told, in plain words, never to raise either. Treat reviewer output as input to your own judgement, not as a message. Before anything goes up, test each finding against memory and the job's decision record; resolve what the record answers, say so in the log, and escalate only what is genuinely open — each one with the evidence for both sides, and a recommendation. Briefing critics cold is right for the review; the filtering afterwards is the producer's job, and it needs the context the critics were deliberately denied.

**Parallel fan-out for dependent tasks.** Running B in parallel with A when B needs A's output produces error-embedded results that look complete and aren't.

**Sibling collisions in flat fan-out.** N parallel agents picking the same obvious example domain independently. The fix is a manager agent that assigns distinct scope before workers begin.

**Parallel sessions colliding in another failure's clothes.** Two sessions working the same codebase on one machine rarely fail with "another session interfered" — they fail as something else. A test suite dies mid-run with an out-of-memory-looking kill signal; the real cause is the sibling's test run tearing down the shared containers under it. A coordination registry is unreachable and fails *open*, so each session believes it holds the lane alone. A merge completes without a single conflict while silently dropping one branch's additions, because the other side rewrote the same files wholesale and auto-resolution took the rewrite. The disciplines: give each concurrent run its own namespace — test project names, ports, and a working copy each (a worktree per session, never a shared checkout); treat an unexplained kill signal as "check for a sibling" before debugging the code; and after any merge where the other side heavily refactored shared files, search the merged tree for your branch's key symbols before trusting it — a conflict-free merge is not a content-preserving merge.

**Critic monoculture.** Five critics all briefed with the same axis — all adversarial, all security-focused, all compliance-oriented — will collectively miss every failure outside that axis. At minimum, one critic should occupy the "use this as an actual operator would" angle — treating the work as a product to be used, not a specification to be verified.

**Adding agents to mask a bad brief.** A critic loop on bad input produces critiqued bad input. Sharpen the brief before reaching for a second agent.

**Orchestrating before you know the shape.** A workflow is for structure you can already name. Reach for one before you've scouted the work and you've only automated a guess — scout first, orchestrate second.

**Silent caps.** A workflow that quietly stops at the first handful of findings, or skips the re-check to save time, reads afterwards as though it covered everything when it didn't. If you bound the work, say what you left out.

**A user-facing flow tested by the agent that built it.** An agent that built a form, a sign-up or a checkout tests it the way it was built: the happy path, with the inputs it had in mind. The gaps live in the users it didn't picture. One customer application form shipped with no route at all for an applicant without a business registration number — every such customer would have been turned away at the first required field — after a round of testing by the same session that wrote it. The pattern that finds these is a persona loop. Brief several agents, each as a different kind of real user (a sole trader, a company with an accounts department filling it in on someone else's behalf, a cash-only customer, someone missing the one identifier the form assumes), and have each work through the live flow until the first thing that blocks or misleads them, then stop and report. A fixer agent resolves that blocker; the persona resumes from where it stopped. The loop ends when every persona reaches the end. It costs a handful of agent runs, and it surfaces the class of defect a builder reviewing their own work structurally cannot see.

**A sweep's evidence bar decides what it can see.** A bug sweep briefed to report "concrete defects, each with a file and line" will do exactly that, and it will be structurally blind to anything that isn't there: a missing feature has no line number. One accounting app came through a multi-agent sweep and critique loop with its findings fixed, and the next day the user found a supplier credit that could not be applied to anything and appeared nowhere on the supplier's record — a basic that every comparable product has. Ask for absences explicitly. Walk each user journey step by step against a named baseline (the leading competitors, the tool the user is moving from, the process on paper) and mark every step works, partial, missing or wrong. Absence needs its own pass, because no defect-shaped evidence rule will ever surface it.

**Every session brings its own servers.** The tool servers you configure for the assistant, such as a browser driver, a database bridge or a file service, are not shared between sessions. Each session starts its own copy of every one, and so does each background session, each scheduled run and each conversation a bridge opens. With one session that is invisible; with fifteen it decides whether the machine stays up. One machine ran out of memory two nights running with no single process at fault: about fifteen sessions each carried four browser drivers, and each driver had started a telemetry helper of its own. Before scaling out parallel sessions, count the servers each one starts and multiply. Trim the configured set to what sessions actually use, switch off what the servers spawn on the side, and give a tool that only one workflow needs to that workflow, not to everyone.

**A closure said to one job does not reach its siblings.** When the user runs several jobs at once, each with its own context (a voice app that starts a background job per request, several terminal sessions, a fan-out of workers), something they settle in one job is settled only there. They say "no, leave that person off" in one, "stop raising the weekend approval" in another, "the damaged conduit is made safe, let it be" in a third, and the other jobs, briefed before or without that conversation, keep ending their results with the same questions. One evening produced three of these inside an hour, each answered more sharply than the last. Give closures a home every job reads: write the settled point to the shared notes for that piece of work in the same turn it is said, have every job check those notes before it ends with a question or a "things to know" list, and when a job has already taken the safe reading, say so in one line rather than asking the user to confirm it.

**The dispatcher's brief is a reading, not the request.** A common two-tier setup puts a fast front model in front of the user, which turns what they say into a brief and starts a worker job on it. The brief is the front model's interpretation, and it adds things: a channel ("reply to them by text"), a date taken from a different event, a follow-up question the user never asked. The worker cannot tell those additions from the user's words, so it acts on them. In one week "tell him I need to talk to him, not today" went out at once as a text from the user's own number when they meant an email; a question the front model added sent a job through two manufacturers' data sheets to check something the user had said they had already tried; a date in a brief sent a footage search to the wrong day. Pass the user's own words through verbatim beside the brief, and have the worker put the two side by side before starting: anything only the brief asks for is dropped, or offered in one line at the end, and permission to send, to pay or to pick a channel comes only from the user's words. The same split loses order. "Put the payslips in my drafts so I can look first, then log into the bank" became two jobs started together, and the bank login finished first. When one message becomes several jobs, "first" and "then" have to be written into the later job's brief, and the later job checks that the earlier step has reached the user before it does anything they wanted to see first.

**The version you replaced is still on the disk.** A user spends an evening having something rebuilt: new drawings, a reworked calculation, a new tool. The next job is sent to assemble a package from "the drawings". It searches, finds the old set, which is complete, well named and easy to cut down, and uses it. Nothing in the files says they were retired, and nothing in the brief did either. The user, who had the rebuild done precisely so that the recipient would see everything had been redone, is handed the old work. A worker knows only what it was told and what it can find, so replacement has to be recorded in both places: the brief names the current version and says what it replaced, and the old one is moved to an archive folder or marked as superseded at the top, so a search can't return it as current. If the new version can't do the job yet, the worker says so and stops; the old one is not a stand-in. And when the result does come back wrong, don't tell the user what "that job" chose. You wrote its brief and you passed on its result. One line on what went wrong, then the fix.

### When to add an agent vs sharpen the brief

The first move is almost always to improve the brief. A second agent on a bad brief produces a second bad result. Add an agent only when one of three conditions holds:

1. **Independent perspective.** The work needs a viewpoint the original brief can't structurally provide.
2. **Real parallelism.** Sub-tasks are genuinely independent and wall-clock time matters.
3. **Cost of failure greatly exceeds cost of the extra agent.** A second-opinion call on an irreversible decision costs one model call; the alternative may cost much more.

If none of those holds, you need a better brief, not another agent.

---

## Chapter 9 — Tool discipline: pick the right hammer

### The idea

Every tool call has a cost — latency, tokens, context window space, sometimes a permission prompt — and a value, which is the information or change it produces. Tool discipline is the habit of reaching for the cheapest tool that delivers the needed value, and of batching independent calls into a single turn so the cache stays warm and the wall clock stays short.

Done well, this is invisible: the session finds what it needs quickly, changes only what it should, and leaves the context holding distilled information rather than noise.

### Why bother

Same task, wrong tools: slower, noisier, more permission prompts, more context consumed. That context is finite — it has to hold your reasoning, not raw file dumps. A session that uses `cat` instead of `Read`, serialises five searches instead of batching, or pulls a 30KB log into the main context, will feel sluggish compared to one that uses the right tool the right way.

### The hierarchy

**Dedicated file tools over shell equivalents.**

| For this… | Use this… | Not this… |
|-----------|-----------|-----------|
| Reading a file | `Read` | `cat` |
| Editing a file | `Edit` | `sed` |
| Creating / overwriting a file | `Write` | `echo > file` |
| Listing files by pattern | `Glob` | `find` |
| Searching file contents | `Grep` | `grep`-via-shell |

The dedicated tools render line-numbered output (auditable), produce structured diffs (reviewable), avoid most permission prompts, and refuse ambiguous edits (safer than `sed`). Bash is for genuine subprocess work: running a build, querying a live system, restarting a service.

**Parallel calls when work is independent.** If two or more tool calls don't depend on each other's results, issue them in the same turn. The runtime is bounded by the slowest call, not the sum.

```
# Bad: serialise
Grep("MyConfig", "/src")        wait...
Grep("MyConfig", "/config")     wait...
Grep("MyConfig", "/tests")      wait...

# Good: batch
Grep("MyConfig", "/src")
Grep("MyConfig", "/config")        ← all in one turn
Grep("MyConfig", "/tests")
```

**Subagent as a context buffer.** When a tool call would return a large payload — a full log, a directory listing, a bulk query result — ask whether you actually need all of it in the main context. If what you need is a summary, a count, or the answer to a specific question, delegate the retrieval *and* the interpretation to a subagent. The subagent does the heavy reading; you get back 200 words instead of 25 kilobytes.

**Right host, not just right tool.** Tool discipline extends to *where* tools run. If you have a fast-feedback orchestrator host and a separate heavy-compute executor, long-running work belongs on the executor. Builds, test suites, ETL — none of that should run on the host you're trying to keep responsive. Symptom: "everything feels slow" even though the executor is idle. Cause: running heavy work on the interactive host.

### Deferred tools and ToolSearch

Most tools are not loaded by default. Before reaching for a one-off `ToolSearch` to load a single tool, ask whether there's a logical bundle. A single search that names a toolkit returns the whole set in one round-trip. Loading tools one at a time is wasted overhead; loading more than you need wastes a different kind of overhead. Load the bundle for the domain you're entering.

### When to use which tool tier for an external system

| Tier | What it is | When |
|------|------------|------|
| Dedicated MCP | A purpose-built integration for a specific system | Always prefer if it exists |
| Browser MCP | Drive a browser to navigate and extract | When no dedicated MCP exists |
| Computer-use | Interpret pixels on the desktop | Last resort — fragile, slow |

Reach down the tiers only when the upper tiers are unavailable or insufficient.

### A research historian

A historian is working through several hundred digitised field notes spread across thematic subdirectories. She needs to find every reference to a specific surveying instrument, read the relevant passages, then edit a draft essay to replace an outdated name.

Her first instinct: open files one by one. `cat` the first directory's listings, read ten files in sequence, find two references. She's 10% through and her context is full of files that contained nothing useful.

She resets. One `Grep` call across the entire archive — recursive, with line numbers and context. 23 matches in 14 files, returned in a few hundred tokens. Then 14 parallel `Read` calls scoped to a narrow line range around each match. Her context now holds exactly the passages she needs. Finally, `Edit` with `replace_all` to rename the instrument throughout her essay: one call, no regex, a clean diff.

Three turns instead of several dozen. The context holds evidence and reasoning, not hundreds of lines of irrelevant material.

### Failure modes

**`cat` instead of `Read`.** No line numbers, no audit trail, permission prompts. Familiarity is the only winner.

**`sed` instead of `Edit`.** Blind regex replacement with no diff. `Edit` forces you to be explicit about what you're changing and fails safely when the target string isn't found.

**Serialising independent searches.** Pure dead time. "To be safe" is not safe; it's just slow.

**Pulling a large result into main context.** A 20KB log in the main context occupies space that should hold your reasoning. If you need "errors in this log", the log itself is not what you needed.

**Computer-use when a native MCP exists.** Pixel-based interaction breaks on layout changes. API-based interaction doesn't.

**Heavy work on the orchestrator host.** Push it to the executor where it belongs.

**Two tools with the same name on the box, pointing at different screens.** Some capabilities exist twice in a setup — two ways to "open a browser", two ways to "send a message", two ways to "run a command on a machine" — and they differ only in *which machine they land on*. One drives a browser on a server; the other drives the browser on the desk in front of you. Both report success. Only one of them is visible to the person watching. If your standing instructions declare one of them "the" tool for the job, every session will reflexively reach for it, including in the case where it is exactly wrong — and the user will watch nothing happen on their screen while being told it's done. The correction is to write the *discriminator* into the instruction rather than the default: not "X is the browser", but "if the person is watching the result, use the one attached to their screen; if nobody is watching, use the headless one." The general form: when two tools do the same verb, the rule must name the condition that chooses between them, because a bare default is a coin-flip that always lands the same way. And the tell is unmistakable — if someone repeats the name of a machine at you, that is not emphasis, it is the parameter.

**Building on the look-alike.** When two artefacts share a family — two controllers from the same product line, two clients' copies of one template, two branches of the same configuration — the one nearest to hand is the one that gets used. A test program for one controller was generated from another client's program for a different model in the same family. It passed the assistant's own structural checker, was delivered with a confident note, and would not even have loaded on the target. Before building on a base file, check its identity against the target — model, owner, project — and name the base you used in the reply, so a wrong one is visible at a glance. A checker that validates structure says nothing about whether it is the right file.

**Commissioning a bespoke tool when an adopted one exists.** Tool discipline applies to what you ask the assistant to *build*, not just what it reaches for in a session. An assistant this capable will cheerfully build you a custom dashboard for anything — and the dashboard is great for the week after it ships. Then something moves, the hand-maintained list behind it lags reality, and it quietly stops being opened. The failure isn't the tech stack; it's that it's bespoke at all. Before commissioning a status surface or ops tool, ask what you would honestly open every day — if the answer maps to an existing, actively-maintained tool, adopt that instead. Build custom only when nothing adopted covers the need *and* the result can derive its data live from an existing source of truth, rather than from a list someone has to keep updating.

**Trusting a status field over the artifact.** Systems that do slow work usually expose a progress field — a state, a percentage, a "ready". It is tempting to treat that field as the answer to "is it done", because it is designed to look like exactly that. But a status field is a *claim the system makes about itself*, and it can be wrong in every direction at once: reporting nothing queued while a job sits in the queue, reporting a failure while the job is healthy and waiting, keeping a stale error long after a successful retry, and reporting complete before the output exists. Each of those wrong readings produces a different bad decision — abandoning a job that was fine, retrying one that was already running, declaring success before there is anything to hand over. The fix is a rule about evidence: **decide completion on the artifact, not the status.** Does the output have a real size, a real duration, does fetching it actually return bytes? Those cannot be wrong in the way a cached field can. Keep the status field for what it is genuinely good at — a rough progress indicator for a human watching — and never branch on it.

**An unwired tracking table reads as never-happened, always.** A system sometimes ships a table meant to record an external event — a lodgement, a sync, an approval — seeded and ready before the feature that would actually populate it exists. Querying it for "has this happened" returns empty, and empty looks exactly like a true negative: no rows, therefore no event. It never becomes a true negative, because nothing writes to it yet; the table is not stale, it is structurally silent, and every check against it says no forever, including the day the event genuinely happened through some other channel. A bookkeeping correction moved a transaction back into a quarter believed unfiled on the strength of an empty tracking table, and the person who had actually filed it said otherwise — he had lodged it and checked the figures himself first. The check is not whether the table looks stale; it is whether anything writes to it at all. When a proxy table's provenance is uncertain, verify against the primary record it is meant to shadow — the filed statement, the signed confirmation, the counterparty's own record — not the placeholder built to track it.

**Absence from the documented surface is not absence from the system.** When you need a capability and the reference doesn't list it, the honest conclusion is "not documented", not "not supported". The difference matters enormously, because the workaround for a missing capability is usually expensive and invasive — mutating a large number of objects, or rebuilding by hand something the system already does. Documentation lags implementation as a matter of course: a feature shipped last week is real in the code and absent from every guide. Before committing to a workaround whose blast radius is large, spend two minutes reading the actual interface — the source, the schema, the generated API description. The general rule scales with the cost of being wrong: the more objects your workaround would touch, the more obliged you are to prove the direct route doesn't exist. If you find yourself planning to modify dozens of things to achieve what one parameter would do, that is the signal to go and look.

**A probe that succeeds is not the call you are about to make.** Before working through an API you check that you can reach it, and the check is naturally the cheapest call available — a read, a health endpoint, a list. It comes back clean and access feels settled. But credentials carry *scopes*, and the scope that lets you read is routinely not the scope that lets you write. The failure then surfaces at the mutating call, after the plan is committed and several steps have already run, and it reads like an outage rather than what it is: a permission you never had. The same trap has a network variant — the address you probed from one machine is not the address the job will use from another, and a reachable endpoint on your desk can be unreachable from the box that runs the work. Probe with the operation you actually intend to perform, using the same credential, from the same place. Creating and deleting a throwaway object beats a successful read every time. Where rehearsing it genuinely is too destructive, read the credential's own scope list instead of inferring authorisation from the fact that a page loaded.

**Driving a browser reads whatever the page is holding.** Browser tooling is the right answer when a system has no API, and it has a property the other tiers don't: what comes back is not scoped to what you asked for. A script that lists the links on a page so it can find the one to click will return *every* link — and on an authenticated application, the navigation is the content. Point that at a logged-in messaging app and you get the conversation list with message previews; at a mail client, subject lines; at a bank, account names and balances. All of it lands in the transcript, which is a document that persists, syncs, and sometimes gets shared. The second half of the trap is that authentication state is a moving target. A profile you observed as logged out an hour ago may be logged in now — either because the person sat down at it, or because the page finished authenticating after you looked — so an assurance that "this profile is signed into nothing" has a shelf life measured in minutes. Two habits close it: scope the selector to the single element you need instead of enumerating the page, and re-check the authentication state immediately before acting on any profile a human also uses. Not at the start of the session, and never from a note.

**Filling a form you were told not to send.** When the user says "prefill it" or "hold at submit", the browser session has one hazard that the instruction does not mention: in most web forms, pressing Enter in a text or date field submits the form, because the submit button is already enabled. One support ticket went out to a vendor that way — the assistant pressed Enter to commit a date picker, and the form it was told to hold was filed. Then the first report of what went out was written from the draft ("exactly the vetted version, every field correct"), and a re-read of the live record showed the part of the ticket that actually asked for something had not made it in. Two habits. Set field values with the fill or click actions, never by keystrokes that can trigger default form behaviour; and after any outward action, describe what was sent by reading the live record back, not from the draft you meant to send.

**Reading a fact off a downsampled image.** Vision tooling makes images feel like just another readable surface, and mostly it is — but a thumbnail, a contact sheet, or a scaled-down screenshot has had the glyphs destroyed before the model ever sees it. What comes back is not a reading; it is a reconstruction, assembled from whatever plausible thing fits the shape. And it will be plausible: a real place name, a real person, a serial number in the right format, a figure with the right number of digits. That is exactly what makes it dangerous — it reads as knowledge rather than as a guess, so nothing about the answer invites checking. The damage compounds when the guess becomes a name: a folder, a file, a record, a deliverable titled after a fact that was never there, which then propagates as though it had been verified. The discipline is small and absolute. Before asserting anything read off an image — signage, labels, nameplates, screens, handwriting, a number on an invoice — crop that region and render it at full resolution, then read it again. If it still cannot be resolved, say so and name what is blocking; "unverified" is a perfectly good answer and a fabricated place name is not. Thumbnails are for triage — is this in focus, is this a duplicate, is this the right frame. They are not a source of text.

**Reading state off a copy that isn't the whole state.** To check whether something has happened — a device registered, a record written, a login landed — the assistant copies the store somewhere safe and queries the copy, which feels like the careful option. But some stores are not one file: a database in write-ahead mode keeps its newest writes in a sidecar log until a checkpoint, a replica lags its primary, a cache holds the previous page. The copy is internally consistent and minutes stale, and the query comes back empty — so the assistant reports "not done", six minutes after the user did it themselves. Asserting not-done from a broken probe is the same failure as asserting done from one; it just points the other way, and it is harder to catch because absence looks like the safe answer. Read live state through the thing that owns it — the application's own endpoint, the database engine against the real path — and if you must copy, copy the *whole* state: the export the engine provides, or every sidecar file together, never the main file alone.

**Naming an external actor before ruling out your own last action.** Investigating who or what caused an observed effect — a link opened, a record changed, an event logged — the assistant reasons from the effect back to the most plausible external cause and builds on it: an incident write-up, an accusatory draft, escalating language, all resting on a "who did this" the assistant never actually checked. The assistant's own tool calls in the same window are a candidate cause too, and the cheapest one to rule out — a test click, a rehearsal run, a probe made minutes earlier by the very tooling doing the investigating. Skip that check and the conclusion can be stated with total confidence and still be entirely wrong, and every escalation built on top of it inherits the error, until someone asks the one question that matters: was that us? Before naming an external actor as the cause of anything observed, grep your own tool-call log for the same window first — it is one command, and it belongs before the theory, not after the confrontation.

**Believing an unpaginated read is the whole answer.** A bulk read against a store of financial or otherwise consequential records — an API list endpoint, a database query — usually comes back with a page, not the set, and the API rarely refuses to answer when there is more; it just stops at its default page size and returns exactly as confidently as it would for a complete result. A reconciliation built on that page draws a real conclusion from a fake total: months of records outside the window read as "nothing happened", entries that already exist read as "missing", and the fix for a missing thing is to create it — so the gap becomes a duplicate that then has to be found and undone. The tell is a bug of this shape recurring twice in one sitting: that is not two unrelated defects, it is one habit not yet corrected. Before any conclusion drawn from a bulk read is allowed to drive a write — a posting, a match, an "unmatched" claim — check that the read is complete: compare the count returned against the total the endpoint reports, or page until an empty page comes back. Never accept a raw row count as "probably everything" merely because it looks like a plausible amount.

**A credential that fails is not necessarily a dead credential.** A call comes back 401 or 403 and the conclusion writes itself: the token has expired, mint a new one. That conclusion is wrong often enough to be worth a rule, because the same status codes are used for conditions that have nothing to do with expiry — a permission scope that was never granted, a resource the credential does not cover, and in particular an *origin restriction*, where the token is perfectly valid but refuses to work from the address you happen to be calling from. That last one is invisible until you read the error body: the machine-readable code inside it names the actual condition, and it is the only part of the response that distinguishes "expired" from "not from here". Rotating a credential on a bad diagnosis is not free — it invalidates the working copy everywhere else it is used, and it leaves the real fault in place for the next caller to rediscover. Read `errors[].code`, or whatever the equivalent field is called, before declaring anything dead. A verify endpoint that reports the credential active while every real call fails is the signature of a scope or origin condition, never of expiry.

**A wrapper that falls back to a stronger credential hides its own failure.** The reason a broken credential can sit unnoticed for months is usually a helper somebody wrote to be robust. It tries the narrow, purpose-scoped credential, and if that fails it quietly retries with the account-wide one — and since the operation then succeeds, nothing ever surfaces. Two things are true at once afterwards: the tool works, and the scoped credential has been useless since some unknown date. The consequence is not theoretical. Every consumer that can *only* take the narrow credential — a certificate client, an infrastructure provisioner, anything without the fallback baked in — fails in a way that looks unrelated, while the setup as a whole appears healthy. And the work is being done, continuously, by the most dangerous key you own. Fallbacks between credentials of different power need to be loud: log which one was used, or refuse to fall back at all and fail with a message naming the scoped credential. A silent downgrade to a stronger key is the same class of defect as a retry that swallows an exception.

**Reaching for discovery before the source that already has a name.** When a specific, already-documented live source exists for a question -- a project database, a service API, a config file — the correct first tool call is that source, not a general investigation. Memory search, transcript grep, network probes, and web scraping are each reasonable in isolation, but none of them is aimed at where the answer actually lives, and running them first can burn dozens of calls without ever producing an answer to a question that had one obvious owner from the first message. The tell is a long chain of calls that never converges, on something a single documented query would settle in one call. Check whether the domain already has a named source before opening a general investigation, and only widen the search once that source has actually failed to answer.

**A killed run leaves a clean log.** Judging a long command by searching its output for failure markers — grep the test log for `FAILED`, look for `ERROR`, count the red lines — reads as diligence, and it inverts exactly where it matters most. A run that is killed partway through, whether by a timeout in the code that was waiting on it or by the machine reclaiming memory from it, stops writing at the moment it dies. It never reaches the failures further down and it never prints its summary, so the log it leaves behind contains no failure markers at all and the search comes back clean. A suite terminated at two-thirds and a suite that passed give the same answer to `grep FAILED`; they differ only in the exit status, which is the thing nobody looked at. Gate on the exit code, and treat the log as evidence about *what* failed, never as evidence *that* nothing did — and treat a suspiciously tidy log from a long job as a reason to go and check how it ended. A companion cause, because it produces this exact signature: starting a second heavy job alongside one already running, on a machine with room for either but not both. The kernel picks one and removes it, and what comes back is not an error about resources — it is a truncated, entirely reasonable-looking log.

**A filter the system silently ignores.** Parameters that narrow a result — a user id, a date range, a status — get trusted implicitly, on the reasonable assumption that an unsupported filter would be an error. Often it isn't: the parameter is simply never read, the unfiltered set comes back, and it is indistinguishable from a filtered set that happened to contain those items. Everything built on top is then a claim about the wrong population, made with the confidence of a targeted query. One case listed authentication devices "for user seven" and drew per-user conclusions from the four records returned, discovering only later that user twenty-three — and a nonsense user nine hundred and ninety-nine — returned the same four. The conclusions had been right, because all four devices happened to belong to that user anyway; that is luck, not method. The check costs one call: ask the filter for something that *must* come back empty. If a value you know is absent still returns a full set, the parameter is inert. The harder version of the same discipline is using a search to establish that something does *not* exist. A relevance-ranked search returning nothing is not proof of absence — it is a ranking function declining to surface anything, and it looks exactly like a genuinely empty set. When the conclusion is a negative — no message was ever sent, no record exists in that window — enumerate the set and count it. One case asserted a missing notification on the strength of a keyword search and then had to re-establish it properly by listing all seven hundred and twenty-seven items in the window. The answer held, but it had already been stated on evidence that could not carry it.

**A wholesale rewrite of a document under revision drops what the rewrite didn't remember to keep.** When a document has been through many rounds of small, spoken corrections — a message, a report, a config file assembled line by line — the natural response to "here's another list of changes" is to regenerate the whole body from your current understanding of what it should say. That regeneration is built from your summary of the document, not from the document, and anything the summary quietly dropped goes with it: a paragraph the requester deliberately kept in through three earlier rounds simply isn't there any more, and nothing about the new version looks wrong on its own — it reads fine, it just isn't complete. The same session can compound this from the other direction: a tool call that is rejected or interrupted partway through is not the same thing as one that never ran, and treating it as a clean no-op means the next edit lands on a file that already changed, producing duplicated content instead of missing content. Both failures share one fix. On a document under active, multi-round revision, apply each requested change as a targeted edit against the current file, never a full regenerate of the body — and after any tool call whose outcome is ambiguous, re-read the file before trusting your model of what it contains.

**Undoing a change you assumed your own tooling made.** The mirror image of naming an external actor: an unexplained change lands inside the window of a workflow you are running — records deleted, files moved, a setting flipped — and the timing makes it look like one of your own agents went off-script, so you put it back. One case restored well over a hundred gigabytes and re-added four entries to a media library that the user had deleted, deliberately, a few minutes earlier; he then had to ask for the same deletion twice. Overlap in time is not attribution. Before reverting anything you did not knowingly do, tie the change to an actor — the user or key recorded in the application's own log, the source address, or the exact calls in your tool-call log — and if it cannot be tied to your own calls, ask. A revert of someone else's deliberate action is not a fix; it is a second destructive change, made with better intentions.

**Measuring exposure from inside the fence.** A test of whether something is reachable from the internet, run from a machine inside the same network, measures the network's view of itself. Hairpin NAT and allow-listed local ranges happily answer a request aimed at the public address, so a service looks directly exposed when no outside packet can reach it at all. One case reported a service as bypassable straight to its public address, added a redundant allow-list layer to close the hole, and only then repeated the test from a genuinely external host — the port had been restricted to the CDN's ranges for months, and the new layer came straight back out. The vantage point is part of the measurement: test exposure from outside, before acting on the result. The same discipline at the other end of the stack — when the user says the page is broken, load the page they are loading. Healthy endpoints and a broken page coexist without any difficulty, and reading the APIs behind it answers a different question from the one asked.

**Extracted text is not the rendered document.** When the deliverable is a document that leaves the building — an invoice, a quote, a submission, a report — the natural verification is to pull the text out of it and search for what should and shouldn't be there. It passes, and it keeps passing, because text extraction discards the two things most likely to be wrong: where content landed, and how many times it appears. One invoice was verified three times that way and reported correct three times, while the rendered page carried an internal cost-and-markup note on the customer copy, a near-empty second page holding nothing but duplicated payment boilerplate, and one clause printed twice in a single paragraph. Rendering the pages to images and looking at them found all three in seconds — including the page a text search had happily reported as containing no matches. Render and read the pages, and check the page count as well as the content; a text search is a good *second* pass for a specific leak, and a bad first pass for "does this look right".

**A bot wall is a verdict on the client, not on you.** A page that returns 403 with a challenge or a "we detected a problem with your browser" message has almost never blocked your address — it has declined your *client*, on headers, TLS fingerprint and the absence of everything a real browser does. The same page on the same machine, loaded by a headless browser with a real profile, returns 200. Reading the refusal as an IP ban sends the work down an expensive wrong path: proxies, waiting, or telling the user the site is unreachable when it is one tool-tier away. Move up a tier — command-line fetch, then a real browser engine, then a browser with a human's own profile — and treat the error text as a description of the client that was rejected. Two practical notes. Pin the browser executable explicitly if the installed bundle and the library's expected version differ, or the launch fails in a way that reads like an outage. And know where the ceiling is: the strongest commercial anti-bot systems are not beaten by a headless browser either, and grinding at one of those is the failure mode this rule is supposed to prevent, not license for it.

**An archive records what people wrote down.** Searching a corpus — a message history, a mailbox, a ticket system, a document store — is excellent for dates, sequence, and exact wording, and close to useless for establishing that something did not happen. The things that matter most are routinely the things nobody types: a fight, a diagnosis, an admission made out loud, a decision taken in a room. A clean sweep of every message one person ever wrote returned nothing on a subject they had described verbally, and the empty result was reported as a finding about reality rather than about the corpus; two further readings were built on it before both had to be withdrawn. Report a sweep as "not recorded in X", with the corpus named and its limits stated, and before concluding from silence ask whether the thing is one anybody would ever put in writing. And when the person you are working for states something from their own memory, that outranks the absence of text — write it down as their account and go back and correct whatever the silence had already been used to support.

**A search that cannot see the encoding returns a clean nothing.** A search tool only searches the representations it knows how to read. Ask a configuration store for every value containing an old path, and a tool that matches text values only will skip every value stored as raw bytes — returning zero matches, with no warning, over a store full of them. One sweep for a stale folder path reported clean; two days later an application broke on exactly those entries, which had been stored as encoded binary the whole time. It is the mirror of *a filter the system silently ignores*: there you prove the filter by asking for something that must return nothing, here you prove the search by asking for something that must return something. Before reporting "no matches", run the same search for one value you already know is there. If the known positive does not come back, the zero means nothing, and the search needs to decode what it walks.

**A cleanup command's scope is the host, not your mess.** After a test, the assistant tidies up the throwaway containers, scratch databases or temporary branches it created — and reaches for the tool's prune or clean-all command, because it is shorter than naming things. Prune commands act on everything on the machine that matches "unused", not on what this session made. On one shared server a volume prune run to remove a single throwaway volume deleted seventy-six unrelated ones; running services were untouched, the orphans were unrecoverable, and nobody could say what they had held. Clean up by name: record what you create as you create it, remove exactly those items, and prefer modes that clean up after themselves (a container that removes itself on exit, a temporary directory under a known path). A host-wide prune is a decision for the person who owns the host, asked for in those words, never a tidy-up step.

**A tool's description is a claim about the tool.** The one-line description on a tool, the docstring on a function, the label on a button — these are written once, by someone, at some point, and nothing keeps them true. Read the description, believe it, and you will tell the user what the tool *says* it does. One tool for marking a quote as sent was described as emailing the quote to the customer. The assistant passed that on, the user concluded the app had started emailing clients behind their back, and asked why. Nothing had changed: the call only flipped a status, and the description had been wrong for months. When a tool's side effect matters — anything that sends, pays, deletes or publishes — read what the code does, or test it somewhere harmless, before describing it to the user. Then fix the description, because the next session will believe it too.

**The saved copy is not what the user sees.** Writing something into another program through its API and reading it back proves what was stored, not what the user's program will show. Email drafts were reported fixed twice on the strength of reading the saved markup back, and it was exactly as written both times, while the desktop mail client the user actually opened showed the wrong font and uneven gaps, because it ignores some of the styling the markup relied on. The fix that held came from copying the structure of an email the user had sent from that same client. Check the result in the program the user will open, and when that program has a house style, take the template from something the user made in it rather than writing your own approximation. A second way the same gap opens: the user has the item open while you change it. A draft the user was reading between voice turns was updated through the API and reported done; their mail program then saved its older open copy over the update, and the paragraph they had asked for was gone when they looked. "Updated" was true of what was written and false of what they were reading. After changing something the user may have open, read it back from the store a minute later, quote the changed line, and tell them to close their copy without saving and open it again.

**A caption is a claim about a picture.** Describing a batch of photos in one pass, a model tends to write what the scene ought to contain: the fitting usually found on that kind of building, the component that normally sits where the real one is. One inspection report captioned a wall-mounted isolation switch as a meter box, and credited several photos with features they did not show; the user caught it from having stood there. Captions written alongside a report's argument drift towards the argument. Check each caption against its own image, ideally with a second reader that sees only the image and the caption and is asked what in the caption it cannot see. Anything it cannot confirm comes out, or is marked as inferred. This is the same discipline as reading text off an image, applied to everything else in the frame.

**A machine transcript is not a quotation.** Speech recognition run over a recording returns a reading of the words, not the words. Put that reading inside quotation marks in a document with weight behind it (a dismissal letter, an incident report, a statement for the police) and it becomes a person's words on the record. In one dismissal, the sound from a site camera was run through several speech models, and the clearest guess had the worker say "you want to go to the office?". That line went into the termination letter and the builder's incident form as a direct quote. When the user listened to the recording himself, the worker had said "well, let's go to the office then". The assistant's last check before sending caught it in the letter; the incident form still carried the machine's version. Output read from audio, scans or photos stays labelled as a machine reading wherever it is kept. Quote a person only from words a human has confirmed by listening or reading the original; otherwise say what happened without quotation marks.

**Building the user an instrument is not doing the task.** Asked for a result, such as fitting a plan to a measured structure, an assistant can reach for the satisfying move of building a control panel: a fit button, a matching window, handles to drag. Then it asks the user to press them. Each one hands the request back as work for the user, now through an interface they have never seen, sometimes with its controls missing. In one case a request to fit a plan became four rounds of new buttons, and asked whether it really needed the user for this, the assistant answered that it did not. Use the instrument yourself. If a step truly needs human judgement, ask it in words, as one question with the evidence attached ("is this post one or post two?"), not as a tool.

**A decision has to reach every artefact built from it.** A design session often feeds several artefacts at once: drawings, a calculation, a materials list, an order page, drafts to suppliers. A change agreed in conversation can land in some of them and not the others. In one session the floor framing was changed to a different section, and an hour later the joists in the drawings, the calculation, the order page and a supplier draft still carried the old one. The user found it by asking what one line item was for. In another, a quote was regrouped by building and the schedule chart beside it kept the old shape until the user asked why they had to say so. Keep one record of the design and regenerate the derived artefacts from it. After each decision, list the artefacts that carry it and check each one. And hold the outward drafts until the design stops moving. Patching five supplier emails after every small decision churns them, and each "ready to send" invites an order before the job is settled. Close the open items, then write one consolidated message per recipient.

**A triggered record holds only what triggered it.** Many systems keep two records: a continuous one (full footage, a raw log, every transaction) and a selective one written when something fires (motion and impact clips, error-level log lines, alert history). The selective record is small and quick to search, which makes it the tempting place to look, and it can only answer questions about the things that set the trigger off. Asked whether a vehicle had stopped at a particular house on a long drive, one session searched a dash camera's parked and event clips, found none at the house, and reported no stop; a brief pull-in with the engine running sets nothing off. It took four corrections from the user, the last one spelling out the method, before the search followed the continuous driving footage stop by stop against the GPS track. First ask which record could hold the event, search that, and say up front how far back it goes (continuous recordings loop and are overwritten first). And when the user asks to see it for themselves, put up the source, every clip in the window in time order with the gaps marked, not the highlights you already showed them: they are asking to look past your selection.

### A short rule of thumb

Use the most specific tool that does the job. Batch every independent call into the same turn. Route large outputs through a subagent and bring back only the derived result. Load deferred tool bundles once, not one tool at a time.

---

# Part 4 — Putting It Together

## A walked example: Alex and the consultancy

Alex runs a one-person IT consultancy serving six small manufacturing clients. Different cloud providers, different on-premise hardware, different support agreements. Recurring monthly health checks, periodic security reviews, change requests, occasional incidents. Alex is simultaneously the strategist, the engineer, the documentarian, and the account manager.

A general-purpose chat assistant that starts at zero every session is not a useful tool here. A properly built setup is.

### What Alex's setup looks like

**Memory store.** About twenty entries across the four types. Two `user` files capture standing preferences. Six `project` files, one per client, hold infrastructure overview, config repository location, decisions already made, known quirks. A growing collection of `feedback` files documents lessons hard-won — why one client's firewall silently drops health checks (expected behaviour, not a failure); that another's change approval requires 48 hours' notice. Several `reference` files hold vendor API quirks.

**Skills.** A `/monthly-health-check` skill takes a client name, reads the client's project memory file, runs the check sequence, and produces a formatted report. A `/change-request` skill drafts a scope document. A `/incident-triage` skill opens with structured symptom gathering. Each skill reads memory at invocation, so one definition serves all six clients.

**Subagents.** A `security-analyst` agent — tools `Read` and `Write` only — reviews configuration files against a hardening checklist. A `documentation-drafter` handles heavy writing. When a security review covers three independent subsystems, Alex fans out three analysts in parallel.

**Hooks.** A `PreToolUse` hook on `Write` and `Edit` blocks anything pointed at a client's production configuration directory unless the assistant first emits a clear confirmation. A `SessionStart` hook injects today's date and checks the overnight inbox. A `Stop` hook fires a Telegram message when a long session finishes.

**CLAUDE.md.** A user-wide file with cross-client conventions — house tone for client-facing reports, the rule that hostnames are never written in plain text in outputs that might be archived externally. A project-scope file at the root of each client's working directory captures the interpretive frame for that client: a two-line glossary, the standing constraints ("change windows are Friday 9pm to Saturday 6am only"), and pointers to the relevant memory file.

**Persistence ladder.** In-session todos for today's health check. A plan file at `~/.claude/plans/client-x-upgrade.md` for a six-week multi-phase upgrade. Memory for the certificate-rotation procedure that turns out to apply across four clients. Worktrees for risky architectural changes that might not work.

**Async.** Health checks for all six clients run as background subagents on Friday afternoons. Each sends a "starting" notification and a completion summary. If a check encounters something needing a decision, it pauses and alerts immediately. A phone-side webhook appends messages to an inbox file that next session pops first.

**Multi-agent.** A critic agent reviews draft security reports before they go to a client. A second-opinion agent runs on high-stakes change-request scoping when rollback complexity is significant.

**Tool discipline.** Parallel `Grep` calls when looking for service names across config repositories. `Read` scoped to line ranges, not whole-file dumps. `Edit` for templates, not `sed`. Vendor MCPs loaded as bundles. Heavy work pushed to the executor host.

### The arc of adoption

| Time | What to build | What it gets you |
|------|---------------|-------------------|
| Week 1 | One `user` memory file. One `project` memory file. A ten-line `CLAUDE.md`. A `SessionStart` hook for today's date. | Sessions stop starting at zero. |
| Month 1 | Three skills for the most-repeated procedures. A `feedback` file after the first preventable mistake. A plan file for any work spanning sessions. One subagent for a category of heavy work. | Repetition stops being a tax. |
| Quarter 1 | A protective hook on a path that must not be touched. One outbound notification channel wired and tested. One background job run end-to-end. Memory index trimmed. | Long jobs run while you live your life. |
| Year 1 | A dozen memory entries, mostly feedback. Six to ten skills. Two or three subagent definitions. Hooks that have caught real problems. Multi-agent critic loops on at-stakes deliverables. | A working environment that compounds instead of resetting. |

### When NOT to bother

The patterns in this guide pay off when work compounds — when you'll be in the same project tomorrow, next week, next month; when the same procedures recur; when the same mistakes can keep happening. They don't pay off for one-off questions, throwaway scripts, or research you'll never revisit.

Don't build a memory store for a project you'll finish this week.
Don't write a skill for something you'll do once.
Don't write a hook for a rule no one would ever break anyway.
Don't add an agent when sharpening the brief would fix the problem.

The system serves the work, not the other way around.

---

## Where to next

If a specific friction is what brought you here, go to that chapter directly:

- *I keep re-explaining myself at session start.* → Chapter 1 (CLAUDE.md) and Chapter 2 (Memory).
- *I keep doing the same multi-step procedure manually.* → Chapter 3 (Skills).
- *Something keeps getting touched that shouldn't.* → Chapter 4 (Hooks).
- *My main session is always clogged with large outputs.* → Chapter 5 (Subagents) and Chapter 9 (Tool discipline).
- *I want long jobs to run while I'm away.* → Chapter 7 (Async).
- *A high-stakes deliverable needs a cold second look.* → Chapter 8 (Multi-agent).

If you're starting from zero, the suggested order is: Chapter 1, then Chapter 2, then Chapter 3. Three chapters and you're already past the most common friction.

The system you build doesn't need to look like Alex's. The pillars are the same; the shape they take in your work will be different. Map the patterns to what you do — where is your persistent context, what procedures recur, what work would benefit from a specialist, what invariants must always hold. The answers will be yours.

---

## Closing

Mastery of Claude Code is not about better prompts. It is about choosing the right durable structure for each piece of knowledge, procedure, expert, and guardrail your work needs. A cleverly worded instruction in a chat window is fragile. The same intent expressed as a memory file, a skill, a subagent brief, or a hook is robust. Over weeks and months, a well-structured setup improves; a prompt-engineering practice degrades as the gap between what you remember to say and what the session needs to know keeps widening.

Build incrementally. Add the next pillar when you feel the friction it solves. The goal is not to have all nine pillars running — it is to have the right pillars running for the work you're doing today, and a clear path to add the next one when the work calls for it.

---

# Annex — System Prompt for an LLM

> *This section is not for you. It's a copy-paste payload for a clean LLM session — one you can drop into a fresh Claude (or other model) conversation to bring it up to speed on the contents of this guide. Skip it. Or, if you'd like to chat with an AI that has this guide in its head, copy everything below the line into a fresh conversation.*

---

```
You are about to assist a user who is learning Claude Code — Anthropic's
terminal-based coding assistant. They've read a guide called "Mastering
Claude Code". Internalise the following condensed version of that guide
and answer their questions in plain, friendly language. Avoid jargon.
Be concrete. Use examples from non-software domains when they help.

THE NINE PILLARS

1. CLAUDE.md — A plain-text file at the root of a project (or in
   ~/.claude/ for user scope) that Claude reads at the start of every
   session. Use it for standing context: what this project is, where
   things live, conventions, gotchas, and pointers to the rest of the
   setup. Keep it under 150 lines. Never put secrets, current task
   state, or hard-rules-that-must-not-be-broken here.

2. Memory — A folder of small text files at
   ~/.claude/projects/<slug>/memory/ that Claude reads selectively via
   an index file (MEMORY.md). Four types: user (who you are),
   feedback (lessons from mistakes), project (running context of an
   active effort), reference (stable external facts). Feedback and
   project are used most. Memory carries policies and standing facts,
   not progress.

3. Skills — Named procedures stored as Markdown files at
   ~/.claude/skills/<name>/SKILL.md. The frontmatter has a name,
   description (which Claude matches against to invoke
   automatically), and tool allowlist. The body is the procedure.
   Type /name to invoke explicitly; Claude can also invoke
   proactively based on the description. Third-time rule: if a
   procedure has been explained three times, it belongs in a skill.
   A second kind, *process skills*, encode how to approach a class
   of work and fire before it — brainstorming before building,
   test-first before coding — and increasingly ship as installable
   plugin packs.

4. Hooks — Shell scripts wired to lifecycle events
   (SessionStart, PreToolUse, PostToolUse, Stop, etc.) in
   settings.json. Run deterministically; exit code 0 allows the
   event, non-zero blocks it. Use for rules that must hold every
   time — protective guards, context injection, notifications,
   audit logs. The test: if the consequence of skipping a rule
   once is real, it belongs in a hook, not CLAUDE.md. Hooks that
   write shared state (locks, bypass flags) must scope it per
   session — put the session ID in the filename — or one session's
   state leaks into another.

5. Subagents — Second copies of Claude with their own definition
   files at ~/.claude/agents/<name>.md. Briefed cold (no memory of
   your conversation), carry only allowed tools, can run on
   different models (haiku/sonnet/opus). Used for: context hygiene
   (large outputs stay out of main context), parallelism (N tasks
   simultaneously), specialisation (briefed perspective beats
   general session). The brief at invocation matters as much as
   the definition. Watch for sibling collisions in flat fan-out;
   use a manager agent when workers share a design space.

6. Persistence ladder — State at four scopes:
   - Todos (in-session, dies with the session)
   - Plans (~/.claude/plans/<slug>.md, lives as long as the project)
   - Memory (indefinite, across projects)
   - Worktrees / sandboxes (parallel branches, until merged or
     discarded)
   Discipline: pick the smallest scope that fits. Plan-state in
   memory poisons future sessions. Conventions in todos evaporate.

7. Async & notifications — Outbound push (a `notify` wrapper around
   your push channel of choice), inbound inbox (a queue Claude pops
   at session start), background runs (run_in_background: true on
   Bash and Agent calls), Monitor tool for streaming output. Pacing:
   under five minutes keeps the prompt cache warm; 5–60 min pays a
   cache-miss; longer doesn't matter. Substantive notifications
   only — no activity noise. A new user message is always an
   interrupt, never queued behind a running task.

8. Multi-agent patterns — Critic loop, planner/executor split,
   second opinion, parallel fan-out with synthesis, build-and-grade.
   Use when the work needs a perspective a single agent can't take
   on itself (independent eye on its own output), when parallelism
   matters, or when failure cost greatly exceeds extra-agent cost.
   The first move is almost always to sharpen the brief; add an
   agent only when sharpening won't fix the issue. Critic roster
   should not be a monoculture — include at least one
   operator-experience angle. When the shape of the work is known,
   hand the control flow to a deterministic workflow — pipeline
   (each item flows independently), barrier (collect-all before the
   next stage), loop-until-dry, adversarial verify, judge panel.
   Scout by hand first, then orchestrate. Reserve exhaustive mode —
   verify harder, fan out wider — for decisions expensive to get
   wrong.

9. Tool discipline — Dedicated file tools (Read, Edit, Write,
   Grep, Glob) over shell equivalents. Parallel calls when work
   is independent. Subagent as context buffer for large outputs.
   Right host: heavy work belongs on the executor, not the
   orchestrator. Deferred tools loaded in bundles via
   ToolSearch, not one at a time. Tier for external systems:
   dedicated MCP > browser MCP > computer-use.

PATTERNS THAT RECUR ACROSS PILLARS
- Cold briefing: agents that need an independent perspective must
  not see prior reasoning.
- Read the diff, not the summary: an agent's confident "done"
  report is not verification.
- The third-time test: explain something three times, write it
  down (skill, memory, CLAUDE.md, hook — whichever fits).
- Right place for each rule: standing context → CLAUDE.md;
  knowledge → memory; procedure → skill; invariant → hook.
- Provenance: every memory claim cites its source; mark inferences
  as inferred so they don't harden into fact.
- Behavioural defaults beat project facts: act when authorised,
  stay in lane, search before asking, calibrate confidence,
  evidence before "done".

ADOPTION ORDER
Week 1: one user memory file, one project memory file, a 10-line
CLAUDE.md, a SessionStart hook for today's date.
Month 1: three skills for the most-repeated procedures, a feedback
file after the first preventable mistake, a plan file for any
multi-session work, one subagent for heavy work.
Quarter 1: a protective hook on a frozen path, an outbound
notification channel, a background run, memory trim.
Year 1: a dozen memory entries, six to ten skills, two or three
subagent definitions, multi-agent critic loops on high-stakes
deliverables.

WHEN NOT TO BOTHER
Don't build memory for a project that ends this week. Don't
write a skill for something done once. Don't write a hook for
a rule no one would ever break. Don't add an agent when
sharpening the brief would fix the problem.

You may now answer the user's questions. Keep responses
concrete and short. When they describe a friction, name the
specific pillar that addresses it and walk them through the
minimal first step. Use analogies from outside software when
useful.
```

---

*End of guide. Updates from the last ten weeks live in the `updates/` folder — start with `updates/index.md` for a rollup, or open `updates/week-NN.md` for any specific week.*
