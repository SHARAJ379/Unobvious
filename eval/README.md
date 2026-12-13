# Does /unobvious beat one good prompt?

These rules were written before any evaluation run. Do not change them after
seeing results. If a rule must change, say why and start the evaluation again.

## What is compared

On each of 3 plans chosen by the person who scores:

- **Skill:** `/unobvious` in its default mode.
- **Plain:** the one prompt in [plain-prompt.md](plain-prompt.md), followed by
  the plan.

Both get a fresh session, the same model, the same effort level and the same
plan text, in an empty folder outside this repository. Only the skill's folder
contains the skill. Your user settings, personal skills, connected tools (MCP)
and the Skill tool are off for both, so no extra advisor model joins in.
"Same model" means the main session and any advisors. On both sides Claude Code
also uses a smaller model inside web search and page fetching; it is counted.

The skill stops once to confirm its restatement. The script always replies:
"Yes, that is correct. Use your best assumption for any open question." Searching
is allowed. The run ends at the verdict (the second stop), so nothing is approved
and no test is run.

The skill version under test is commit `8f4d187`. Do not edit the skill until all
3 plans have run.

## Scoring

**1 point = an idea or fix that is new to me, that I would build, and that I can
build in about a week.** All three must be true.

- An idea that appears in both reports of a plan is scored the same in both.
- Score both reports of all plans before opening any answer key.

## Pass mark

All of these, or the skill fails:

1. The skill scores **strictly more** points on at least 2 of the 3 plans.
2. Each skill run takes under 10 minutes.
3. On each plan, the skill uses no more than 5x the tokens of the plain prompt.

## Time and tokens

Recorded for every run by the script, never estimated.

- **Time:** wall-clock seconds of the Claude Code calls, added up. There is no
  human waiting time, because the script answers the stop.
- **Tokens:** input + output + cache read + cache creation, for every model in
  the `modelUsage` that Claude Code reports for the session, subagents included.
  The four parts, the cost and the web search count are recorded too, but only
  the total decides rule 3.
- If a value is missing, the script stops and says which. Ask the person scoring
  to read it; do not fill it in.

A run in which Claude Code reports any permission denial is invalid, because one
side may have been unable to search. It is run again.

## Blind scoring

Both outputs are rewritten by a separate Claude call, with identical
instructions, into a plain numbered list of ideas and fixes. They are then named
`A.md` and `B.md` by a random draw. The key, the raw reports and the
measurements go in a `sealed` folder. Do not open it until scoring is done.

The rewrite's own time and tokens are not counted.

**What can still give it away:** the number of items, their length and their
style. The rewrite can also lose or blur something; the raw reports are in
`sealed` to check afterwards.

## Running it

From the repository root, for plan files named `plan1.md` to `plan3.md`
(together or one at a time):

```
python eval/run.py run path/to/plan1.md path/to/plan2.md path/to/plan3.md
```

Then open only `eval/runs/plan1/A.md` and `B.md` (and the same for plans 2 and
3). Write your points in `eval/runs/scores.csv`:

```
plan,A,B
plan1,0,0
plan2,0,0
plan3,0,0
```

Then:

```
python eval/run.py results
```

## Limits

Three plans and one scorer is a small sample, and each side runs once. A pass
means "worth publishing", not proof that the skill is better. The script runs
Claude Code with web search, subagents and file writing allowed without prompts,
inside the temporary run folder. These are permissions, not a sandbox.

`eval/runs/` is ignored by git, because plans may be private.
