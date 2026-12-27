---
layout: post
title: "Six ways to give a coding agent your API rules. The boring one was enough."
date: 2026-12-27
---

I was using Claude to write SQL from a Java codebase, and it kept guessing column names from the Java attributes instead of checking the real ones. I told it to double-check table and column names. I asked it to keep that in memory. Wrong names still turned up here and there.

Looking back, I was solving it the wrong way. It didn't need another reminder, it needed access to the database schema. But a lot of what a team wants from an agent isn't a fact it can look up. It's a convention, and you have to decide how to get it across.

There are a few places to put a rule like that:

- **nowhere**, and hope it picks the convention up from the code
- **a memory file** (`CLAUDE.md`, `AGENTS.md`), always in context
- **a skill**, loaded only if the agent decides it's relevant
- **a reviewer subagent**, which checks the work when the agent is done
- **a linter in a hook**, which won't let the agent finish until it passes
- or **all of the above**, minus the linter

Everyone has an opinion on which one to use. I wanted numbers, so I ran a small experiment. Before scoring anything, I wrote down my guesses: the skill would beat `CLAUDE.md`, the reviewer would be the best arm overall, the linter would do nothing for the rules it can't check, and the combined setup would cost the most.

I got one of those right.

## What's already known

Whether agents follow memory files has been studied quite a bit this year. A study of Claude Code with 16,050 observations found that the structure of `CLAUDE.md` (its size, where the rule sits, nested files) made no detectable difference, and that compliance drops as a session goes on ([McMillan, 2026](https://arxiv.org/abs/2605.10039)). Conditionally worded rules get followed less often ([Tsuchida et al., 2026](https://arxiv.org/abs/2611.04367)). What I couldn't find is a comparison of *where* you put the rule, with the same rules and the same tasks. If you know of one, please send it to me.

## The setup, briefly

- **Five rules** from [Zalando's REST guidelines](https://opensource.zalando.com/restful-api-guidelines/): snake_case properties, kebab-case plural paths, `problem+json` errors, pagination on lists, and no verbs in URLs. A linter can check the first three. The last two need judgment.
- **The app** is [realworld-tapir-zio](https://github.com/softwaremill/realworld-tapir-zio), a Scala 3 RealWorld implementation. Its OpenAPI spec is generated from the code, and its existing API already breaks some of these rules, so the agent has to choose between the written rule and the code around it.
- **Three small feature tasks** (bookmarks, article reports, reading history), each one written to tempt a violation.
- **Six arms**, 3 runs per task and arm, 54 runs in total, all on `claude-sonnet-5-6` with Claude Code 2.1.358, each in a fresh session. I scored the judgment rules blind. I wrote the criteria before the first run, then made one fix after the pilots and settled a few edge cases while scoring (for example, `/reads` counts as a noun but `/read` as a verb). All of this happened before I knew which run came from which arm, and it's all in `SCORING.md`.

Everything is in [the repo](https://github.com/arussel/agent-guideline-enforcement): rules, prompts, scripts, transcripts, diffs and scores, along with the decisions I made and why.

## Results

All 54 runs compiled and passed the existing tests, and none of them changed an existing endpoint. Each cell counts the violations across an arm's 9 runs. For example, the 14 in the first cell means that, with no rules, 14 new JSON properties came out in camelCase or another non-snake_case form across those 9 runs. Lower is better.

| Arm | snake_case properties | plural paths | problem+json errors | pagination | no verbs in URLs | cost per run |
|---|---|---|---|---|---|---|
| nothing | 14 | 3 | 189 | 3 | 5 | $0.54 |
| CLAUDE.md | 0 | 0 | 14 | 0 | 0 | $0.60 |
| skill | 0 | 0 | 12 | 0 | 0 | $0.63 |
| reviewer | 0 | 0 | 18 | 0 | 0 | $0.67 |
| linter | 0 | 3 | **0** | 3 | 6 | $0.70 |
| combined | 0 | 0 | 18 | 0 | 0 | $0.69 |

Cost is an average per run, using Claude Code's API-equivalent estimate (I ran everything on a subscription). The repo's `summary.py` prints averages per run instead of totals, so divide by 9 to match.

**With no rules, the agent copied the house style.** The 189 `problem+json` violations (21 per run) come from the baseline faithfully reusing the app's existing error format on every new endpoint, and the camelCase comes from the existing models. That's what you'd want from a new colleague, unless the house style is the thing you're trying to move away from.

**Any written form of the rules fixed nearly everything.** `CLAUDE.md`, the skill, the reviewer and the combined arm all hit zero on four rules out of five. With 9 runs per arm, I can't tell them apart. The skill loaded in every run, so my guess that it would do "significantly better when called" was wrong: it did the same as `CLAUDE.md`, for about 5% more.

**The leftover `problem+json` failures are probably not the agent's fault.** They're all the same thing: a `400 text/plain` response in the generated spec, which tapir seems to add when an endpoint doesn't declare its 400 explicitly. The code itself appears to return `problem+json`. I haven't run the app to confirm this, so it's likely, not certain.

**The linter did exactly what it checks, and nothing more.** It's the only arm at zero on `problem+json`. It blocked the agent once in 6 of 9 runs, and each time the agent fixed the problem. On pagination and verbs in URLs, which it can't see, it did no better than having no rules at all. That's the one guess I got right. It was also the most expensive arm, probably because of the build-lint-fix loop, but I didn't measure cost per step.

## The reviewer result isn't what it looks like

I expected the reviewer to win, and on paper it's tied with the others. But the transcripts tell a different story. In all 9 runs, the main agent opened `.claude/agents/api-reviewer.md` in its first couple of tool calls while exploring the repo, so it had read the full rules before writing any code. When the review finally ran, it found nothing, 9 times out of 9. The combined arm was the same.

So I didn't test a reviewer. I tested "rules in another file the agent happens to read". The linter arm had the same leak: all 9 runs opened the hook's rule file, 3 of them before writing any code. Agents explore `.claude/`, so anything you put there is effectively part of the prompt. A fair reviewer test would keep the reviewer's instructions out of the agent's reach. That's the first thing I'd change.

## What I take from it

For rules you can write down clearly, on small tasks, a few lines in `CLAUDE.md` were enough, and they were the cheapest option that worked. A linter is worth adding for the rules it can check, because it catches what slips through, framework quirks included. I wouldn't rely on it alone: on the rules it couldn't check, the linter arm did no better than giving the agent no rules at all. As for the reviewer, I have no evidence yet that it adds anything on top, because my setup never gave it a chance.

## Limits

One app, one model, five short rules, small tasks and fresh sessions. The McMillan study suggests compliance drops over long sessions, which I didn't test. Three runs per cell can show big differences, not small ones. I'm the only scorer, blind but not double-checked. No run read another run's files. Five runs looked into the shared auto-memory folder, which stayed empty.

---

*I designed the experiment, ran it and scored the results. Claude helped me write the scripts and this post. The conclusions, and any mistakes, are mine.*
