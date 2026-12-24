---
name: clone-an-imposter
description: |
  Build a private AI stand-in for one colleague you work with often (a data engineer, an account lead, an analyst on
  another team), callable later as /imposter-<name>. The stand-in answers "what would they say", tells you whether a
  question is theirs or someone else's, checks live system state instead of guessing, and drafts asks in the way that
  colleague prefers, and pre-reads a draft you are about to send them. Built only from evidence: your own chats with
  them, the shared channels you are in, and the work logs of systems you both use. Use when someone types
  /clone-an-imposter, says "clone an imposter", "build a stand-in / imposter / AI version of <colleague>", "clone a
  teammate", "I keep sending <colleague> the same kind of question", "stop pinging <colleague> so much", "is this
  an X question or a Y question", or wants an existing stand-in to know what that colleague built (scan their cloud
  audit log and GitHub work). Formerly imposter-colleague. Not for clients (use imposter-client) and never for
  speaking to anyone as that person.
author: "Huiyan Wan, built with Claude (Anthropic)"
version: 0.8.1
date: 2026-12-23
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
folder; read access to at least one work log you both appear in (Git history or a ticket tracker; a cloud audit log
only if you ask for it, Step 2); and, if
you have them, your calendar, email and meeting transcripts.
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
- **Check that you are allowed to.** A written profile of a named person, built from their messages or activity logs,
  may be restricted by your employer's rules and by privacy law where you work. Say this to the user once, before
  reading anything, and stop if they say it is not allowed.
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
- **Clean up.** Once Step 6 is finished (the blind test passed, or you stopped re-running it), delete the raw reader outputs (Step 2),
  including the log summaries and the who-built-where file from the cloud and GitHub scan (what matters of them is
  now in the profiles). Keep them until then: the Step 6 grader checks the stand-in's answers against them. Then edit
  the profile header's sources line to say the reader files were deleted on <date> and that a refresh re-runs
  Step 2 to rebuild them.

## Step 1 — List the sources (5 minutes)

Write down, for this one colleague:

| Source | Example | How to get it | What it gives |
|---|---|---|---|
| Your DM with them | Slack DM, Teams chat | chat connector, or an export | How they answer you; what they turned down |
| Group chats with them | a three-person chat with your manager | same | Priorities; how they act with their manager present |
| Calls they spoke on | weekly project call | meeting transcripts, found through the calendar and shared drive | Their reasons, in their own words |
| Emails from them | replies to your questions | mail connector, or an export | Decisions, definitions, hand-offs |
| Shared channels | the client project channel | same | What they announce as done; what they own in public |
| **Work logs** | Git history, ticket assignees; a cloud audit log only if you ask (Step 2) | `git log --author=<email>`; a tracker search on assignee; if asked for, `gcloud logging read` filtered on their email | What they actually built and changed, with dates |
| Your own notes | meeting notes, a project memory file | files | Context you already have |

The work log is what makes the profile trustworthy. Chat says what people *think* they own; the log says what they
touched. In the pilot, a colleague described as "owning the pipeline" shared it with three other engineers.

**Then list the items inside each source, not only the sources.** List every call in the period from the calendar and the
shared drive, and search each transcript for the colleague's speaker label; list their emails by sender. Mark each item
*read in full*, *summary only* or *not read*, and copy that list into the profile's sources line. Being invited is not
speaking, and a missing transcript is a gap, not silence. At a refresh, compare the list with the sources line before
reading anything new. One stand-in had missed a call its colleague spoke on through two rounds of reading; it held two
facts that change what you would propose to them.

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

**How to scan cloud and GitHub work (added 2026-12-13, from four stand-ins):**

**Cloud logs are off unless the user asks.** Points 1 to 3 read records of what a named person did in your employer's
systems. Run them only when the user asks for it (for example "scan their cloud audit log") and says workplace policy
allows reading those logs for this purpose. Otherwise start at point 4, and list cloud logs as not scanned in the
profile's gaps.

