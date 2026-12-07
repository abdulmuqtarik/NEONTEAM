# Contributing to NEON TEAM

Thank you for considering a contribution. Contributions include code, tests, documentation, design, research, translation, issue triage and mentoring.

## 1. Before you start

1. Read the [Code of Conduct](CODE_OF_CONDUCT.md), [Community Guidelines](COMMUNITY.md) and [Security Policy](SECURITY.md).
2. Read the README and the target project's README.
3. Search existing issues and pull requests before opening a new one.
4. For substantial changes, open an issue or discussion first and agree on scope with the maintainer.
5. Do not begin work on a task already assigned to someone else without coordinating with them.

## 2. Choose the right contribution route

- **Public contributor:** fork the repository, create a branch in your fork and open a pull request.
- **Trusted collaborator:** use an assigned branch in the upstream repository when a maintainer has granted write access.
- **Beginner / learner:** choose an issue marked `good first issue` or `learning`; ask questions and request a mentor.
- **Kid Team participant:** work only in the designated learning repository or supervised fork, with the assigned mentor's guidance. Do not request production access.

No contributor needs write access to the upstream repository to contribute.

## 3. Branch naming

Use lowercase names and hyphens:

```text
feat/<area>/<short-description>
fix/<area>/<short-description>
docs/<area>/<short-description>
test/<area>/<short-description>
research/<area>/<short-description>
learn/<track>/<short-description>
```

Examples:

```text
feat/ai-ml/dataset-validator
fix/software/input-validation
docs/community/onboarding
learn/python/first-cli
```

Do not use `main`, `release/*` or another contributor's branch for personal work.

## 4. Fork workflow

Replace `<your-username>` with your GitHub username.

```bash
git clone https://github.com/<your-username>/NEONTEAM.git
cd NEONTEAM

git remote add upstream https://github.com/abdulmuqtarik/NEONTEAM.git
git fetch upstream
git switch -c docs/community/my-contribution

# Make your changes, then inspect them.
git status
git diff --check
git diff

git add <specific-files>
git commit -m "docs: improve community onboarding"
git push -u origin docs/community/my-contribution
```

Then open a pull request from your fork's branch into `abdulmuqtarik/NEONTEAM:main`.

Keep your branch current:

```bash
git fetch upstream
git switch main
git merge --ff-only upstream/main
git switch docs/community/my-contribution
git rebase main
```

If a rebase becomes confusing, stop and ask for help. Do not force-push to the upstream repository. If you need to update your own fork branch after a rebase, use `--force-with-lease`, never a blind `--force`.

## 5. Assigned-branch workflow

Only use this route if a maintainer has explicitly granted repository write access and assigned the project branch.

```bash
git clone https://github.com/abdulmuqtarik/NEONTEAM.git
cd NEONTEAM
git switch main
git pull --ff-only
git switch -c feat/software/my-feature

# Make and test your changes.
git status
git diff --check
git add <specific-files>
git commit -m "feat: describe the change"
git push -u origin feat/software/my-feature
```

Open a pull request into the target branch specified by the maintainer. Having write access does not authorize direct pushes to `main`.

## 6. Commit messages

Use a short, descriptive prefix:

- `feat:` new capability
- `fix:` defect correction
- `docs:` documentation
- `test:` tests
- `refactor:` internal restructuring
- `build:` build or dependency tooling
- `security:` security improvement
- `research:` research or experiment

Example: `fix: validate empty project slug`

## 7. Pull request requirements

A pull request should:

- Explain the problem and the proposed solution.
- Link the relevant issue (`Closes #123` when appropriate).
- State what changed and what did not change.
- Include tests and their results, or explain why tests are not applicable.
- Include screenshots or recordings for meaningful UI changes.
- Update documentation where behavior or setup changes.
- Identify migration, compatibility, privacy and security implications.
- Be limited to one coherent change where practical.

Use the pull request template. Mark work as a draft if it is not ready for review.

## 8. Review and merge

- Automated checks must pass, unless a maintainer documents an approved exception.
- A reviewer may request changes, ask questions or leave suggestions.
- Authors should respond respectfully and resolve review threads.
- The author must not approve their own pull request.
- Project maintainers decide whether changes meet project requirements.
- Changes affecting shared architecture, security boundaries, data handling or public interfaces require senior engineering review.
- The designated maintainer merges the pull request after approval.

A review is about the work, not the worth of the contributor. Explain requested changes and provide a path to resolution.

## 9. Security and privacy

Never commit passwords, tokens, private keys, `.env` files, personal data, customer data or private datasets. Do not upload malware, exploit code targeting systems without authorization, or sensitive vulnerability details to public issues. Follow [SECURITY.md](SECURITY.md).

## 10. Questions and help

If blocked, explain what you tried, what you expected and what happened. Share minimal reproducible examples, sanitized logs and relevant environment details. Never share credentials or private user data.

We welcome first contributions. We do not expect beginners to know everything; we do expect care, honesty and willingness to learn.
