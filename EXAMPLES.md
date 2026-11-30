# 📚 Git Smart Commit - Usage Examples

## Scenario 1: Simple Feature Development

```bash
# 1. Create a feature branch
git checkout -b feature/add-login

# 2. Make changes
vim src/auth.js src/components/Login.tsx

# 3. Run smart commit (stage + commit + push + create PRs to uat and main)
git smartc

# What happens:
# - Fetches origin so it knows what is already pushed
# - Stages all changes
# - The selected AI provider analyzes your code changes
# - Generates a commit message: "feat(auth): add login form component"
#   (plus a short body describing what changed, sized to the change)
# - Shows the plan and waits for confirmation
# - Creates the commit and pushes to origin/feature/add-login
# - For each target (uat, main), analyzes the diff origin/<target>...feature/add-login
#   and generates a PR title and a PR description
#   (fills in the repo's pull_request_template.md if one exists)
# - Creates a PR to uat and a PR to main
```

## Scenario 2: Bug Fix with Quick Commit

```bash
# 1. Make a fix
git checkout bugfix/null-check
vim src/utils/parser.js

# 2. Quick commit without PR
git smartc --push-only     # aliases: --no-pr, -po, -p

# What happens:
# - Same as above but without PR creation
# - No target branches are analyzed and no PR titles/descriptions are generated — just commit & push
# - Use when you just want to push and handle PRs manually
```

## Scenario 2.1: Commit Message vs PR Title (Branch Diff Analysis)

```bash
# 1. Create feature branch from develop
git checkout -b feature/auth-enhancement develop

# 2. Make several changes, committing each one locally
vim src/auth.js          # Add 2FA validation
git smartc --no-pr

# ... more work ...
vim src/models/User.ts   # Update User model
git smartc --no-pr

# ... more work ...
vim src/middleware/auth.ts  # Update middleware

# 3. Commit the last change and create PRs to both develop and main
git smartc develop,main

# The PLAN shows:
# ├─ Commit message (current changes only): "fix(auth): update middleware logic"
# ├─ PR to develop: "feat(auth): add 2FA validation and update middleware"
#    (analyzes ALL commits: 2FA + model update + middleware fix)
# └─ PR to main: "feat(auth): comprehensive authentication enhancement"
#    (analyzes ALL commits across the larger branch diff to main)
# Each PR also gets its own generated description (Summary, Changes, How to test).

# Why different?
# - Commit message = just what's being committed NOW
# - PR title/description = summary of ALL changes between the branches
# - This gives reviewers better context for each target branch
```

## Scenario 2.2: Skipping Steps — Push Only, PR Only

The run is a pipeline (`stage → commit → push → pr`) and each step is skipped
when it has nothing to do, so most of these need no flag at all.

```bash
# You already committed by hand; just push and open the PR.
git commit -m "fix(parser): handle null input"
git smartc uat
# stage   skipped (working tree clean)
# commit  skipped (nothing staged)
# push    origin/bugfix/null-check
# pr      → uat

# The branch is already pushed — you only want the PR.
git smartc uat
# stage   skipped (working tree clean)
# commit  skipped (nothing staged)
# push    skipped (origin already up to date)
# pr      → uat
```

Use the explicit flags when your intent differs from what the state suggests:

```bash
# Dirty tree, but leave every local change alone: push + PR only.
git smartc uat -nc

# Same, spelled as intent rather than as a skipped step.
git smartc uat --pr-only

# Commit locally now, push later yourself.
git smartc uat -np

# Not sure what a run will do? Ask first — it changes nothing.
git smartc uat --dry-run
```

## Scenario 2.5: Manual Stage Mode (Selective Commit)

```bash
# When you have multiple changes but want to commit them separately

# 1. Stage only specific files
git add src/auth.js src/components/Login.tsx
# (don't add tests yet)

# 2. Create commit from only staged files
git smartc --no-stage      # alias: -ns

# What happens:
# - Takes ONLY staged changes for diff analysis
# - Generates commit message for those files
# - Commits without auto-staging everything
# - Other modified files remain uncommitted

# 3. Later, stage and commit the remaining changes
git add tests/auth.test.js
git smartc --no-stage
```

This is powerful when you want to:
- Commit logic changes separately from tests
- Split a large change into logical parts
- Exclude debug/temp files from commit
- Keep commits atomic and focused

