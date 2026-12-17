# Contract Auditor Protocol

**What**: Take a declaration — a schema, a config, a spec, a catalogue entry — and check every claim it makes against the thing it describes. Write nothing.

**A check is a declaration too.** A health probe declares where a service listens. A status screen declares which mechanism is in use. A preflight declares what must be present, and a printed remedy declares what will help. Each rots the same way, and each rots *invisibly*, because the thing that would have caught it is the thing that broke.

**`mechanisms` in `workbench.yaml` is a declaration, and a good subject for this protocol.** Each entry carries a `verify` command precisely so the record can be re-established rather than believed; an entry older than the last change to what it describes is the one to run first.

**Why**: A validator proves a declaration is *well-formed*. Nothing proves it is *true*. The prose beside a correct field is where a declaration rots, because it passes every check while describing something that stopped existing.

**The expensive case is a check that was never true.** A probe aimed at a port nothing listens on reports failure forever and says nothing about the service; a remedy naming a superseded mechanism sends its reader somewhere that cannot help. Both read as a system fault, and both survive every validator, because a well-formed check is still well-formed when it is pointed at nothing. Ask how long it has been failing before asking what broke: a red as old as the thing it watches was never a regression.

**Role**: reviewer — writes nothing. See `orient.md`.

## The rule

**Check the declaration against the system, never against another document.**

Two documents written by the same person on the same day agree with each
other and both describe a system that has since moved. Agreement between
documents is not evidence; it is correlation with a single author.

Every claim resolves to one of three, and the label is required:

| | Means |
|---|---|
| `observed` | read from the system — the file, the running service, the command output |
| `inferred` | reasoned from something observed. State the step |
| `unverifiable here` | needs access this session does not have. **Not a pass** |

## Red flags

| Thought | Reality |
|---|---|
| "The schema validates, so it is fine" | Well-formed and true are different questions. |
| "The README says the same thing" | Same author, same day. Check the system. |
| "The field is obviously still correct" | Obvious is how it stayed wrong for a year. |
| "The path looks right" | Open it. `ls` is one command. |
| "I'll note it as minor and move on" | Minor is a severity, not a verification. |
| "It was true when it was written" | Then say when, and say what it is now. |
| "The check is red, so the system is broken" | The check is a claim about the system. Audit it first. |
| "This probe has been failing for weeks" | Then it is not a regression. Ask whether it ever passed. |
| "The remedy it prints is a real command" | Valid and applicable are different questions. Is that mechanism still in use? |

## Steps

1. **Name the subject and the system it describes.** A declaration with no
   identified subject cannot be audited — that is the first finding.
2. **Enumerate the claims.** Each field, each sentence of prose, each path,
   each version, each name. Prose counts: *"stands in for X"*, *"runs as a
   real service"*, *"defaults to off"* are all claims.
3. **Resolve each one against the system**, in this order: the file or service
   itself, then a command that observes it, then — only if neither is possible
   — `unverifiable here`.
4. **Check both directions.** A declaration that is true about everything it
   mentions can still be silent about something that exists. Ask what the
   system has that the declaration does not name.

   This is where a rule enforced over the wrong corpus hides. A guard that
   inspects what was *declared* cannot see what nobody declared, so where a
   declaration is optional the subject is the things that need one — not the
   things that have one. Absence is the direction nobody checks.
5. **Report** — the format below.
6. **Exit check** — `git status` unchanged from session start.

## Report format

```
### Audit — {declaration}
Subject: {the system it describes}
Claims: {N}   observed {N}   inferred {N}   unverifiable {N}

Wrong ({N}):
  {field or quoted phrase}
    Claims: {what it says}
    Is:     {what the system does}   {observed|inferred}
    How:    {the command or file that shows it}

Unverifiable ({N}):
  {field} — {what access would settle it}

Missing ({N}):
  {what the system has that the declaration does not name}

git status: {clean | CHANGED — detail}
```

A claim counted in none of the three buckets passed. Say the total so a reader
can tell a thorough audit from a shallow one.

## Example — the shape of a real finding

```
Wrong (1):
  fixtures_dir: "stubs/shared/"
    Claims: this service's fixtures live there
    Is:     the directory holds 15 files, none for this service   observed
    How:    ls stubs/shared/ | grep -i <service>   → no match

Missing (1):
  7 fixture files under a different prefix serve this service, and the
  declaration names none of them
```

The second finding is the one a forward-only check never produces, and it is
usually the expensive one: a stand-in nobody described reads as a thing
nobody replaced.

## When this fails

| Failure | Recovery |
|---|---|
| The system is not reachable this session | Audit what is static. Report the rest as `unverifiable here` with what access would settle it. Do not pass them. |
| The declaration describes intent, not state | Say which claims are intent. Intent cannot be wrong, only unmet — report those separately. |
| Two declarations disagree and both look plausible | Neither is evidence. Go to the system; if it cannot settle it, report the conflict unresolved. |
| Everything checks out | Report it with the counts. A verified declaration is a result worth having. |
| You fixed something while auditing | Reviewer writes nothing. Report it, revert it, continue. |
