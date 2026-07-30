---
name: detailed-review
description: Use when the user wants a thorough GitHub PR review — runs /review, /simplify, and ponytail:ponytail-review against the same PR in parallel, dedupes overlapping findings, and posts the unique ones as inline PR comments.
---

# Detailed Review

Three independent review passes over one PR, merged into one set of inline comments.

## Usage

`/detailed-review <pr-url-or-number> [owner/repo]`

If `owner/repo` is omitted, use the current repo's `origin` remote.

## Environment: output-filtering hooks

Some setups run a shell hook that rewrites `git`/`gh` commands and **compresses
their output, including into file redirects**. On the machine this skill was
written for that hook is `rtk` (a token-saving CLI proxy); the same trap applies
to any output-filtering hook.

Observed: `gh pr diff <n> > f.diff` on a PR with 5146 additions wrote a 511-line
file of `// ... 509 lines omitted` placeholders. `rtk proxy "gh pr diff <n>" > f.diff`
produced 5873 lines containing **zero** `diff --git` / `+++ b/` headers — `proxy`
un-filters what you *see* in the terminal, not what a redirect captures.

- To capture raw output, shell out from Python: `subprocess.run([...], capture_output=True)` is not intercepted, because the hook only rewrites the top-level Bash command (`python3`).
- **Always sanity-check a captured diff**: `grep -c '^+++ b/'` must equal the PR's `changedFiles`. Zero means you captured garbage.

