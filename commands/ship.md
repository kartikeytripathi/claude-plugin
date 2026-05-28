# /ship

Ship the current working changes as a pull request.

**Arguments:** `$ARGUMENTS` — commit message (required). Example: `/ship feat: add Next Lab button`

## Steps to follow exactly, in order:

1. Run `git status` and `git diff --stat` in parallel to understand what changed.

2. Run `git log --oneline -5` to learn the commit message style used in this repo.

3. Stage all modified and untracked files that are relevant to the change. Do NOT stage `.env*`, secrets, or build artifacts. Use specific file paths where possible — avoid `git add .` unless the change spans many files.

4. Create a commit using the message from `$ARGUMENTS`. Always append the co-author trailer:
   ```
   Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
   ```
   Use a HEREDOC to pass the message to avoid quoting issues.

5. Push the branch. If the current branch is `main`, first create a feature branch named after the commit message slug (e.g. `feat/add-next-lab-button`) using `git checkout -b`, then push with `-u origin`.

6. Create a pull request with `gh pr create`. Use this body format:
   ```
   ## Summary
   <1-3 bullet points describing what changed and why>

   ## Test plan
   <bulleted checklist of what to verify before merging>

   🤖 Generated with [Claude Code](https://claude.com/claude-code)
   ```

7. Print the PR URL so the user can review it.

## Rules
- Never skip steps.
- Never push directly to main — always go through a PR.
- If there are no changes to commit, say so and stop.
- If the commit message argument is missing, ask for it before doing anything.
