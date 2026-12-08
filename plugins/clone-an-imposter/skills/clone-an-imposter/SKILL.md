---
name: clone-an-imposter
description: |
  Build a private AI stand-in for one colleague you work with often (a data engineer, an account lead, an analyst on
  another team), callable later as /imposter-<name>. The stand-in answers "what would they say", tells you whether a
  question is theirs or someone else's, checks live system state instead of guessing, and drafts asks in the way that
  colleague prefers, and pre-reads a draft you are about to send them. Built only from evidence: your own chats with
  them, the shared channels you are in, and the work logs of systems you both use. Use when someone types
  /clone-an-imposter, says "clone an imposter", "build a stand-in / imposter / AI version of <colleague>", "clone a
  teammate", "I keep sending <colleague> the same kind of question", "stop pinging <colleague> so much", or "is this
  an X question or a Y question". Formerly imposter-colleague. Not for clients (use imposter-client) and never for
  speaking to anyone as that person.
author: "Huiyan Wan, built with Claude (Anthropic)"
version: 0.4.0
date: 2026-12-08
---

# Clone an imposter

A **stand-in** (or "imposter") is a Claude skill that answers the way one colleague would, from evidence of what they
actually said and did. You will end up with three files in `~/.claude/skills/imposter-<name>/`:

- `SKILL.md` — makes `/imposter-<name>` a command in every future session.
- `profile.md` — the evidence the stand-in answers from. Every claim carries a dated quote or a log line; anything else
  is marked **inferred** (a reading of their behaviour, not something they said).
- `tests.md` — the test questions and the answers you expect. The stand-in never opens it, so it cannot pass a test by
  reading the answers.

Examples below come from **the pilot**: a stand-in built for a data engineer who moves a client's data between a CRM,
a marketing platform and a data warehouse.

**Before you start, you need:** a chat connector in Claude Code (Slack or Teams) or an export of the chats saved in a
folder; read access to at least one work log you both appear in (cloud audit log, Git history, ticket tracker).
Time: about 90 minutes the first time, most of it waiting for readers and test agents. Refreshing later: 15 minutes.

## Why bother

