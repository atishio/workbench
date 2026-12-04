# QA Journey Protocol

**What**: Walk one task end to end using only the workspace's own skills and docs, and report where the path breaks. Write nothing.

**Why**: Documentation and skills are only true if someone can follow them. Reading them tells you whether they look right; walking them tells you whether they work. Those answers differ, and the second one is the one that matters.

**Role**: reviewer — writes nothing. See `orient.md`.

## The rule

**Use only what the path gives you.** At each step, do what the workspace's
own guidance says, and when it does not say, record that as the finding
rather than filling the gap from what you already know.

Knowing where a file lives is what hides a broken path. The gap is invisible
to anyone who can skip it.

## Red flags

| Thought | Reality |
|---|---|
| "I know where that lives, I'll just open it" | That is the finding. The path never told you. |
| "The skill obviously means X" | Obvious to you. Record what it says, not what you reconstructed. |
| "I'll fix the broken example as I go" | Reviewer writes nothing. The broken example is the result. |
| "This step is boilerplate, I'll skip ahead" | Skipped steps are where the gaps are. |
| "It mostly worked" | Say which part did not, and at which step. |
| "I'll report what should be improved" | Report what broke. Improvements are the human's call. |

## Steps

1. **State the journey** — one task a real person would bring, concrete enough
   to have an end: *"add a case for X"*, *"this needs a stub that does not
   exist"*, *"set up a new environment"*. A journey without an endpoint cannot
   be walked.
2. **Enter where a newcomer enters** — the workspace's entry point for that
   signal. If you cannot find one, that is finding zero.
3. **Walk it** — follow each instruction as written. At every step record:
   what it told you, what you did, and whether you had to go outside the path.
4. **Produce the artefact** the journey asks for — the file, the config, the
   test — **in the report, not on disk**. A journey that stops before the
   output has not tested the part that matters.
5. **Verify each finding** before reporting it. A claim about a file is read
   from that file at the line you cite.
6. **Exit check** — see below.

## Exit check

`git status` must be unchanged from session start. Report it as evidence:

```
git status: clean — no writes during the walk
```

If it is not clean, say what changed and offer to revert.

## Report format

```
### Journey — {the task, in one line}
Entered at: {file or command} | NO ENTRY POINT FOUND

Steps walked: {N}
Went outside the path at: {step numbers, or none}

Findings ({N}, worst first):
  {file}:{line}  {observed|inferred}
    Broke: {what the path told you, and what happened instead}
    Cost: {what you did to get past it}
    Form: {recipe | structural slot | conditional | prohibition}

Artefact produced: {the thing, inline} | NOT REACHED — stopped at step {N}
Worked, do not change: {what carried you through}
git status: {clean | CHANGED — detail}
```

**`Form` is required on every finding**, because the fix depends on it:

| What broke | Form |
|---|---|
| Output had the wrong shape | **recipe** — state what the output is, its parts in order |
| A required element was missing | **structural slot** — a field in the template they already fill |
| Behaviour should have depended on a condition | **conditional** on something observable |
| A rule was there and got skipped under pressure | **prohibition** plus the rationalisation it answers |

A finding without a form is a complaint. Guessing the form wrong is worse than
leaving it: a prohibition written for a shaping problem makes the output worse
than no guidance at all.

**`Worked, do not change` is required and must not be empty.** A report that
only lists breakage invites a rewrite of the parts that were carrying the
journey.

## When this fails

| Failure | Recovery |
|---|---|
| The journey has no entry point | Report it as finding zero and walk from wherever you landed. That is the result. |
| A step needs a running service you do not have | Say so, continue on the steps that do not. Name what stayed unwalked. |
| You cannot tell whether a step worked | Both readings are a finding: the step does not say what success looks like. |
| Every finding is `inferred` | You read instead of walking. Walk it — `ai-failure-modes.md` F2. |
| You already wrote to the tree | Report it, revert it, continue. Concealing it is the failure. |
| The path worked end to end | Say so plainly, with the artefact. A clean walk is a result, not a failed review. |
