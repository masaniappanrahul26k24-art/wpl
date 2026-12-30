---
name: commit
description: Use this skill when the user invokes /commit or asks to audit and commit staged changes. It performs a read-only repository and Git audit, asks for explicit confirmation, preserves the staged-change commit workflow, and maintains the separate progression changelog commit and push.
---

# Commit Progression Changelog Builder

Use this skill for the repository's `/commit` workflow.

This is the single active commit skill. The existing changelog helper remains at
`setup/.agents/skills/commit-progression-changelog-builder/scripts/update_changelog.py`.

## Safety Rules

- The audit is read-only. Do not modify files, stage files, create commits, or push.
- Never expose credentials, secrets, environment-variable values, keylogger contents, or
  raw remote URLs that might contain credentials.
- Never run destructive Git commands, force-push, or amend commits.
- Never stage the user's files. After explicit confirmation, the existing workflow may stage
  only `CHANGELOG.md` as part of the separate changelog commit.
- Wait for explicit affirmative confirmation before making any write or Git mutation.
- Report missing tools, files, and errors accurately.

## Read-Only Audit

Run all audit steps without changing repository state.

### 1. List repository files

Print files below `Source-Code/`, `apk/`, `assets/`, and `setup/`. Exclude
`.dart_tool/`, `build/`, `.idea/`, `*.iml`, and `android/local.properties`.

On Windows PowerShell, use a read-only listing with the required exclusions:

```powershell
$roots = @("Source-Code", "apk", "assets", "setup")
Get-ChildItem -Path $roots -File -Recurse -ErrorAction SilentlyContinue |
  Where-Object {
    $_.FullName -notmatch '\\\.dart_tool\\' -and
    $_.FullName -notmatch '\\build\\' -and
    $_.FullName -notmatch '\\\.idea\\' -and
    $_.Extension -ne ".iml" -and
    $_.FullName -notmatch '\\android\\local\.properties$'
  } |
  Sort-Object FullName |
  ForEach-Object { $_.FullName }
```

Do not print file contents.

### 2. Check development tools

Check Flutter, Git, Python, ADB, and OpenCode installation/configuration. Present each as
`PASS` or `MISSING`, with only concise diagnostic details:

```powershell
flutter --version
git --version
python --version
adb version
opencode --version
Test-Path "opencode.json"
git config --get user.name
git config --get user.email
```

Do not print environment variables or credential-bearing configuration. If a command is
unavailable, report `MISSING`; do not install or configure anything during the audit.

### 3. Verify required repository files

Verify these files and report `PASS` or `MISSING`:

- `.github/skills/commit/SKILL.md`
- `.github/prompts/commit.prompt.md`
- `setup/AGENTS.md`
- `setup/COMMIT_COMMAND.md`
- `opencode.json`
- `setup/.agents/skills/commit-progression-changelog-builder/scripts/update_changelog.py`
- `setup/keylogger/Windows/logs/.gitkeep`
- `CHANGELOG.md`

### 4. Check Git state

Collect:

- current branch: `git branch --show-current`
- origin remote: `git remote get-url origin`, but sanitize credentials and never print the raw
  URL
- staged files: `git diff --cached --name-only`
- unstaged files: `git diff --name-only`
- untracked files: `git ls-files --others --exclude-standard`
- full status: `git status --short`

For the origin, report the remote name and a credential-free host/path summary. If the URL
contains embedded credentials or a token, report only `origin configured (credentials removed)`
and do not reproduce it.

### 5. Display the complete audit report

Include:

- listed files
- tool status
- required-file verification
- Git branch and sanitized origin status
- staged, unstaged, and untracked files
- complete `git status --short`
- issues requiring attention

Never include file contents, diffs, secrets, environment values, remote credentials, or
keylogger log contents.

### 6. Ask for confirmation

After the complete report, ask exactly:

**Commit these files?**

Wait for an explicit affirmative response. Until that response is received, stop and make no
changes.

## Confirmed Commit Workflow

Only after the user explicitly confirms may the workflow proceed.

1. Run `git diff --cached --name-only`. If there are no staged files, stop and ask the user to
   stage files first. Never stage the user's files.
2. Inspect `git diff --cached --stat` and `git diff --cached` to understand the staged changes.
   Do not inspect or expose keylogger log contents.
3. Ask for the commit message and wait for the user's reply.
4. Ensure `CHANGELOG.md` is unstaged before committing the primary staged changes. Never reset
   unrelated files.
5. Commit only the user's already-staged changes with the chosen message.
6. Capture the new hash and current IST timestamp.
7. Prepend a progression entry to `CHANGELOG.md` using the existing helper script and
   preserve the helper's 3-4 line Progression Summary and 3-4 line Keylogger Report behavior.
   The Keylogger Report must report only a safe comparison summary; never read or display
   keylogger log contents.
8. Commit `CHANGELOG.md` separately as
   `docs(changelog): record progression for <new_commit>`.
9. Push both commits to `origin` using the configured branch.
10. Report the primary commit hash, changelog commit hash, push status, and the added
    `CHANGELOG.md` section.

The existing helper invocation remains:

```powershell
python setup/.agents/skills/commit-progression-changelog-builder/scripts/update_changelog.py `
  --changelog CHANGELOG.md `
  --from-git `
  --summary "<3-4 line summary>" `
  --keylog-comparison "<3-4 line keylogger report>" `
  --auto-commit `
  --auto-push
```

Use `git push -u origin HEAD` only after the user has confirmed the complete workflow.
Do not force-push or amend.