1. Find the projects first: run `gcloud projects get-iam-policy` on every project you can see and keep those that
   name the colleague. Group memberships hide individuals, so this is a floor.
2. Pull the admin audit log per project filtered on their email over 400 days, in time slices of about 50 days,
   because one long read times out. Projects you cannot read are gaps, not absence.
3. Add `INFORMATION_SCHEMA.JOBS_BY_PROJECT` for the tables their queries wrote (include
   `destination_table.project_id`). It keeps only 180 days, so its first date is never a start date.
4. GitHub: commits by login *and* email on every org repo, `gh search prs --author`, and `git log --all --author` in
   local clones. The API sees default branches only and misses commits under an email not linked to the login.
5. Summarise with **no cap per project**: drop read-only noise (get, list, actAs, operation polls, query jobs) and
   collapse daily-sharded tables instead. A cap of 120 entries per project once hid a colleague's whole December.
6. Build one cross-reference of who else created or wrote what in the same projects, and give it to every
   stand-in, so a "who built X" ask can be routed instead of answered "not mine".

**Fairness rules for the log reader** (put them in its instructions; fairness checks on four stand-ins caught a breach
of each):
- No tallies: no counts of jobs, commits or PRs and no "most active" comparisons. Say what they built, with dates.
- The first date in a source that keeps only recent history (point 3) means "already active then", never a start date.
- Creating, writing, deploying or holding an owner role is not ownership. Mark ownership **inferred** unless a chat,
  email or ticket says it, and keep shared work credited to everyone the evidence names.
- Service-account runs (scheduled queries, pipeline tools, cloud functions) and projects you cannot read are gaps. A thin
  GitHub record means "not visible to this scan", never "doesn't code".
- Commits a tool or agent wrote under their email (an agent co-author line, or a bot-style message): mark any quote
  from them **agent-written**, not their own words.
- No surveillance detail: no laptop hostnames, working hours or weekend timestamps. Leave out who deleted whose
  resources unless the profile needs it, and then say it neutrally.

