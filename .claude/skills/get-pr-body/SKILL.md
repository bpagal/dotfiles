---
name: get-pr-body
description: Draft a PR summary + test plan for the current branch's changes against its base branch, print it, and copy it to the clipboard. Use when asked to write/draft/generate a PR description, PR body, or pull request summary.
---

# get-pr-body

Generates a PR description from the current branch's actual changes and puts it on the
clipboard, ready to paste into GitHub (or wherever). Works in any git repo — nothing here is
project-specific.

## 1. Figure out the base branch

Prefer, in order:

1. `$1` if the user passed one explicitly (e.g. `/get-pr-body develop`).
2. The repo's default branch: `git remote show origin | sed -n '/HEAD branch/s/.*: //p'`
   (falls back to `main`, then `master`, if that lookup fails or there's no remote).

Confirm the current branch isn't the base branch itself — if it is, there's nothing to
summarize; say so and stop.

## 2. Gather the real diff — don't guess from the branch name

```bash
git log --oneline <base>..HEAD
git diff --stat <base>...HEAD
git diff <base>...HEAD
```

If there are zero commits ahead of `<base>`, say so and stop rather than inventing content.

Read enough of the actual diff (not just the stat summary) to understand _why_ each change
was made, the same way you would before writing a commit message. Skim commit messages too —
they often already carry the "why" you need.

## 3. Write the body

Two sections, following this repo's usual PR convention:

```markdown
## Summary

- <what changed and why, one bullet per logical change — not one per file>

## Test plan

- [x] <what was actually run/verified — tests, builds, manual checks>
```

Rules for the Summary bullets:

- Group by logical change, not by file — a fix that touches 3 files is one bullet, not three.
- State the _why_ (the bug, the gap, the ask) before the _what_, the same "why over what" bias
  as this repo's commit-message rules. If a bullet only restates a filename or property name
  already visible in the diff, rewrite it or cut it.
- If something was found but deliberately **not** fixed (a known limitation, an out-of-scope
  side effect), say so explicitly rather than letting the diff imply full coverage — this is
  worth a bullet of its own, e.g. "Documented X as a known gap; not fixed here because Y."
- Don't pad. A one-commit branch gets a short list, not an inflated one.

Rules for the Test plan:

- Only list what was actually verified in this session (build/typecheck commands run, tests
  executed, manual comparisons made) — never a generic "tested thoroughly" placeholder.
- If nothing was actually verified, say that plainly instead of fabricating a checklist.

## 4. Copy it to the clipboard

Detect the platform and pipe the finished markdown to whichever clipboard tool exists:

```bash
if command -v pbcopy >/dev/null 2>&1; then
    CLIP="pbcopy"                                    # macOS
elif command -v clip.exe >/dev/null 2>&1; then
    CLIP="clip.exe"                                  # WSL
elif command -v xclip >/dev/null 2>&1; then
    CLIP="xclip -selection clipboard"                # Linux (X11)
elif command -v xsel >/dev/null 2>&1; then
    CLIP="xsel --clipboard --input"                  # Linux (X11, alternative)
elif command -v wl-copy >/dev/null 2>&1; then
    CLIP="wl-copy"                                   # Linux (Wayland)
else
    CLIP=""
fi
```

Pipe the body through `$CLIP` via a heredoc (`cat <<'EOF' | $CLIP`). If no clipboard tool was
found, say so explicitly — don't silently skip the step.

## 5. Show it too

Print the same markdown in the reply after copying it, so the user can see exactly what's now
on their clipboard without having to paste it somewhere first to check.

## 6. Don't open the PR yourself

This skill's job ends at "body drafted and copied." Creating the actual PR (`gh pr create`,
pushing the branch) is a separate, visible action — only do that if the user separately asks
for it, and only after confirming they want to push/open it.
