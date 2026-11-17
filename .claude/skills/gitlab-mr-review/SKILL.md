---
name: gitlab-mr-review
description: >
  GitLab MR Review
  trigger phrase:
  - GitLab MR review
  - "review MR", "review merge request"
  Input: GitLab MR URL（e.g. https://gitlab.com/group/project/-/merge_requests/123）
---

# GitLab MR Review

Automated code review workflow: parse MR URL, checkout branches, analyze diffs, perform deep review, and post inline comments via GitLab MCP.

## Workflow

### Step 1: Parse MR URL

Extract `project_path` and `merge_request_iid` from the URL.

Pattern: `https://{host}/{project_path}/-/merge_requests/{iid}`

Example:
- URL: `https://gitlab.deepwisdomai.com/solutions_general/metagpt/metagptx-backend/-/merge_requests/3141`
- project_path: `solutions_general/metagpt/metagptx-backend`
- iid: `3141`

### Step 2: Fetch MR Details

Use `mcp__gitlab__get_merge_request` to get:
- `source_branch`, `target_branch`
- `diff_refs.base_sha`, `diff_refs.head_sha`, `diff_refs.start_sha` (required for inline comments)
- `title`, `description`, `author`

```
mcp__gitlab__get_merge_request(project_id=project_path, merge_request_iid=iid)
```

### Step 3: Checkout & Diff

Run in parallel:

```bash
git fetch origin <source_branch> <target_branch>
```

Then:

```bash
git checkout <source_branch>
git log --oneline origin/<target_branch>..origin/<source_branch>
git diff origin/<target_branch>...origin/<source_branch>
```

### Step 4: Deep Code Review

**Review the whole MR regardless of the number of findings.** Severity determines priority. A clean review can finish with zero findings.

1. Inventory the changes at the MR's reviewed head with `git diff --name-status <base_sha> <head_sha>`. Read the linked issue and its acceptance criteria when available. Keep a working checklist of changed files, affected behaviors, and requirements. For a large or truncated diff, read it in batches and carry the remaining checklist into the next batch.
2. Read every changed hunk in its full file context. For each changed behavior, trace the inputs from its callers and the outputs to their consumers. Check the applicable failure paths, including retries, partial writes, authorization, compatibility with existing data, and concurrency. Check whether the tests would fail if the required behavior broke.
3. Make a fresh pass for missed defects before drafting comments. Start from callers, requirements, and interactions between changed files. When independent reviewers are available, give them the diff and relevant requirements without sharing earlier findings. Split large reviews into distinct scopes and reconcile their coverage against the checklist.
4. Follow each concrete lead until code, a focused test, or a safe local check confirms or rules it out. For a confirmed finding, identify a reachable trigger, the observable consequence, and the changed line responsible. When a new failure mode emerges, revisit the other paths it could affect. Merge duplicates that share a root cause and a single fix. Keep independently fixable issues separate.

Finish when every checklist item has been examined and the fresh pass has no concrete leads left to investigate. If access or execution limits prevent completion, identify the exact paths or behaviors still unverified and mark the review partial.

#### Review Checklist

Categorize findings by severity:

| Severity | Label | Criteria |
|----------|-------|----------|
| HIGH | Security, Data Loss, Critical Bug | Path traversal, injection, auth bypass, data corruption |
| MEDIUM | Authorization, Business Logic, Performance | Missing permission checks, missing validation, N+1 queries |
| LOW | Code Quality, Style, Error Handling | Dead code, naming, silent failures, missing tests |

For each finding, include:
- Severity tag and category
- Concrete description of the problem
- Code snippet showing the issue
- Suggested fix with code example (reference existing codebase patterns when possible)

### Step 5: Post Inline Comments

Use `glab mr note create` to post the finding as inline merge request comments.
Use `--file $file` for the file and `--line $line` for the positioning.

Post every distinct confirmed finding across all severity levels. Check existing discussions first and link an existing thread when it already covers the same issue.

Examples of how to use it:

```
# Add a diff comment on line 42 of main.go
glab mr note create 123 --file main.go --line 42 -m "Needs refactoring"

# Add a diff comment on lines 10-15 (multiline range)
glab mr note create 123 --file main.go --line 10:15 -m "Extract this block"

# Add a diff comment on a removed line (old side)
glab mr note create 123 --file main.go --old-line 7 -m "Why was this removed?"

# Add a file-level diff comment (no line specified)
glab mr note create 123 --file main.go -m "General comment on this file"
```

Key rules:
- For **added lines** (in the diff's new file): set `new_line` to the line number, `old_line` to `null`
- For **deleted lines** (in the diff's old file): set `old_line` to the line number, `new_line` to `null`
- For **unchanged context lines**: set both `old_line` and `new_line`
- `old_path` and `new_path` are the same unless the file was renamed
- Post all comments **in parallel** since they are independent

#### Comment Format

```markdown
<severity_emoji> **[<SEVERITY> - <Category>] <Title>**

<Description of the problem>

<Code snippet or reference>

**<Suggestion label>** <Fix with code example>
```

Severity emoji mapping: HIGH = `🔴`, MEDIUM = `🟡`, LOW = `🟢`

### Step 6: Summary

Include one row per confirmed finding, ordered by severity. Link its discussion when available.

```markdown
| # | File | Line | Severity | Issue |
|---|------|------|----------|-------|
| 1 | path/to/file.py | 123 | HIGH | [Description](discussion-url) |
| ... |
```

Include the MR web URL for reference.
