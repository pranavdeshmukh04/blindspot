# Blindspot

A Claude Code plugin that reviews a pull request from the side most reviewers skip.

Most AI reviewers read your diff first, so they accept your approach and comment on details. Blindspot adds a planner that never sees your change. It reads only the requirement and the code as it was before, and writes the smallest plan that would solve it. Two more agents read the diff, one for bugs and one for unnecessary code. A judge compares everything and gives you one report:

- what the requirement asked for that the change does not do
- what the change adds that a minimal solution would not need
- which bugs to fix first
- how much shorter the change could be

## Install

```
/plugin marketplace add pranavdeshmukh04/blindspot
/plugin install blindspot@blindspot
```

## Use

```
/blindspot:blindspot                     review the current branch
/blindspot:blindspot 42                  review pull request 42
/blindspot:blindspot --req "add rate limiting to the orders API"
/blindspot:blindspot --req docs/ticket.md
```

The requirement is taken from `--req`, a linked issue, a ticket, or the PR description, in that order. If none is found, Blindspot asks you for one sentence.

Blindspot only reads. It never edits code, commits, or posts comments.

## How it works

| Agent | Sees | Does |
|---|---|---|
| Blind planner | Requirement and the code before the change | Writes the smallest plan that meets the requirement |
| Bug reviewer | Requirement and the diff | Finds code that breaks when it runs |
| Bloat reviewer | The diff | Finds code that can be removed |
| Judge | All three results | Checks findings, merges overlaps, writes the report |

The planner works in a temporary copy of the repository at the commit before your change, so your code is not there for it to read.

## The report

Shortened example from an invented project:

```
BLINDSPOT   #42  Add rate limiting to the orders API

VERDICT     Fix before merge
            2 must fix   2 questions for you   95 lines can go

DO THESE FIRST
1. limiter.go:61   Crash when the client has no API key.
                   Fix: return an error before reading key.Limit.
2. limiter.go:104  Counter is read and written without a lock.
                   Fix: guard with the existing mutex.

DOES THE CHANGE MATCH THE REQUIREMENT?
Asked for, but not found in the change
  - Limit must reset every minute.
In the change, but a minimal solution would not need it
  - redis_store.go: Redis backend. Requirement says single instance.

CAN THIS BE SHORTER?   yes, by about 95 lines
  limiter.go:12-27   16-line comment. 2 lines say the same.     -14

HOW MUCH TO TRUST THIS REPORT
  Behaviour   clear
  Placement   clear
  Planner assumed "per client" means per API key
```

The last section tells you how far to trust the result: how clear the requirement was, what the planner had to assume, and which findings the judge threw out.

## Cost

One run starts three agents. On a small change (one file, about 150 lines) a run used about 230,000 tokens and took under a minute. Most of that is fixed overhead per agent, so small changes cost nearly as much as medium ones.

## Limits

- It needs a requirement to compare against. With a vague one, the "missing" and "not needed" lists are less reliable, and the report says so.
- Borderline findings can change severity between runs.
- The planner is kept blind by instructions and a separate checkout, not by a hard sandbox.
- Other plugins you have installed can influence the agents.
- Tried so far on one deliberately faulty Go file, where it reported all 16 planted faults. Not yet tried on large changes.

## Layout

```
.claude-plugin/     plugin manifest and marketplace file
skills/blindspot/   the skill
```

## Status

Early version. Planned: ranking bugs by whether a test covers the line.

## License

MIT
