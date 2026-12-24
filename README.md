# clone-an-imposter

**Before you interrupt a busy colleague: is this question theirs, and can you check it yourself?**

A Claude Code skill that builds a private AI stand-in for one colleague you work with often, from what they actually
said and did. Ask the stand-in first: it says whether the question is theirs or someone else's, runs a read-only check
when live state matters, and drafts the ask the way they like to get it. For people who depend on a busy colleague,
have a long chat history with them, and work somewhere that allows this.

**The check:** each stand-in is tested blind against a generic answer for the same job (Step 6 below). If it does not
clearly win, the skill says to send new judgement calls to the real person. No success rate is published here, because
the stand-ins this was developed on are private. Nobody has yet measured how many questions a stand-in saves the
real person.

> **Check your workplace policy first.** This writes a profile of a named person from their messages. Your employer's
> rules and privacy law where you work may restrict that. The skill's rules also ask you to tell the colleague before
> you build it, and to stop if they say no. Cloud audit logs are not read unless you ask for it.

[![Tests](https://github.com/wan-huiyan/clone-an-imposter/actions/workflows/test.yml/badge.svg)](https://github.com/wan-huiyan/clone-an-imposter/actions/workflows/test.yml)
![license](https://img.shields.io/badge/license-MIT-blue)
![Claude Code](https://img.shields.io/badge/Claude_Code-skill-orange)

![From chats and work logs to a stand-in that sorts your questions](docs/demo.gif)

53-second demo ([MP4, full resolution](docs/demo.mp4)). "Sam" and every question in it are examples.

## Why

Many questions you send a busy colleague are not theirs (what a field *means* is a business question, not one for the
engineer who imported it), or you could answer them yourself with one command they would have run anyway. A stand-in
built from their real words is meant to filter those out. The questions that are left reach them the way they like: one topic, the
exact table, what you already checked.

A stand-in is only as good as its evidence. A check against reading notes cannot catch a mistake the notes already
hold, so the skill opens the original message or transcript behind every past decision before it trusts one. When the
author checked 163 past decisions from eight stand-ins this way on 2026-12-23, 126 needed a correction, although the
profiles had already passed a check against the notes. Those stand-ins and their sources are private, so you cannot
check this figure yourself.

## Quick start

An invented example:

```
You:    /clone-an-imposter build a stand-in for Sam, our data engineer
Claude: Lists the sources (your DM with Sam, the project channel, the Git history),
        reads each one, merges them, checks every quote, and writes
        ~/.claude/skills/imposter-sam/SKILL.md + profile.md

You:    /imposter-sam why is the orders table half empty this morning?
Claude: (runs the read-only row-count check first, then answers the way Sam would)
        — Stand-in answer, not Sam. Route: Sam. Based on: live check + profile §4.
          Confidence: from evidence (dated). Ask the real Sam? only if it is still short after 09:00.
```

## Install

**Plugin install (recommended)**

```bash
claude plugin marketplace add wan-huiyan/clone-an-imposter
claude plugin install clone-an-imposter@wan-huiyan-clone-an-imposter
```

**Manual copy**

```bash
git clone --depth 1 https://github.com/wan-huiyan/clone-an-imposter.git /tmp/clone-an-imposter
mkdir -p ~/.claude/skills && cp -R /tmp/clone-an-imposter/plugins/clone-an-imposter/skills/clone-an-imposter ~/.claude/skills/clone-an-imposter
```

**Renamed in 0.3.0.** `imposter-colleague` is now `clone-an-imposter`. The stand-ins it builds keep their
`/imposter-<name>` names. If you installed the plugin before, remove the old one first: `claude plugin uninstall
imposter-colleague@wan-huiyan-imposter-colleague`, then `claude plugin marketplace remove wan-huiyan-imposter-colleague`,
then install as above. `marketplace add` alone keeps the old cached name.

Then, in any Claude Code session: `/clone-an-imposter build a stand-in for <name>`.

## What you get

For each colleague, three private files in `~/.claude/skills/imposter-<name>/`:

| File | What it holds |
|---|---|
| `SKILL.md` | The `/imposter-<name>` command: read the profile, classify the question, check live state, answer, add the stand-in footer; or pre-read a draft you are about to send them |
| `profile.md` | Who they are, what they own, what is not theirs and who to ask instead, how they reason, read-only live checks, voice, an impersonation brief, how to ask them, open questions, where the stand-in is weakest |
| `tests.md` | The answer key the stand-in never opens: four fixed questions with the answers you expect (live-state answers name the check, never a value), and the result of the blind task test |

Every claim in the profile carries a dated quote or a log line; anything else is marked **inferred**.

## How it works

The times are rough estimates, not measurements, and add up to about two hours.

| Step | What happens | Time |
|---|---|---|
| 1. List sources | Your DM, group chats, shared channels, a work log you both appear in (Git history, ticket tracker; a cloud audit log only if you ask), then every call and email in them, each marked read in full, summary only or not read | 5 min |
| 2. Read | One reader per source, each returning the same five lists: does, does not, good questions, deflected, tone | 30–45 min |
| 3. Merge | A fresh agent merges the lists, keeping disagreements between sources visible | 10 min |
| 4. Check | Evidence check (opens the original behind every past decision: is the quote real, was it their idea, is it their view?), then fairness check (would they call it unfair?), then a search for leftovers of anything corrected | 20–30 min |
| 5. Write | The three files | 10 min |
| 6. Test | A blind test: the stand-in and a generic "<role> at <kind of company>" answer the same real ask, and a grader who cannot tell them apart counts the points only someone who knows the person could make, then checks each against the evidence. The stand-in must clearly win, with nothing made up. Then four fixed questions, re-asked after every refresh, including one no source covers | 30 min |

## Ground rules the skill gives Claude

These are written instructions; no program enforces them.

- **Check that you are allowed to.** Workplace policy and privacy law come first.
- **Tell the colleague first.** If they say no, stop. Show them the profile if they ask; delete it if they ask.
- **Private.** The profile never goes in a repo or a shared folder. Share this skill, never your `imposter-<name>` folder.
- **It never speaks for them.** No messages sent, no "X says…" in decks or tickets, never a stand-in for their approval.
- **Your own access only.** Chats you are in, logs you may already read.
- **Work behaviour only.** No health, family, money, complaints about others, or anything said in confidence.

## Limitations

- It is only as good as the chats and logs you can read. A colleague you mostly talk to in person will have a thin profile.
- It goes stale as people change roles. Refresh when an answer turns out wrong or every couple of months.
- It cannot tell you what the colleague *thinks* of something they have never discussed. It says so and points you to the real person.
- Live checks need the same read access the colleague's systems give you; without it, answers fall back to the profile and are marked inferred.

## Requirements

- Claude Code with a chat connector (Slack or Teams), or exported chats saved as files.
- Read access to at least one work log you both appear in (Git history or a ticket tracker is enough).
- Subagents (the Agent tool) make step 2 faster, but you can also read the sources one at a time. The step 6 blind test needs them (or separate `claude -p` runs).

## Related

- [no-ask-left-behind](https://github.com/wan-huiyan/no-ask-left-behind): its `imposter-client` skill builds AI clients for *client* people and uses them to review a deliverable before the client sees it. Several ideas here came from it.
- [nuwa-skill](https://github.com/alchaincyf/nuwa-skill) distils stand-ins for public figures. Step 6 builds on its validation playbook: the blind comparison with a generic answer, the two-pass grading and the boundary question.

## Version history

- **0.8.1** (2026-12-24): updates the bundled description checker. The skill itself is unchanged.
- **0.8.0** (2026-12-23): cloud audit log scans are off unless you ask for them. A workplace-policy warning, in the README and in the skill's ground rules.
- **0.7.0** (2026-12-23): lessons from building, checking and re-testing eight stand-ins. The evidence check opens the original message or transcript behind every past decision: it found errors in profiles that had already passed a check against the notes. The most common error was an idea or a view credited to the wrong person. Also new since 0.4.0: a step-by-step scan of cloud and GitHub work with fairness rules, three independent answers per blind question, how to tell why a blind test failed, a limit on live queries in tests, and how to keep a stand-in fresh after each call or email. (0.4.1 to 0.6.0 were used privately; their changelog is in `SKILL.md`.)
- **0.4.0** (2026-12-08): step 6 builds on nuwa-skill's validation playbook. A blind task test against a generic answer (one fabricated case or quote fails it), a boundary question no source covers, and the test questions moved out of `profile.md` into `tests.md`, which the stand-in never opens. Live-state expected answers name the check, never a dated value. Optional dated case cards in "How they reason".
- **0.3.0** (2026-11-26): renamed from `imposter-colleague`. From `imposter-client`: raw transcripts over AI summaries, an impersonation brief in the profile, fixed test questions re-asked after each refresh, a backup before each refresh, pre-reading a draft in a fresh subagent, reader count and tier stated before launching.
- **0.2.0** (2026-11-25): first shared version. Steps for someone new, ground rules on consent and privacy, examples from a pilot stand-in for a data engineer.

## License

MIT