**Why this matters more than it looks:** the failure is silent — no error, no
non-zero exit, and the file is plausibly large. Every downstream consumer (the
hunk parser in step 4, the line-anchor check, three subagents reviewing "the
diff") then operates on fiction and returns confidently wrong results. Detect it
at capture time or not at all.

## Process

### 1. Resolve the PR and set up worktrees

```
gh pr view <num> --repo <owner>/<repo> --json headRefOid,baseRefName,changedFiles,additions,url
git fetch origin pull/<num>/head:pr-<num>-review
git merge-base origin/<baseRefName> pr-<num>-review     # → BASE
git worktree add /tmp/pr<num>-wt pr-<num>-review        # shared, read-only
git worktree add /tmp/pr<num>-simplify pr-<num>-review --detach
```

**Review from a worktree, not from diff text.** The findings worth posting come
from reading *outside* the hunks — the caller that redefines a prop, the helper
600 lines up that already does this, the sibling file with the same styled-component.
Diff-only review degrades to style nits. Worktrees keep the user's working tree
and branch untouched, so this is still read-only with respect to their work.

The second worktree isolates the `simplify` agent, which normally applies edits.

Note the worktree has **no `node_modules`** — agents can't verify anything that
depends on installed packages. That's fine; see the unverifiable-findings rule below.

### 2. Launch 3 reviewers in parallel

One message, three `Agent` calls (`general-purpose`), `run_in_background: false`.
Subagents inherit no conversation context, so each prompt must be self-contained.

Give every agent:

- PR URL, title, size, base branch
- its worktree path and head SHA
- `BASE` merge-base SHA, and the exact diff command:
  `rtk proxy "git -C <worktree> diff <BASE>...HEAD -- <path>"`
- the rtk warning above, verbatim — an agent that reads a compressed diff reviews fiction
- a pointer to the repo's `CLAUDE.md` for conventions
- **READ-ONLY**: no edits, no writes, no `gh` posting, no commits, anywhere
- **verify PR-introduced**: a finding must be in the PR's own changes, not
  pre-existing code that merely appears as hunk context. Check against `BASE`.
  (This caught 2 false findings on the run this skill came from.)
- **unverifiable items**: report separately in prose, do not silently drop and do not assert

Agents:

- **A — Strict review**: Skill `review`. Correctness, security, performance, maintainability.
- **B — Simplify**: Skill `simplify`. Reuse / simplification / efficiency / altitude passes.
  Explicit override: *the skill normally applies fixes — report only, apply nothing.*
  Tell it to grep `sf/` and `src/` before claiming a new helper is novel.
- **C — Ponytail cuts**: Skill `ponytail:ponytail-review`. YAGNI, over-abstraction, dead code.

Each returns **a JSON array and nothing else**:

```json
[{"file":"src/...","line":123,"severity":"high|medium|low","category":"kebab-case",
  "title":"<=70 char claim","detail":"what's wrong + concrete failure scenario",
  "suggestion":"concrete fix, naming the existing helper if it's a reuse finding"}]
```

`detail` and `suggestion` are not optional — without them you cannot write a
comment body and will have to re-derive every fix yourself.

### 3. Dedupe

Merge the three lists. Two findings are the same **only if they describe the same
underlying concern** — judge semantically. Proximity is not identity: on the run
this skill came from, `hook.ts:163` (polling never stops) and `hook.ts:164`
(predicate duplicated across files) are one line apart and are different findings.
Both were posted.

Expect *less* overlap than feels intuitive — the three skills split cleanly by
lens (runtime bugs / abstraction boundaries / duplication). On a 38-file PR the
overlap was 2 near-collisions out of 15. If you're merging aggressively, you're
probably destroying findings.

Where two agents genuinely agree, keep the sharper phrasing. Where two findings
pull in opposite directions on the same subsystem, post both and say so — that
tension is information for the author.

### 4. Verify every line anchors in the diff

GitHub 422s any inline comment on a line outside the diff. Verify before posting,
never after. Context lines (` `) are valid anchors, not just `+` lines.

```python
# /tmp/anchor.py — run as `python3 /tmp/anchor.py` (subprocess dodges the rtk hook)
import re, json, subprocess
BASE, WT = "<merge-base-sha>", "/tmp/pr<num>-wt"
out = subprocess.run(["git", "-C", WT, "diff", f"{BASE}...HEAD"],
                     capture_output=True, text=True, check=True).stdout
files, cur, n = {}, None, 0
for line in out.split("\n"):
    if m := re.match(r'^\+\+\+ b/(.*)$', line): cur = m.group(1); files.setdefault(cur, set()); continue
    if m := re.match(r'^@@ -\d+(?:,\d+)? \+(\d+)', line): n = int(m.group(1)); continue
    if cur is None or line.startswith('---'): continue
    if line.startswith(('+', ' ')): files[cur].add(n); n += 1
print("files in diff:", len(files))   # must equal changedFiles
for f in json.load(open('/tmp/findings.json')):
    avail = files.get(f['file'])
    if not avail: print("NO-FILE", f['file'], f['line'])
    elif f['line'] in avail: f['anchor'] = f['line']; print("OK", f['file'], f['line'])
    else: f['anchor'] = min(avail, key=lambda x: abs(x - f['line'])); print("SNAP", f['file'], f['line'], "->", f['anchor'])
```

A finding that can't anchor anywhere (whole-file or architectural concern) goes
in a top-level comment instead of being dropped.

### 5. Confirm, then post

Posting is visible to others on a real PR. **Ask before submitting**, even if
earlier steps ran unattended. Ask two things via `AskUserQuestion`:

- **Format** — one review with inline comments (one notification, recommended) vs. individual comments (N notifications) vs. one summary comment.
- **Scope** — all findings, or high+medium only with nits folded into the body.

Present the deduped table first so the choice is informed.

**One review, N inline comments** (default):

```
gh api repos/<owner>/<repo>/pulls/<num>/reviews -X POST --input - <<'JSON'
{"commit_id":"<headRefOid>","event":"COMMENT","body":"...",
 "comments":[{"path":"src/foo.ts","line":42,"side":"RIGHT","body":"..."}]}
JSON
```

**Individual comments** — POST each to `/pulls/<num>/comments` with
`commit_id`, `path`, `line`, `side: "RIGHT"`. Drive it from Python, sleep ~1.5s
between posts to stay under secondary rate limits, and `--jq .html_url` so you
can hand the user the links and a `posted=N failed=M` tally.

Comment body format that reads well:

```
**🔴 High · efficiency** — <title>

<detail>

**Suggestion:** <suggestion>
```

Severity markers: `🔴 High`, `🟡 Medium`, `⚪ Nit`.

### 6. Clean up

```
git worktree remove /tmp/pr<num>-wt --force
git worktree remove /tmp/pr<num>-simplify --force
```

Leave the `pr-<num>-review` branch; tell the user the delete command rather than
running it.

## Notes

- If a reviewer times out or errors, post with whatever the other two returned and say so.
- Report unverifiable items to the user in prose, outside the posted comments (e.g. "asserts an asset filename exists in a package the worktree has no `node_modules` for — CI will catch it").
- Tell the user which lens produced what. It's how they learn whether all three passes are still earning their cost.
