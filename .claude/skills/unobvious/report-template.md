# Report layout (under 900 words)

```
# Unobvious: <plan in a few words>
<date> · <default | full | quick> · Skipped: <nothing | what and why>

## Verdict: BUILD | CHANGE | DROP
<2-4 sentences. Say here if the idea already exists.>

## Already out there
| Product | What it does | Users complain about | Gap |

## Flaws
F1. <flaw> [proven | disproven | unverified] - raised by <advisors>
    Evidence: <link, test result, or the question to ask>
    Fix: <feature> · effort S/M/L · could break: <...> · test: <...>

## Best 3 ideas
I1. <name> - unique n/5, useful n/5, effort n/5 · <not found in my search | found: link>
    30-second demo: <what a viewer sees and does>

## Other ideas
<one line each, labelled "unchecked" or with the search result>

## Where the advisors disagreed
<who said what>

## Proposed tests
T1. <which flaw> · <what it shows> (code shown below the report)

## Your call
Which of F1..Fn and I1..I3 do you approve? Which tests may I run?
```

# Memory layout (.unobvious/memory.md)

```
# Unobvious memory
## Runs
- <run folder> · <verdict>
## Flaws
- <flaw> · <proven|disproven|unverified> · <open|fix approved|fix rejected|closed> · fix: <the latest proposed fix, one line> · rejected fixes: <each one, if any>
## Ideas
- <idea> · <approved|rejected|undecided> · <user's reason, if given>
```
