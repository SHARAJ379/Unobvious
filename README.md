# Unobvious

A Claude Code skill that challenges your project plan before you build it, then
helps you make it less obvious.

> **Experimental.** Unobvious has not been shown to do better than one plain
> prompt. A blind comparison was started and not finished.

[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue)](LICENSE)
[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-8A2BE2)](https://code.claude.com/docs/en/skills)

## Why use it

- **It looks around first.** It searches for similar products and what their
  users complain about.
- **It goes past a list of flaws.** You get proposed fixes, unusual feature
  ideas and a verdict: build, change or drop.
- **You decide.** The revised plan applies only what you approve.

## Quick start

You need [Claude Code](https://code.claude.com/docs/en/skills) and Git. Web
search and subagents are used when available.

### 1. Install into one project

Set `project` to your project's folder.

**Windows (PowerShell)**

```powershell
git clone https://github.com/SHARAJ379/Unobvious.git
$project = "C:\path\to\your\project"
New-Item -ItemType Directory -Force "$project\.claude\skills" | Out-Null
Copy-Item -Recurse Unobvious\.claude\skills\unobvious "$project\.claude\skills\"
```

**macOS or Linux** (untested)

```sh
git clone https://github.com/SHARAJ379/Unobvious.git
project="/path/to/your/project"
mkdir -p "$project/.claude/skills"
cp -r Unobvious/.claude/skills/unobvious "$project/.claude/skills/"
```

<details>
<summary>Install for all your projects instead (untested)</summary>

**Windows (PowerShell)**

```powershell
git clone https://github.com/SHARAJ379/Unobvious.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse Unobvious\.claude\skills\unobvious "$HOME\.claude\skills\"
```

**macOS or Linux**

```sh
git clone https://github.com/SHARAJ379/Unobvious.git
mkdir -p ~/.claude/skills
cp -r Unobvious/.claude/skills/unobvious ~/.claude/skills/
```

</details>

To update, delete the copied `unobvious` folder and copy it again.

### 2. First run

Start Claude Code in your project (restart it if it was already open), then
type:

```
/unobvious path/to/plan.md
```

You can also type the plan itself after the command. Runs so far were headless;
the interactive screen is untested.

**Private plans:** the skill searches the web. It describes your product in
general terms, but searches may still reveal parts of a private plan. Reply
"no search" at the first stop to skip them.

## How it works

```mermaid
flowchart TD
    A[Your plan] --> B[Restate it]
    B --> S1{{Stop 1: you confirm}}
    S1 --> C[Research and independent advisors]
    C --> D[Ideas, flaws, fixes and verdict]
    D --> S2{{Stop 2: you approve}}
    S2 --> E[Approved tests, revised plan, memory]
```

<details>
<summary>The steps in detail</summary>

1. Your plan restated, for you to confirm. **First stop.**
2. Similar products, their user complaints and the gap left.
3. Independent advisors, run in parallel.
4. A twist round, then the best 3 ideas with a 30-second demo each.
5. Each flaw marked proven, disproven or unverified, with a fix.
6. A verdict: build, change or drop. You pick fixes, ideas and tests.
   **Second stop.**
7. A revised plan with a week 1 build prompt.
8. Memory in `.unobvious/`, so later runs review only what changed.

In a git project the skill adds `.unobvious/` to your `.gitignore`.

</details>

## Modes

| mode | advisors | time | tokens | cost Claude Code reported |
| --- | --- | --- | --- | --- |
| `--quick` | user advocate, simplifier | 248 s | 1.07 million | $0.86 |
| default | user advocate, simplifier, competitor researcher | 302 s | 1.56 million | $1.21 |
| `--full` | default, plus architect and security | 307 s | 2.04 million | $1.49 |

A second run with an unchanged plan took 125 s, 0.41 million tokens and $0.33.

```
/unobvious --quick A CLI that turns meeting notes into tickets
/unobvious --full path/to/plan.md
```

<details>
<summary>How these were measured</summary>

Measured on 14 December 2026 on
[examples/sample-plan.md](examples/sample-plan.md), with Claude Sonnet 5.5 at
medium effort, headless, **one run each**. The runs used a version with two
small changes to memory and the search limit that are not on `main` yet. Time is
the model's working time up to the second stop, not the time you spend
answering. Tokens include cache reads.

Writing the revised plan after you approve took another 30 to 80 seconds. Your
numbers will differ with your plan, model and search results.

</details>

## Example output

Shortened excerpts from one default-mode run on
[a receipt-to-expiry-reminder app](examples/sample-plan.md), 13 December 2026.
It ran headless: a script confirmed the first stop and approved nothing at the
second. Yours will differ.

> **Verdict: CHANGE.** The idea already exists, several times over, including
> free versions and another product called ShelfLife. Test it by hand for two
> weeks, then build a much smaller version.
>
> **Already out there** (3 of 6): [freshIt](https://freshit.app/),
> [UseFirst](https://usefirst.app/), [ShelfLife](https://useshelflife.xyz/)
>
> **F1. The list goes stale** [unverified]. A receipt shows what came in, not
> what was eaten. Fix: one-tap "ate it / froze it / binned it" answers.
>
> **F6. The name is taken** [proven]. Fix: rename.
>
> **No fix found:** little reason to switch or pay.
>
> **I2. Ask when you rebuy** (not found in my search): new spinach on a receipt
> asks "Did the last bag get eaten?"

That run took 309 seconds and 1.3 million tokens, including cache reads. An
earlier run of the skill stated an accuracy figure that the linked paper gave for
a different system. The skill now has to check cited claims on the page first.
That rule is an instruction, so **check the links yourself**.

## Limits

- **The safety rules are instructions, not an enforced sandbox.** This includes
  "no network" for throwaway tests. You are shown test code before it runs:
  read it, and use Claude Code's permission prompts or sandbox settings.
- All advisors are the same underlying model. They do not see each other's
  answers, but they can share blind spots. Agreement is not proof.
- "Not found in my search" means just that. Search is limited and can be
  regional. Ideas marked "unchecked" were not searched at all.
- **A second run may suggest a fix you already rejected.** Memory lists
  rejected ideas, but has no separate place for rejected fixes.
- A default run uses 3 advisors and `--full` uses 5. Helpers that check citations
  add more subagents. All use many tokens; see [Modes](#modes).
- A test can mark a flaw 'proven' based on an assumption the test made up.
  Check the test before trusting that label.
- "User complaints" are only what search turns up. It does not replace talking
  to users.
- Your plan is sent to the model. Do not include secrets.

## Project files

| path | what it holds |
| --- | --- |
| [.claude/skills/unobvious/](.claude/skills/unobvious/) | the skill, its advisor roles and report layout |
| [examples/](examples/) | the sample plan |
| [eval/](eval/README.md) | rules and runner for the unfinished blind comparison |
| [docs/comparison.md](docs/comparison.md) | how it differs from similar tools |

## Contributing

Issues and pull requests are welcome. Say what you ran, what you expected and
what happened. Leave private plans and secrets out.

## Licence

[MIT](LICENSE)