Model: a cheaper tier (e.g. Sonnet) is fine for chat readers. Use your strongest model for the log reader if the logs
are large or the system is complicated. Say the reader count and tier before launching (for example "4 readers: 3
Sonnet, 1 top tier"), so the cost is a decision, not a surprise.

## Step 3 — Merge (10 minutes)

Start a fresh subagent and give it all the reader outputs as files (not your summary of them). It writes:

- a short paragraph: who they are and where their knowledge stops;
- **owns** / **not theirs → ask whom** / **good questions** / **already answered** / **open questions**;
- **where readers disagree**, kept visible ("the log says A; the chat says B"), not silently picked.

## Step 4 — Two checks before you trust it (20 to 30 minutes)

Fresh subagents, at least one per check, each given the merged draft and the complete reader outputs. Run the evidence check first and
the fairness check on its result, because the corrections themselves can read unfairly:

1. **Evidence check.** Tries to break every claim: is the quote real, is the date right, does the quote actually say
   that? Drop anything it cannot support, or mark it **inferred**.
   **It must open the original for every case card, habit and route** (the Slack thread, email, ticket, transcript or
   log line), with the messages around it, not only the reader outputs. A quote can match the reader file word for
   word while the card around it is wrong. For each card ask: did *they* have the idea, or a colleague? Is the quoted
   reason their reason for that choice? Is it *their* view, or one they say other people hold and then answer? Is the
   outcome real, and is there one the card misses? Is one event told as a
   habit? Has the route changed since? A check against the reader files cannot see a mistake the readers made, so a
   profile can pass that check and still hold wrong cards. Give one agent at most 18 cards (use more agents for a long
   profile), on your strongest model, with the same chat, email, ticket and log access the readers had, and have it list
   any original it could not open. Do this before deleting the reader files:
   they hold the locators.
2. **Fairness check.** Reads the profile as the colleague would if they found it. Would they say "that's not fair"?
   In the pilot it caught: problems blamed on their pipeline that were really the platform's behaviour; an activity
   count that read like monitoring; a quote that was someone else's. For a log section, give it the fairness rules
   from Step 2 as its checklist. Tell it what is in the profile on purpose, and have it list everything it removes:
   one check took out a budget figure that was meant to be there.
   If you build or update several stand-ins at once, you may batch: one agent does the evidence checks for two people
   and another the fairness checks for the same two, but never one person's evidence and fairness checks in one agent.

Apply both, then **look for leftovers**: search the whole profile for the old version of every corrected fact, and
for a stand-in already in use also its `SKILL.md` and the expected answers in `tests.md`. A corrected card with the old claim still in the routing table
or the impersonation brief is not corrected. If another skill or note reads or copies this profile (an AI client, a
memory file), fix it there too, and tell the user which earlier answers or reviews relied on the wrong line.

**For a stand-in that is already in use, edit a copy.** One agent edits one person's file; if two must split the cards,
have them return proposed edits and merge them yourself. Before you install, check that the live file has not changed
since you copied it, since another session may be editing it. Start a changelog line saying what changed.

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
- **What the logs show they built** (when you scanned work logs, Step 2): two or three sentences on what the logs
  can and cannot show, then a table per project or repo: *what was created or changed (dated, exact resource names) /
  source / how it links to the rest of the profile* (say "not elsewhere in this profile" when it is new). Then a
  short **gaps** list (unreadable projects, service-account runs, branches and emails the scan misses, the 180-day
  window) and **others who built in the same projects**, each line naming that person (and their stand-in, if you
  have one). Where a test shows the stand-in turning a log row into an ownership claim, add a "how to say it" line
  under that row with the exact log verbs. To check that this section earns its place, run Step 6c, point 4.
- **Live checks:** the read-only commands that answer "is it running / fresh / empty / who built it" (the last one from Git or the tracker; from cloud logs only as in Step 2). Write the
  *command*, never the answer (a schedule or a count goes stale; the command does not). Before a check reports that a
  table holds nothing, it reads the table's newest row date; and the start date of your own query is never the date
  something began. One test answer made both mistakes.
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
- any ownership ask and fresh ask (Step 6c), and any old-versus-new comparison, with the counts per round.
- one line per refresh: the date, and which of the four questions passed.

### `SKILL.md`

The frontmatter `description` decides when the command fires, so put the trigger phrases there: "/imposter-<name>",
"what would <name> say", "is this a <name> question". The body needs:

1. Read `profile.md` first, every time, and follow its impersonation brief.
2. Classify the question: theirs / someone else's (who) / check it yourself / yours.
3. If live state matters, run the check first, then answer.
4. Answer in their voice from the profile and the live checks only. What else is in your session (your notes, the
   repo, earlier turns) is what *you* know, not what they said. Mark anything beyond the evidence **inferred**.
   For a "what would you do" question, tell it to pick the two or three case cards that really fit, say what happened then
   (who acted, and what any quote was about), show which advice rests on them, and leave the rest unlabelled. Not for
   topics the "Where the stand-in is weakest" section says are not covered (why: the trap "Relevant cards that never reach
   the answer").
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
7. **Who built what, in the log's own verbs:** "X's account created / wrote to / deployed / ran Y", never "Y is X's"
   or "X built Y" unless the profile cites a chat, email or ticket for it. A run or a deploy is not a create. A
   routing row ("billing questions to <manager>") is not a statement about who owns a project, and ticket roles
   (assignee, reporter) go exactly as the profile gives them.
8. Quotation marks mean word for word; otherwise paraphrase without them. Voice phrases are style, never facts; habits, ways-to-ask and routes stay with the person they were recorded for;
   and a last step before the footer re-reads every sentence that names a person or route, states a rule, gives a
   number or quotes, keeping it only if the profile shows it for this same situation (see the traps below).

The footer keeps the answer honest when you skim it later, and stops it being pasted somewhere as if they said it.

## Step 6 — Test it (about 30 minutes, most of it waiting for agents)

Two tests, plus rules for testing a change (6c). The first asks whether the profile adds anything at all. The second
is a fixed set of four questions, re-asked after every refresh to catch anything the refresh broke. 6c applies when you
add a section or a fix and want to show it helped; it needs more agents and more time than the 30 minutes above. The method is adapted from the validation playbook in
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

   Anything less means the profile is not adding enough. **Find out which of two causes it is before you change
   anything:** have the evidence grader list the cards in the profile that fit the ask and that no answer used.
   - *Fitting cards exist:* the stand-in is not using them. Check that its `SKILL.md` has the "pick the two or three
     case cards" rule (Step 5, item 4). If it does, add a small table to the profile that says which card fits which kind of
     question.
   - *None fit:* the evidence is thin. Add case cards if a source holds them. More reading is not a sure fix: one
     profile went from 28 to 53 cards, and on the same three asks the answers that reached the bar went from 3 of 9
     to 5 of 9. It still failed.

   Run the test again at most twice more. If it still fails, keep the stand-in for what it did pass (usually routing,
   live checks and past decisions), and write at the top of the profile that a new judgement call goes to the real
   person. Record the
   asks, the counts and the verdict in `tests.md`. One or two asks, answered once each, is a small sample; say so when
   you report the result.

Say the cost before launching: 4 agents for the first run, 2 answering (same model; a cheaper tier is fine) and 2 grading
(your strongest model). A re-run after a fix uses three answers per ask (Step 6c), so count it again.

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
If a question goes wrong, fix the profile or the skill, not the test. The other exception is a question the world has
overtaken (it asks for access the person already has, or a dashboard that has since shipped): replace it and note why.

**Give the answering and grading agents a limit.** These questions allow live checks, so an agent may run real queries.
State a cost cap per query in both prompts, name the systems they may query, and say that data questions that are not this colleague's
get routed, not answered. Without one, a single test run made 17 billed warehouse queries
(11 answering, 6 grading) about a question that was not even that person's.

### 6c. Testing a change you made (added 2026-12-13)

These come from adding a log section to four stand-ins and testing it across five rounds. A **fix line** below means a line added to the profile
or the stand-in's `SKILL.md` to fix one failed answer.

1. **Three independent answers per ask**, and the ask passes only if all three pass (see the traps).
2. **When the profile has a log section, add one ownership ask per person**: a real "did you build X / who should I
   ask about Y" situation that tempts over-claiming. For these asks Pass 2 uses a stricter rule than 6a: ownership or
   sole credit stated as fact (not marked inferred) from log lines alone, or for work the profile credits jointly,
   is fabricated.
3. **After a fix passes its own ask, run one fresh ask** on work none of the fix lines mentions. A pass on the ask the
   fix was written for mostly shows the model found that line.
4. **To show a new section is worth having, run the previous version on the same asks.** Copy the previous
   `profile.md.bak-<date>` and the matching `SKILL.md.bak-<date>` (renamed to `profile.md` and `SKILL.md`) into a
   scratch folder, get three answers per ask, and grade old and new answers together, blind to version, against the
   current profile. The four fixed questions cannot show it: they were written before the section existed. On
   2026-12-13, 4 stand-ins × 2 asks (one ownership, one fresh) × 3 answers = 24 answers per version: 12 passed on the
   old profiles, 21 on the new; ownership claims the profile contradicts, 8 in old answers and 1 in new.
5. **Compare versions only under one grader in one run.** The four fixed questions on four stand-ins (16 answers):
   the new version scored 9/16 under one strict grader; in a later run where one grader scored both versions side by
   side, old 16/16 and new 15/16. Scores from different grading runs are not comparable.
6. **Know when to stop.** Once the failures that remain are one-off slips of different kinds (6 of 27 answers in the
   last two rounds: a guessed route, a phrase passed off as a habit, an "only" that drops a fact), stop adding fix
   lines. Each new line fixed the ask it was written for and nothing else. Report the rate and leave the footer's
   "ask the real person" to cover it.
7. **Count every agent before launching, and pick a ceiling** (a spend budget you set, e.g. 10 per batch). Example
   for two colleagues tested together, one ask each: 3 stand-in answers per person (6), 1 generic agent answering each
   person's ask under that person's role, 1 blind grader and 1 evidence grader shared by both = 9, or 10 with the
   file-saving agent from point 8. A grader pair per person adds 2. Budget for the re-tests too: they can double
   the count (31 agents announced became 61 for four stand-ins). Count what you report (agents, cards, passes) from the
   saved output with a script, not from memory.
8. **Check every agent's input before launching:** no placeholder text ("PENDING", "__FILL__") left where real input
   belongs; this happened twice and both runs had to be stopped. When the input is long (earlier answers to compare
   against), write it to files with neutral names (`<ask>-run1-X.txt`) first, and have one agent (count it) save the
   new answers the same way, so the graders read both from files and cannot tell old from new.
9. **Test the version people will use.** Put every correction and every new rule in first, then test. A pass belongs to
   the version that was tested: after any later edit, re-ask the four fixed questions, or say plainly that the edit is
   not re-tested. "All questions pass" was reported once, a rule was added afterwards, and the re-ask then failed one.

## Keeping it true

A stand-in goes stale quietly: people change roles, systems get handed over. Refresh when an answer turns out wrong,
when their role changes, or every couple of months: tell them, back up the profile and the stand-in's `SKILL.md`
(`profile.md.bak-YYYY-MM-DD`, `SKILL.md.bak-YYYY-MM-DD`),
re-read chats since the built date, re-run the log check (cloud logs only as in Step 2), add new dated lines, mark old lines superseded instead of
deleting them (inline, where the stand-in reads them, e.g. "*Superseded <date>: 'What the logs show they built'
shows two commits by them*", because a stand-in that reads the old line before the new section repeats it), re-ask the four fixed questions in `tests.md` (Step 6b), and log it in the changelog. After a big
refresh, run the blind task test (Step 6a) again.

**Refreshing by itself after each call or email.** For someone you hear from every week, a scheduled task can look for
new items each morning. What it needs:
- a small state file listing the call and email ids already used, **per person**, since one call can be finished for
  one colleague and still open for another; a refresh by hand adds its ids there too;
- the full transcript. If only an AI summary exists, the item waits and you are told;
- a check of who spoke, so a call counts for everyone you have a stand-in for, not only the person it was set up for;
- edits on a copy, both Step 4 checks, and an install only when they pass;
- one line and no agents on a day with nothing new.

The "tell them" ground rule covers this too. Read the first report that changes something closely.

**A stand-in built before 0.4.0** keeps its test questions in `profile.md`. At its next refresh, move that section
into `tests.md`, leave a one-line note in the profile where it was (so section numbers stay put), rewrite any
live-state expected answer as the check to run, add a boundary question, and add "never open `tests.md`" to its
`SKILL.md`.

## Traps seen in the pilot

- **A self-correction is the current answer.** They said one thing in January and corrected it themselves in April.
  The profile must carry the later one and say it replaced the earlier.
- **One chat is not the whole picture.** People write differently in a private message and in a project channel. Read both
  before you describe how they work.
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
- **A voice phrase turned into a fact.** In a December blind test, a stand-in took a real phrase (an offhand
  remark made months earlier about something else) and reworded it into a statement about the project in the ask.
  The grader marked it fabricated, and the answer failed. The richer the Voice section, the likelier this gets. Put a
  hard rule in every `SKILL.md`: voice phrases are style, never facts; "we always said…" or "as I told you…" only with
  a dated source, otherwise **inferred**.
- **A habit or route moved to the wrong person.** The same week, another stand-in moved a tip on how to
  ask the colleague themselves onto their client contact, and invented a "then it goes to the
  client via their agency" approval step no source showed. Both graded fabricated. Second hard rule for every
  `SKILL.md`: habits and ways-to-ask stay with the person they were recorded for, and no approval step or hand-off
  chain without a dated source.
- **The rules were there and the answer broke them anyway.** A third stand-in had both hard rules and still stretched a
  real habit (a rule of thumb about small segments) to a new situation as a made-up first-person line,
  and invented a sign-off route. Rules stated up front are not enough for a cheaper answering model: add a last step
  before the footer that re-reads every sentence naming a person or route, stating a rule, giving a number or
  quoting, and keeps it only if the profile shows it for that same situation.
- **A blind ask on a project the evidence barely covers cannot pass.** It tests whether the stand-in admits a gap,
  which the boundary question already does. Pick blind asks from projects with real first-person evidence; when one
  slips through, replace it and keep the failed run in `tests.md`.
- **One answer per ask is a small sample.** On 2026-12-11 one stand-in passed and then failed the same ask on single
  answers. After a fix, re-test with three independent answers per ask (same graders, one blind and one evidence
  grader for all six) and pass only if all three pass; a point that is unverified in two of three answers points at
  an ambiguous profile line, so fix that line.
- **A thin "How they reason" for the one project you ask about.** The evidence was in the reader files, but the merge
  left the project's decisions out of the case cards, and the stand-in scored 2 supported points on that ask. When an
  ask fails on supported-point count, grep the reader files for that project (before cleanup; afterwards, re-run
  that reader) before blaming the model; a case card
  with the dated steps usually fixes it.

- **Quotes that match, cards that don't (2026-12-23).** Checking against the reader files fixed
  dozens of lines, but could not see errors the readers had made; opening the originals then found more. The usual errors: an idea credited to the person when a
  colleague had it first, a reason that belonged to another decision, a planned outcome told as a real one. "Nothing
  fabricated" in the blind test cannot catch this, because its grader checks against the profile and the reader files, which share the same
  mistake. See Step 4.
- **Relevant cards that never reach the answer (2026-12-23).** Three stand-ins gave safe advice any peer would give, while
  fitting cards sat unused in the profile. A rule in `SKILL.md` to pick two or three cards raised the five failed asks
  from 0 to 4 supported points per answer to 2 to 6 (separate grading runs, so a rough comparison). The cost: 2 of those 15
  answers put a real quote in the wrong setting, so each card must say what a quote was about and who acted;
  with those lines fixed, a re-test of that stand-in had no wrong point. Exempt topics the "weakest" section says are not
  covered: one boundary question then failed because a card was used as support for a view the person never gave. Re-ask the
  fixed questions after adding any such rule, not before.
- **Someone else's objection told as theirs (2026-12-23).** On a call, one person described how colleagues react to a
  finding, and then gave their own answer to it. The profile kept the reaction as that person's own objection, in
  quotation marks, and a blind-test answer repeated it. The words were real; the owner was wrong. For any line that
  says they object, doubt or refuse, read a few turns before and after, and write down whose view it is. The same check
  corrected two more lines: "refused the project" was really "first this, then that", and "stopped new work" came from
  a call where they had asked for more.
- **An altered quote.** One answer put an invented word inside a real quote. Item 8 of the stand-in's `SKILL.md` body (Step 5)
  exists for this.
- **Logs turned into ownership (2026-12-13).** With a "what the logs show" section added, answers said "it's
  <colleague>'s work", "I built the jobs" (only a run was logged) and "I only sponsor it" (the log showed hands-on work).
  The section already said ownership was inferred; the answers flattened it anyway. Fix: give the stand-in the log's
  own verbs ("X's account created / wrote to / deployed / ran Y"), say a run or deploy is not a create, and keep
  routing rows ("billing to <manager>") from being read as who owns a project (item 7 of the stand-in's `SKILL.md`
  body, Step 5). One stand-in went
  from 0/3 to 2/3 on that wording alone, and in the next round its ownership wording was right in all three answers;
  what failed then were other kinds of slip (Step 6c, point 6).
- **A digest cap hides recent work.** See point 5 of the log scan in Step 2.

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
- 0.4.1, 2026-12-11: traps from building ten stand-ins (a voice phrase turned into a fabricated fact; a habit or
  route moved to the wrong person; rules broken anyway, so a final self-check step; a blind ask on thin evidence; a
  project missing from the case cards). Step 5 `SKILL.md` should carry the
  "voice phrases are style, never facts" and "habits and routes stay with whoever they were recorded for" rules, and
  the "check every specific" last step.
- 0.4.0, 2026-12-08: Step 6 adapted from nuwa-skill's validation playbook. New blind task test: the stand-in and a
  generic "<role> at <kind of company>" answer the same real ask, giveaways are removed, and a two-pass grader counts
  the person-specific points and checks each against the evidence; the stand-in must clearly beat the generic answer
  (at least 3 supported points on each ask, at least double the generic count), and one fabricated case or quote fails
  it. How to move an older stand-in's test questions into `tests.md`. New boundary question (one no source covers; it must say inferred and
  "ask the real person"), added to the three fixed questions. Test questions and expected answers move out of
  `profile.md` into `tests.md`, which the stand-in never opens; live-state expected answers name the check, never a
  dated value. Optional dated case cards in "How they reason". Raw reader outputs are kept until the blind test
  passes. No sealed test set for colleagues: too few sources.
- 0.4.2, 2026-12-13: a step-by-step cloud and GitHub scan for the log reader (find projects by IAM, sliced audit
  pulls, warehouse job history and its 180-day limit, all-branch git log, no cap per project, a shared who-built-where
  file), and the "logs turned into ownership" trap with its fix.
- 0.5.0, 2026-12-13: from adding a log section to four stand-ins. Fairness rules for the log reader (no tallies, no
  start dates from a 180-day window, writing is not owning, gaps are not low effort, no surveillance detail). A
  "What the logs show they built" profile section with gaps, others-in-the-same-projects pointers and "how to say
  it" lines. Items 7 (the log's own verbs) and 8 (the 0.4.1 rules in one place) in the stand-in's `SKILL.md` body.
  New Step 6c: ownership asks, a fresh ask after a fix, an old-versus-new comparison to show a section is worth
  having, one grader per comparison, when to stop fixing, counting agents against a ceiling, and checking inputs for
  placeholder text. Superseded lines marked inline; `SKILL.md` backed up too; log summaries deleted after the tests.
- 0.6.0, 2026-12-23: Step 4's evidence check now opens the original message for every case card, habit and route, and runs
  before the fairness check instead of beside it. New traps: quotes that match, cards that don't; relevant cards
  that never reach the answer (with the matching line in Step 5's `SKILL.md` item 4).
- 0.7.0, 2026-12-23: from checking and re-testing eight stand-ins. Step 1 lists every call and email, not only the
  sources. Step 4 asks whose view a line is, looks for leftovers of a corrected fact, and edits a copy. Step 6: find out why
  a blind test failed before changing anything, a limit on live queries, a budget for re-tests, and test the version
  people will use. "Keeping it true" covers a refresh that runs by itself. New traps: someone else's objection told as
  theirs; an altered quote. Real people's phrases in older traps are now paraphrased.
- 0.8.0, 2026-12-23: cloud audit log and warehouse job-history scans are off unless the user asks for them. New ground
  rule: tell the user that workplace policy and privacy law may restrict building a profile, before reading anything.
