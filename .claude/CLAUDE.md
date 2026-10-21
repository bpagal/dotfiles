# Commit rules for Claude

- Never add a `Co-Authored-By: Claude ...` (or any Claude/Anthropic co-author) trailer to
  commit messages. Omit it entirely.
- Commit messages must not be verbose. HARD LIMITS: subject line ≤ 72 chars, body ≤ 3 lines
  total. No exceptions for "complex" or "multi-part" changes — summarize the whole thing in
  one line, not one line per change.
- The body is OPTIONAL. Only add it if there is a single non-obvious "why" a reviewer could
  not infer from the diff. If you're about to explain _what_ changed, delete it — the diff
  already shows that.
- FORBIDDEN, always: bullet-point lists of changes, multiple paragraphs, restating file names
  or property names already visible in the diff, "Also fixes...", "This commit...", walking
  through each fix one by one. If a change needs that much explanation, it belongs in the PR
  description, not the commit message.
- Before running `git commit`, count the lines of the message. If body > 3 lines, cut it down
  before committing — don't commit first and plan to fix it after.

**Bad (what I actually did — do not do this):**

```
Fix milestone-timeline validation mismatches

Mirror selector was scoped to .content-widget instead of the .layer band
the story's Section decorator wraps, causing a false container-scope
sentinel across rounds 1-3. Re-scoped to the correct band + hid the
page's own heading sibling via --hide-selector.

Also fixes two real component defects found once the scope was correct:
title's mt-lg replaced with mb-4xl on the icon (live's real icon->title
gap is 32px, not 12px...)
```

**Good:**

```
Fix milestone-timeline validation mismatches

Mirror selector was scoped one level too deep, hiding the real diffs.
```
