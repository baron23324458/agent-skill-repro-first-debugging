---
name: repro-first-debugging
description: Fix bugs by reproducing them first, then proving the fix. Use when the user reports something broken, failing, crashing, flaky, or behaving differently than expected, and whenever a fix is proposed for a defect nobody has observed yet. Triggers include "this is broken", "it crashes when", "the test fails", "sometimes it doesn't work", "fix this bug", and any stack trace, error log, or failing CI run.
---

# Repro-First Debugging

## Purpose

Agents fix bugs the way fortune tellers read palms: look at the code, guess
the most plausible cause, edit something, and declare victory. Half the time
the guess is wrong, and now there are two bugs — the original and the "fix".

This skill inverts that. No fix is attempted until the bug has been
**reproduced on demand**, and no fix is claimed until the same reproduction
**passes**. The reproduction is the contract: it defines the bug before the
fix and proves the fix after it.

## When to Use

- A user reports a crash, wrong output, failing test, or flaky behavior.
- CI is red and nobody has seen the failure locally.
- A fix is about to be written for a defect that has only been described,
  never observed.
- The bug is intermittent — "sometimes it just doesn't work."

## When NOT to Use

- The user asks for a feature, refactor, or explanation, not a defect fix.
- The failure is in a system you cannot run or observe at all (then say so,
  and ask for logs, inputs, or access instead of guessing).
- A typo-level error with an unambiguous compiler message pointing at the
  exact line — fix it, but still run the build to prove it.

## Workflow

### 1. Restate the bug as an observable claim

Turn the report into something checkable: input, action, expected result,
actual result. "Login is broken" becomes "POST /login with a valid password
returns 500 instead of a session token." If the report has no input or no
expected result, ask for them before touching code.

### 2. Reproduce it — smallest case that still fails

Run the failing thing yourself: the test, the script, the endpoint, the
build. Shrink the case until removing anything makes the failure disappear.
A reproduction you can trigger in one command is worth more than an hour of
code reading.

If you cannot reproduce it, that is a finding, not a dead end. Report exactly
what you tried, under what conditions (version, OS, data, timing), and what
extra information would settle it. Never paper over a failed reproduction
with a speculative fix.

### 3. Capture the failure signature

Record the exact error, stack trace, exit code, or wrong output. This
signature is how you will recognize the same bug later — and how you will
know whether your fix changed the failure or merely moved it.

### 4. Form one hypothesis, then test it cheaply

State the suspected cause in one sentence, and name the observation that
would prove it wrong. Check that observation first (a log line, a print, a
bisect step, a smaller input) before writing the fix. One hypothesis at a
time; changing three things at once teaches you nothing.

### 5. Fix the cause, not the symptom

Edit the smallest surface that addresses the confirmed cause. If the fix
needs a workaround instead of a root-cause change, say so explicitly and
note what the real fix would require.

### 6. Re-run the reproduction — then the neighborhood

The original reproduction must now pass. Then run the surrounding tests
(the same file, module, or suite) to check the fix did not break its
neighbors. A fix that passes the repro but reddens three other tests is not
done; it is a trade, and the user should hear about it as one.

### 7. Report with evidence

Close with: the reproduction command, the failure signature before, the
cause in one sentence, the change made, and the passing result after. If a
regression test was added, name it. If the bug could not be reproduced, say
that plainly instead of claiming a fix.

## Guardrails

- **No reproduction, no fix.** A plausible-looking edit is not evidence.
- **Never claim "fixed" from reading the diff.** Only a re-run proves it.
- **Do not silence the failure.** Deleting the test, catching the exception,
  or retrying until green hides the bug; it does not fix it.
- **Flaky is a diagnosis, not an excuse.** If it fails one run in five, run
  it twenty times and report the rate before and after.
- **One change at a time.** Bundled edits make the passing repro meaningless.
- **Keep the repro.** Leave the reproduction as a regression test whenever
  the project has a test suite to hold it.

## Examples

**Bad:** "The crash is probably a null user object. I added a null check in
`login.ts`, so it should be fixed now."
*(Never reproduced, cause guessed, fix unverified, symptom possibly masked.)*

**Good:** "Reproduced: `npm test auth` fails with `TypeError: cannot read
'session' of undefined` when the password contains a `+`. Cause: the form
body is not URL-decoded before lookup. Fixed the decode step in
`auth/parse.ts`; the same test now passes, the full auth suite (42 tests) is
green, and I added a regression test for `+` in passwords."

## Quality Checklist

- [ ] The bug was restated as input → expected vs. actual.
- [ ] It was reproduced on demand before any fix was written.
- [ ] The failure signature (error/output) was captured.
- [ ] One hypothesis was tested before the fix, not after.
- [ ] The fix addresses the confirmed cause, minimally.
- [ ] The original reproduction now passes.
- [ ] Neighboring tests were run and their result reported.
- [ ] A regression test was added, or its absence was explained.
