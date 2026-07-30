---
name: composer-delegate
description: Delegate mechanical file edits to the Composer agent for faster execution. Use when you have a clear, fully-specified edit plan and need speed over reasoning depth.
---

# Composer Delegation

Composer is a fast external agent accessed via the `agent` CLI. It edits files quickly but lacks Claude's reasoning depth. Use it as fast hands — Claude does the thinking, Composer does the typing.

## When to Delegate to Composer

- Import changes across multiple files
- Adding/moving constants, types, or declarations
- Renaming variables/functions across files
- Applying a known pattern to multiple locations
- Mechanical refactors where every change is fully specified
- Boilerplate generation from a clear template

## When NOT to Delegate

- Exploration or discovery (Claude's Grep/Glob/Read are better)
- Design decisions or complex refactoring requiring judgment
- Changes where the "what" isn't fully specified yet
- Tasks requiring understanding of business logic
- Anything where you'd need to say "figure out the best way"

## Command Format

```bash
agent -p "<detailed instructions>" --model "Composer 2.5" --output-format text
```

**Timeout**: Set `timeout: 120000` (2 min) for multi-file edits.

## Prompt Guidelines

Composer needs explicit, step-by-step instructions. Do NOT leave room for interpretation.

### Structure

```
I need you to make the following changes in <absolute path to project root>:

### Step 1: Edit <absolute file path>
<Exact description of what to change — old text → new text>

### Step 2: Edit <absolute file path>
<Exact description of what to change>

Do NOT change any other code — only the changes described above.
```

### Rules

1. **Use absolute file paths** — Composer doesn't know your working directory
2. **Show exact old → new text** for replacements, not vague descriptions
3. **One instruction per step** — don't combine unrelated changes
4. **End with a constraint** — "Do NOT change any other code" prevents drift
5. **Keep prompts focused** — one logical task per invocation, not "fix everything"

## Parallel Execution

Run multiple Composer tasks simultaneously using `run_in_background: true`:

```
Bash(run_in_background: true): agent -p "Edit file A..." --model "Composer 2.5" --output-format text
Bash(run_in_background: true): agent -p "Edit file B..." --model "Composer 2.5" --output-format text
```

Only parallelize when tasks touch **different files**. Same-file edits must be sequential.

## Verification (Required)

Composer is fast but less careful. After every delegation:

1. **Read modified files** — confirm changes are correct and complete
2. **Check import ordering** — Composer may place imports in wrong groups
3. **Run type checking** — `yarn check-types`
4. **Handle deletions yourself** — Composer can't delete files

## Known Limitations

- Cannot delete files (blocked by sandbox)
- No access to Grep, Glob, or Read tools — searches are less precise
- May misplace imports (wrong group, missing newlines between groups)
- Less reliable with complex conditional logic or edge cases
- Stateless — each invocation starts fresh, no memory of previous calls
