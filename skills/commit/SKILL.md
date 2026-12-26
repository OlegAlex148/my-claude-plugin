---
name: commit
description: Create git commits for the Web Clock project following the project's Conventional Commits style and GitHub Flow branching conventions. Use this whenever the user asks to commit changes, create a commit, prepare a pull request, or otherwise wants staged/unstaged changes turned into a commit in this repo — including requests like "закоммить это", "сделай коммит", "запушь изменения", or "создай PR".
---

# Commit

Guidance for creating commits and managing branches/PRs in the Web Clock project, following **GitHub Flow** and **Conventional Commits**.

## Branch Naming Convention

- `feat/<feature-name>` — new features (e.g., `feat/mobile-layout-fix`)
- `fix/<issue-name>` — bug fixes (e.g., `fix/timezone-handling`)
- `docs/<doc-name>` — documentation updates (e.g., `docs/setup-guide`)
- `refactor/<area>` — code refactoring (e.g., `refactor/clock-logic`)

## Workflow Steps

1. **Create a feature branch** from `main`:

   ```bash
   git checkout main
   git pull origin main
   git checkout -b feat/your-feature-name
   ```

2. **Commit changes** following Conventional Commits (see format below).

3. **Push to remote**:

   ```bash
   git push -u origin feat/your-feature-name
   ```

4. **Create a Pull Request** on GitHub with:
   - Clear description of changes
   - Reference to any related issues
   - Steps to test the changes

5. **Merge to `main`** after review approval.

6. **Delete the feature branch** after merge (locally and on remote).

## Commit Message Convention

Use the Conventional Commits format:

```
<type>(<scope>): <subject>

<body>
```

**Types:**

- `feat` — new feature
- `fix` — bug fix
- `style` — code style changes (formatting, missing semicolons, etc.)
- `refactor` — code refactoring without feature or fix
- `docs` — documentation changes
- `chore` — maintenance tasks, dependencies

**Examples:**

- `feat(footer): add year display in footer`
- `fix(clock): correct timezone handling`
- `style: format code with prettier`
- `docs: update README with setup instructions`

Keep commits atomic and focused — each commit should represent a single logical change.

## Pull Request Description Guidelines

All PRs should include:

- **Summary** — description of what was implemented/changed
- **Testing** — steps to verify the changes
- **Related Issues** (if applicable) — references to GitHub issues
- **Notes** (optional) — any important context or caveats

**Example PR description structure:**

```
## Summary
- Brief description of the feature or fix
- Key changes made

## Testing
- Steps to test the changes
- Devices/browsers tested (for UI changes)
- Test coverage added (if applicable)

## Related Issues
Closes #<issue-number> (if applicable)

## Notes
Any additional context (optional)
```

## Practical steps when this skill triggers

Execution context:
Project status !`git status`
Recent commits !`git log --oneline -10`

1. Run `git diff` (staged + unstaged) to see what changed.
2. Determine the right Conventional Commits `type(scope)` for the change.
3. Stage relevant files by name (avoid `git add -A`/`.` to prevent accidentally including secrets or unrelated files).
4. Write a concise commit message (imperative, focused on _why_), following the format above.
5. Only commit when the user explicitly asked for a commit — never commit proactively.
6. If asked to create a PR, follow the branch naming convention and PR description template above.
