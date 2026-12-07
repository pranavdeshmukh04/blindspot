# Blindspot

A Claude Code plugin that reviews a pull request from the side most reviewers skip.

Most AI reviewers read your diff first, so they accept your approach and comment on details. Blindspot adds a planner that never sees your change. It reads only the requirement and the code as it was before, and writes the smallest plan that would solve it. A second agent reads the diff for bugs and unnecessary code. A judge compares everything and gives you one report:

- what the requirement asked for that the change does not do
- what the change adds that a minimal solution would not need
- where the change differs from what the requirement says
- which bugs to fix first
- how much shorter the change could be

## Install

```
/plugin marketplace add pranavdeshmukh04/blindspot
/plugin install blindspot@blindspot
```

## Use

```
/blindspot:review                     review the current branch
/blindspot:review 42                  review pull request 42
/blindspot:review 42 --quick          planner only, about half the cost
/blindspot:review --req "add rate limiting to the orders API"
/blindspot:review --req docs/ticket.md
```

The requirement is taken from `--req`, a linked issue, a ticket, or the PR description, in that order. If none is found, Blindspot asks you for one sentence.

Blindspot only reads. It never edits code, commits, or posts comments.

## How it works

| Agent | Sees | Does |
|---|---|---|
| Blind planner | Requirement and the code before the change | Writes the smallest plan that meets the requirement |
| Diff reviewer | Requirement and the diff | Finds bugs, and code that can be removed |
| Judge | Both results | Checks findings, merges overlaps, writes the report |

The planner works in a temporary copy of the repository at the commit before your change, so your code is not there for it to read.

`--quick` runs the planner and the judge only. You get the requirement comparison, which is the part other reviewers do not give you, without bug or unnecessary-code findings.

## The report

Shortened example from an invented project:

```
BLINDSPOT   #42  Add rate limiting to the orders API

VERDICT     Fix before merge
            2 must fix   2 questions for you   95 lines can go

DO THESE FIRST
1. orders/limiter.go:61   Crash when the client has no API key.
                          Fix: return an error before reading key.Limit.
2. orders/limiter.go:104  Counter is read and written without a lock.
                          Fix: guard with the existing mutex.

DOES THE CHANGE MATCH THE REQUIREMENT?
Asked for, but not found in the change
  - Limit must reset every minute.
In the change, but a minimal solution would not need it
  - orders/redis_store.go: Redis backend. Requirement says single instance.
Differs from what the requirement says
  - Requirement: limit per client. Change: limit per IP address.

CAN THIS BE SHORTER?   yes, by about 95 lines
  orders/limiter.go:12-27   16-line comment. 2 lines say the same.     -14

HOW MUCH TO TRUST THIS REPORT
  Mode        full
  Behaviour   clear
  Placement   clear
  Planner assumed "per client" means per API key
```

The last section tells you how far to trust the result: how clear the requirement was, what the planner had to assume, and which findings the judge threw out.

## Cost

Measured on a small change (one file, about 150 lines), in a session with many connectors and plugins enabled:

| Mode | Agents | Tokens |
|---|---|---|
| full | planner and diff reviewer | about 156,000 |
| quick | planner only | about 77,000 |

Each took under a minute. The judge runs in your own session and is not counted here.

Most of the cost is fixed per agent, not driven by the size of the change: every agent step carries your session's whole setup. Fewer connectors and plugins enabled means a cheaper run. Starting from a fresh session keeps the judge cheap.

## Limits

- It needs a requirement to compare against. With a vague one, the "missing" and "not needed" lists are less reliable, and the report says so.
- Borderline findings can change severity between runs.
- The planner is kept blind by instructions and a separate checkout, not by a hard sandbox.
- Other plugins and project rules loaded in your session can influence the agents.
- Tried so far on one deliberately faulty Go file, where it reported all planted faults, and once on a real pull request. Not yet tried on large changes.

## Layout

```
.claude-plugin/     plugin manifest and marketplace file
skills/review/      the skill
```

## Status

Early version.

## License

MIT