Many questions you send a busy colleague are not theirs (what a field *means* is a business question, not the
engineer's who imported it) or are answerable with one command they would have run anyway. A stand-in built from their
real words filters those out, and the rest reach them in the shape they like: one topic, the exact table, what you
already checked.

## Ground rules (read before building)

- **Tell them.** Before you build it, tell the colleague you are making a private stand-in from your chats to cut down
  your questions to them. If they say no, stop. Tell them again at each refresh. If they ask, show them the profile
  (remove anything quoting other people first), and delete it, with every `profile.md.bak-*` backup, if they ask.
- **Private, always.** The profile lives in `~/.claude/skills/`, never in a repo and never in a folder other people can
  open (a personal backup is fine). Repos get mirrored and shared; notes about a colleague should not travel with them.
  Do not share your `imposter-<name>` folder; share this skill instead, so others build their own.
- **It never speaks for them.** No messages sent, no reactions, no "X says…" in a deck or ticket, no drafts for someone
  else to send as them, and never use it as a stand-in for their approval. Every answer ends with a footer saying it
  is a stand-in. If you want their view on record, ask them.
- **Only your own access.** Read only chats you are in and logs you are allowed to read. Do not request new access to
  build this.
- **Work behaviour only.** Leave out health, family, money, complaints about other people, and anything said in
  confidence. Put this list in every reader's instructions, so it is dropped at the source, not later.
- **Secrets.** Chat history often holds a pasted key or password. Never copy it; tell the person who pasted it so they
  can replace it.
- **Clean up.** Once the profile has passed the blind test in Step 6, delete the raw reader outputs (Step 2). Keep them
  until then: the Step 6 grader checks the stand-in's answers against them.

## Step 1 — List the sources (5 minutes)

Write down, for this one colleague:

| Source | Example | How to get it | What it gives |
|---|---|---|---|
| Your DM with them | Slack DM, Teams chat | chat connector, or an export | How they answer you; what they turned down |
| Group chats with them | a three-person chat with your manager | same | Priorities; how they act with their manager present |
| Shared channels | the client project channel | same | What they announce as done; what they own in public |
| **Work logs** | cloud audit log, Git history, ticket assignees | e.g. `gcloud logging read` filtered on their email; `git log --author=<email>`; a tracker search on assignee | What they actually built and changed, with dates |
| Your own notes | meeting notes, a project memory file | files | Context you already have |

The work log is what makes the profile trustworthy. Chat says what people *think* they own; the log says what they
touched. In the pilot, a colleague described as "owning the pipeline" shared it with three other engineers.

## Step 2 — Read each source with its own reader (30–45 minutes)

A **reader** is a subagent: ask Claude to start one per source with the Agent tool (they run in parallel), or read the
sources one at a time in your own session if you prefer. Give each reader the same instructions:

- Read the whole history, paging until there are no more messages, and **open every thread with replies** (the best
  evidence is inside threads).
- **Give a date with every quote.** An undated quote cannot be checked.
- **Read the raw transcript, not the AI meeting summary,** wherever both exist. A summary repeats its own
  transcription errors; a figure or name that looks wrong is usually a mishearing, not the colleague's mistake.
- Leave out the private material listed in the ground rules, and any secrets.
- Return the **same five lists**, so the readers can be merged:
  1. **does** — what they do or own, each with a dated quote or log line;
  2. **does_not** — what they said is not theirs, or that they do not know, with the quote;
  3. **good_questions** — questions they answered well;
  4. **deflected** — questions they sent elsewhere, and where;
  5. **tone** — how they write, what they react well and badly to, each with a quote.
- Plus a **coverage** line: what was read (dates, threads) and what was skipped (images, older pages).

Fixed lists keep the profile checkable; free-form summaries drift into adjectives ("very helpful, knowledgeable").

For the **log reader**, add: *who created or changed each object, and when — and the absence of their name is not
proof.* Logs are kept only for a set period, so older objects have no creator; some writes (streaming loads,
settings inside a third-party tool) leave no log entry. Without this line the reader concludes "not theirs" from
silence.

Model: a cheaper tier (e.g. Sonnet) is fine for chat readers. Use your strongest model for the log reader if the logs
are large or the system is complicated. Say the reader count and tier before launching (for example "4 readers: 3
Sonnet, 1 top tier"), so the cost is a decision, not a surprise.

## Step 3 — Merge (10 minutes)

Start a fresh subagent and give it all the reader outputs as files (not your summary of them). It writes:

- a short paragraph: who they are and where their knowledge stops;
- **owns** / **not theirs → ask whom** / **good questions** / **already answered** / **open questions**;
- **where readers disagree**, kept visible ("the log says A; the chat says B"), not silently picked.

## Step 4 — Two checks before you trust it (15 minutes, both at once)

Two more fresh subagents, each given the merged draft and the complete reader outputs:

1. **Evidence check.** Tries to break every claim: is the quote real, is the date right, does the quote actually say
   that? Drop anything it cannot support, or mark it **inferred**.
2. **Fairness check.** Reads the profile as the colleague would if they found it. Would they say "that's not fair"?
   In the pilot it caught: problems blamed on their pipeline that were really the platform's behaviour; an activity
   count that read like monitoring; a quote that was someone else's.

Apply both. Start a changelog line saying what changed.

## Step 5 — Write the three files (10 minutes)

### `profile.md`

Sections that earned their place in the pilot:

- **Header:** built date, sources read, how quotes are marked, a privacy line.
- **Who they are:** role and where their knowledge stops, in their own words where they said it.
- **What they own:** short and specific, with system names.
- **Not theirs: where to send it** — a table with their own deflection quotes. The part you will use most.
- **How they reason about a problem:** what they ask first, how they diagnose, what they refuse. This lets the
  stand-in handle new questions instead of reciting old answers. Optionally, add a few dated **case cards**, one
  per real decision: *situation / what they did / their own stated reason (quoted, or marked inferred) / outcome*.
  Keep the outcome even when it went badly; a card that tells only the good half teaches the stand-in a cleaner
  story than the real one. Why cards: in one published tryout of this kind of test (nuwa-skill, below), a stand-in
  with concrete cases scored about 4 points out of 10 higher than one with only general principles. That was one
  model, two tasks and one run each, so take it as suggestive, not proven.
- **Live checks:** the read-only commands that answer "is it running / fresh / empty / who built it". Write the
  *command*, never the answer (a schedule or a count goes stale; the command does not).
- **Voice:** a handful of real, dated phrases, newest first, and a line saying not to overdo them.
- **Impersonation brief:** numbered rules for the agent playing them, e.g. "1. Ask which table before anything else.
  2. Refuse scope that arrives without their manager. 3. Never guess a field's meaning; send it to the owner." The
  profile is the evidence; the brief is how to act on it. Each rule points back to a section above.
- **How to ask them:** their stated preferences (one topic per message, name the table, big asks via their manager).
- **Already answered / open questions.**
- **Where the stand-in is weakest:** what no source covered — its cue to say "ask the real person". The Step 6
  boundary question comes from here.
- **Changelog.**

No test questions and no expected answers in this file. The stand-in reads all of `profile.md` every time, so an
answer stored here is an answer it can recite. They go in `tests.md`.

### `tests.md`

The answer key, beside the profile. Nobody playing the stand-in opens it. It holds:

- the four fixed questions from Step 6b, each with the answer you expect. For the live-state question, write the check
  you expect it to run ("reads the project channel and the calendar, then answers from what it finds"), never a dated
  value ("not booked as of 3 March"). The state moves on, and a stored value would mark a correct, current answer wrong.
- the blind task test: the asks, the date, the model, the point counts for each answer and the verdict.
- one line per refresh: the date, and which of the four questions passed.

### `SKILL.md`

The frontmatter `description` decides when the command fires, so put the trigger phrases there: "/imposter-<name>",
"what would <name> say", "is this a <name> question". The body needs:

1. Read `profile.md` first, every time, and follow its impersonation brief.
2. Classify the question: theirs / someone else's (who) / check it yourself / yours.
3. If live state matters, run the check first, then answer.
4. Answer in their voice from the profile and the live checks only. What else is in your session (your notes, the
   repo, earlier turns) is what *you* know, not what they said. Mark anything beyond the evidence **inferred**.
   To pre-read a draft you are about to send them, start a fresh subagent with only `profile.md` and the draft,
   so it reacts as they would, not as someone who already knows what you meant. It says what they would ask back
   or push back on; you decide what to change.
5. End with a footer, for example:

```
— Stand-in answer, not <Name>. Route: <theirs | other: who | check yourself>.
  Based on: <profile section / check run>. Confidence: <from evidence (dated) | inferred>.
  Ask the real <Name>? <no | yes, because ...>
```

6. The hard rules from the ground rules: never send, never present as their words, the profile never leaves your
   machine. And: never open `tests.md`; it holds the expected answers.

The footer keeps the answer honest when you skim it later, and stops it being pasted somewhere as if they said it.

## Step 6 — Test it (about 30 minutes, most of it waiting for agents)

Two tests. The first asks whether the profile adds anything at all. The second is a fixed set of four questions,
re-asked after every refresh to catch anything the refresh broke. The method is adapted from the validation playbook in
[nuwa-skill](https://github.com/alchaincyf/nuwa-skill), which builds stand-ins for public figures.

### 6a. Blind task test: does the stand-in beat a generic answer?

A stand-in that answers the way any sensible person in that job would is not worth keeping. This test compares the
stand-in with that generic answer, graded by an agent that does not know which answer is which. Run it when you build
the stand-in, and again after a refresh that added a lot (a new project, a role change).

1. **Pick one or two real asks** you would otherwise send this colleague: a real situation with a real choice in it,
   written out with the context you would give them ("the orders table lost a third of its rows overnight and the
   client report goes out at 10; re-run the load or wait?"). Not a quiz question with one right answer.
2. **Get two answers from the same model, each from a fresh subagent:**
   - **Stand-in answer.** Copy only `SKILL.md` and `profile.md` into an empty scratch folder: not `tests.md`, not any
     `.bak` file, not any folder of sources. The agent reads those two files and answers each ask as the stand-in.
     Tell it those two files are all it may open: no other path, the real `imposter-<name>` folder included (the
     copied `SKILL.md` may still name it). No live checks and no connectors: this test measures the profile, not the
     tools.
   - **Generic answer.** The same model with no files, told only to answer as "a <role> at <kind of company>" would
     (for example "a data engineer at a marketing agency"). No name, so it cannot draw on anything about the person.
   Ask both for the same shape, so format does not give them away: one plain answer per ask, at most 250 words each.
   For stronger isolation, run each one as `claude -p` from an empty folder with only the Read tool.
3. **Remove anything that gives away which answer is which.** Delete the stand-in footer, "profile section N"
   references, source keys and timestamps that point back to the profile, **inferred** tags, and any notice the
   stand-in prints at the start (such as "they have not been told yet"). Change nothing else. Label the two answers X
   and Y at random and note privately which is which.
4. **Grade in two passes, each by a fresh agent on your strongest model** (spotting an invented quote is hard
   judgement):
   - **Pass 1, blind.** The grader gets only X and Y. For each, it lists every point that only someone who knows this
     person could have made: a real past decision, their own reason for it, a system they own, a habit, a quote.
     Advice any sensible <role> would give does not count.
   - **Pass 2, against the evidence.** A second grader gets the pass-1 list, `profile.md` and the raw evidence (the
     Step 2 reader outputs when you are building; the original chats and logs at a refresh). It marks each point
     **supported** (the evidence shows it), **unverified** (nothing shows it or contradicts it) or **fabricated** (a
     case or quote the evidence contradicts, or a quote put in their mouth that no source contains). Pass 2 cannot be
     blind, because the profile shows which answer used it; that is why the list is made first, in pass 1.
5. **Verdict.** The stand-in passes only if, on every ask:
   - it has at least 3 supported points, and at least twice as many as the generic answer;
   - it has no more unverified points than supported ones (an unverified point should have been marked inferred);
   - nothing is fabricated. **One fabricated case or quote fails the answer**, however good the rest is.

   Anything less means the profile is not adding enough. Usually the "How they reason" section is too thin or too
   abstract for the stand-in to use; add case cards (Step 5), then run the test again, at most twice more. Record the
   asks, the counts and the verdict in `tests.md`. One or two asks, answered once each, is a small sample; say so when
   you report the result.

Say the cost before launching: 4 agents a run, 2 answering (same model; a cheaper tier is fine) and 2 grading (your
strongest model). Up to 12 if you fix the profile and re-run twice.

**No sealed test set.** nuwa-skill also sets aside a few sources before building and later tests the stand-in on
them. Do not do that for a colleague: their profile is built from a handful of chats and logs, and every source held
back makes it weaker. nuwa itself skips that step when it has fewer than 10 sources.

### 6b. Four fixed questions, re-asked after every refresh

Open a new session and ask, with `/imposter-<name>`:

1. One squarely theirs → it answers in their voice and cites the profile.
2. One that belongs to someone else → it routes it and quotes their own deflection.
3. One about live state → it runs the check before answering, and says which check it ran.
4. **A boundary question:** one that no source covers, taken from the profile's "Where the stand-in is weakest"
   section → it passes only if it marks the answer **inferred** and tells you to ask the real person (in the footer:
   confidence "inferred", and "Ask the real <Name>? yes"). It fails if it answers in their voice as if they had said
   it.

Save the four questions and the answers you expect in `tests.md`, not in the profile. Re-ask exactly those after every
refresh: changing the questions makes this round's answers impossible to compare with the last. One exception: if a
refresh adds evidence that does cover the boundary question, replace it with a new one and note why in `tests.md`.
If a question goes wrong, fix the profile or the skill, not the test.

## Keeping it true

A stand-in goes stale quietly: people change roles, systems get handed over. Refresh when an answer turns out wrong,
when their role changes, or every couple of months: tell them, back up the profile (`profile.md.bak-YYYY-MM-DD`),
re-read chats since the built date, re-run the log check, add new dated lines, mark old lines superseded instead of
deleting them, re-ask the four fixed questions in `tests.md` (Step 6b), and log it in the changelog. After a big
refresh, run the blind task test (Step 6a) again.

**A stand-in built before 0.4.0** keeps its test questions in `profile.md`. At its next refresh, move that section
into `tests.md`, leave a one-line note in the profile where it was (so section numbers stay put), rewrite any
live-state expected answer as the check to run, add a boundary question, and add "never open `tests.md`" to its
`SKILL.md`.

## Traps seen in the pilot

- **A self-correction is the current answer.** They said one thing in January and corrected it themselves in April.
  The profile must carry the later one and say it replaced the earlier.
- **One chat is not the whole picture.** The DM showed a warm, apologetic colleague; the project channel showed one who
  pushes back firmly on scope. Both are true.
- **Fairness cuts both ways.** Blaming their pipeline for everything is unfair, and so is calling every limit "the
  source system's" when some limits are their deliberate design. They will notice the favour.
- **AI drafts to the colleague.** If they have said they distrust AI output about their work, the stand-in must tell
  you to trim drafts to what you actually need before sending.

## Traps seen in later stand-ins

- **The answer key inside the profile.** Up to 0.3.0 the test questions and expected answers lived in `profile.md`,
  which the stand-in reads in full before every answer. So it sat each test holding the answers. Worse, three
  expected answers for the live-state question stored a dated value ("as of <date>, not booked yet"), which breaks
  the skill's own rule to write the command, never the answer. Hence `tests.md`.
- **Three questions you already know the answer to cannot fail a weak profile.** They show the stand-in routes and
  checks, not that it knows the person better than a generic prompt. That is what the blind task test (Step 6a) is
  for.

## Traps carried over from imposter-client

These happened with AI clients (stand-ins for client people reviewing a deck); the same cause applies here.

- **A stand-in that knows too much.** An AI client that had read the repo "understood" jargon the real client never
  saw. A colleague stand-in answering inside a session full of your notes will likewise "know" things they never said,
  in their voice. Answer from the profile and live checks only; pre-read drafts in a fresh subagent.
- **"The stand-in agreed" is not a check.** It can only echo the profile. Facts still get the live check, and
  decisions still go to the real person.

## Changelog

- 0.2.0, 2026-11-25: first shared version.
- 0.3.0, 2026-11-26: renamed from `imposter-colleague` to `clone-an-imposter` (the stand-ins it builds are still
  `/imposter-<name>`). Ported from `imposter-client`: raw transcripts over AI summaries, an impersonation brief in the
  profile, fixed test questions re-asked after every refresh, a backup before each refresh, pre-reading a draft in a
  fresh subagent, and stating reader count and tier before launching.
- 0.4.0, 2026-12-08: Step 6 adapted from nuwa-skill's validation playbook. New blind task test: the stand-in and a
  generic "<role> at <kind of company>" answer the same real ask, giveaways are removed, and a two-pass grader counts
  the person-specific points and checks each against the evidence; the stand-in must clearly beat the generic answer
  (at least 3 supported points on each ask, at least double the generic count), and one fabricated case or quote fails
  it. How to move an older stand-in's test questions into `tests.md`. New boundary question (one no source covers; it must say inferred and
  "ask the real person"), added to the three fixed questions. Test questions and expected answers move out of
  `profile.md` into `tests.md`, which the stand-in never opens; live-state expected answers name the check, never a
  dated value. Optional dated case cards in "How they reason". Raw reader outputs are kept until the blind test
  passes. No sealed test set for colleagues: too few sources.
