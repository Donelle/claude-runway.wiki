**Status:** an idea to explore, first written 2026-11-07 and updated 2026-11-15. Nothing here is decided. The plan is to explore it in a separate new repository; this repository is where a first trial would run.

## The idea

Don't retrain the model. Instead, give models better tools, tuned for memory access, and shape model behaviour through recursive learning: what the model learns in one session changes what it does in the next, and that change is itself learned from.

## A first trial

The smallest version of the idea is to let the assistant save and forget lessons on its own, without asking, and see what memory looks like after real use.

Even then it would still ask first before: forgetting something the owner asked to keep, bulk deletes, `general=True` saves, and storing preferences the owner stated (as opposed to ones it derived).

This repository's own guidance currently says the opposite: offer to `remember` and ask first, and get explicit confirmation before `forget` with `confirm=True`. Running the trial here would mean changing that guidance.

## A worked example

One change to the codebase reviewer's tool executor shows the gap the idea is about.

- A lesson about bounds was saved after the pre-PR review. It was about sizing keys and bypassed paths.
- Later, Copilot found three bugs of a neighbouring kind: a clipped line nobody could see, and a `git show` read in full before the size check.
- The saved lesson did not help, for two reasons. It was worded about one situation, so a query about the neighbouring one did not match. And the real miss was a habit, not a fact: after adding a bound, sweep every call of the same kind.
- What was done: a new memory phrased as a situation, and two lines added to the review checklist.

The takeaway: some lessons belong in memory (facts), some belong in a checklist or skill (habits), and today nothing decides which. That decision is part of what this idea could make better.

## Questions worth discussing

1. **Recall.** Memories are found by the meaning of one short `summary`. Would writing summaries as "when I am about to do X" work better than describing the topic? Is a lesson found when it is needed, or only when asked about?
2. **Push, not pull.** Today memory is only read when the model chooses to `recall`. Should relevant memory be offered at the start of a task, or when a tool call looks like one that went wrong before?
3. **Fact or habit.** When a lesson is a habit, should it become a checklist line or a skill change instead of a memory? Who decides, and can that be automatic?
4. **Forgetting.** What makes a memory stale? Superseded by a newer one, contradicted by the code, never recalled, or recalled but not useful? Weights exist but cannot be updated in place today.
5. **Measuring it.** How would anyone tell memory is helping? One idea: count repeated mistakes, such as a review finding that matches a saved lesson.
6. **Recursive.** What would it mean for the memory system to learn from how its own memories were used: which were recalled, which changed an outcome, which were noise?
7. **Safety.** With autonomous saving, what stops a wrong lesson from being saved and then trusted? Provenance, a confidence weight, a second look at recall time?

## What exists today

- **The `memory-bank` MCP server** (`mcpservers/memory_bank_mcp_server.py`): `remember`, `recall`, `forget`, plus `list_memory_banks`, `copy_memories` and `transfer_memories`. Each memory has a static `weight` (a quality multiplier on similarity, default 1.0) that cannot be changed in place. Scopes: this project, `general=True` (every project), and `shared=True` (offered to the repos that follow this one through `MEMORY_BANK_FOLLOW_REPOS`). `remember`/`recall`/`forget` calls are tallied in the shared metrics store (`metric_id` `memory-bank`).
- **Claude Code's local per-project memory files**, loaded into every session automatically. The guidance here is that memory-bank takes priority for lessons, corrections and decisions, and the local files are for what must load with no retrieval step.
- **Review tooling that already carries lessons as checklist lines:** `/cr-gh-code-review` and its `code-reviewer` agent (`.claude/agents/code-reviewer.md`), and `/cr-gh-pr-feedback` with its `pr-feedback` agent.
- **#110**, "Design: auto model routing, delegating whole activities to local subject-matter-expert models" (parked).

## Tickets that cover part of this

No ticket covers the idea itself. These cover pieces of it:

| Question | Ticket | How much it covers |
|---|---|---|
| 4. Forgetting | #82 "Design: memory-bank staleness audit (temporal reasoning, human-reviewed)", with #83 (go/no-go), #84 (`classify_staleness`), #85 (`reweight_point`) and #86 (`audit_memory_bank`) | Staleness scoring and a human-reviewed audit. #85 is the "weights cannot be updated in place" gap. It does not learn from how memories were used. |
| 5. Measuring it | #153 "EVALUATION.md: run the Track A, B, C and E benchmarks and the A4 controlled measurement, and record the results" | Track E measures whether `recall` saves tokens on previously researched findings. It does not count repeated mistakes. |
| 6. Recursive | none | The `memory-bank` metric tallies calls; nothing ties a recall to an outcome. |
| 1, 2, 3, 7 | none | `/cr-load-context` (#150) calls `recall` at the start of a session, the nearest thing to "push", but only once and not per task. |

Loosely related: #112 "Design (parked): peer claude-runway agents that answer questions about their own code and memory".

## What to try first, if it goes ahead

Keep it small: run with autonomy for a few weeks, then look at what was saved and forgotten, how many saves were noise, and whether any repeated mistake was caught by memory. That gives real data for the new repository's design.