## Scenario 3: Multiple Changes to Same Feature

```bash
# Change 1: Add password validation
vim src/validation.js
git smartc --no-pr

# Change 2: Add password strength indicator
vim src/components/PasswordStrength.tsx
git smartc --no-pr

# Change 3: Update tests, then open the PRs
vim tests/validation.test.js
git smartc

# Result: 3 separate commits with meaningful messages, and PRs
# whose titles and descriptions summarize all three
```

## Scenario 4: Custom Target Branches

```bash
# Instead of uat/main, open PRs to dev/staging/prod
git smartc dev,staging,prod

# What happens:
# - Commit and push (as usual)
# - Create a PR to dev, staging, and prod (each with its own title and description)
# - Print merge instructions for each target that ended up with an open PR

# Merge locally into the non-protected targets as well
git smartc dev,staging,prod --merge-local
# - dev and prod are merged locally and pushed
# - staging is protected (main, master, uat, staging) — merge it via the GitHub UI
```

## Scenario 5: Refactoring Large Codebase

```bash
# Make many changes
git checkout -b refactor/db-layer
# ... make 50+ file changes ...

# Run smart commit
git smartc

# What happens:
# - The AI model analyzes the large diff
# - Identifies that it's a DB layer refactor
# - Generates: "refactor(db): extract database layer into separate module"
#   with one bullet per distinct part of the change in the body
# - Creates a meaningful commit despite the size
# - Note: very large diffs are truncated (5000 lines for the commit message,
#   8000 lines for PR titles/descriptions)
```

## Scenario 6: Dependency Updates

```bash
# Update dependencies
npm update
git smartc

# Generated message might be:
# "chore(deps): update dependencies"
```

## Scenario 7: Documentation Changes

```bash
# Update docs
vim README.md
vim docs/API.md
git smartc

# Generated message might be:
# "docs: add API authentication examples"
```

## Scenario 8: Performance Optimization

```bash
# Optimize query
vim src/services/api.ts
git smartc

# Generated message might be:
# "perf(api): add request caching layer"
```

## Scenario 9: CI/CD Configuration

```bash
# Update CI configuration
vim .github/workflows/main.yml
git smartc

# Generated message might be:
# "ci: add pre-commit linting checks"
```

## Scenario 10: Complex Multi-part Feature

```bash
# Part 1: Core feature
git checkout -b feature/payment-gateway
# ... implement Stripe integration ...
git smartc --no-pr

# Part 2: Webhook handler
# ... add webhook handler ...
git smartc --no-pr

# Part 3: Tests
# ... add comprehensive tests ...
git smartc --no-pr

# Part 4: Documentation, then open the PRs
# ... update docs ...
git smartc

# Result: 4 well-organized commits:
# 1. "feat(payment): integrate Stripe API"
# 2. "feat(payment): add webhook handler"
# 3. "test(payment): add integration tests"
# 4. "docs(payment): add Stripe setup guide"
# and PRs titled e.g. "feat(payment): add Stripe payment gateway"
```

## Common Workflows Comparison

### Old Manual Process (10+ minutes)

```bash
# Step 1: Stage changes (1 min)
git add .
git status

# Step 2: Think of commit message (2 min)
# Write something vague like "update code"

# Step 3: Commit (1 min)
git commit -m "update code"

# Step 4: Push (1 min)
git push

# Step 5: Create PR manually (3+ min)
# - Open GitHub
# - Navigate to repo
# - Click "New PR"
# - Fill in title and description
# - Click create

# Step 6: Repeat the PR for each target branch (2+ min each)
```

### With git-smart-commit (30 seconds)

```bash
git smartc
# - Review the plan: commit message, PR titles and descriptions (10 sec)
# - Confirm once (or pass -y to skip the prompt)
# - System does the rest (20 sec)
```

### With --no-stage (Manual Selective Commits)

```bash
# Workflow for precise control
git add src/core-feature.js
git smartc --no-stage --no-pr  # Commit 1: Core logic
# Result: "feat(core): implement search algorithm"

git add tests/core.test.js
git smartc --no-stage --no-pr  # Commit 2: Tests
# Result: "test(core): add search algorithm tests"

git add docs/SEARCH.md
git smartc --no-stage          # Commit 3: Documentation + PRs
# Result: "docs(core): add search documentation"

# Total time: 1.5 minutes for 3 well-organized commits
# Quality: Each commit is focused and meaningful
```

## Model Selection

The tool uses a small, fast model from whichever provider you configure.
Commit messages and PR titles are a summarization/classification task, so
speed and cost matter more than deep reasoning.

| Provider | Default model | Override |
|----------|---------------|----------|
| Claude (`CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY`) | `claude-haiku-5-5` | Edit `CONFIG.model` in the script |
| OpenAI (`OPENAI_API_KEY`) | `gpt-6-luna` | `OPENAI_MODEL` |
| Google Gemini (`GEMINI_API_KEY` or `GOOGLE_API_KEY`) | `gemini-3.1-flash-lite` | `GEMINI_MODEL` |
| OpenCode (`OPENCODE_API_KEY`) | `deepseek-v4.1-flash` | `OPENCODE_MODEL` |

If several credentials are set, the first one in the table wins. The script
prints which provider and model it selected on every run.

## Tips for Best Results

### Good Example

```bash
# Change multiple related files
# - Add new feature module
# - Update imports in main app
# - Add tests
# - Update documentation

# The model will generate:
# "feat(search): add full-text search functionality"
```

### Less Ideal

```bash
# Change many unrelated files
# - Fix a bug in auth.js
# - Add feature in products.ts
# - Update config file
# - Delete old files

# Result might be vague: "chore: update multiple files"
# Recommendation: commit each logical change separately
```

## Integration with CI/CD

### GitHub Actions Example

```yaml
# .github/workflows/smart-merge.yml
name: Auto Merge Feature
on:
  push:
    branches: [feature/*, bugfix/*]

jobs:
  merge:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Check if PR exists
        run: |
          # Only auto-merge if PR was created by git-smart-commit
          # You can identify it by commit message pattern
```

## Environment Variables

```bash
# Required: set ONE of these (tried in this order)
export CLAUDE_CODE_OAUTH_TOKEN=$(claude setup-token)  # Claude subscription
export ANTHROPIC_API_KEY=sk-ant-api03-...              # Claude API
export OPENAI_API_KEY=sk-...                           # OpenAI
export GEMINI_API_KEY=...                              # Google Gemini
export OPENCODE_API_KEY=oc_sk_...                      # OpenCode Console or Go
export OPENCODE_PLAN=go                                # only for a Go subscription
export GIT_SMART_COMMIT_PROVIDER=opencode              # optional: force a provider

# Optional: model overrides
export OPENAI_MODEL=gpt-6-luna
export GEMINI_MODEL=gemini-3.1-flash-lite
export OPENCODE_MODEL=deepseek-v4.1-flash

# Add to ~/.zshrc or ~/.bashrc to persist.
# For PR creation, authenticate the gh CLI once:
gh auth login
```

See the README for endpoint, proxy, timeout and retry settings.

## Troubleshooting Specific Scenarios

### Scenario: Merge conflicts during --merge-local

```bash
# If git smartc fails while merging locally into a target
git merge --abort
git checkout develop
git pull origin develop
git merge feature/my-branch
# Resolve conflicts manually, then push
git push origin develop
git checkout feature/my-branch
```

### Scenario: Want to write the message yourself

```bash
# Commit by hand, then let git smartc push and open the PRs
git add .
git commit  # Opens editor for message
git smartc  # commit step is skipped (nothing staged)
```

### Scenario: Accidentally committed to wrong branch

```bash
git reset HEAD~1
git checkout correct-branch
git smartc
```

## Best Practices

1. **Commit frequently** - Small, logical changes are easier for AI to describe
2. **Keep branches focused** - One feature per branch for better commit messages and PR descriptions
3. **Review the plan** - Always confirm the generated message, titles and descriptions make sense
4. **Use conventional format** - Helps with changelog generation and CI automation
5. **Test before committing** - Ensure tests pass before running git smartc
6. **Use `--dry-run`** when unsure - It prints the plan and changes nothing

## Advanced: Custom Commit Prompts

You can modify the prompts in `git-smart-commit.js` to generate different styles:

```javascript
// Current format: conventional commits
// Possible alternatives:
// - Angular style
// - Gitmoji style
// - Custom company format
// - With generated changelog entries
```
